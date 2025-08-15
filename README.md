#sidhubscript

-- ===== SID HUB OTIMIZADO =====
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
    Name = "Sid Hub",
    Icon = 0,
    LoadingTitle = "Loading...",
    LoadingSubtitle = "by nikon",
    ShowText = "Sid hub",
    Theme = "Default",
    ToggleUIKeybind = "K",
    ConfigurationSaving = {
        Enabled = true,
        FileName = "Sid Hub"
    },
    KeySystem = false
})

local maintab = Window:CreateTab("Maintab", 4483362458)

Rayfield:Notify({
    Title = "Sid Hub está funcionando",
    Content = "Criado por nikon",
    Duration = 6.5,
    Image = 4483362458,
})

-- ===== VARIÁVEIS =====
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local localPlayer = Players.LocalPlayer
local highlightColor = Color3.fromRGB(255, 0, 0)
local highlightTransparency = 0.5
local highlights = {}
local espEnabled = false
local noclipEnabled = false
local noclipConnection
local infiniteJumpEnabled = false

-- ===== FUNÇÕES SEGURAS =====
local function getHumanoid(char)
    if char then
        return char:FindFirstChildOfClass("Humanoid")
    end
    return nil
end

-- ===== ESP =====
local function createESP(player)
    if player ~= localPlayer and player.Character and not highlights[player] then
        local highlight = Instance.new("Highlight")
        highlight.Name = "ESPHighlight"
        highlight.FillColor = highlightColor
        highlight.FillTransparency = highlightTransparency
        highlight.OutlineColor = highlightColor
        highlight.OutlineTransparency = 0
        highlight.Adornee = player.Character
        highlight.Parent = player.Character
        highlights[player] = highlight
    end
end

local function removeESP(player)
    if highlights[player] then
        highlights[player]:Destroy()
        highlights[player] = nil
    end
end

local function refreshESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if espEnabled then
            createESP(player)
        else
            removeESP(player)
        end
    end
end

Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function()
        if espEnabled then
            createESP(player)
        end
    end)
end)

Players.PlayerRemoving:Connect(removeESP)

maintab:CreateToggle({
    Name = "ESP",
    CurrentValue = false,
    Flag = "Esp",
    Callback = function(Value)
        espEnabled = Value
        refreshESP()
    end
})

maintab:CreateColorPicker({
    Name = "Cor do ESP",
    Color = highlightColor,
    Flag = "EspColor",
    Callback = function(Value)
        highlightColor = Value
        refreshESP()
    end
})

maintab:CreateSlider({
    Name = "Transparência ESP",
    Range = {0, 1},
    Increment = 0.1,
    Suffix = "T",
    CurrentValue = highlightTransparency,
    Flag = "EspTransp",
    Callback = function(Value)
        highlightTransparency = Value
        refreshESP()
    end
})

-- ===== Walkspeed =====
local walkSlider = maintab:CreateSlider({
    Name = "Walkspeed",
    Range = {0, 100},
    Increment = 1,
    Suffix = "Speed",
    CurrentValue = 16,
    Flag = "SliderWalk",
    Callback = function(Value)
        local hum = getHumanoid(localPlayer.Character)
        if hum then hum.WalkSpeed = Value end
    end
})

-- ===== JumpPower =====
local jumpSlider = maintab:CreateSlider({
    Name = "JumpPower",
    Range = {0, 200},
    Increment = 5,
    Suffix = "Power",
    CurrentValue = 50,
    Flag = "SliderJump",
    Callback = function(Value)
        local hum = getHumanoid(localPlayer.Character)
        if hum then
            hum.UseJumpPower = true
            hum.JumpPower = Value
        end
    end
})

-- ===== Infinite Jump =====
UserInputService.JumpRequest:Connect(function()
    if infiniteJumpEnabled then
        local hum = getHumanoid(localPlayer.Character)
        if hum then
            hum:ChangeState("Jumping")
        end
    end
end)

maintab:CreateToggle({
    Name = "Infinite Jump",
    CurrentValue = false,
    Flag = "InfJump",
    Callback = function(Value)
        infiniteJumpEnabled = Value
    end
})

-- ===== Noclip =====
maintab:CreateToggle({
    Name = "Noclip",
    CurrentValue = false,
    Flag = "Noclip",
    Callback = function(Value)
        noclipEnabled = Value
        if noclipEnabled then
            noclipConnection = RunService.Stepped:Connect(function()
                local char = localPlayer.Character
                if char then
                    for _, part in pairs(char:GetDescendants()) do
                        if part:IsA("BasePart") then
                            part.CanCollide = false
                        end
                    end
                end
            end)
        else
            if noclipConnection then
                noclipConnection:Disconnect()
                noclipConnection = nil
            end
        end
    end
})

-- ===== Botão Reset =====
maintab:CreateButton({
    Name = "Reset Velocidade/Pulo",
    Callback = function()
        local hum = getHumanoid(localPlayer.Character)
        if hum then
            hum.WalkSpeed = 16
            hum.JumpPower = 50
            hum.UseJumpPower = true
        end
        walkSlider:Set(16)
        jumpSlider:Set(50)
    end
})
