local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")

wait(1)

local plantSeedRE = Instance.new("RemoteEvent")
plantSeedRE.Name = "PlantSeedRE"
plantSeedRE.Parent = ReplicatedStorage

print("✓ RemoteEvent created")

local assets = ReplicatedStorage:WaitForChild("Assets")
local plantFolder = assets:WaitForChild("Plant")
local cropsFolder = assets:WaitForChild("Crops")
local SeedModule = require(ReplicatedStorage:WaitForChild("SeedModule"))

-- JANGAN WaitForChild tanpa batas buat MutationModule -- kalau
-- belum ditaruh di ReplicatedStorage, script ini (dan DataStore-nya)
-- bakal nge-hang SELAMANYA. Sekarang non-blocking: kalau gagal ketemu/
-- gagal require, sistem mutation dinonaktifkan (dummy no-op), tapi
-- SISANYA (plant, DataStore, dll) tetap jalan normal.
local DUMMY_MUTATION_MODULE = {
    Roll = function() return {} end,
    GetMultiplier = function() return 1 end,
    GetMultiplierFromInstance = function() return 1 end,
    Serialize = function() return "" end,
    Deserialize = function() return {} end,
    ClearEffects = function() end,
    ApplyEffects = function() end,
    ApplyAttributes = function() end,
    Apply = function() end,
    GetNameSuffix = function() return "" end,
}

local MutationModule = DUMMY_MUTATION_MODULE
local mutationModuleScript = ReplicatedStorage:FindFirstChild("MutationModule")
if mutationModuleScript and mutationModuleScript:IsA("ModuleScript") then
    local success, result = pcall(require, mutationModuleScript)
    if success and type(result) == "table" then
        MutationModule = result
        print("✓ MutationModule loaded")
    else
        warn("❌ MutationModule require failed, mutation dinonaktifkan sementara:", result)
    end
else
    warn("⚠ MutationModule tidak ditemukan di ReplicatedStorage. Mutation dinonaktifkan, tapi plant/DataStore tetap jalan normal.")
end

print("✓ Assets loaded")

local PlantSaveModule
local USE_DATASTORE = false

local dataStoreScript = script.Parent:FindFirstChild("PlantDataStore")
if dataStoreScript and dataStoreScript:IsA("ModuleScript") then
    local success, result = pcall(function()
        return require(dataStoreScript)
    end)
    if success and type(result) == "table" then
        PlantSaveModule = result
        USE_DATASTORE = true
        print("✓ PlantDataStore loaded successfully")
    else
        warn("❌ PlantDataStore require failed:", result)
        warn("⚠ DataStore disabled - plants will NOT save!")
    end
else
    warn("❌ PlantDataStore ModuleScript not found")
    warn("⚠ DataStore disabled - plants will NOT save!")
end

-- activePlants[userId] = { [plotKey] = { serverClone, clientClone, penanda, targetPart, plantData, plotKey } }
local cooldowns = {}
local activePlants = {}

local ALLOWED_SEEDS = {
    ["Carrot"] = true,
    ["Coconut"] = true,
    ["Blueberry"] = true,
    ["Tomato"] = true
}

local function isOwnerServer(player, targetPart)
    if not targetPart then return false end

    local gardenModel = targetPart.Parent
    if not gardenModel or not gardenModel:IsA("Model") then
        gardenModel = targetPart:FindFirstAncestorOfClass("Model")
    end

    if not gardenModel then return false end

    local ownerValue = gardenModel:FindFirstChild("Owner")
    if not ownerValue then return false end

    return ownerValue.Value == player.UserId
end

-- ✅ FIX (bug "cuma 2 plant" & bug "gak muncul lagi"):
-- ✅ FIX (bug "sisa 1 plant"): SATU platform plot bisa ditanami BANYAK plant
-- di titik klik yang beda-beda (lihat "Tanaman_X_Z" marker di createPlant).
-- plotKey SEBELUMNYA cuma berdasarkan posisi Part platform-nya sendiri,
-- jadi 3 plant di platform yang sama = 3x plotKey yang SAMA = saling timpa
-- di DataStore, cuma yang terakhir disave yang selamat.
--
-- Sekarang plotKey = nama platform + posisi klik LOKAL (relatif ke platform
-- itu sendiri, bukan ke keseluruhan Garden). Ini juga otomatis tahan
-- terhadap Garden instance yang beda tiap join, karena tidak bergantung ke
-- posisi absolut/gardenPivot sama sekali.
local function getPlotKey(targetPart, clickPosition)
    if not targetPart then return nil end
    local localOffset = targetPart.CFrame:PointToObjectSpace(clickPosition)
    return string.format("%s@%.1f_%.1f", targetPart.Name, localOffset.X, localOffset.Z)
end

local function parsePlotKey(plotKey)
    local partName, xStr, zStr = plotKey:match("^(.+)@([%-%d%.]+)_([%-%d%.]+)$")
    if not partName then return nil end
    return partName, tonumber(xStr), tonumber(zStr)
end

-- Dipakai saat load: cari plot PLATFORM (by name) di garden yang sedang
-- dimiliki player, lalu hitung ulang posisi klik dunia dari offset lokalnya.
local function findPlotPartByKey(gardenModel, plotKey)
    local partName, offsetX, offsetZ = parsePlotKey(plotKey)
    if not partName then return nil, nil end

    local plotPart = gardenModel:FindFirstChild(partName, true)
    if not plotPart or not plotPart:IsA("BasePart") then return nil, nil end

    local worldPoint = plotPart.CFrame:PointToWorldSpace(Vector3.new(offsetX, 0, offsetZ))
    local tinggiPermukaan = plotPart.Position.Y + (plotPart.Size.Y / 2)
    local clickPos = Vector3.new(worldPoint.X, tinggiPermukaan, worldPoint.Z)

    return plotPart, clickPos
end

-- ✅ FIX (bug "kedua kalinya gak muncul"): cari Garden yang SEDANG dimiliki
-- player berdasarkan value Owner, TIDAK peduli nama instance-nya apa.
-- Jadi walau Garden yang di-assign beda tiap join, tetap ketemu.
local function findOwnedGarden(player, gardenFolder)
    for _, gardenModel in ipairs(gardenFolder:GetChildren()) do
        if gardenModel:IsA("Model") then
            local ownerValue = gardenModel:FindFirstChild("Owner")
            if ownerValue and ownerValue.Value == player.UserId then
                return gardenModel
            end
        end
    end
    return nil
end

local function giveCropToPlayer(player, seedName, weight, toolScale, mutationList)
    local cropTemplate = cropsFolder:FindFirstChild(seedName)
    if not cropTemplate then
        warn("Crop template tidak ada:", seedName)
        return
    end

    local cropClone = cropTemplate:Clone()
    cropClone.Name = seedName .. " " .. math.floor(weight * 10) / 10 .. "kg" .. MutationModule.GetNameSuffix(mutationList)

    for _, part in ipairs(cropClone:GetDescendants()) do
        if part:IsA("BasePart") then
            part.Size = part.Size * toolScale
        end
    end

    -- ✅ Efek visual (Attachment) HARUS di sebuah BasePart, tapi attribute
    -- mutation-nya kita taruh di Tool-nya LANGSUNG (bukan di part), karena
    -- SellSystemServer baca attribute dari instance Tool itu sendiri.
    if mutationList and #mutationList > 0 then
        local toolPart = cropClone.PrimaryPart or cropClone:FindFirstChildWhichIsA("BasePart")
        if toolPart then
            MutationModule.ApplyEffects(toolPart, mutationList)
        end
        MutationModule.ApplyAttributes(cropClone, mutationList)
    end

    local backpack = player:FindFirstChild("Backpack")
    if backpack then
        cropClone.Parent = backpack
    end
end

local function calculateOfflineProgress(plantedTime, growTime)
    local elapsed = os.time() - plantedTime
    local progress = math.clamp((elapsed / growTime) * 100, 0, 100)
    return progress
end

local function calculateOfflineFruitStates(fruitStates, respawnTime)
    local newStates = {}
    local currentTime = os.time()

    for i, state in pairs(fruitStates) do
        if state.visible then
            newStates[i] = {visible = true, lastHarvest = 0}
        else
            local timeSinceHarvest = currentTime - state.lastHarvest
            if timeSinceHarvest >= respawnTime then
                newStates[i] = {visible = true, lastHarvest = 0}
            else
                newStates[i] = state
            end
        end
    end

    return newStates
end

-- Hanya plant "hoki" yang dapat size (multiplier) lebih besar.
-- Plant normal selalu multiplier = 1 (size default).
-- ✅ FIX (bug "melayang" pas hoki): SIZE part di-scale pakai multiplier,
-- tapi JARAK antar part (offset ke primary) sebelumnya TIDAK ikut discale.
-- Jadi pas plant hoki (lebih besar), batang membesar tapi buah/daun tetap
-- di jarak posisi template ASLI (kecil) -> keliatan lepas/melayang.
-- Sekarang translasi offset-nya ikut discale pakai scaleFactor yang sama
-- dengan yang dipakai buat size (multiplier * progress tumbuh saat ini).
local function scaleOffset(offset, scaleFactor)
    local rotationOnly = offset - offset.Position
    return CFrame.new(offset.Position * scaleFactor) * rotationOnly
end

local function rollPlantStats(config)
    local rng = Random.new()
    local rollHoki = rng:NextInteger(1, 100)
    local isHoky = rollHoki >= 85

    local multiplier, weight
    if isHoky then
        multiplier = rng:NextNumber(1.7, 2.3)
        weight = rng:NextNumber(config.hokyMinWeight, config.hokyMaxWeight)
    else
        multiplier = 1
        weight = rng:NextNumber(config.minWeight, config.maxWeight)
    end

    return multiplier, weight, isHoky
end

local function setupFruitHarvest(player, serverClone, clientClone, plantData, config, targetPart, clickPosition)
    local maxFruits = config.maxFruits or 3
    local respawnTime = config.fruitRespawnTime or 60
    local promptsFolder = serverClone:FindFirstChild("Prompts")

    if not promptsFolder then return end

    for _, promptPart in ipairs(promptsFolder:GetChildren()) do
        if promptPart:IsA("BasePart") then
            promptPart.Transparency = 1
            promptPart.CanCollide = false
            promptPart.CanQuery = false
            promptPart.CanTouch = false
        end
    end

    local savedFruitStates = plantData:FindFirstChild("FruitStates")
    local fruitStates = {}

    if savedFruitStates then
        for i = 1, maxFruits do
            local stateValue = savedFruitStates:FindFirstChild("Fruit_" .. i)
            if stateValue then
                local parts = string.split(stateValue.Value, "|")
                fruitStates[i] = {
                    visible = parts[1] == "true",
                    lastHarvest = tonumber(parts[2]) or 0
                }
            else
                fruitStates[i] = {visible = true, lastHarvest = 0}
            end
        end

        fruitStates = calculateOfflineFruitStates(fruitStates, respawnTime)
    else
        for i = 1, maxFruits do
            fruitStates[i] = {visible = true, lastHarvest = 0}
        end
    end

    -- ✅ Mutation per-fruit: kalau ada data tersimpan, PAKAI itu (biar gak
    -- ke-reroll tiap kali plant di-load ulang). Kalau gak ada (fruit baru),
    -- ROLL mutation baru buat fruit itu.
    local savedMutationStates = plantData:FindFirstChild("MutationStates")
    local fruitMutations = {}

    for i = 1, maxFruits do
        if savedMutationStates then
            local mutationValue = savedMutationStates:FindFirstChild("Fruit_" .. i)
            fruitMutations[i] = MutationModule.Deserialize(mutationValue and mutationValue.Value or "")
        else
            fruitMutations[i] = MutationModule.Roll()
        end
    end

    -- ✅ Folder ini SELALU disinkronin ke fruitMutations tiap kali berubah
    -- (termasuk pas fruit baru di-roll, bukan cuma pas di-load dari save).
    -- Ini supaya safety-save pas player keluar bisa baca mutation yang
    -- LAGI aktif sekarang, bukan cuma yang udah pernah tersimpan.
    local mutationStatesFolder = savedMutationStates
    if not mutationStatesFolder then
        mutationStatesFolder = Instance.new("Folder")
        mutationStatesFolder.Name = "MutationStates"
        mutationStatesFolder.Parent = plantData
    end

    local function syncMutationState(i)
        local stateValue = mutationStatesFolder:FindFirstChild("Fruit_" .. i)
        if not stateValue then
            stateValue = Instance.new("StringValue")
            stateValue.Name = "Fruit_" .. i
            stateValue.Parent = mutationStatesFolder
        end
        stateValue.Value = MutationModule.Serialize(fruitMutations[i])
    end

    for i = 1, maxFruits do
        syncMutationState(i)
    end

    local fruits = {}
    for i = 1, maxFruits do
        local fruitModel = clientClone:FindFirstChild("fruit_" .. i, true) or
            clientClone:FindFirstChild("Fruit_" .. i, true)
        if fruitModel then
            fruits[i] = fruitModel

            local fruitBasePart = fruitModel.PrimaryPart or fruitModel:FindFirstChildWhichIsA("BasePart")
            if fruitBasePart then
                MutationModule.ApplyEffects(fruitBasePart, fruitMutations[i])
            end

            if not fruitStates[i].visible then
                for _, part in ipairs(fruitModel:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.Transparency = 1
                    end
                end
            else
                for _, part in ipairs(fruitModel:GetDescendants()) do
                    if part:IsA("BasePart") then
                        part.Transparency = 1
                        local tween = TweenService:Create(part, TweenInfo.new(0.5), {Transparency = 0})
                        tween:Play()
                    end
                end
            end
        end
    end

    for i = 1, maxFruits do
        local promptPart = promptsFolder:FindFirstChild(tostring(i))
        local fruitModel = fruits[i]

        if promptPart and promptPart:IsA("BasePart") and fruitModel then
            local highlight = Instance.new("Highlight")
            highlight.FillColor = Color3.fromRGB(255, 255, 255)
            highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
            highlight.FillTransparency = 0.5
            highlight.OutlineTransparency = 0
            highlight.Adornee = fruitModel
            highlight.Enabled = false
            highlight.Parent = fruitModel

            local prompt = Instance.new("ProximityPrompt")
            prompt.ObjectText = plantData:FindFirstChild("SeedName") and plantData.SeedName.Value or "Fruit"
            prompt.ActionText = "Collect"
            prompt.HoldDuration = 0
            prompt.MaxActivationDistance = 7
            prompt.RequiresLineOfSight = false
            prompt.Enabled = false
            prompt.Parent = promptPart

            local connection
            connection = RunService.Heartbeat:Connect(function()
                if not promptPart or not promptPart.Parent then
                    connection:Disconnect()
                    return
                end

                local ownerNearby = false
                if player and player.Character then
                    local hrp = player.Character:FindFirstChild("HumanoidRootPart")
                    if hrp then
                        local distance = (hrp.Position - promptPart.Position).Magnitude
                        if distance <= 7 then
                            ownerNearby = true
                        end
                    end
                end

                local fruitVisible = fruitStates[i].visible

                highlight.Enabled = ownerNearby and fruitVisible
                prompt.Enabled = ownerNearby and fruitVisible
            end)

            prompt.Triggered:Connect(function(triggerPlayer)
                local plantOwner = plantData:FindFirstChild("PlantOwner")
                if not plantOwner or plantOwner.Value ~= triggerPlayer.UserId then
                    return
                end

                for _, part in ipairs(fruitModel:GetDescendants()) do
                    if part:IsA("BasePart") then
                        local tween = TweenService:Create(part, TweenInfo.new(0.3), {Transparency = 1})
                        tween:Play()
                    end
                end

                -- ✅ FIX: hapus effect mutation dari fruit begitu dicabut.
                -- Sebelumnya cuma di-clear pas fruit REGROW, jadi selama fruit
                -- lagi invisible (nunggu respawn), effect-nya masih nyala.
                do
                    local fruitBasePart = fruitModel.PrimaryPart or fruitModel:FindFirstChildWhichIsA("BasePart")
                    if fruitBasePart then
                        MutationModule.ClearEffects(fruitBasePart)
                    end
                end

                fruitStates[i] = {visible = false, lastHarvest = os.time()}

                local harvestWeight = plantData:FindFirstChild("Weight")
                local harvestMultiplier = plantData:FindFirstChild("Multiplier")

                if harvestWeight and harvestMultiplier then
                    giveCropToPlayer(triggerPlayer, plantData.SeedName.Value, harvestWeight.Value, harvestMultiplier.Value, fruitMutations[i])
                end

                prompt.Enabled = false
                highlight.Enabled = false

                if USE_DATASTORE and PlantSaveModule then
                    local plotKey = getPlotKey(targetPart, clickPosition)
                    if plotKey then
                        task.spawn(function()
                            local plantPrimaryPart = serverClone.PrimaryPart or serverClone:FindFirstChildWhichIsA("BasePart")
                            local savedPosition = {0, 0, 0}
                            if plantPrimaryPart then
                                savedPosition = {plantPrimaryPart.Position.X, plantPrimaryPart.Position.Y, plantPrimaryPart.Position.Z}
                            end

                            local serializedMutations = {}
                            for idx, list in pairs(fruitMutations) do
                                serializedMutations[idx] = MutationModule.Serialize(list)
                            end

                            local saveData = {
                                seedName = plantData.SeedName.Value,
                                plantedTime = plantData:FindFirstChild("PlantedTime") and plantData.PlantedTime.Value or os.time(),
                                growProgress = 100,
                                weight = harvestWeight.Value,
                                multiplier = harvestMultiplier.Value,
                                position = savedPosition,
                                fruitStates = fruitStates,
                                fruitMutations = serializedMutations
                            }
                            PlantSaveModule.SavePlant(triggerPlayer.UserId, plotKey, saveData)
                        end)
                    end
                end

                task.wait(respawnTime)
                if fruitModel and fruitModel.Parent then
                    fruitStates[i] = {visible = true, lastHarvest = 0}

                    -- ✅ Fruit regrow = kesempatan baru buat dapet mutation lagi.
                    -- Hapus efek lama dulu, roll ulang, pasang efek yang baru.
                    local fruitBasePart = fruitModel.PrimaryPart or fruitModel:FindFirstChildWhichIsA("BasePart")
                    if fruitBasePart then
                        MutationModule.ClearEffects(fruitBasePart)
                    end
                    fruitMutations[i] = MutationModule.Roll()
                    syncMutationState(i)
                    if fruitBasePart then
                        MutationModule.ApplyEffects(fruitBasePart, fruitMutations[i])
                    end

                    for _, part in ipairs(fruitModel:GetDescendants()) do
                        if part:IsA("BasePart") then
                            part.Transparency = 1
                            local tween = TweenService:Create(part, TweenInfo.new(0.5), {Transparency = 0})
                            tween:Play()
                        end
                    end

                    if USE_DATASTORE and PlantSaveModule then
                        local plotKey2 = getPlotKey(targetPart, clickPosition)
                        if plotKey2 then
                            task.spawn(function()
                                local plantPrimaryPart = serverClone.PrimaryPart or serverClone:FindFirstChildWhichIsA("BasePart")
                                local savedPosition = {0, 0, 0}
                                if plantPrimaryPart then
                                    savedPosition = {plantPrimaryPart.Position.X, plantPrimaryPart.Position.Y, plantPrimaryPart.Position.Z}
                                end

                                local serializedMutations = {}
                                for idx, list in pairs(fruitMutations) do
                                    serializedMutations[idx] = MutationModule.Serialize(list)
                                end

                                local saveData = {
                                    seedName = plantData.SeedName.Value,
                                    plantedTime = plantData.PlantedTime.Value,
                                    growProgress = 100,
                                    weight = harvestWeight.Value,
                                    multiplier = harvestMultiplier.Value,
                                    position = savedPosition,
                                    fruitStates = fruitStates,
                                    fruitMutations = serializedMutations
                                }
                                PlantSaveModule.SavePlant(triggerPlayer.UserId, plotKey2, saveData)
                            end)
                        end
                    end
                end
            end)
        end
    end
end

-- createPlant RETURN data plant yang dipakai (weight, multiplier, plantedTime)
-- supaya caller tidak perlu roll ulang.
local function createPlant(player, seedName, targetPart, clickPosition, savedData)
    local seedDataFolder = plantFolder:FindFirstChild(seedName)
    if not seedDataFolder then return nil end

    local serverModelTemplate = seedDataFolder:FindFirstChild("ServerModel")
    local clientModelTemplate = seedDataFolder:FindFirstChild("ClientModel")

    if not serverModelTemplate or not clientModelTemplate then return nil end

    local stringPosisi = string.format("%.1f_%.1f", clickPosition.X, clickPosition.Z)
    local penanda = Instance.new("BoolValue")
    penanda.Name = "Tanaman_" .. stringPosisi
    penanda.Parent = targetPart

    local serverClone = serverModelTemplate:Clone()
    local clientClone = clientModelTemplate:Clone()

    serverClone.Parent = targetPart
    clientClone.Parent = targetPart

    local primary = serverClone.PrimaryPart or serverClone:FindFirstChildWhichIsA("BasePart")
    if not primary then
        penanda:Destroy()
        serverClone:Destroy()
        clientClone:Destroy()
        return nil
    end

    local tinggiPermukaan = targetPart.Position.Y + (targetPart.Size.Y / 2)
    local posisiAkhir = Vector3.new(clickPosition.X, tinggiPermukaan, clickPosition.Z)

    serverClone:SetPrimaryPartCFrame(CFrame.new(posisiAkhir))

    if clientClone.PrimaryPart then
        clientClone:SetPrimaryPartCFrame(CFrame.new(posisiAkhir))
    end

    local config = SeedModule[seedName]
    if not config then return nil end

    local totalWaktuTumbuh = config.GrowTimePerPart or 5

    local multiplier, weight, plantedTime, growProgress

    if savedData then
        multiplier = savedData.multiplier
        weight = savedData.weight
        plantedTime = savedData.plantedTime
        growProgress = calculateOfflineProgress(plantedTime, totalWaktuTumbuh)
        print("✓ Loading saved plant:", seedName, "Progress:", growProgress .. "%")
    else
        multiplier, weight = rollPlantStats(config)
        plantedTime = os.time()
        growProgress = 0
        print("✓ Creating new plant:", seedName, "Size multiplier:", multiplier)
    end

    -- ✅ FIX (bug: effect muncul pas masih nanam): Mutation buat plant "full"
    -- harvest type CUMA di-restore di sini kalau emang udah ada data
    -- tersimpan (artinya plant ini udah pernah 100% tumbuh sebelumnya).
    -- Kalau BELUM ada (plant baru / masih growing pas kesave), rolling-nya
    -- BARU dilakukan nanti setelah tumbuh 100% -- lihat di dalam task.spawn.
    local plantMutation
    if config.harvestType == "full" and savedData and savedData.mutations then
        plantMutation = MutationModule.Deserialize(savedData.mutations)
    end

    local plantData = Instance.new("Folder")
    plantData.Name = "PlantData"
    plantData.Parent = serverClone

    local weightValue = Instance.new("NumberValue")
    weightValue.Name = "Weight"
    weightValue.Value = weight
    weightValue.Parent = plantData

    local multiplierValue = Instance.new("NumberValue")
    multiplierValue.Name = "Multiplier"
    multiplierValue.Value = multiplier
    multiplierValue.Parent = plantData

    local ownerValue = Instance.new("IntValue")
    ownerValue.Name = "PlantOwner"
    ownerValue.Value = player.UserId
    ownerValue.Parent = plantData

    local seedNameValue = Instance.new("StringValue")
    seedNameValue.Name = "SeedName"
    seedNameValue.Value = seedName
    seedNameValue.Parent = plantData

    local plantedTimeValue = Instance.new("NumberValue")
    plantedTimeValue.Name = "PlantedTime"
    plantedTimeValue.Value = plantedTime
    plantedTimeValue.Parent = plantData

    if plantMutation then
        local mutationValue = Instance.new("StringValue")
        mutationValue.Name = "Mutations"
        mutationValue.Value = MutationModule.Serialize(plantMutation)
        mutationValue.Parent = plantData

        -- Pasang efek visual ke clientClone (plant "full" type gak punya
        -- Fruit_x, jadi efeknya ditempel ke primary part plant-nya sendiri)
        local clientBasePart = clientClone.PrimaryPart or clientClone:FindFirstChildWhichIsA("BasePart")
        if clientBasePart then
            MutationModule.ApplyEffects(clientBasePart, plantMutation)
        end
    end

    if savedData and savedData.fruitStates then
        local fruitStatesFolder = Instance.new("Folder")
        fruitStatesFolder.Name = "FruitStates"
        fruitStatesFolder.Parent = plantData

        for i, state in pairs(savedData.fruitStates) do
            local stateValue = Instance.new("StringValue")
            stateValue.Name = "Fruit_" .. i
            stateValue.Value = tostring(state.visible) .. "|" .. tostring(state.lastHarvest)
            stateValue.Parent = fruitStatesFolder
        end
    end

    if savedData and savedData.fruitMutations then
        local mutationStatesFolder = Instance.new("Folder")
        mutationStatesFolder.Name = "MutationStates"
        mutationStatesFolder.Parent = plantData

        for i, serialized in pairs(savedData.fruitMutations) do
            local stateValue = Instance.new("StringValue")
            stateValue.Name = "Fruit_" .. i
            stateValue.Value = serialized
            stateValue.Parent = mutationStatesFolder
        end
    end

    local plotKey = getPlotKey(targetPart, clickPosition)

    -- ✅ Attribute ini dipakai script Shovel (terpisah) buat nemuin & hapus
    -- plant ini tanpa perlu akses tabel activePlants internal script ini.
    if plotKey then
        serverClone:SetAttribute("PlotKey", plotKey)
        clientClone:SetAttribute("PlotKey", plotKey)
        penanda:SetAttribute("PlotKey", plotKey)
    end

    if not activePlants[player.UserId] then
        activePlants[player.UserId] = {}
    end
    if plotKey then
        activePlants[player.UserId][plotKey] = {
            serverClone = serverClone,
            clientClone = clientClone,
            penanda = penanda,
            targetPart = targetPart,
            plantData = plantData,
            plotKey = plotKey
        }
    end

    local ukuranDanPosisiAsli = {}
    local primaryCFrame = primary.CFrame

    for _, part in ipairs(serverClone:GetDescendants()) do
        if part:IsA("BasePart") then
            local offsetCFrame = primaryCFrame:ToObjectSpace(part.CFrame)
            ukuranDanPosisiAsli[part] = {
                size = part.Size * multiplier,
                offset = offsetCFrame
            }
        end
    end

    for _, part in ipairs(clientClone:GetDescendants()) do
        if part:IsA("BasePart") then
            local offsetCFrame = primaryCFrame:ToObjectSpace(part.CFrame)
            ukuranDanPosisiAsli[part] = {
                size = part.Size * multiplier,
                offset = offsetCFrame
            }
        end
    end

    local initialFactor = 0.1 + (0.9 * (growProgress / 100))
    for part, data in pairs(ukuranDanPosisiAsli) do
        if part and part.Parent then
            part.Size = data.size * initialFactor
        end
    end

    -- Position itu titik TENGAH part, bukan alasnya.
    -- Setelah size membesar (apalagi hoki), naikkan primary supaya
    -- bagian BAWAH part pas di permukaan plot, bukan tenggelam ke tanah.
    local correctedY = tinggiPermukaan + (primary.Size.Y / 2)
    primary.CFrame = CFrame.new(clickPosition.X, correctedY, clickPosition.Z)

    -- clientClone.PrimaryPart TIDAK di-set manual di sini lagi -- dia ikut
    -- ke-handle di loop scaled-offset di bawah (sama seperti part lainnya),
    -- supaya posisinya konsisten dengan size yang sudah discale.
    local initialOffsetScale = multiplier * initialFactor
    for part, data in pairs(ukuranDanPosisiAsli) do
        if part and part.Parent and part ~= primary then
            part.CFrame = primary.CFrame:ToWorldSpace(scaleOffset(data.offset, initialOffsetScale))
        end
    end

    local billboard = nil
    local textLabel = nil

    if growProgress < 100 then
        billboard = Instance.new("BillboardGui")
        billboard.Name = "GrowthProgress"
        billboard.Size = UDim2.new(15, 0, 3, 0)
        billboard.AlwaysOnTop = true
        billboard.StudsOffset = Vector3.new(0, 4, 0)
        billboard.Adornee = primary
        billboard.Enabled = false
        billboard.Parent = primary

        textLabel = Instance.new("TextLabel")
        textLabel.Size = UDim2.new(1, 0, 1, 0)
        textLabel.BackgroundTransparency = 1
        textLabel.Font = Enum.Font.Cartoon
        textLabel.TextSize = 25
        textLabel.TextColor3 = Color3.fromRGB(255, 215, 0)
        textLabel.Text = math.floor(growProgress) .. "%"
        textLabel.Parent = billboard

        local uiStroke = Instance.new("UIStroke")
        uiStroke.Thickness = 3
        uiStroke.Color = Color3.fromRGB(0, 0, 0)
        uiStroke.Parent = textLabel

        local connection
        connection = RunService.Heartbeat:Connect(function()
            if not billboard or not billboard.Parent then
                connection:Disconnect()
                return
            end

            billboard.Enabled = false

            if player and player.Parent and player.Character then
                local plantOwner = plantData:FindFirstChild("PlantOwner")
                if plantOwner and plantOwner.Value == player.UserId then
                    local hrp = player.Character:FindFirstChild("HumanoidRootPart")
                    if hrp and primary and primary.Parent then
                        local distance = (hrp.Position - primary.Position).Magnitude
                        if distance <= 50 then
                            billboard.Enabled = true
                        end
                    end
                end
            end
        end)
    end

    -- ✅ Dipanggil pas plant "full" type BENERAN udah 100% tumbuh (di 2
    -- titik di dalam task.spawn di bawah). Kalau plantMutation udah ke-set
    -- dari savedData (udah pernah tumbuh sebelumnya), gak akan roll ulang.
    local function rollFullMutationIfNeeded()
        if config.harvestType == "full" and not plantMutation then
            plantMutation = MutationModule.Roll()

            local mutationValue = Instance.new("StringValue")
            mutationValue.Name = "Mutations"
            mutationValue.Value = MutationModule.Serialize(plantMutation)
            mutationValue.Parent = plantData

            local clientBasePart = clientClone.PrimaryPart or clientClone:FindFirstChildWhichIsA("BasePart")
            if clientBasePart then
                MutationModule.ApplyEffects(clientBasePart, plantMutation)
            end
        end
    end

    task.spawn(function()
        if growProgress >= 100 then
            if config.harvestType == "full" then
                rollFullMutationIfNeeded()

                local highlight = Instance.new("Highlight")
                highlight.FillColor = Color3.fromRGB(255, 255, 255)
                highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
                highlight.FillTransparency = 0.5
                highlight.OutlineTransparency = 0
                highlight.Adornee = clientClone
                highlight.Enabled = false
                highlight.Parent = clientClone

                local promptAttachPart = clientClone.PrimaryPart
                if not promptAttachPart then
                    for _, desc in ipairs(clientClone:GetDescendants()) do
                        if desc:IsA("BasePart") then
                            promptAttachPart = desc
                            break
                        end
                    end
                end

                if promptAttachPart then
                    local prompt = Instance.new("ProximityPrompt")
                    prompt.ObjectText = seedName
                    prompt.ActionText = "Collect"
                    prompt.HoldDuration = 0
                    prompt.MaxActivationDistance = 7
                    prompt.RequiresLineOfSight = false
                    prompt.Enabled = false
                    prompt.Parent = promptAttachPart

                    local connection
                    connection = RunService.Heartbeat:Connect(function()
                        if not promptAttachPart or not promptAttachPart.Parent then
                            connection:Disconnect()
                            return
                        end

                        local ownerNearby = false
                        if player and player.Character then
                            local hrp = player.Character:FindFirstChild("HumanoidRootPart")
                            if hrp then
                                local distance = (hrp.Position - promptAttachPart.Position).Magnitude
                                if distance <= 7 then
                                    ownerNearby = true
                                end
                            end
                        end

                        highlight.Enabled = ownerNearby
                        prompt.Enabled = ownerNearby
                    end)

                    prompt.Triggered:Connect(function(triggerPlayer)
                        local plantOwner = plantData:FindFirstChild("PlantOwner")
                        if not plantOwner or plantOwner.Value ~= triggerPlayer.UserId then
                            return
                        end

                        giveCropToPlayer(triggerPlayer, seedName, weight, multiplier, plantMutation)
                        connection:Disconnect()
                        serverClone:Destroy()
                        clientClone:Destroy()
                        penanda:Destroy()

                        if USE_DATASTORE and PlantSaveModule then
                            local deletePlotKey = getPlotKey(targetPart, clickPosition)
                            if deletePlotKey then
                                PlantSaveModule.DeletePlant(triggerPlayer.UserId, deletePlotKey)
                                if activePlants[triggerPlayer.UserId] then
                                    activePlants[triggerPlayer.UserId][deletePlotKey] = nil
                                end
                            end
                        end
                    end)
                end
            else
                setupFruitHarvest(player, serverClone, clientClone, plantData, config, targetPart, clickPosition)
            end
            return
        end

        local jedaPerPersen = totalWaktuTumbuh / (100 - growProgress)

        for percent = math.floor(growProgress) + 1, 100 do
            task.wait(jedaPerPersen)

            if textLabel and textLabel.Parent then
                textLabel.Text = percent .. "%"
            end

            local growthFactor = 0.1 + (0.9 * (percent / 100))
            local offsetScale = multiplier * growthFactor

            for part, data in pairs(ukuranDanPosisiAsli) do
                if part and part.Parent then
                    local targetSize = data.size * growthFactor

                    local tween = TweenService:Create(
                        part,
                        TweenInfo.new(jedaPerPersen, Enum.EasingStyle.Linear),
                        {Size = targetSize}
                    )
                    tween:Play()

                    if part ~= primary then
                        part.CFrame = primary.CFrame:ToWorldSpace(scaleOffset(data.offset, offsetScale))
                    else
                        local currentPos = part.Position
                        part.Position = Vector3.new(currentPos.X, tinggiPermukaan + (targetSize.Y / 2), currentPos.Z)
                    end
                end
            end
        end

        if billboard and billboard.Parent then
            billboard:Destroy()
        end

        if config.harvestType == "full" then
            rollFullMutationIfNeeded()

            local highlight = Instance.new("Highlight")
            highlight.FillColor = Color3.fromRGB(255, 255, 255)
            highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
            highlight.FillTransparency = 0.5
            highlight.OutlineTransparency = 0
            highlight.Adornee = clientClone
            highlight.Enabled = false
            highlight.Parent = clientClone

            local promptAttachPart = clientClone.PrimaryPart
            if not promptAttachPart then
                for _, desc in ipairs(clientClone:GetDescendants()) do
                    if desc:IsA("BasePart") then
                        promptAttachPart = desc
                        break
                    end
                end
            end

            if promptAttachPart then
                local prompt = Instance.new("ProximityPrompt")
                prompt.ObjectText = seedName
                prompt.ActionText = "Collect"
                prompt.HoldDuration = 0
                prompt.MaxActivationDistance = 7
                prompt.RequiresLineOfSight = false
                prompt.Enabled = false
                prompt.Parent = promptAttachPart

                local connection
                connection = RunService.Heartbeat:Connect(function()
                    if not promptAttachPart or not promptAttachPart.Parent then
                        connection:Disconnect()
                        return
                    end

                    local ownerNearby = false
                    if player and player.Character then
                        local hrp = player.Character:FindFirstChild("HumanoidRootPart")
                        if hrp then
                            local distance = (hrp.Position - promptAttachPart.Position).Magnitude
                            if distance <= 7 then
                                ownerNearby = true
                            end
                        end
                    end

                    highlight.Enabled = ownerNearby
                    prompt.Enabled = ownerNearby
                end)

                prompt.Triggered:Connect(function(triggerPlayer)
                    local plantOwner = plantData:FindFirstChild("PlantOwner")
                    if not plantOwner or plantOwner.Value ~= triggerPlayer.UserId then
                        return
                    end

                    giveCropToPlayer(triggerPlayer, seedName, weight, multiplier, plantMutation)
                    connection:Disconnect()
                    serverClone:Destroy()
                    clientClone:Destroy()
                    penanda:Destroy()

                    if USE_DATASTORE and PlantSaveModule then
                        local deletePlotKey = getPlotKey(targetPart, clickPosition)
                        if deletePlotKey then
                            PlantSaveModule.DeletePlant(triggerPlayer.UserId, deletePlotKey)
                            if activePlants[triggerPlayer.UserId] then
                                activePlants[triggerPlayer.UserId][deletePlotKey] = nil
                            end
                        end
                    end
                end)
            end
        else
            setupFruitHarvest(player, serverClone, clientClone, plantData, config, targetPart, clickPosition)
        end
    end)

    return {
        weight = weight,
        multiplier = multiplier,
        plantedTime = plantedTime,
        mutations = plantMutation and MutationModule.Serialize(plantMutation) or nil
    }
end

-- Bangun saveData lengkap dari state PlantData yang sekarang (bukan roll
-- ulang), dipakai untuk "safety save" saat player keluar.
local function buildSaveDataFromActivePlant(plantInfo)
    local serverClone = plantInfo.serverClone
    local plantData = plantInfo.plantData

    if not serverClone or not serverClone.Parent then return nil end
    if not plantData or not plantData.Parent then return nil end

    local seedNameValue = plantData:FindFirstChild("SeedName")
    local weightValue = plantData:FindFirstChild("Weight")
    local multiplierValue = plantData:FindFirstChild("Multiplier")
    local plantedTimeValue = plantData:FindFirstChild("PlantedTime")

    if not (seedNameValue and weightValue and multiplierValue and plantedTimeValue) then
        return nil
    end

    local primaryPart = serverClone.PrimaryPart or serverClone:FindFirstChildWhichIsA("BasePart")
    local savedPosition = {0, 0, 0}
    if primaryPart then
        savedPosition = {primaryPart.Position.X, primaryPart.Position.Y, primaryPart.Position.Z}
    end

    local fruitStates = nil
    local fruitStatesFolder = plantData:FindFirstChild("FruitStates")
    if fruitStatesFolder then
        fruitStates = {}
        for _, stateValue in ipairs(fruitStatesFolder:GetChildren()) do
            local idx = tonumber(stateValue.Name:match("Fruit_(%d+)"))
            if idx then
                local parts = string.split(stateValue.Value, "|")
                fruitStates[idx] = {
                    visible = parts[1] == "true",
                    lastHarvest = tonumber(parts[2]) or 0
                }
            end
        end
    end

    -- ✅ Mutation (full-type: satu StringValue "Mutations")
    local mutations = nil
    local mutationsValue = plantData:FindFirstChild("Mutations")
    if mutationsValue then
        mutations = mutationsValue.Value
    end

    -- ✅ Mutation per-fruit (fruit-type: folder "MutationStates")
    local fruitMutations = nil
    local mutationStatesFolder = plantData:FindFirstChild("MutationStates")
    if mutationStatesFolder then
        fruitMutations = {}
        for _, stateValue in ipairs(mutationStatesFolder:GetChildren()) do
            local idx = tonumber(stateValue.Name:match("Fruit_(%d+)"))
            if idx then
                fruitMutations[idx] = stateValue.Value
            end
        end
    end

    return {
        seedName = seedNameValue.Value,
        plantedTime = plantedTimeValue.Value,
        growProgress = 0,
        weight = weightValue.Value,
        multiplier = multiplierValue.Value,
        position = savedPosition,
        fruitStates = fruitStates,
        mutations = mutations,
        fruitMutations = fruitMutations
    }
end

plantSeedRE.OnServerEvent:Connect(function(player, seedName, targetPart, clickPosition)
    if not ALLOWED_SEEDS[seedName] then return end

    local now = tick()
    if cooldowns[player.UserId] and (now - cooldowns[player.UserId]) < 0.5 then
        return
    end
    cooldowns[player.UserId] = now

    if not seedName or not targetPart or not clickPosition then return end
    if not targetPart:IsA("BasePart") then return end
    if not isOwnerServer(player, targetPart) then return end

    local toolSeed = nil
    local backpack = player:FindFirstChild("Backpack")
    if backpack then
        toolSeed = backpack:FindFirstChild(seedName)
    end
    if not toolSeed then
        local character = player.Character
        if character then
            toolSeed = character:FindFirstChild(seedName)
        end
    end

    if not toolSeed or not toolSeed:IsA("Tool") then return end

    local stringPosisi = string.format("%.1f_%.1f", clickPosition.X, clickPosition.Z)
    if targetPart:FindFirstChild("Tanaman_" .. stringPosisi) then return end

    toolSeed:Destroy()

    local plantResult = createPlant(player, seedName, targetPart, clickPosition, nil)

    if USE_DATASTORE and PlantSaveModule and plantResult then
        local plotKey = getPlotKey(targetPart, clickPosition)
        if plotKey then
            task.spawn(function()
                local tinggiPermukaan = targetPart.Position.Y + (targetPart.Size.Y / 2)

                local saveData = {
                    seedName = seedName,
                    plantedTime = plantResult.plantedTime,
                    growProgress = 0,
                    weight = plantResult.weight,
                    multiplier = plantResult.multiplier,
                    position = {clickPosition.X, tinggiPermukaan, clickPosition.Z},
                    mutations = plantResult.mutations
                }
                local success = PlantSaveModule.SavePlant(player.UserId, plotKey, saveData)
                if success then
                    print("✓ Saved new plant:", seedName, "at plot:", plotKey)
                else
                    warn("❌ Failed to save plant:", seedName)
                end
            end)
        else
            warn("❌ Gagal hitung plotKey untuk", seedName, "- plant TIDAK akan tersimpan!")
        end
    end
end)

Players.PlayerRemoving:Connect(function(player)
    if activePlants[player.UserId] then
        -- Safety save SEMUA plant yang masih aktif SEBELUM di-destroy.
        -- Menjamin tidak ada plant yang hilang walau save individual
        -- sempat gagal/telat (misal nanam banyak plant beruntun lalu
        -- langsung keluar server).
        if USE_DATASTORE and PlantSaveModule then
            for plotKey, plantInfo in pairs(activePlants[player.UserId]) do
                local saveData = buildSaveDataFromActivePlant(plantInfo)
                if saveData then
                    local success = PlantSaveModule.SavePlant(player.UserId, plotKey, saveData)
                    if success then
                        print("✓ Safety-saved:", plotKey, saveData.seedName)
                    else
                        warn("❌ Safety-save FAILED:", plotKey)
                    end
                end
            end
        end

        for _, plantInfo in pairs(activePlants[player.UserId]) do
            if plantInfo.serverClone then plantInfo.serverClone:Destroy() end
            if plantInfo.clientClone then plantInfo.clientClone:Destroy() end
            if plantInfo.penanda then plantInfo.penanda:Destroy() end
        end
        activePlants[player.UserId] = nil
    end
    print("✓ Cleaned up plants for", player.Name)
end)

local function loadPlantsForPlayer(player)
    if not USE_DATASTORE or not PlantSaveModule then
        print("⚠ DataStore disabled for", player.Name)
        return
    end

    local gardenFolder = workspace:FindFirstChild("Garden")
    if not gardenFolder then
        warn("❌ Garden folder not found in Workspace!")
        return
    end

    -- Tunggu (dengan timeout) sampai Garden benar-benar ke-assign Owner =
    -- player ini, karena sistem assign Garden bisa lebih lambat dari
    -- beberapa detik di server yang rame.
    local ownedGarden = nil
    local waited = 0
    local TIMEOUT = 15

    while waited < TIMEOUT and player.Parent do
        ownedGarden = findOwnedGarden(player, gardenFolder)
        if ownedGarden then break end
        task.wait(0.5)
        waited = waited + 0.5
    end

    if not ownedGarden then
        warn("❌ Tidak menemukan Garden yang dimiliki", player.Name, "setelah menunggu", waited, "detik")
        return
    end

    print("✓ Garden ditemukan untuk", player.Name, ":", ownedGarden.Name, "(setelah", waited, "detik)")

    local success, savedPlots = pcall(function()
        return PlantSaveModule.LoadPlants(player.UserId)
    end)

    if not success then
        warn("❌ Failed to load plants for", player.Name, ":", savedPlots)
        return
    end

    if not savedPlots or type(savedPlots) ~= "table" then
        print("⚠ No saved plants found for", player.Name)
        return
    end

    local plantCount = 0

    for plotKey, plantData in pairs(savedPlots) do
        print("📦 Found saved plot:", plotKey, "Seed:", plantData.seedName)

        local plotPart, clickPos = findPlotPartByKey(ownedGarden, plotKey)
        if plotPart and clickPos then
            -- ✅ Bungkus dengan pcall supaya 1 data plant yang korup/aneh
            -- TIDAK menghentikan proses load plant lainnya.
            local ok, err = pcall(function()
                createPlant(player, plantData.seedName, plotPart, clickPos, plantData)
            end)

            if ok then
                plantCount = plantCount + 1
                print("  ✓ Restored plant:", plantData.seedName, "at", plotKey)
            else
                warn("  ❌ Gagal restore plant:", plotKey, "-", err)
            end
        else
            warn("  ❌ Plot part tidak ketemu untuk key:", plotKey)
        end
    end

    print("✓ Loaded", plantCount, "plants for", player.Name)
end

Players.PlayerAdded:Connect(loadPlantsForPlayer)

-- ✅ FIX (bug utama loading intermiten): Players.PlayerAdded CUMA nangkep
-- player yang join SETELAH baris Connect() di atas dieksekusi. Kalau
-- player udah keburu masuk SEBELUM script ini selesai loading (script
-- makin panjang = makin lama loading-nya = makin sering kejadian), event
-- PlayerAdded buat dia udah lewat duluan dan gak akan pernah terpanggil.
-- Makanya loading-nya kelihatan "acak" -- tergantung siapa yang lebih
-- cepat, script ini atau proses join player. Fix: proses manual player
-- yang SUDAH ada di server saat baris ini jalan.
for _, existingPlayer in ipairs(Players:GetPlayers()) do
    task.spawn(loadPlantsForPlayer, existingPlayer)
end

print("✓ Plant system ready" .. (USE_DATASTORE and " with DataStore" or " (WARNING: DataStore disabled)"))
