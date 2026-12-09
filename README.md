
-- BHC SCRIPT V1000000
-- LocalScript em StarterPlayerScripts
-- Para seu próprio jogo no Roblox Studio

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local camera = workspace.CurrentCamera

local gui = Instance.new("ScreenGui")
gui.Name = "BHC_V1000000"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local function criar(class, props, parent)
    local obj = Instance.new(class)
    for k, v in pairs(props) do
        obj[k] = v
    end
    obj.Parent = parent
    return obj
end

local function arredondar(obj)
    criar("UICorner", {
        CornerRadius = UDim.new(0, 8)
    }, obj)
end

-- PAINEL
local frame = criar("Frame", {
    Size = UDim2.fromOffset(310, 390),
    Position = UDim2.new(0.5, -155, 0.5, -195),
    BackgroundColor3 = Color3.fromRGB(18,18,24),
    BorderSizePixel = 0
}, gui)
arredondar(frame)

criar("TextLabel", {
    Size = UDim2.new(1,0,0,48),
    BackgroundColor3 = Color3.fromRGB(115,0,210),
    Text = "BHC SCRIPT V1000000",
    TextColor3 = Color3.new(1,1,1),
    TextSize = 18,
    Font = Enum.Font.GothamBold
}, frame)

-- BOTÃO DE ABRIR E FECHAR
local toggle = criar("TextButton", {
    Size = UDim2.fromOffset(105,40),
    Position = UDim2.new(1,-115,0,10),
    Text = "BHC: ON",
    TextColor3 = Color3.new(1,1,1),
    BackgroundColor3 = Color3.fromRGB(30,170,80),
    Font = Enum.Font.GothamBold,
    TextSize = 14
}, gui)
arredondar(toggle)

local painelAberto = true

toggle.MouseButton1Click:Connect(function()
    painelAberto = not painelAberto
    frame.Visible = painelAberto
    toggle.Text = painelAberto and "BHC: ON" or "BHC: OFF"
end)

-- AVISO
local avisoLabel = criar("TextLabel", {
    Size = UDim2.new(0.9,0,0,30),
    Position = UDim2.new(0.05,0,1,-35),
    BackgroundTransparency = 1,
    Text = "",
    TextColor3 = Color3.new(1,1,1),
    TextSize = 13
}, frame)

local function aviso(texto)
    avisoLabel.Text = texto
end

-- ESTADOS
local flyAtivo = false
local speedAtivo = false
local hitboxAtivo = false
local aimbotAtivo = false

local velocidade = 32
local alcance = 80
local alturaFly = 0

-- BOTÕES
local function criarBotao(nome, y, callback)
    local b = criar("TextButton", {
        Size = UDim2.new(0.8,0,0,40),
        Position = UDim2.new(0.1,0,0,y),
        Text = nome,
        BackgroundColor3 = Color3.fromRGB(65,25,95),
        TextColor3 = Color3.new(1,1,1),
        Font = Enum.Font.GothamBold,
        TextSize = 15
    }, frame)

    arredondar(b)
    b.MouseButton1Click:Connect(callback)
    return b
end

local function atualizarBotao(botao, nome, ativo)
    botao.Text = nome .. (ativo and " : ON" or " : OFF")
    botao.BackgroundColor3 = ativo
        and Color3.fromRGB(30,150,75)
        or Color3.fromRGB(65,25,95)
end

local flyBotao = criarBotao("FLY : OFF",65,function()
    flyAtivo = not flyAtivo
    atualizarBotao(flyBotao,"FLY",flyAtivo)
    aviso("Fly de treino: " .. (flyAtivo and "ON" or "OFF"))
end)

local speedBotao = criarBotao("SPEED : OFF",115,function()
    speedAtivo = not speedAtivo
    atualizarBotao(speedBotao,"SPEED",speedAtivo)
    aviso("Speed: " .. (speedAtivo and "ON" or "OFF"))
end)

local hitboxBotao = criarBotao("HITBOX : OFF",165,function()
    hitboxAtivo = not hitboxAtivo
    atualizarBotao(hitboxBotao,"HITBOX",hitboxAtivo)
    aviso("Área de treino: " .. (hitboxAtivo and "ON" or "OFF"))
end)

local aimBotao = criarBotao("AIMBOT : OFF",215,function()
    aimbotAtivo = not aimbotAtivo
    atualizarBotao(aimBotao,"AIMBOT",aimbotAtivo)
    aviso("Mira de treino: " .. (aimbotAtivo and "ON" or "OFF"))
end)

local fecharBotao = criarBotao("FECHAR PAINEL",265,function()
    gui:Destroy()
end)

-- VELOCIDADE AJUSTÁVEL
local speedLabel = criar("TextLabel", {
    Size = UDim2.new(0.8,0,0,25),
    Position = UDim2.new(0.1,0,0,315),
    BackgroundTransparency = 1,
    Text = "Velocidade: 32",
    TextColor3 = Color3.new(1,1,1),
    TextSize = 14
}, frame)

local menos = criarBotao("-",345,function()
    velocidade = math.max(16,velocidade - 4)
    speedLabel.Text = "Velocidade: " .. velocidade
end)
menos.Size = UDim2.fromOffset(55,30)
menos.Position = UDim2.new(0.2,0,0,345)

local mais = criarBotao("+",345,function()
    velocidade = math.min(64,velocidade + 4)
    speedLabel.Text = "Velocidade: " .. velocidade
end)
mais.Size = UDim2.fromOffset(55,30)
mais.Position = UDim2.new(0.6,0,0,345)

-- ATUALIZAÇÃO DO PERSONAGEM
RunService.Heartbeat:Connect(function()
    if not gui.Parent then return end

    local character = player.Character
    local humanoid = character and character:FindFirstChildOfClass("Humanoid")
    local root = character and character:FindFirstChild("HumanoidRootPart")

    if not humanoid or not root then return end

    -- SPEED
    humanoid.WalkSpeed = speedAtivo and velocidade or 16

    -- FLY DE TREINO
    if flyAtivo then
        humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
        root.AssemblyLinearVelocity = Vector3.new(
            root.AssemblyLinearVelocity.X,
            25,
            root.AssemblyLinearVelocity.Z
        )
    end
end)

-- AIMBOT DE TREINO:
-- Procura NPCs dentro de workspace.TrainingNPCs.
-- Não mira em jogadores.
RunService.RenderStepped:Connect(function()
    if not aimbotAtivo then return end

    local pasta = workspace:FindFirstChild("TrainingNPCs")
    if not pasta then return end

    local melhorAlvo = nil
    local menorDistancia = alcance

    for _, npc in ipairs(pasta:GetChildren()) do
        local humanoid = npc:FindFirstChildOfClass("Humanoid")
        local head = npc:FindFirstChild("Head")

        if humanoid and head and humanoid.Health > 0 then
            local distancia = (camera.CFrame.Position - head.Position).Magnitude

            if distancia < menorDistancia then
                menorDistancia = distancia
                melhorAlvo = head
            end
        end
    end

    if melhorAlvo then
        camera.CFrame = CFrame.lookAt(
            camera.CFrame.Position,
            melhorAlvo.Position
        )
    end
end)

-- HITBOX DE TREINO:
-- Apenas mostra uma área de detecção, sem alterar
-- o tamanho físico dos personagens.
local marcador = Instance.new("Part")
marcador.Name = "BHC_TrainingArea"
marcador.Shape = Enum.PartType.Ball
marcador.Size = Vector3.new(alcance,alcance,alcance)
marcador.Transparency = 0.85
marcador.Anchored = true
marcador.CanCollide = false
marcador.CanTouch = false
marcador.CanQuery = false
marcador.Material = Enum.Material.ForceField
marcador.Color = Color3.fromRGB(170,0,255)
marcador.Parent = workspace

RunService.RenderStepped:Connect(function()
    local character = player.Character
    local root = character and character:FindFirstChild("HumanoidRootPart")

    marcador.Transparency = hitboxAtivo and 0.85 or 1

    if root then
        marcador.Position = root.Position
    end
end)

aviso("BHC carregado!")

