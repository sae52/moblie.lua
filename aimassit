--// SERVICES
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera
local LocalPlayer = Players.LocalPlayer

--// MOBILE ONLY CHECK
if not UserInputService.TouchEnabled then
	return -- mobile only
end

--// SETTINGS
local AimPart = "Head"
local FOVSize = 500
local AimAssistStrength = 0.25
local HitboxPadding = 35
local SnaplineColor = Color3.fromRGB(255, 0, 0)

--// STATE
local LockedPlayer = nil

--// UI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

-- LOCK BUTTON
local LockButton = Instance.new("TextButton")
LockButton.Size = UDim2.fromScale(0.18, 0.08)
LockButton.Position = UDim2.fromScale(0.8, 0.85)
LockButton.Text = "LOCK"
LockButton.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
LockButton.TextColor3 = Color3.new(1,1,1)
LockButton.TextScaled = true
LockButton.Parent = ScreenGui

-- SNAPLINE (UI FRAME)
local Snapline = Instance.new("Frame")
Snapline.AnchorPoint = Vector2.new(0, 0.5)
Snapline.Size = UDim2.new(0, 0, 0, 2)
Snapline.BackgroundColor3 = SnaplineColor
Snapline.BorderSizePixel = 0
Snapline.Visible = false
Snapline.Parent = ScreenGui

--// UTILS
local function getTouchPos()
	return UserInputService:GetMouseLocation()
end

local function getClosestPlayer()
	local closest, shortest = nil, math.huge
	local touchPos = getTouchPos()

	for _, player in ipairs(Players:GetPlayers()) do
		if player ~= LocalPlayer
			and player.Character
			and player.Character:FindFirstChild("Humanoid")
			and player.Character.Humanoid.Health > 0 then

			local part = player.Character:FindFirstChild(AimPart)
			if part then
				local screenPos, onScreen = Camera:WorldToViewportPoint(part.Position)
				if onScreen then
					local dist = (Vector2.new(screenPos.X, screenPos.Y) - touchPos).Magnitude
					if dist < shortest and dist <= FOVSize then
						shortest = dist
						closest = player
					end
				end
			end
		end
	end

	return closest
end

--// TOGGLE
LockButton.MouseButton1Click:Connect(function()
	if LockedPlayer then
		LockedPlayer = nil
	else
		LockedPlayer = getClosestPlayer()
	end
end)

--// RENDER LOOP
RunService.RenderStepped:Connect(function()
	if not LockedPlayer
		or not LockedPlayer.Character
		or not LockedPlayer.Character:FindFirstChild(AimPart) then
		Snapline.Visible = false
		return
	end

	local targetPart = LockedPlayer.Character[AimPart]
	local screenPos, onScreen = Camera:WorldToViewportPoint(targetPart.Position)

	if not onScreen then
		Snapline.Visible = false
		return
	end

	-- SNAPLINE LOGIC (CENTER → TARGET)
	local screenCenter = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
	local targetPos = Vector2.new(screenPos.X, screenPos.Y)
	local direction = targetPos - screenCenter
	local distance = direction.Magnitude

	Snapline.Position = UDim2.fromOffset(screenCenter.X, screenCenter.Y)
	Snapline.Size = UDim2.fromOffset(distance, 2)
	Snapline.Rotation = math.deg(math.atan2(direction.Y, direction.X))
	Snapline.Visible = true

	-- AIM ASSIST
	if distance > HitboxPadding then
		local ray = Camera:ViewportPointToRay(targetPos.X, targetPos.Y)
		local cf = CFrame.new(
			Camera.CFrame.Position,
			Camera.CFrame.Position + ray.Direction
		)

		Camera.CFrame = Camera.CFrame:Lerp(cf, AimAssistStrength)
	end
end)
