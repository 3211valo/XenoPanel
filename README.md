local Players, RunService, UIS = game:GetService("Players"), game:GetService("RunService"), game:GetService("UserInputService")
local LP = Players.LocalPlayer
local Parent = (gethui and gethui()) or game:GetService("CoreGui")
if Parent:FindFirstChild("XenoPanel") then Parent.XenoPanel:Destroy() end

local cfg = { esp = false, fly = false, speed = 60 }
local espMap, noclipMap = {}, {}

local gui = Instance.new("ScreenGui", Parent); gui.Name = "XenoPanel"; gui.ResetOnSpawn = false
local frame = Instance.new("Frame", gui)
frame.Size = UDim2.fromOffset(210, 150); frame.Position = UDim2.fromScale(0.05, 0.25)
frame.BackgroundColor3 = Color3.fromRGB(24, 26, 32); frame.Active = true; frame.Draggable = true
Instance.new("UICorner", frame)

local function btn(txt, y, fn)
	local b = Instance.new("TextButton", frame)
	b.Size = UDim2.new(1, -16, 0, 32); b.Position = UDim2.fromOffset(8, y)
	b.BackgroundColor3 = Color3.fromRGB(40, 44, 54); b.TextColor3 = Color3.new(1, 1, 1)
	b.Font = Enum.Font.GothamBold; b.TextSize = 12; b.Text = txt
	Instance.new("UICorner", b)
	b.MouseButton1Click:Connect(function() fn(b) end)
	return b
end

local function clearESP(p)
	if espMap[p] then for _, v in pairs(espMap[p]) do v:Destroy() end; espMap[p] = nil end
end

local function setESP(on)
	for _, p in ipairs(Players:GetPlayers()) do
		clearESP(p)
		local hrp = p ~= LP and p.Character and p.Character:FindFirstChild("HumanoidRootPart")
		if on and hrp then
			local hl = Instance.new("Highlight", Parent); hl.Adornee = p.Character; hl.DepthMode = 0; hl.FillTransparency = 0.6
			local bg = Instance.new("BillboardGui", Parent); bg.Adornee = hrp; bg.Size = UDim2.fromOffset(140, 30); bg.StudsOffset = Vector3.new(0, 3, 0); bg.AlwaysOnTop = true
			local lbl = Instance.new("TextLabel", bg); lbl.Size = UDim2.fromScale(1, 1); lbl.BackgroundTransparency = 1; lbl.TextColor3 = Color3.new(1, 1, 1); lbl.TextStrokeTransparency = 0.2; lbl.Font = Enum.Font.GothamBold; lbl.TextSize = 12
			espMap[p] = { hl, bg, lbl }
		end
	end
end

local function setNoclip(on)
	local c = LP.Character
	if not c then return end
	if on then
		for _, v in ipairs(c:GetDescendants()) do
			if v:IsA("BasePart") then
				if noclipMap[v] == nil then noclipMap[v] = v.CanCollide end
				v.CanCollide = false
			end
		end
	else
		for part, old in pairs(noclipMap) do
			if part and part.Parent then part.CanCollide = old end
		end
		table.clear(noclipMap)
	end
end

local bv, bg, flyConn
local function setFly(on)
	cfg.fly = on
	if flyConn then flyConn:Disconnect(); flyConn = nil end
	if bv then bv:Destroy(); bv = nil end
	if bg then bg:Destroy(); bg = nil end
	setNoclip(false)
	local c = LP.Character; local hum = c and c:FindFirstChildOfClass("Humanoid"); local hrp = c and c:FindFirstChild("HumanoidRootPart")
	if hum then hum.PlatformStand = on end
	if not (on and hrp) then return end
	bv = Instance.new("BodyVelocity", hrp); bv.MaxForce = Vector3.one * 1e5
	bg = Instance.new("BodyGyro", hrp); bg.MaxTorque = Vector3.one * 1e5; bg.P = 1e4
	flyConn = RunService.RenderStepped:Connect(function()
		setNoclip(true)
		local cam = workspace.CurrentCamera; local d = Vector3.zero
		if UIS:IsKeyDown(Enum.KeyCode.W) then d += cam.CFrame.LookVector end
		if UIS:IsKeyDown(Enum.KeyCode.S) then d -= cam.CFrame.LookVector end
		if UIS:IsKeyDown(Enum.KeyCode.A) then d -= cam.CFrame.RightVector end
		if UIS:IsKeyDown(Enum.KeyCode.D) then d += cam.CFrame.RightVector end
		if UIS:IsKeyDown(Enum.KeyCode.Space) then d += Vector3.yAxis end
		if UIS:IsKeyDown(Enum.KeyCode.LeftControl) then d -= Vector3.yAxis end
		bv.Velocity = d.Magnitude > 0 and d.Unit * cfg.speed or Vector3.zero
		bg.CFrame = CFrame.lookAt(hrp.Position, hrp.Position + cam.CFrame.LookVector)
	end)
end

btn("ESP: OFF", 10, function(b) cfg.esp = not cfg.esp; b.Text = "ESP: " .. (cfg.esp and "ON" or "OFF"); setESP(cfg.esp) end)
btn("FLY: OFF", 48, function(b) cfg.fly = not cfg.fly; b.Text = "FLY: " .. (cfg.fly and "ON" or "OFF"); setFly(cfg.fly) end)
local spdL = Instance.new("TextLabel", frame); spdL.Size = UDim2.new(1, -16, 0, 20); spdL.Position = UDim2.fromOffset(8, 86); spdL.BackgroundTransparency = 1; spdL.TextColor3 = Color3.new(1, 1, 1); spdL.Text = "Speed: " .. cfg.speed
btn("- Speed", 108, function() cfg.speed = math.max(15, cfg.speed - 15); spdL.Text = "Speed: " .. cfg.speed end).Size = UDim2.fromOffset(92, 30)
local upB = btn("+ Speed", 108, function() cfg.speed = math.min(250, cfg.speed + 15); spdL.Text = "Speed: " .. cfg.speed end); upB.Size = UDim2.fromOffset(92, 30); upB.Position = UDim2.fromOffset(110, 108)

UIS.InputBegan:Connect(function(i, gp) if not gp and i.KeyCode == Enum.KeyCode.RightShift then frame.Visible = not frame.Visible end end)
Players.PlayerRemoving:Connect(clearESP)

RunService.RenderStepped:Connect(function()
	if not cfg.esp then return end
	local myHRP = LP.Character and LP.Character:FindFirstChild("HumanoidRootPart")
	for p, t in pairs(espMap) do
		local hrp = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
		if hrp and myHRP then t[3].Text = string.format("%s [%dm]", p.DisplayName, (hrp.Position - myHRP.Position).Magnitude) end
	end
end)
