-- SERVIÇOS
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

-- VARIÁVEIS
local LocalPlayer = Players.LocalPlayer
local espActive = false
local storage = {} -- Armazena as referências dos Highlights

-- CONFIGURAÇÕES VISUAIS
local SETTINGS = {
    FillColor = Color3.fromRGB(0, 255, 127), -- Verde Primavera
    OutlineColor = Color3.fromRGB(255, 255, 255),
    FillTransparency = 0.5,
    OutlineTransparency = 0
}

-- CRIAÇÃO DA INTERFACE SIMPLES (UI)
local ScreenGui = Instance.new("ScreenGui")
local ToggleButton = Instance.new("TextButton")

ScreenGui.Name = "DebugMenu"
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
ScreenGui.ResetOnSpawn = false

ToggleButton.Size = UDim2.new(0, 150, 0, 40)
ToggleButton.Position = UDim2.new(0.05, 0, 0.05, 0)
ToggleButton.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
ToggleButton.Text = "ESP: OFF"
ToggleButton.TextColor3 = Color3.new(1, 1, 1)
ToggleButton.Font = Enum.Font.RobotoMono
ToggleButton.TextSize = 18
ToggleButton.Parent = ScreenGui

-- FUNÇÃO PARA CRIAR O HIGHLIGHT NO PERSONAGEM
local function createHighlight(character: Model)
    if not character then return end
    
    -- Remove highlight antigo se existir
    local existing = character:FindFirstChild("DebugHighlight")
    if existing then existing:Destroy() end

    local highlight = Instance.new("Highlight")
    highlight.Name = "DebugHighlight"
    highlight.Adornee = character
    highlight.FillColor = SETTINGS.FillColor
    highlight.OutlineColor = SETTINGS.OutlineColor
    highlight.FillTransparency = SETTINGS.FillTransparency
    highlight.Enabled = espActive
    highlight.Parent = character
    
    return highlight
end

-- FUNÇÃO PRINCIPAL DE TOGGLE
local function toggleVisuals()
    espActive = not espActive
    ToggleButton.Text = "ESP: " .. (espActive and "ON" or "OFF")
    ToggleButton.BackgroundColor3 = espActive and Color3.fromRGB(0, 150, 0) or Color3.fromRGB(150, 0, 0)

    for _, player in ipairs(Players:GetPlayers()) do
        if player.Character then
            local h = player.Character:FindFirstChild("DebugHighlight")
            if h then
                h.Enabled = espActive
            else
                createHighlight(player.Character)
            end
        end
    end
end

-- CONEXÕES DE EVENTOS
Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function(char)
        task.wait(0.5) -- Espera o personagem carregar totalmente
        createHighlight(char)
    end)
end)

-- Atalho de teclado (Tecla 'T')
UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == Enum.KeyCode.T then
        toggleVisuals()
    end
end)

ToggleButton.MouseButton1Click:Connect(toggleVisuals)

-- Inicialização para jogadores já presentes no servidor
for _, player in ipairs(Players:GetPlayers()) do
    if player ~= LocalPlayer and player.Character then
        createHighlight(player.Character)
    end
end
