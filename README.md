-- Aimbot + ESP - Rayfield
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
    Name = "🎯 Aimbot + ESP",
    LoadingTitle = "Aimbot + ESP",
    LoadingSubtitle = "Carregando...",
    Theme = "Default",
    DisableRayfieldPrompts = false,
    DisableBuildWarnings = false,
})

local AimbotTab = Window:CreateTab("🎯 Aimbot", 4483362458)
local ESPTab    = Window:CreateTab("👁️ ESP",    4483362458)

-- ═══════════════════════════════
-- SERVIÇOS
-- ═══════════════════════════════
local Players          = game:GetService("Players")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Teams            = game:GetService("Teams")
local camera           = workspace.CurrentCamera
local lp               = Players.LocalPlayer

-- ═══════════════════════════════
-- VARIÁVEIS AIMBOT
-- ═══════════════════════════════
local aimbotEnabled  = false
local fov            = 150
local smoothness     = 0.3
local targetPart     = "Head"
local showFOV        = true

-- ═══════════════════════════════
-- VARIÁVEIS ESP
-- ═══════════════════════════════
local espEnabled     = false
local showBox        = true
local showName       = true
local showDistance   = true
local showHealth     = true
local showTracers    = false
local espObjects     = {} -- [player] = { box, name, dist, health, tracer }

-- ═══════════════════════════════
-- UTILITÁRIOS
-- ═══════════════════════════════

local function getTeamColor(player)
    -- 1. Time do Roblox Teams
    if player.Team then
        return player.TeamColor.Color
    end
    -- 2. Cor do shirt/pants (fallback por BrickColor do torso)
    local char = player.Character
    if char then
        local torso = char:FindFirstChild("Torso") or char:FindFirstChild("UpperTorso")
        if torso and torso:IsA("BasePart") then
            return torso.Color
        end
    end
    -- 3. Fallback branco
    return Color3.fromRGB(255, 255, 255)
end

local function getHealth(player)
    local char = player.Character
    if not char then return 0, 100 end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return 0, 100 end
    return hum.Health, hum.MaxHealth
end

local function getDistance(player)
    local char = player.Character
    if not char then return 0 end
    local hrp  = char:FindFirstChild("HumanoidRootPart")
    local lhrp = lp.Character and lp.Character:FindFirstChild("HumanoidRootPart")
    if not hrp or not lhrp then return 0 end
    return math.floor((hrp.Position - lhrp.Position).Magnitude)
end

local function isAlive(player)
    local char = player.Character
    if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    return hum and hum.Health > 0
end

-- ═══════════════════════════════
-- FOV CIRCLE
-- ═══════════════════════════════
local fovCircle          = Drawing.new("Circle")
fovCircle.Visible        = false
fovCircle.Radius         = fov
fovCircle.Color          = Color3.fromRGB(255, 255, 255)
fovCircle.Thickness      = 1.5
fovCircle.Filled         = false
fovCircle.Position       = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)

-- ═══════════════════════════════
-- ESP: CRIAR / REMOVER
-- ═══════════════════════════════

local function newDrawing(type_, props)
    local d = Drawing.new(type_)
    for k, v in pairs(props) do d[k] = v end
    return d
end

local function createESPFor(player)
    if espObjects[player] then return end
    local color = getTeamColor(player)

    espObjects[player] = {
        box = newDrawing("Square", {
            Visible = false, Color = color,
            Thickness = 1.5, Filled = false,
        }),
        boxOutline = newDrawing("Square", {
            Visible = false, Color = Color3.new(0,0,0),
            Thickness = 3, Filled = false,
        }),
        name = newDrawing("Text", {
            Visible = false, Color = color,
            Size = 14, Center = true,
            Outline = true, OutlineColor = Color3.new(0,0,0),
            Text = player.Name,
        }),
        dist = newDrawing("Text", {
            Visible = false, Color = Color3.fromRGB(200,200,200),
            Size = 12, Center = true,
            Outline = true, OutlineColor = Color3.new(0,0,0),
            Text = "",
        }),
        healthBg = newDrawing("Square", {
            Visible = false, Color = Color3.fromRGB(0,0,0),
            Thickness = 1, Filled = true,
        }),
        healthBar = newDrawing("Square", {
            Visible = false, Color = Color3.fromRGB(0,255,0),
            Thickness = 1, Filled = true,
        }),
        tracer = newDrawing("Line", {
            Visible = false, Color = color,
            Thickness = 1,
        }),
    }
end

local function removeESPFor(player)
    if not espObjects[player] then return end
    for _, d in pairs(espObjects[player]) do
        pcall(function() d:Remove() end)
    end
    espObjects[player] = nil
end

local function removeAllESP()
    for player in pairs(espObjects) do
        removeESPFor(player)
    end
end

-- ═══════════════════════════════
-- ESP: ATUALIZAR
-- ═══════════════════════════════

local function updateESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if player == lp then continue end

        if not espObjects[player] then
            createESPFor(player)
        end

        local esp   = espObjects[player]
        local char  = player.Character
        local color = getTeamColor(player)

        if not espEnabled or not char or not isAlive(player) then
            for _, d in pairs(esp) do d.Visible = false end
            continue
        end

        local hrp = char:FindFirstChild("HumanoidRootPart")
        if not hrp then
            for _, d in pairs(esp) do d.Visible = false end
            continue
        end

        local screenPos, onScreen = camera:WorldToViewportPoint(hrp.Position)
        if not onScreen then
            for _, d in pairs(esp) do d.Visible = false end
            continue
        end

        -- Calcula tamanho do box baseado na distância
        local dist   = getDistance(player)
        local scale  = 1 / (screenPos.Z * math.tan(math.rad(camera.FieldOfView / 2)) * 2 / camera.ViewportSize.Y)
        local height = math.clamp(scale * 5.5, 20, 600)
        local width  = height * 0.55
        local sx, sy = screenPos.X, screenPos.Y

        -- Atualiza cor do time em tempo real
        esp.box.Color     = color
        esp.name.Color    = color
        esp.tracer.Color  = color

        -- BOX
        local boxVisible = showBox
        esp.boxOutline.Visible = boxVisible
        esp.boxOutline.Size    = Vector2.new(width + 2, height + 2)
        esp.boxOutline.Position = Vector2.new(sx - width/2 - 1, sy - height/2 - 1)

        esp.box.Visible  = boxVisible
        esp.box.Size     = Vector2.new(width, height)
        esp.box.Position = Vector2.new(sx - width/2, sy - height/2)

        -- NOME
        esp.name.Visible  = showName
        esp.name.Text     = player.Name .. (player.Team and (" [" .. player.Team.Name .. "]") or "")
        esp.name.Position = Vector2.new(sx, sy - height/2 - 16)

        -- DISTÂNCIA
        esp.dist.Visible  = showDistance
        esp.dist.Text     = dist .. "m"
        esp.dist.Position = Vector2.new(sx, sy + height/2 + 2)

        -- HEALTH BAR
        local hp, maxHp = getHealth(player)
        local hpRatio   = math.clamp(hp / maxHp, 0, 1)
        local hpColor   = Color3.fromRGB(
            math.floor((1 - hpRatio) * 255),
            math.floor(hpRatio * 255),
            0
        )
        local barH      = height * hpRatio

        esp.healthBg.Visible  = showHealth
        esp.healthBg.Size     = Vector2.new(4, height)
        esp.healthBg.Position = Vector2.new(sx - width/2 - 7, sy - height/2)

        esp.healthBar.Visible  = showHealth
        esp.healthBar.Color    = hpColor
        esp.healthBar.Size     = Vector2.new(4, barH)
        esp.healthBar.Position = Vector2.new(sx - width/2 - 7, sy + height/2 - barH)

        -- TRACER
        local center = camera.ViewportSize / 2
        esp.tracer.Visible = showTracers
        esp.tracer.From    = Vector2.new(center.X, center.Y)
        esp.tracer.To      = Vector2.new(sx, sy + height/2)
    end
end

-- ═══════════════════════════════
-- AIMBOT
-- ═══════════════════════════════

local function getClosestPlayer()
    local closest     = nil
    local closestDist = fov
    local center      = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)

    for _, player in ipairs(Players:GetPlayers()) do
        if player == lp then continue end
        local char = player.Character
        if not char or not isAlive(player) then continue end
        local part = char:FindFirstChild(targetPart) or char:FindFirstChild("HumanoidRootPart")
        if not part then continue end

        local screenPos, onScreen = camera:WorldToViewportPoint(part.Position)
        if not onScreen then continue end

        local dist = (Vector2.new(screenPos.X, screenPos.Y) - center).Magnitude
        if dist < closestDist then
            closestDist = dist
            closest     = part
        end
    end
    return closest
end

-- ═══════════════════════════════
-- LOOP PRINCIPAL
-- ═══════════════════════════════

RunService.Heartbeat:Connect(function()
    -- FOV circle
    fovCircle.Radius   = fov
    fovCircle.Visible  = showFOV and aimbotEnabled
    fovCircle.Position = Vector2.new(camera.ViewportSize.X / 2, camera.ViewportSize.Y / 2)

    -- Aimbot
    if aimbotEnabled and UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
        local target = getClosestPlayer()
        if target then
            local cf = camera.CFrame
            camera.CFrame = cf:Lerp(CFrame.lookAt(cf.Position, target.Position), smoothness)
        end
    end

    -- ESP
    updateESP()
end)

-- Eventos de jogador
Players.PlayerAdded:Connect(function(p)
    p.CharacterAdded:Connect(function()
        task.wait(0.5)
        if espEnabled then createESPFor(p) end
    end)
end)

Players.PlayerRemoving:Connect(function(p)
    removeESPFor(p)
end)

-- ═══════════════════════════════
-- UI — AIMBOT
-- ═══════════════════════════════

AimbotTab:CreateSection("Configurações")

AimbotTab:CreateToggle({
    Name = "Ativar Aimbot",
    CurrentValue = false,
    Flag = "AimbotToggle",
    Callback = function(v)
        aimbotEnabled = v
        Rayfield:Notify({
            Title = v and "✅ Aimbot ON" or "❌ Aimbot OFF",
            Content = v and "Segure clique direito para mirar." or "Desativado.",
            Duration = 2,
        })
    end,
})

AimbotTab:CreateToggle({
    Name = "Mostrar Círculo FOV",
    CurrentValue = true,
    Flag = "FOVCircle",
    Callback = function(v) showFOV = v end,
})

AimbotTab:CreateSlider({
    Name = "Campo de Visão (FOV)",
    Range = {10, 600},
    Increment = 5,
    Suffix = " px",
    CurrentValue = 150,
    Flag = "FOVSlider",
    Callback = function(v) fov = v end,
})

AimbotTab:CreateSlider({
    Name = "Suavidade",
    Range = {1, 100},
    Increment = 1,
    Suffix = "%",
    CurrentValue = 30,
    Flag = "SmoothSlider",
    Callback = function(v) smoothness = v / 100 end,
})

AimbotTab:CreateDropdown({
    Name = "Parte Alvo",
    Options = {"Head", "HumanoidRootPart", "UpperTorso"},
    CurrentOption = {"Head"},
    Flag = "TargetPart",
    Callback = function(v) targetPart = v[1] end,
})

-- ═══════════════════════════════
-- UI — ESP
-- ═══════════════════════════════

ESPTab:CreateSection("ESP Principal")

ESPTab:CreateToggle({
    Name = "Ativar ESP",
    CurrentValue = false,
    Flag = "ESPToggle",
    Callback = function(v)
        espEnabled = v
        if v then
            for _, p in ipairs(Players:GetPlayers()) do
                if p ~= lp then createESPFor(p) end
            end
        else
            removeAllESP()
        end
        Rayfield:Notify({
            Title = v and "👁️ ESP ON" or "👁️ ESP OFF",
            Content = v and "ESP ativado com cor do time." or "ESP desativado.",
            Duration = 2,
        })
    end,
})

ESPTab:CreateSection("Opções Visuais")

ESPTab:CreateToggle({
    Name = "Box",
    CurrentValue = true,
    Flag = "ESPBox",
    Callback = function(v) showBox = v end,
})

ESPTab:CreateToggle({
    Name = "Nome + Time",
    CurrentValue = true,
    Flag = "ESPName",
    Callback = function(v) showName = v end,
})

ESPTab:CreateToggle({
    Name = "Distância",
    CurrentValue = true,
    Flag = "ESPDist",
    Callback = function(v) showDistance = v end,
})

ESPTab:CreateToggle({
    Name = "Barra de Vida",
    CurrentValue = true,
    Flag = "ESPHealth",
    Callback = function(v) showHealth = v end,
})

ESPTab:CreateToggle({
    Name = "Tracers (linha até jogador)",
    CurrentValue = false,
    Flag = "ESPTracers",
    Callback = function(v) showTracers = v end,
})

ESPTab:CreateSection("Interface")

ESPTab:CreateKeybind({
    Name = "Abrir / Fechar",
    CurrentKeybind = "RightShift",
    HoldToInteract = false,
    Flag = "UIKey",
    Callback = function() Rayfield:Toggle() end,
})

Rayfield:LoadConfiguration()
