-- Blox Fruits Multi-Feature Script for Delta Executor
-- Features: Auto Farm, Auto Level, Auto Buy, Auto Combat

-- Services
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local rootPart = character:WaitForChild("HumanoidRootPart")

-- Settings
local autoFarmEnabled = true
local autoLevelEnabled = true
local autoBuyEnabled = true
local autoCombatEnabled = true

local targetMobName = "Bandit" -- Change to desired mob for farming
local targetLevel = 150 -- Target level to stop auto leveling

-- Utility Functions
local function getNearestMob(name)
    local mobs = workspace.Enemies:GetChildren()
    local nearest = nil
    local shortestDistance = math.huge

    for _, mob in pairs(mobs) do
        if mob.Name == name and mob:FindFirstChild("Humanoid") and mob.Humanoid.Health > 0 then
            local distance = (mob.HumanoidRootPart.Position - rootPart.Position).Magnitude
            if distance < shortestDistance then
                shortestDistance = distance
                nearest = mob
            end
        end
    end
    return nearest
end

local function teleportTo(position)
    rootPart.CFrame = CFrame.new(position) + Vector3.new(0, 5, 0)
end

-- Auto Farm Loop
spawn(function()
    while autoFarmEnabled do
        local mob = getNearestMob(targetMobName)
        if mob then
            -- Teleport near mob
            teleportTo(mob.HumanoidRootPart.Position)
            wait(0.5)

            -- Attack mob (simulate combat)
            while mob.Humanoid.Health > 0 and humanoid.Health > 0 do
                -- Use basic attack or abilities here
                -- Example: Fire a remote event to attack
                ReplicatedStorage.Remotes.CommF_:FireServer("Attack", mob)
                wait(0.3)
            end
        else
            wait(1)
        end
        wait(0.5)
    end
end)

-- Auto Level Up
spawn(function()
    while autoLevelEnabled do
        if player.Data.Level.Value < targetLevel then
            ReplicatedStorage.Remotes.CommF_:FireServer("LevelUp", "Melee") -- Change "Melee" to desired fighting style
            wait(5)
        else
            autoLevelEnabled = false
        end
        wait(1)
    end
end)

-- Auto Buy Abilities
spawn(function()
    while autoBuyEnabled do
        local fruit = player.Data.Fruit.Value
        if fruit == "None" then
            -- Buy a fruit automatically (example)
            ReplicatedStorage.Remotes.CommF_:FireServer("BuyFruit", "Bomb Fruit") -- Change fruit name as needed
            wait(10)
        end
        wait(10)
    end
end)

-- Auto Combat (basic example)
spawn(function()
    while autoCombatEnabled do
        local mob = getNearestMob(targetMobName)
        if mob then
            -- Approach and attack mob
            teleportTo(mob.HumanoidRootPart.Position)
            wait(0.5)
            ReplicatedStorage.Remotes.CommF_:FireServer("Attack", mob)
        end
        wait(1)
    end
end)

print("Blox Fruits Multi-Feature Script running...")
