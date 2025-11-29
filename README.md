--========================================================
-- GUI COMPLETA 100% IGUAL AO PRINT + SPEED BOOST + RGB NAS BORDAS + NOCLIP + ESP PLAYER
--========================================================

local Player = game:GetService("Players").LocalPlayer
local Mouse = Player:GetMouse()
local UIS = game:GetService("UserInputService")

local savedPos = nil
local espOn = false
local espPlayersOn = false
local speedOn = false
local noclipOn = false
local normalSpeed = 16

-- GUI
local gui = Instance.new("ScreenGui")
gui.Parent = Player:WaitForChild("PlayerGui")
gui.ResetOnSpawn = false

----------------------------------------------------------
-- BOTÃO DANI (RGB)
----------------------------------------------------------

local DaniBtn = Instance.new("ImageButton")
DaniBtn.Parent = gui
DaniBtn.Size = UDim2.new(0, 80, 0, 80)
DaniBtn.Position = UDim2.new(0.03, 0, 0.40, 0)
DaniBtn.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
DaniBtn.BackgroundTransparency = 0.15
DaniBtn.BorderSizePixel = 0
DaniBtn.Image = ""

local DaniCorner = Instance.new("UICorner", DaniBtn)
DaniCorner.CornerRadius = UDim.new(1, 0)

local DaniStroke = Instance.new("UIStroke", DaniBtn)
DaniStroke.Thickness = 4
DaniStroke.Color = Color3.fromRGB(255, 40, 100)
DaniStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

-- RGB LOOP
task.spawn(function()
	while true do
		for i = 0,255 do
			DaniStroke.Color = Color3.fromHSV(i/255, 1, 1)
			task.wait(0.02)
		end
	end
end)

local DaniText = Instance.new("TextLabel", DaniBtn)
DaniText.Size = UDim2.new(1, 0, 1, 0)
DaniText.BackgroundTransparency = 1
DaniText.Text = "DN"
DaniText.Font = Enum.Font.Arcade
DaniText.TextScaled = true
DaniText.TextColor3 = Color3.fromRGB(255, 255, 255)

----------------------------------------------------------
-- MAIN (FUNDO TRANSPARENTE)
----------------------------------------------------------

local Main = Instance.new("Frame")
Main.Parent = gui
Main.Size = UDim2.new(0, 260, 0, 440)
Main.Position = UDim2.new(0.15, 0, 0.23, 0)
Main.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
Main.BackgroundTransparency = 0.35
Main.BorderSizePixel = 0

local MainCorner = Instance.new("UICorner", Main)
MainCorner.CornerRadius = UDim.new(0, 25)

local Title = Instance.new("TextLabel", Main)
Title.Size = UDim2.new(1, 0, 0, 50)
Title.BackgroundTransparency = 1
Title.Text = "DN HUB"
Title.Font = Enum.Font.Arcade
Title.TextScaled = true
Title.TextColor3 = Color3.fromRGB(255, 255, 255)

----------------------------------------------------------
-- FUNÇÃO CRIAR BOTÃO
----------------------------------------------------------

local function CreateButton(text, posY)
    local btn = Instance.new("TextButton")
    btn.Parent = Main
    btn.Size = UDim2.new(0.85, 0, 0, 45)
    btn.Position = UDim2.new(0.075, 0, posY, 0)
    btn.BackgroundColor3 = Color3.fromRGB(70, 0, 120)
    btn.Text = text
    btn.Font = Enum.Font.Arcade
    btn.TextScaled = true
    btn.TextColor3 = Color3.fromRGB(255, 255, 255)
    btn.BorderSizePixel = 0

    local c = Instance.new("UICorner", btn)
    c.CornerRadius = UDim.new(0, 13)

    return btn
end

----------------------------------------------------------
-- BOTÕES
----------------------------------------------------------

local BtnESPBase      = CreateButton("Esp Base",        0.16)
local BtnTeleport     = CreateButton("Instant Teleport", 0.28)
local BtnSave         = CreateButton("Save Position",   0.40)
local BtnSpeed        = CreateButton("Speed Boost",     0.52)
local BtnNoclip       = CreateButton("Noclip",          0.64)
local BtnESPPlayer    = CreateButton("ESP Player",      0.76)
local BtnDiscord      = CreateButton("Discord",         0.88)

----------------------------------------------------------
-- SAVE POSITION
----------------------------------------------------------

BtnSave.MouseButton1Click:Connect(function()
    local char = Player.Character
    if char and char:FindFirstChild("HumanoidRootPart") then
        savedPos = char.HumanoidRootPart.CFrame
    end
end)

----------------------------------------------------------
-- TELEPORT
----------------------------------------------------------

BtnTeleport.MouseButton1Click:Connect(function()
    if savedPos then
        local char = Player.Character
        if char and char:FindFirstChild("HumanoidRootPart") then
            char.HumanoidRootPart.CFrame = savedPos
        end
    end
end)

----------------------------------------------------------
-- SPEED BOOST
----------------------------------------------------------

BtnSpeed.MouseButton1Click:Connect(function()
    local char = Player.Character
    if not char then return end
    local hum = char:FindFirstChild("Humanoid")
    if not hum then return end

    speedOn = not speedOn

    if speedOn then
        BtnSpeed.TextColor3 = Color3.fromRGB(0,255,0)
        task.spawn(function()
            while speedOn do
                hum.WalkSpeed = 22
                task.wait(0.1)
            end
        end)
    else
        BtnSpeed.TextColor3 = Color3.fromRGB(255,255,255)
        task.spawn(function()
            while not speedOn do
                hum.WalkSpeed = normalSpeed
                task.wait(0.1)
            end
        end)
    end
end)

----------------------------------------------------------
-- NOCLIP
----------------------------------------------------------

task.spawn(function()
	while true do
		task.wait()
		if noclipOn then
			for _, v in pairs(Player.Character:GetDescendants()) do
				if v:IsA("BasePart") and v.CanCollide == true then
					v.CanCollide = false
				end
			end
		end
	end
end)

BtnNoclip.MouseButton1Click:Connect(function()
	noclipOn = not noclipOn
	BtnNoclip.TextColor3 = noclipOn and Color3.fromRGB(0,255,0) or Color3.fromRGB(255,255,255)

	if not noclipOn then
		for _, v in pairs(Player.Character:GetDescendants()) do
			if v:IsA("BasePart") then
				v.CanCollide = true
			end
		end
	end
end)

----------------------------------------------------------
-- ESP BASE (RAIO X)
----------------------------------------------------------

BtnESPBase.MouseButton1Click:Connect(function()
    espOn = not espOn

    for _, obj in pairs(workspace:GetDescendants()) do
        if obj:IsA("BasePart") then
            obj.LocalTransparencyModifier = espOn and 0.3 or 0
        end
    end
end)

----------------------------------------------------------
-- ESP PLAYER (CONTORNO VERDE)
----------------------------------------------------------

local espBoxes = {}

local function removeESP(char)
    if char and espBoxes[char] then
        for _, line in pairs(espBoxes[char]) do
            line:Remove()
        end
        espBoxes[char] = nil
    end
end

local function applyESP(char)
    if not char then return end
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hrp then return end

    removeESP(char)

    local lines = {}
    for i = 1,4 do
        local line = Drawing.new("Line")
        line.Color = Color3.fromRGB(0,255,0)
        line.Thickness = 2
        line.Visible = true
        lines[i] = line
    end

    espBoxes[char] = lines

    task.spawn(function()
        while espPlayersOn and char and hrp and hrp.Parent do
            local cf = hrp.CFrame
            local pos, vis = workspace.CurrentCamera:WorldToViewportPoint(cf.Position)

            if vis then
                local sizeY = 1200 / pos.Z
                local sizeX = sizeY / 2

                local topLeft     = Vector2.new(pos.X - sizeX, pos.Y - sizeY)
                local topRight    = Vector2.new(pos.X + sizeX, pos.Y - sizeY)
                local bottomLeft  = Vector2.new(pos.X - sizeX, pos.Y + sizeY)
                local bottomRight = Vector2.new(pos.X + sizeX, pos.Y + sizeY)

                local l = lines
                l[1].From, l[1].To = topLeft, topRight
                l[2].From, l[2].To = topRight, bottomRight
                l[3].From, l[3].To = bottomRight, bottomLeft
                l[4].From, l[4].To = bottomLeft, topLeft

                for _, ln in pairs(l) do ln.Visible = true end
            else
                for _, ln in pairs(lines) do ln.Visible = false end
            end

            task.wait()
        end

        removeESP(char)
    end)
end

BtnESPPlayer.MouseButton1Click:Connect(function()
    espPlayersOn = not espPlayersOn
    BtnESPPlayer.TextColor3 = espPlayersOn and Color3.fromRGB(0,255,0) or Color3.fromRGB(255,255,255)

    if not espPlayersOn then
        for _, plr in pairs(game.Players:GetPlayers()) do
            removeESP(plr.Character)
        end
        return
    end

    for _, plr in pairs(game.Players:GetPlayers()) do
        if plr ~= Player then
            applyESP(plr.Character)
        end
    end

    game.Players.PlayerAdded:Connect(function(plr)
        plr.CharacterAdded:Connect(function(char)
            task.wait(1)
            if espPlayersOn then applyESP(char) end
        end)
    end)
end)

----------------------------------------------------------
-- ABRIR/FECHAR
----------------------------------------------------------

DaniBtn.MouseButton1Click:Connect(function()
    Main.Visible = not Main.Visible
end)

----------------------------------------------------------
-- DRAG
----------------------------------------------------------

local dragging = false
local dragStart, startPos

Main.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = true
        dragStart = input.Position
        startPos = Main.Position
    end
end)

Main.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

UIS.InputChanged:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseMovement and dragging then
        local delta = input.Position - dragStart
        Main.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset + delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset + delta.Y
        )
    end
end)
