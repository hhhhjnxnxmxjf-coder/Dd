-- Universal Aimbot + ESP + TeamCheck for Delta Executor
-- Made for educational purposes

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

local AimbotEnabled = false
local ESPEnabled = true
local TeamCheck = true  -- true면 같은 팀은 aimbot/ESP 제외
local AimPart = "Head"  -- Head, HumanoidRootPart, UpperTorso 등
local Smoothness = 0.1   -- 낮을수록 빠름 (0.05 ~ 0.3 추천)
local FOV = 150          -- aimbot FOV (픽셀)

local ESPColor = Color3.fromRGB(255, 0, 0)     -- Enemy
local TeamESPColor = Color3.fromRGB(0, 255, 0) -- Team

local Connections = {}
local ESPObjects = {}

-- Team Check 함수
local function IsEnemy(player)
    if not TeamCheck then return true end
    if not player.Team or not LocalPlayer.Team then return true end
    return player.Team ~= LocalPlayer.Team
end

-- Closest Player 찾기 (Aimbot)
local function GetClosestPlayer()
    local closest = nil
    local shortestDist = FOV
    
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character and player.Character:FindFirstChild(AimPart) then
            if not TeamCheck or IsEnemy(player) then
                local humanoid = player.Character:FindFirstChild("Humanoid")
                if humanoid and humanoid.Health > 0 then
                    local screenPos, onScreen = Camera:WorldToViewportPoint(player.Character[AimPart].Position)
                    if onScreen then
                        local dist = (Vector2.new(screenPos.X, screenPos.Y) - Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)).Magnitude
                        if dist < shortestDist then
                            shortestDist = dist
                            closest = player
                        end
                    end
                end
            end
        end
    end
    return closest
end

-- Aimbot Loop
local function AimbotLoop()
    if not AimbotEnabled then return end
    local target = GetClosestPlayer()
    if target and target.Character and target.Character:FindFirstChild(AimPart) then
        local targetPos = Camera:WorldToScreenPoint(target.Character[AimPart].Position)
        local mousePos = Vector2.new(UserInputService:GetMouseLocation().X, UserInputService:GetMouseLocation().Y)
        
        local newPos = mousePos:Lerp(targetPos, Smoothness)
        mousemoverel(newPos.X - mousePos.X, newPos.Y - mousePos.Y)
    end
end

-- ESP 생성
local function CreateESP(player)
    if ESPObjects[player] then return end
    if player == LocalPlayer then return end
    
    local highlight = Instance.new("Highlight")
    highlight.FillColor = IsEnemy(player) and ESPColor or TeamESPColor
    highlight.OutlineColor = Color3.new(1,1,1)
    highlight.FillTransparency = 0.5
    highlight.OutlineTransparency = 0
    highlight.Parent = player.Character or player.CharacterAdded:Wait()
    
    -- Name Tag (BillboardGui)
    local billboard = Instance.new("BillboardGui")
    billboard.Adornee = player.Character and player.Character:FindFirstChild("Head")
    billboard.Size = UDim2.new(0, 200, 0, 50)
    billboard.StudsOffset = Vector3.new(0, 3, 0)
    billboard.AlwaysOnTop = true
    
    local text = Instance.new("TextLabel")
    text.Size = UDim2.new(1,0,1,0)
    text.BackgroundTransparency = 1
    text.Text = player.Name .. " | " .. (player.Character and player.Character:FindFirstChild("Humanoid") and math.floor(player.Character.Humanoid.Health) or "?")
    text.TextColor3 = IsEnemy(player) and ESPColor or TeamESPColor
    text.TextScaled = true
    text.Font = Enum.Font.SourceSansBold
    text.Parent = billboard
    
    billboard.Parent = player.Character or player.CharacterAdded:Wait()
    
    ESPObjects[player] = {Highlight = highlight, Billboard = billboard}
    
    -- Character respawn 처리
    player.CharacterAdded:Connect(function(char)
        if ESPObjects[player] then
            ESPObjects[player].Highlight:Destroy()
            ESPObjects[player].Billboard:Destroy()
        end
        wait(0.5)
        CreateESP(player)
    end)
end

-- ESP 업데이트
local function UpdateESP()
    for _, player in ipairs(Players:GetPlayers()) do
        if player ~= LocalPlayer and player.Character then
            if ESPEnabled and (not TeamCheck or IsEnemy(player)) then
                if not ESPObjects[player] then
                    CreateESP(player)
                end
            else
                if ESPObjects[player] then
                    ESPObjects[player].Highlight:Destroy()
                    ESPObjects[player].Billboard:Destroy()
                    ESPObjects[player] = nil
                end
            end
        end
    end
end

-- Keybinds
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    if input.KeyCode == Enum.KeyCode.F then  -- F 키로 Aimbot 토글
        AimbotEnabled = not AimbotEnabled
        print("Aimbot: " .. (AimbotEnabled and "ON" or "OFF"))
    elseif input.KeyCode == Enum.KeyCode.G then  -- G 키로 ESP 토글
        ESPEnabled = not ESPEnabled
        print("ESP: " .. (ESPEnabled and "ON" or "OFF"))
    elseif input.KeyCode == Enum.KeyCode.H then  -- H 키로 TeamCheck 토글
        TeamCheck = not TeamCheck
        print("TeamCheck: " .. (TeamCheck and "ON" or "OFF"))
    end
end)

-- Main Loops
table.insert(Connections, RunService.RenderStepped:Connect(AimbotLoop))
table.insert(Connections, RunService.Heartbeat:Connect(UpdateESP))

-- Player join 처리
Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function()
        wait(1)
        if ESPEnabled then CreateESP(player) end
    end)
end)

-- Cleanup
local function Cleanup()
    for _, conn in ipairs(Connections) do
        conn:Disconnect()
    end
    for _, obj in pairs(ESPObjects) do
        if obj.Highlight then obj.Highlight:Destroy() end
        if obj.Billboard then obj.Billboard:Destroy() end
    end
    print("Script cleaned up")
end

print("Universal Aimbot + ESP 로드 완료!")
print("F = Aimbot Toggle | G = ESP Toggle | H = TeamCheck Toggle")
