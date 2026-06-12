local Players         = game:GetService("Players")
local TweenService    = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local CoreGui         = game:GetService("CoreGui")
local RunService = game:GetService("RunService")
local GuiService = game:GetService("GuiService")

local COS_PLACE_ID = 5233782396
local AOK_PLACE_ID = 133684807437544

local ShutdownTerminal
local ScriptAlive = true

local LocalPlayer = Players.LocalPlayer

local Env = getgenv and getgenv() or _G

if Env.PoseidonShutdownTerminal then
	pcall(Env.PoseidonShutdownTerminal)
	Env.PoseidonShutdownTerminal = nil
end

-- // Helpers
local function Tween(obj, props, t, style, dir)
	TweenService:Create(obj, TweenInfo.new(t or 0.25, style or Enum.EasingStyle.Quint, dir or Enum.EasingDirection.Out), props):Play()
end

local function Corner(r, p)
	local c = Instance.new("UICorner")
	c.CornerRadius = UDim.new(0, r)
	c.Parent = p
end


local function MakeDraggable(frame, handle, onDrag)
	local dragging   = false
	local dragOffset = Vector2.zero
	local targetPos  = frame.Position

	local function getMousePos()
		local mousePos     = UserInputService:GetMouseLocation()
		local topLeftInset = select(1, GuiService:GetGuiInset())
		return mousePos - topLeftInset
	end

	handle.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging    = true
			local mousePos = getMousePos()
			dragOffset  = mousePos - Vector2.new(
				frame.AbsolutePosition.X,
				frame.AbsolutePosition.Y
			)
			targetPos   = frame.Position
		end
	end)

	UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then
			dragging = false
		end
	end)

	-- Safety: also cancel if mouse button is no longer pressed
	UserInputService.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement and dragging then
			if not UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) then
				dragging = false
			end
		end
	end)


	RunService.RenderStepped:Connect(function(dt)
		if dragging then
			local mousePos = getMousePos()
			local newX     = mousePos.X - dragOffset.X
			local newY     = mousePos.Y - dragOffset.Y
			targetPos      = UDim2.new(0, newX, 0, newY)
		end

		-- Snap instead of lerp so it actually follows the mouse
		if dragging then
			frame.Position = targetPos
		else
			local alpha    = math.clamp(dt * 20, 0, 1)
			frame.Position = frame.Position:Lerp(targetPos, alpha)
		end

		if onDrag then onDrag() end
	end)
end

-- // Palette - Ocean Theme
local C = {
	Bg        = Color3.fromRGB(5,    30,  50),   -- Deep ocean blue
	BgPanel   = Color3.fromRGB(10,   45,  70),   -- Lighter ocean blue
	Border    = Color3.fromRGB(30,   100, 140),  -- Ocean borders
	Accent    = Color3.fromRGB(100,  220, 255),  -- Bright cyan/aqua
	AccentDim = Color3.fromRGB(50,   150, 180),  -- Dim cyan
	Green     = Color3.fromRGB(100,  255, 200),  -- Seafoam green
	Red       = Color3.fromRGB(255,  100, 120),  -- Ocean red
	Yellow    = Color3.fromRGB(255,  200, 100),  -- Sand/sun yellow
	Text      = Color3.fromRGB(200,  240, 255),  -- Light ocean
	Dim       = Color3.fromRGB(80,   160, 190),  -- Dim ocean
	Muted     = Color3.fromRGB(40,   100, 130),  -- Muted ocean
}

local RESUME_FILE = "poseidon_resume.txt"
local AUTORESUME_FILE = "poseidon_autoresume.txt"
local DISCORD_SPLASH_FILE = "poseidon_discordsplash.txt"

local function LoadToggle(path, defaultValue)
	local ok, val = pcall(function() return readfile(path) end)
	if not ok or not val or val == "" then
		return defaultValue
	end

	val = tostring(val):lower():match("^%s*(.-)%s*$")
	if val == "true" or val == "on" or val == "1" then
		return true
	elseif val == "false" or val == "off" or val == "0" then
		return false
	end

	return defaultValue
end

local function SaveToggle(path, state)
	pcall(function()
		writefile(path, state and "true" or "false")
	end)
end

local AutoResumeEnabled = LoadToggle(AUTORESUME_FILE, false)
local DiscordSplashEnabled = LoadToggle(DISCORD_SPLASH_FILE, true)

pcall(function()
	local old = CoreGui:FindFirstChild("PoseidonTerm")
	if old then old:Destroy() end
end)
pcall(function()
	local oldSplash = CoreGui:FindFirstChild("PoseidonDiscord")
	if oldSplash then oldSplash:Destroy() end
end)
pcall(function()
	local oldSplash = LocalPlayer.PlayerGui:FindFirstChild("PoseidonDiscord")
	if oldSplash then oldSplash:Destroy() end
end)
pcall(function()
	local oldBlur = game:GetService("Lighting"):FindFirstChild("PoseidonDiscordBlur")
	if oldBlur then oldBlur:Destroy() end
end)

-- // ── Discord Splash ────────────────────────────────────────────────
local TerminalGui = nil
local Boot
local CoS
local BZ
local WIN_W, WIN_H
local Output, InputBar, PlayerListPanel
local PANEL_W

local DiscordGui, Blur, Card, JoinBtn, DismissBtn

local BootStarted = false

local function StartBoot()
	if BootStarted then return end
	BootStarted = true

	if TerminalGui then
		local w = TerminalGui:FindFirstChild("Window")
		if w then
			w.Visible = true
			Tween(w, { Size = UDim2.new(0, WIN_W, 0, WIN_H) }, 0.35, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
		end
	end

	task.delay(0.1, function()
		if Boot then
			Boot()
		end
	end)
end

if DiscordSplashEnabled then
	DiscordGui = Instance.new("ScreenGui")
	DiscordGui.Name           = "PoseidonDiscord"
	DiscordGui.ResetOnSpawn   = false
	DiscordGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
	DiscordGui.DisplayOrder   = 1000
	pcall(function() DiscordGui.Parent = CoreGui end)
	if not DiscordGui.Parent then DiscordGui.Parent = LocalPlayer.PlayerGui end

	Blur = Instance.new("BlurEffect")
	Blur.Name   = "PoseidonDiscordBlur"
	Blur.Size   = 20
	Blur.Parent = game:GetService("Lighting")

	Card = Instance.new("Frame")
	Card.Size                   = UDim2.new(0, 360, 0, 200)
	Card.Position               = UDim2.new(0.5, -180, 0.6, -100)
	Card.BackgroundColor3       = C.BgPanel
	Card.BackgroundTransparency = 0.25
	Card.BorderSizePixel        = 0
	Card.ZIndex                 = 3
	Card.Parent                 = DiscordGui
	Corner(6, Card)

	local CardStroke = Instance.new("UIStroke")
	CardStroke.Thickness = 1
	CardStroke.Color     = C.Border
	CardStroke.Parent    = Card

	local DBar = Instance.new("Frame")
	DBar.Size             = UDim2.new(1, 0, 0, 2)
	DBar.BackgroundColor3 = C.Accent
	DBar.BorderSizePixel  = 0
	DBar.ZIndex           = 4
	DBar.Parent           = Card
	local DBarGrad = Instance.new("UIGradient")
	DBarGrad.Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0,   C.AccentDim),
		ColorSequenceKeypoint.new(0.5, C.Accent),
		ColorSequenceKeypoint.new(1,   C.AccentDim),
	})
	DBarGrad.Parent = DBar

	local DiscordLogo = Instance.new("ImageLabel")
	DiscordLogo.Size                   = UDim2.new(0, 42, 0, 42)
	DiscordLogo.Position               = UDim2.new(0.5, -21, 0, 18)
	DiscordLogo.BackgroundTransparency = 1
	DiscordLogo.Image                  = "rbxassetid://79304688374859"
	DiscordLogo.ImageColor3            = C.Accent
	DiscordLogo.ZIndex                 = 4
	DiscordLogo.Parent                 = Card

	local DTitle = Instance.new("TextLabel")
	DTitle.Size                   = UDim2.new(1, 0, 0, 18)
	DTitle.Position               = UDim2.new(0, 0, 0, 70)
	DTitle.BackgroundTransparency = 1
	DTitle.Text                   = "JOIN THE SERVER"
	DTitle.TextColor3             = C.Text
	DTitle.TextSize               = 13
	DTitle.Font                   = Enum.Font.GothamBold
	DTitle.TextXAlignment         = Enum.TextXAlignment.Center
	DTitle.ZIndex                 = 4
	DTitle.Parent                 = Card

	local DSub = Instance.new("TextLabel")
	DSub.Size                   = UDim2.new(1, -60, 0, 30)
	DSub.Position               = UDim2.new(0, 30, 0, 92)
	DSub.BackgroundTransparency = 1
	DSub.Text                   = "Get updates, report bugs and talk with other users."
	DSub.TextColor3             = C.Muted
	DSub.TextSize               = 11
	DSub.Font                   = Enum.Font.Code
	DSub.TextWrapped            = true
	DSub.TextXAlignment         = Enum.TextXAlignment.Center
	DSub.ZIndex                 = 4
	DSub.Parent                 = Card

	JoinBtn = Instance.new("TextButton")
	JoinBtn.Size             = UDim2.new(0, 140, 0, 30)
	JoinBtn.Position         = UDim2.new(0.5, -150, 0, 152)
	JoinBtn.BackgroundColor3 = C.Accent
	JoinBtn.BorderSizePixel  = 0
	JoinBtn.Text             = "Join Server"
	JoinBtn.TextColor3       = C.Bg
	JoinBtn.TextSize         = 12
	JoinBtn.Font             = Enum.Font.GothamBold
	JoinBtn.ZIndex           = 4
	JoinBtn.Parent           = Card
	Corner(4, JoinBtn)

	DismissBtn = Instance.new("TextButton")
	DismissBtn.Size                   = UDim2.new(0, 140, 0, 30)
	DismissBtn.Position               = UDim2.new(0.5, 10, 0, 152)
	DismissBtn.BackgroundColor3       = C.Muted
	DismissBtn.BackgroundTransparency = 0.4
	DismissBtn.BorderSizePixel        = 0
	DismissBtn.Text                   = "Nah"
	DismissBtn.TextColor3             = C.Text
	DismissBtn.TextSize               = 12
	DismissBtn.Font                   = Enum.Font.Code
	DismissBtn.ZIndex                 = 4
	DismissBtn.Parent                 = Card
	Corner(4, DismissBtn)

	JoinBtn.MouseEnter:Connect(function()
		Tween(JoinBtn, { BackgroundColor3 = C.AccentDim }, 0.12)
	end)
	JoinBtn.MouseLeave:Connect(function()
		Tween(JoinBtn, { BackgroundColor3 = C.Accent }, 0.12)
	end)
	DismissBtn.MouseEnter:Connect(function()
		Tween(DismissBtn, { BackgroundTransparency = 0.2 }, 0.12)
	end)
	DismissBtn.MouseLeave:Connect(function()
		Tween(DismissBtn, { BackgroundTransparency = 0.4 }, 0.12)
	end)
end

local function CloseSplash()
	if not DiscordSplashEnabled then
		StartBoot()
		return
	end

	if not Card or not Blur or not DiscordGui then
		StartBoot()
		return
	end

	Tween(Card, { Position = UDim2.new(0.5, -180, 0.6, -100) }, 0.25, Enum.EasingStyle.Quint, Enum.EasingDirection.In)
	task.delay(0.25, function()
		Tween(Blur, { Size = 0 }, 0.3)
		task.delay(0.3, function()
			pcall(function() Blur:Destroy() end)
			pcall(function() DiscordGui:Destroy() end)
			StartBoot()
		end)
	end)
end

if DiscordSplashEnabled and JoinBtn and DismissBtn and Card then
	JoinBtn.MouseButton1Click:Connect(function()
		setclipboard("https://discord.gg/mgs5jqXM8X")
		JoinBtn.Text = "Copied ✓"
		task.delay(1.2, function()
			CloseSplash()
		end)
	end)

	DismissBtn.MouseButton1Click:Connect(function()
		CloseSplash()
	end)

	Tween(Card, { Position = UDim2.new(0.5, -180, 0.5, -100) }, 0.35, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
end

-- // ── Whitelist Key System ──────────────────────────────────────────
local WHITELIST = {
	["POSEIDON-XZAU-1973-RTOP"] = "11032104695", --OWNER ACCOUNT
    ["POSEIDON-QWME-4821-LKPV"] = "1455648507", --afiliadodedeus
  --["TRIDENTS-ZRXT-6159-MNQC"] = "USERID",
  --["TRIDENTS-XLQD-1847-MZKV"] = "USERID",
  --["ATLANTIS-TLXP-2685-NQVR"] = "USERID",
  --["ATLANTIS-KYXE-6702-PLQV"] = "USERID",
}

local KEY_FILE = "poseidon_key.txt"

local function LoadSavedKey()
	local ok, val = pcall(function() return readfile(KEY_FILE) end)
	if ok and val and val ~= "" then
		return val:match("^%s*(.-)%s*$")
	end
	return nil
end

local function SaveKey(key)
	pcall(function() writefile(KEY_FILE, key) end)
end

local function NormalizeId(v)
	return tostring(v or ""):lower():match("^%s*(.-)%s*$")
end

local function ValidateKey(key)
	if not key or key == "" then return false end

	local boundTo = WHITELIST[key]
	if not boundTo then return false end

	local bound = NormalizeId(boundTo)

	return bound == NormalizeId(LocalPlayer.Name)
		or bound == NormalizeId(LocalPlayer.DisplayName)
		or bound == tostring(LocalPlayer.UserId)
end

local Unlocked = false

local function TryAutoUnlock()
	local saved = LoadSavedKey()
	if saved and ValidateKey(saved) then
		Unlocked = true
		return true
	end
	return false
end

local function RequireAccess(printFn, errFn, infoFn)
	if Unlocked then return true end
	if TryAutoUnlock() then return true end
	errFn("Paid commands require a whitelist key.")
	infoFn("Use:  key <your-key>  to activate your key.")
	infoFn("Keys are account-locked — your key will only work on your account.")
	return false
end

-- // ── Destroy existing ─────────────────────────────────────────────
-- // Root
local Gui = Instance.new("ScreenGui")
Gui.Name            = "PoseidonTerm"
Gui.ResetOnSpawn    = false
Gui.ZIndexBehavior  = Enum.ZIndexBehavior.Sibling
Gui.DisplayOrder    = 999
pcall(function() Gui.Parent = CoreGui end)
if not Gui.Parent then Gui.Parent = LocalPlayer.PlayerGui end
TerminalGui = Gui
if not DiscordSplashEnabled then
end

-- // Window frame
WIN_W, WIN_H = 640, 430
local Win = Instance.new("Frame")
Win.Name              = "Window"
Win.Size              = UDim2.new(0, WIN_W, 0, WIN_H)
Win.Position          = UDim2.new(0.5, -WIN_W/2, 0.5, -WIN_H/2)
Win.BackgroundColor3  = C.Bg
Win.BorderSizePixel   = 0
Win.ZIndex            = 2
Win.ClipsDescendants  = true
Win.Visible           = false
Win.Parent            = Gui
Corner(16, Win)

local WinGrad = Instance.new("UIGradient")
WinGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0,   Color3.fromRGB(3, 20, 40)),
	ColorSequenceKeypoint.new(0.5, Color3.fromRGB(5, 28, 50)),
	ColorSequenceKeypoint.new(1,   Color3.fromRGB(8, 35, 60)),
})
WinGrad.Rotation = 45
WinGrad.Parent = Win

local ABar = Instance.new("Frame")
ABar.Size            = UDim2.new(1, 0, 0, 3)
ABar.BackgroundColor3 = C.Accent
ABar.BorderSizePixel = 0
ABar.ZIndex          = 10
ABar.Parent          = Win
Corner(3, ABar)

local ABarGrad = Instance.new("UIGradient")
ABarGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0,   Color3.fromRGB(80, 200, 255)),
	ColorSequenceKeypoint.new(0.5, Color3.fromRGB(180, 255, 255)),
	ColorSequenceKeypoint.new(1,   Color3.fromRGB(80, 200, 255)),
})
ABarGrad.Parent = ABar

-- // Title bar - Modern Ocean styled
local TBar = Instance.new("Frame")
TBar.Size            = UDim2.new(1, 0, 0, 36)
TBar.Position        = UDim2.new(0, 0, 0, 2)
TBar.BackgroundColor3 = Color3.fromRGB(8, 35, 60)
TBar.BorderSizePixel = 0
TBar.ZIndex          = 3
TBar.Parent          = Win
Corner(12, TBar)

-- Title bar gradient
local TBarGrad = Instance.new("UIGradient")
TBarGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0,   Color3.fromRGB(5, 25, 45)),
	ColorSequenceKeypoint.new(1,   Color3.fromRGB(12, 42, 65)),
})
TBarGrad.Parent = TBar

local TBarSep = Instance.new("Frame")
TBarSep.Size            = UDim2.new(1, 0, 0, 1)
TBarSep.Position        = UDim2.new(0, 0, 1, 0)
TBarSep.BackgroundColor3 = Color3.fromRGB(100, 220, 255)
TBarSep.BorderSizePixel = 0
TBarSep.ZIndex          = 4
TBarSep.Parent          = TBar
Corner(2, TBarSep)

MakeDraggable(Win, TBar, function()
	if PlayerListPanel then
		PlayerListPanel.Position = UDim2.new(
			Win.Position.X.Scale,
			Win.Position.X.Offset + Win.AbsoluteSize.X + 4,
			Win.Position.Y.Scale,
			Win.Position.Y.Offset
		)
	end

	if CoS_SeeSpecPanel then
		CoS_SeeSpecPanel.Position = UDim2.new(
			Win.Position.X.Scale,
			Win.Position.X.Offset - 240 - 4,
			Win.Position.Y.Scale,
			Win.Position.Y.Offset
		)
	end
end)


local TitleLbl = Instance.new("TextLabel")
TitleLbl.Size               = UDim2.new(0, 180, 1, 0)
TitleLbl.Position           = UDim2.new(0, 15, 0, 0)
TitleLbl.BackgroundTransparency = 1
TitleLbl.Text               = "P O S E I D O N"
TitleLbl.TextColor3         = Color3.fromRGB(180, 255, 255)
TitleLbl.TextSize           = 15
TitleLbl.Font               = Enum.Font.GothamBold
TitleLbl.TextXAlignment     = Enum.TextXAlignment.Left
TitleLbl.ZIndex             = 5
TitleLbl.Parent             = TBar

-- Add drifting water effect to title
task.spawn(function()
	local drift = 0
	local driftSpeed = 0.5
	while TitleLbl and TitleLbl.Parent do
		drift = (drift + driftSpeed * 0.016) % (math.pi * 2)
		local waveOffset = math.sin(drift) * 1.5
		TitleLbl.Position = UDim2.new(0, 15 + waveOffset, 0, 0)
		task.wait(0.016)
	end
end)

local VerLbl = Instance.new("TextLabel")
VerLbl.Size               = UDim2.new(0, 200, 1, 0)
VerLbl.Position           = UDim2.new(0, 158, 0, 0)
VerLbl.BackgroundTransparency = 1
VerLbl.Text               = "Where the Ocean Answers.  ·  v1.1.0"
VerLbl.TextColor3         = C.Muted
VerLbl.TextSize           = 11
VerLbl.Font               = Enum.Font.Code
VerLbl.TextXAlignment     = Enum.TextXAlignment.Left
VerLbl.ZIndex             = 5
VerLbl.Parent             = TBar

local function MakeWinBtn(col, offsetX, sym)
	local b = Instance.new("TextButton")
	b.Size             = UDim2.new(0, 16, 0, 16)
	b.Position         = UDim2.new(1, offsetX, 0.5, -8)
	b.BackgroundColor3 = col
	b.BorderSizePixel  = 0
	b.Text             = ""
	b.ZIndex           = 5
	b.Parent           = TBar
	Corner(6, b)

	local s = Instance.new("TextLabel")
	s.Name                 = "Symbol"
	s.Size                 = UDim2.new(1, 0, 1, 0)
	s.BackgroundTransparency = 1
	s.Text                 = sym
	s.TextColor3           = Color3.fromRGB(255, 255, 255)
	s.TextTransparency     = 0.3
	s.TextSize             = 10
	s.Font                 = Enum.Font.GothamBold
	s.ZIndex               = 6
	s.Parent               = b

	return b, s
end

local BtnClose, CloseSym = MakeWinBtn(C.Red,    -18, "x")
local BtnMin,   MinSym   = MakeWinBtn(C.Yellow, -36, "-")

local hoverCount = 0

local function SetMacSymbolsVisible(visible)
	local t = visible and 0.35 or 1
	Tween(CloseSym, { TextTransparency = t }, 0.08)
	Tween(MinSym,   { TextTransparency = t }, 0.08)
end

local function BindMacHover(btn)
	btn.MouseEnter:Connect(function()
		hoverCount += 1
		SetMacSymbolsVisible(true)
	end)

	btn.MouseLeave:Connect(function()
		hoverCount = math.max(0, hoverCount - 1)
		if hoverCount == 0 then
			SetMacSymbolsVisible(false)
		end
	end)
end

BindMacHover(BtnClose)
BindMacHover(BtnMin)

local minimized = false
BtnMin.MouseButton1Click:Connect(function()
	minimized = not minimized
	Tween(Win, { Size = minimized and UDim2.new(0, WIN_W, 0, 39) or UDim2.new(0, WIN_W, 0, WIN_H) }, 0.22, Enum.EasingStyle.Quint)
	Win.ClipsDescendants = false
	TBar.ClipsDescendants = false
	BtnClose.ZIndex = 20
	BtnMin.ZIndex = 20
	TBar.ZIndex = 20
end)
BtnClose.MouseButton1Click:Connect(function()
	ShutdownTerminal()
	Tween(Win, { Size = UDim2.new(0, WIN_W, 0, 0) }, 0.22, Enum.EasingStyle.Quint, Enum.EasingDirection.In)
	task.delay(0.25, function()
		Gui:Destroy()
	end)
end)

-- // ── Resize Handle ─────────────────────────────────────────────────
local RESIZE_SIZE = 14

local ResizeHandle = Instance.new("TextButton")
ResizeHandle.Name             = "ResizeHandle"
ResizeHandle.Size             = UDim2.new(0, RESIZE_SIZE, 0, RESIZE_SIZE)
ResizeHandle.Position         = UDim2.new(1, -RESIZE_SIZE, 1, -RESIZE_SIZE)
ResizeHandle.BackgroundColor3 = Color3.fromRGB(80, 160, 200)
ResizeHandle.BorderSizePixel  = 0
ResizeHandle.Text             = ""
ResizeHandle.ZIndex           = 20
ResizeHandle.AutoButtonColor  = false
ResizeHandle.Parent           = Win
Corner(6, ResizeHandle)

local GripLabel = Instance.new("TextLabel")
GripLabel.Size               = UDim2.new(1, 0, 1, 0)
GripLabel.BackgroundTransparency = 1
GripLabel.Text               = "⌟"
GripLabel.TextColor3         = Color3.fromRGB(200, 255, 255)
GripLabel.TextSize           = 14
GripLabel.Font               = Enum.Font.GothamBold
GripLabel.ZIndex             = 21
GripLabel.Parent             = ResizeHandle

local MIN_W, MIN_H = 420, 280
local resizing, resizeStart, resizeOriginSize

ResizeHandle.InputBegan:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.MouseButton1 then
		resizing = true
		resizeStart = Vector2.new(i.Position.X, i.Position.Y)
		resizeOriginSize = Win.AbsoluteSize
	end
end)
ResizeHandle.InputEnded:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.MouseButton1 then
		resizing = false
	end
end)
UserInputService.InputChanged:Connect(function(i)
	if resizing and i.UserInputType == Enum.UserInputType.MouseMovement then
		local currentPos = Vector2.new(i.Position.X, i.Position.Y)
        local delta = currentPos - resizeStart
		local newW  = math.max(MIN_W, resizeOriginSize.X + delta.X)
		local newH  = math.max(MIN_H, resizeOriginSize.Y + delta.Y)
		Win.Size = UDim2.new(0, newW, 0, newH)
		InputBar.Position  = UDim2.new(0, 0, 1, -42)
		Output.Size        = UDim2.new(1, 0, 1, -82)
		ResizeHandle.Position = UDim2.new(1, -RESIZE_SIZE, 1, -RESIZE_SIZE)
if PlayerListPanel.Visible then
	PlayerListPanel.Size = UDim2.new(0, PANEL_W, 0, newH)
	UpdatePanelPosition()
end

if CoS_SeeSpecOpen and CoS_SeeSpecPanel then
	CoS_SeeSpecPanel.Size = UDim2.new(0, 240, 0, newH)
	CoS_SeeSpecPanel.Position = UDim2.new(
		Win.Position.X.Scale,
		Win.Position.X.Offset - 240 - 4,
		Win.Position.Y.Scale,
		Win.Position.Y.Offset
	)
end
	end
end)

ResizeHandle.MouseEnter:Connect(function()
	Tween(ResizeHandle, { BackgroundColor3 = C.Accent }, 0.12)
	Tween(GripLabel, { TextColor3 = C.Bg }, 0.12)
end)
ResizeHandle.MouseLeave:Connect(function()
	Tween(ResizeHandle, { BackgroundColor3 = C.Muted }, 0.12)
	Tween(GripLabel, { TextColor3 = C.Accent }, 0.12)
end)

-- // Output scroll area - Ocean themed
Output = Instance.new("ScrollingFrame")
Output.Name                = "Output"
Output.Size                = UDim2.new(1, 0, 1, -82)
Output.Position            = UDim2.new(0, 0, 0, 39)
Output.BackgroundColor3    = Color3.fromRGB(8, 35, 60)
Output.BorderSizePixel     = 0
Output.ScrollBarThickness  = 4
Output.ScrollBarImageColor3 = Color3.fromRGB(80, 160, 200)
Output.CanvasSize          = UDim2.new(0, 0, 0, 0)
Output.AutomaticCanvasSize = Enum.AutomaticSize.Y
Output.ScrollingDirection  = Enum.ScrollingDirection.Y
Output.ZIndex              = 3
Output.Parent              = Win

-- Output gradient
local OutGrad = Instance.new("UIGradient")
OutGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0,   Color3.fromRGB(5, 30, 55)),
	ColorSequenceKeypoint.new(1,   Color3.fromRGB(10, 40, 65)),
})
OutGrad.Parent = Output

local OutLayout = Instance.new("UIListLayout")
OutLayout.SortOrder  = Enum.SortOrder.LayoutOrder
OutLayout.Padding    = UDim.new(0, 0)
OutLayout.Parent     = Output

local OutPad = Instance.new("UIPadding")
OutPad.PaddingTop    = UDim.new(0, 10)
OutPad.PaddingBottom = UDim.new(0, 8)
OutPad.PaddingLeft   = UDim.new(0, 14)
OutPad.PaddingRight  = UDim.new(0, 12)
OutPad.Parent        = Output

-- // Input bar - Modern Ocean themed
InputBar = Instance.new("Frame")
InputBar.Size            = UDim2.new(1, 0, 0, 42)
InputBar.Position        = UDim2.new(0, 0, 1, -42)
InputBar.BackgroundColor3 = Color3.fromRGB(8, 35, 60)
InputBar.BorderSizePixel = 0
InputBar.ZIndex          = 3
InputBar.Parent          = Win
Corner(10, InputBar)

-- Input bar gradient
local InputGrad = Instance.new("UIGradient")
InputGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0,   Color3.fromRGB(10, 40, 65)),
	ColorSequenceKeypoint.new(1,   Color3.fromRGB(5, 30, 55)),
})
InputGrad.Parent = InputBar

local InputTopLine = Instance.new("Frame")
InputTopLine.Size            = UDim2.new(1, 0, 0, 1)
InputTopLine.BackgroundColor3 = Color3.fromRGB(100, 220, 255)
InputTopLine.BorderSizePixel = 0
InputTopLine.ZIndex          = 4
InputTopLine.Parent          = InputBar
Corner(2, InputTopLine)

local PromptLbl = Instance.new("TextLabel")
PromptLbl.Size               = UDim2.new(0, 0, 1, -1)
PromptLbl.AutomaticSize      = Enum.AutomaticSize.X
PromptLbl.Position           = UDim2.new(0, 12, 0, 1)
PromptLbl.BackgroundTransparency = 1
PromptLbl.Text               = LocalPlayer.Name .. "@poseidon "
PromptLbl.TextColor3         = Color3.fromRGB(150, 255, 255)
PromptLbl.TextSize           = 13
PromptLbl.Font               = Enum.Font.Code
PromptLbl.TextXAlignment     = Enum.TextXAlignment.Left
PromptLbl.ZIndex             = 5
PromptLbl.Parent             = InputBar

local InputBox = Instance.new("TextBox")
InputBox.Size               = UDim2.new(1, -200, 1, -1)
InputBox.Position           = UDim2.new(0, 162, 0, 1)
InputBox.BackgroundTransparency = 1
InputBox.Text               = ""
InputBox.PlaceholderText    = "enter command..."
InputBox.PlaceholderColor3  = C.Muted
InputBox.TextColor3         = C.Text
InputBox.TextSize           = 13
InputBox.Font               = Enum.Font.Code
InputBox.TextXAlignment     = Enum.TextXAlignment.Left
InputBox.ClearTextOnFocus   = false
InputBox.ZIndex             = 5
InputBox.Parent             = InputBar

-- // ── Player List Panel ─────────────────────────────────────────────
PANEL_W = 200
PlayerListPanel = Instance.new("Frame")
PlayerListPanel.Name             = "PlayerListPanel"
PlayerListPanel.Size             = UDim2.new(0, PANEL_W, 0, WIN_H)
PlayerListPanel.Position         = UDim2.new(0.5, -WIN_W/2 + WIN_W + 4, 0.5, -WIN_H/2)
PlayerListPanel.BackgroundColor3 = C.BgPanel
PlayerListPanel.BorderSizePixel  = 0
PlayerListPanel.Visible          = false
PlayerListPanel.ZIndex           = 2
PlayerListPanel.Parent           = Gui
Corner(10, PlayerListPanel)

local PLStroke = Instance.new("UIStroke")
PLStroke.Thickness = 0
PLStroke.Parent    = PlayerListPanel

local PLABar = Instance.new("Frame")
PLABar.Size             = UDim2.new(1, 0, 0, 2)
PLABar.BackgroundColor3 = C.Accent
PLABar.BorderSizePixel  = 0
PLABar.ZIndex           = 10
PLABar.Parent           = PlayerListPanel
local PLABarGrad = Instance.new("UIGradient")
PLABarGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0,   C.AccentDim),
	ColorSequenceKeypoint.new(0.5, C.Accent),
	ColorSequenceKeypoint.new(1,   C.AccentDim),
})
PLABarGrad.Parent = PLABar

local PLTBar = Instance.new("Frame")
PLTBar.Size             = UDim2.new(1, 0, 0, 36)
PLTBar.Position         = UDim2.new(0, 0, 0, 2)
PLTBar.BackgroundColor3 = C.BgPanel
PLTBar.BorderSizePixel  = 0
PLTBar.ZIndex           = 3
PLTBar.Parent           = PlayerListPanel

local PLTBarSep = Instance.new("Frame")
PLTBarSep.Size             = UDim2.new(1, 0, 0, 1)
PLTBarSep.Position         = UDim2.new(0, 0, 1, 0)
PLTBarSep.BackgroundColor3 = C.Border
PLTBarSep.BorderSizePixel  = 0
PLTBarSep.ZIndex           = 4
PLTBarSep.Parent           = PLTBar

local PLTitle = Instance.new("TextLabel")
PLTitle.Size                = UDim2.new(1, -16, 1, 0)
PLTitle.Position            = UDim2.new(0, 12, 0, 0)
PLTitle.BackgroundTransparency = 1
PLTitle.Text                = "PLAYERS"
PLTitle.TextColor3          = C.Text
PLTitle.TextSize            = 12
PLTitle.Font                = Enum.Font.GothamBold
PLTitle.TextXAlignment      = Enum.TextXAlignment.Left
PLTitle.ZIndex              = 5
PLTitle.Parent              = PLTBar

local PLCount = Instance.new("TextLabel")
PLCount.Size                = UDim2.new(0, 40, 1, 0)
PLCount.Position            = UDim2.new(1, -52, 0, 0)
PLCount.BackgroundTransparency = 1
PLCount.Text                = "0"
PLCount.TextColor3          = C.Muted
PLCount.TextSize            = 11
PLCount.Font                = Enum.Font.Code
PLCount.TextXAlignment      = Enum.TextXAlignment.Right
PLCount.ZIndex              = 5
PLCount.Parent              = PLTBar

local PLScroll = Instance.new("ScrollingFrame")
PLScroll.Size                = UDim2.new(1, 0, 1, -39)
PLScroll.Position            = UDim2.new(0, 0, 0, 39)
PLScroll.BackgroundTransparency = 1
PLScroll.BorderSizePixel     = 0
PLScroll.ScrollBarThickness  = 3
PLScroll.ScrollBarImageColor3 = C.Muted
PLScroll.CanvasSize          = UDim2.new(0, 0, 0, 0)
PLScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
PLScroll.ScrollingDirection  = Enum.ScrollingDirection.Y
PLScroll.ZIndex              = 3
PLScroll.Parent              = PlayerListPanel

local PLLayout = Instance.new("UIListLayout")
PLLayout.SortOrder = Enum.SortOrder.LayoutOrder
PLLayout.Padding   = UDim.new(0, 0)
PLLayout.Parent    = PLScroll

local PLPad = Instance.new("UIPadding")
PLPad.PaddingTop    = UDim.new(0, 8)
PLPad.PaddingBottom = UDim.new(0, 8)
PLPad.PaddingLeft   = UDim.new(0, 0)
PLPad.PaddingRight  = UDim.new(0, 0)
PLPad.Parent        = PLScroll

local playerListOpen = false

local function UpdatePanelPosition()
	PlayerListPanel.Position = UDim2.new(
		Win.Position.X.Scale,
		Win.Position.X.Offset + Win.AbsoluteSize.X + 4,
		Win.Position.Y.Scale,
		Win.Position.Y.Offset
	)
end

local function BuildPlayerList()
	for _, ch in ipairs(PLScroll:GetChildren()) do
		if ch:IsA("TextButton") then ch:Destroy() end
	end

	local plrs = {}
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
			table.insert(plrs, plr)
		end
	end

	PLCount.Text = tostring(#plrs)

	local order = 0
	for _, plr in ipairs(plrs) do
		order += 1
		local row = Instance.new("TextButton")
		row.Size               = UDim2.new(1, 0, 0, 52)
		row.BackgroundTransparency = 1
		row.BorderSizePixel    = 0
		row.Text               = ""
		row.LayoutOrder        = order
		row.ZIndex             = 4
		row.Parent             = PLScroll

		row.MouseEnter:Connect(function()
			row.BackgroundColor3 = C.Accent
			Tween(row, { BackgroundTransparency = 0.85 }, 0.1)
		end)
		row.MouseLeave:Connect(function()
			Tween(row, { BackgroundTransparency = 1 }, 0.1)
		end)

		local div = Instance.new("Frame")
		div.Size             = UDim2.new(1, -24, 0, 1)
		div.Position         = UDim2.new(0, 12, 1, -1)
		div.BackgroundColor3 = C.Border
		div.BorderSizePixel  = 0
		div.ZIndex           = 5
		div.Parent           = row

		local dispLbl = Instance.new("TextLabel")
		dispLbl.Size               = UDim2.new(1, -24, 0, 20)
		dispLbl.Position           = UDim2.new(0, 12, 0, 8)
		dispLbl.BackgroundTransparency = 1
		dispLbl.Text               = "... " .. plr.DisplayName
		dispLbl.TextColor3         = C.Accent
		dispLbl.TextSize           = 13
		dispLbl.Font               = Enum.Font.GothamBold
		dispLbl.TextXAlignment     = Enum.TextXAlignment.Left
		dispLbl.TextTruncate       = Enum.TextTruncate.AtEnd
		dispLbl.ZIndex             = 5
		dispLbl.Parent             = row

		task.spawn(function()
			local hasVoice = false
			pcall(function()
				hasVoice = plr:FindFirstChildWhichIsA("AudioDeviceInput") ~= nil
			end)
			if not hasVoice then
				pcall(function()
					hasVoice = game:GetService("VoiceChatService"):IsVoiceEnabledForUserIdAsync(plr.UserId)
				end)
			end
			if not hasVoice then
				pcall(function()
					hasVoice = plr.Character ~= nil and plr.Character:FindFirstChildWhichIsA("AudioDeviceInput") ~= nil
				end)
			end
			if dispLbl and dispLbl.Parent then
				dispLbl.Text = (hasVoice and "🔊 " or "🔇 ") .. plr.DisplayName
			end
		end)

		local userLbl = Instance.new("TextLabel")
		userLbl.Size               = UDim2.new(1, -24, 0, 16)
		userLbl.Position           = UDim2.new(0, 12, 0, 28)
		userLbl.BackgroundTransparency = 1
		userLbl.Text               = "@" .. plr.Name
		userLbl.TextColor3         = C.Muted
		userLbl.TextSize           = 11
		userLbl.Font               = Enum.Font.Code
		userLbl.TextXAlignment     = Enum.TextXAlignment.Left
		userLbl.TextTruncate       = Enum.TextTruncate.AtEnd
		userLbl.ZIndex             = 5
		userLbl.Parent             = row

		local capturedName = plr.Name
		row.MouseButton1Click:Connect(function()
			local current = InputBox.Text
			if current ~= "" and not current:match("%s$") then
				current = current .. " "
			end
			task.delay(0.05, function()
				InputBox.ClearTextOnFocus = false
				InputBox.Text = current .. capturedName
				InputBox:CaptureFocus()
				InputBox.CursorPosition = #InputBox.Text + 1
			end)
		end)
	end
end

-- // ── Auto-resume helpers ───────────────────────────────────────────
local function SaveResumeCommand(cmd)
	pcall(function()
		local data = game.PlaceId .. "|" .. cmd
		writefile(RESUME_FILE, data)
	end)
end

local function ClearResumeCommand()
	pcall(function() writefile(RESUME_FILE, "") end)
end

local function LoadResumeCommand()
	local success, content = pcall(function() return readfile(RESUME_FILE) end)
	if not success or not content or content == "" then return nil end
	content = content:match("^%s*(.-)%s*$")
	local savedPlaceId, cmd = content:match("^(%d+)|(.+)$")
	if not savedPlaceId or not cmd then return nil end
	if tostring(game.PlaceId) ~= savedPlaceId then return nil end
	return cmd
end

-- // ── Core terminal engine ──────────────────────────────────────────
local Commands    = {}
local history     = {}
local histIdx     = 0
local lineOrder   = 0

local function PrintLine(text, color)
	lineOrder += 1
	local row = Instance.new("Frame")
	row.Size               = UDim2.new(1, 0, 0, 0)
	row.AutomaticSize      = Enum.AutomaticSize.Y
	row.BackgroundTransparency = 1
	row.LayoutOrder        = lineOrder
	row.ZIndex             = 3
	row.Parent             = Output

	local lbl = Instance.new("TextLabel")
	lbl.Size               = UDim2.new(1, 0, 0, 0)
	lbl.AutomaticSize      = Enum.AutomaticSize.Y
	lbl.BackgroundTransparency = 1
	lbl.Text               = text or ""
	lbl.TextColor3         = color or C.Text
	lbl.TextSize           = 13
	lbl.Font               = Enum.Font.Code
	lbl.TextXAlignment     = Enum.TextXAlignment.Left
	lbl.TextWrapped        = true
	lbl.ZIndex             = 4
	lbl.Parent             = row

	task.defer(function()
		Output.CanvasPosition = Vector2.new(0, math.huge)
	end)
end

local function PrintBlank()    PrintLine("") end
local function PrintDiv()      PrintLine("────────────────────────────────────────────────────────", C.Muted) end
local function PrintOk(msg)    PrintLine("  [  OK  ]  " .. msg, C.Green) end
local function PrintErr(msg)   PrintLine("  [ ERR  ]  " .. msg, C.Red) end
local function PrintWarn(msg)  PrintLine("  [ WARN ]  " .. msg, C.Yellow) end
local function PrintInfo(msg)  PrintLine("  [ INFO ]  " .. msg, C.Dim) end

local function RegisterCommand(name, desc, fn)
	Commands[name:lower()] = { desc = desc or "", func = fn }
end

local function Execute(raw)
	if not raw or raw:match("^%s*$") then return end

	PrintLine(LocalPlayer.Name .. "@poseidon " .. raw, C.Dim)

	table.insert(history, 1, raw)
	if #history > 200 then table.remove(history) end
	histIdx = 0

	local parts = {}
	for w in raw:gmatch("%S+") do table.insert(parts, w) end
	local cmd  = parts[1] and parts[1]:lower() or ""
	local args = {}
	for i = 2, #parts do table.insert(args, parts[i]) end

	local loopCommands = { autofarm = true, drink = true, attack = true, killall = true, aggro = true, speed = true }
	if loopCommands[cmd] then
		SaveResumeCommand(raw)
	end

	if cmd == "clear" or cmd == "cls" then
		for _, ch in ipairs(Output:GetChildren()) do
			if ch:IsA("Frame") then ch:Destroy() end
		end
		lineOrder = 0
		return
	end

	if cmd == "playerlist" or cmd == "pl" then
		playerListOpen = not playerListOpen
		UpdatePanelPosition()
		PlayerListPanel.Visible = playerListOpen
		if playerListOpen then
			BuildPlayerList()
			PrintOk("Player list opened. Click a name to paste their username.")
			task.delay(0, function()
				while playerListOpen do
					task.wait(3)
					if playerListOpen then BuildPlayerList() end
				end
			end)
		else
			PrintOk("Player list closed.")
		end
		return
	end

	if cmd == "help" then
		PrintBlank()
		PrintLine("  Poseidon Terminal  —  command reference", C.Accent)
		PrintBlank()
		PrintLine("  clear / cls          Clear the terminal", C.Text)
		PrintLine("  playerlist / pl      Toggle player list panel", C.Text)
		PrintLine("  help                 Show this message", C.Text)
		PrintLine("  echo <text>          Print text to output", C.Text)
		PrintLine("  exit                 Close the terminal", C.Text)
		PrintLine("  activate <key>       Activate a Whitelist key", C.Text)
		PrintLine("  status                Show Whitelist status", C.Text)
		PrintLine("  autoresume on/off     Toggle automatic resume on rejoin", C.Text)
		PrintLine("  discordsplash on/off  Toggle Discord splash on startup", C.Text)
		local any = false
		for name, data in pairs(Commands) do
			if not any then
				PrintBlank()
				PrintLine("  Loaded commands:", C.Accent)
				any = true
			end
			PrintLine(string.format("  %-16s %s", name, data.desc), C.Text)
		end
		if not any then
			PrintBlank()
			PrintLine("  No additional commands loaded.", C.Dim)
		end
		PrintBlank()
		return
	end

	if cmd == "echo" then
		PrintLine("  " .. table.concat(args, " "), C.Text)
		return
	end

	if cmd == "exit" then
		PrintOk("Closing terminal...")
		ShutdownTerminal()
		task.delay(0.4, function()
			Tween(Win, { Size = UDim2.new(0, WIN_W, 0, 0) }, 0.22, Enum.EasingStyle.Quint, Enum.EasingDirection.In)
			task.delay(0.25, function()
				Gui:Destroy()
			end)
		end)
		return
	end

	if cmd == "activate" then
		if #args == 0 then
			PrintErr("Usage: activate <your-key>")
			PrintInfo("Keys are account-locked to your username.")
			return
		end
		local inputKey = args[1]
		if not WHITELIST[inputKey] then
			PrintErr("Invalid key. This key does not exist.")
			PrintInfo("Contact the script owner if you believe this is a mistake.")
			return
		end
		if not ValidateKey(inputKey) then
    PrintErr("This key is not registered to your account (" .. LocalPlayer.Name .. ").")
    PrintInfo("Keys are account-locked and cannot be shared or transferred.")
    return
end
		Unlocked = true
		SaveKey(inputKey)
		PrintOk("Key accepted! paid commands are now unlocked for " .. LocalPlayer.Name .. ".")
		PrintInfo("Your key has been saved and will activate automatically next session.")
		return
	end

	if cmd == "status" then
		PrintBlank()
		PrintLine("  Whitelist Status", C.Accent)
		PrintDiv()
		if Unlocked then
			PrintOk("UNLOCKED  —  Blood Zone commands are active for " .. LocalPlayer.Name)
			local saved = LoadSavedKey()
			if saved then
				local masked = saved:gsub("(%w+%-?%w+%-?)(%w+)(%-?%w+%-?%w*)", function(a, b, c)
					return a .. string.rep("*", #b) .. c
				end)
				PrintInfo("Active key: " .. masked)
			end
		else
			PrintWarn("LOCKED  —  these commands require a whitelist key.")
			PrintInfo("Use:  activate <your-key>  to unlock.")
		end
		PrintBlank()
		return
	end

	if cmd == "autoresume" then
		local mode = args[1] and args[1]:lower()

		if mode ~= "on" and mode ~= "off" then
			PrintInfo("Auto-resume is currently " .. (AutoResumeEnabled and "ON" or "OFF"))
			PrintErr("Usage: autoresume on/off")
			return
		end

		AutoResumeEnabled = (mode == "on")
		SaveToggle(AUTORESUME_FILE, AutoResumeEnabled)

		if AutoResumeEnabled then
			PrintOk("Auto-resume enabled. Saved commands will run automatically on rejoin.")
		else
			PrintOk("Auto-resume disabled.")
		end
		return
	end

	if cmd == "discordsplash" then
		local mode = args[1] and args[1]:lower()

		if mode ~= "on" and mode ~= "off" then
			PrintInfo("Discord splash is currently " .. (DiscordSplashEnabled and "ON" or "OFF"))
			PrintErr("Usage: discordsplash on/off")
			return
		end

		DiscordSplashEnabled = (mode == "on")
		SaveToggle(DISCORD_SPLASH_FILE, DiscordSplashEnabled)

		if DiscordSplashEnabled then
			PrintOk("Discord splash enabled.")
		else
			PrintOk("Discord splash disabled. The terminal will open directly.")
		end
		PrintInfo("Re-execute the script to apply the startup change.")
		return
	end

	if Commands[cmd] then
		local ok2, err2 = pcall(Commands[cmd].func, args, PrintLine, PrintOk, PrintErr, PrintWarn, PrintInfo)
		if not ok2 then PrintErr(tostring(err2)) end
		return
	end

	PrintErr("command not found: '" .. cmd .. "'  —  type 'help' to list commands")
end

-- // ── Input handling ───────────────────────────────────────────────
InputBox.FocusLost:Connect(function(enterPressed)
	if enterPressed then
		local t = InputBox.Text
		InputBox.Text = ""
		Execute(t)
	end
end)

InputBox.Focused:Connect(function()
	InputBox.ClearTextOnFocus = false
end)

local function FocusInput()
	if InputBox and InputBox.Parent and Win and Win.Visible then
		task.defer(function()
			if InputBox and InputBox.Parent and Win and Win.Visible then
				InputBox:CaptureFocus()
				InputBox.CursorPosition = #InputBox.Text + 1
			end
		end)
	end
end

TBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		FocusInput()
	end
end)

Output.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		FocusInput()
	end
end)

InputBar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		FocusInput()
	end
end)

PromptLbl.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		FocusInput()
	end
end)

local tabCandidates = {}
local tabIndex      = 0
local tabPrefix     = ""

local function ResetTab()
	tabCandidates = {}
	tabIndex      = 0
	tabPrefix     = ""
end

local function GetAllCommandNames()
	local names = {
		"help", "clear", "cls", "echo", "exit",
		"playerlist", "pl",
		"key", "status",
		"autoresume", "discordsplash",
		"games", "game",
	}
	for name in pairs(Commands) do
		table.insert(names, name)
	end
	table.sort(names)
	return names
end

UserInputService.InputBegan:Connect(function(input, gpe)
	if gpe or not InputBox:IsFocused() then return end

	if input.KeyCode == Enum.KeyCode.Up then
		histIdx = math.min(histIdx + 1, #history)
		InputBox.Text = history[histIdx] or ""
		InputBox.CursorPosition = #InputBox.Text + 1
		ResetTab()

	elseif input.KeyCode == Enum.KeyCode.Down then
		histIdx = math.max(histIdx - 1, 0)
		InputBox.Text = history[histIdx] or ""
		InputBox.CursorPosition = #InputBox.Text + 1
		ResetTab()

	elseif input.KeyCode == Enum.KeyCode.Tab then
		local text  = InputBox.Text
		local parts = {}
		for w in text:gmatch("%S+") do table.insert(parts, w) end

		if #parts > 1 or (text:match("%s$") and #parts >= 1) then
			ResetTab()
			return
		end

		local partial = (parts[1] or ""):lower()

		if tabPrefix ~= partial or #tabCandidates == 0 then
			tabPrefix     = partial
			tabIndex      = 0
			tabCandidates = {}
			for _, name in ipairs(GetAllCommandNames()) do
				if name:sub(1, #partial) == partial then
					table.insert(tabCandidates, name)
				end
			end
		end

		if #tabCandidates == 0 then return end

		tabIndex = (tabIndex % #tabCandidates) + 1
		InputBox.Text = tabCandidates[tabIndex]
		InputBox.CursorPosition = #InputBox.Text + 1

		if #tabCandidates > 1 then
			local hint = {}
			for i, name in ipairs(tabCandidates) do
				table.insert(hint, i == tabIndex and "["..name.."]" or name)
			end
			PrintLine("  tab  →  " .. table.concat(hint, "  ·  "), C.Muted)
		end

	else
		ResetTab()
	end
end)

-- // ── Boot sequence ────────────────────────────────────────────────
Boot = function()
	local function dp(t, text, color)
		task.delay(t, function() PrintLine(text, color) end)
	end

	dp(0.05, "  Terminal  v1.1.0             " .. os.date("%Y-%m-%d"), C.Dim)
	dp(0.10, "  User  :  " .. LocalPlayer.Name, C.Dim)
	dp(0.15, "  Type 'help' for commands.", C.Muted)
	dp(0.20, "", C.Text)
	dp(0.25, "", C.Muted)
	dp(0.40, "", C.Text)
	dp(0.50, "  [  OK  ]  Awakening the Abyss", C.Green)
	dp(0.70, "  [  OK  ]  Tracking ocean currents...", C.Green)
	dp(0.90, "  [  OK  ]  Session ready", C.Green)
	dp(1.05, "", C.Text)
	dp(1.10, "", C.Muted)
	dp(1.15, "", C.Text)

	task.delay(1.20, function()
		if TryAutoUnlock() then
			PrintOk("Whitelist key auto activated for " .. LocalPlayer.Name .. ".")
		end
	end)

	task.delay(1.25, function() InputBox:CaptureFocus() end)
end

-- // Open animation triggered from CloseSplash
Win.Visible = false
Win.Size = UDim2.new(0, WIN_W, 0, 0)
TerminalGui = Gui

-- // ── Game Registry ─────────────────────────────────────────────────
local GameRegistry = {}

local function RegisterGame(name, aliases, commands)
	local entry = { name = name, commands = commands }
	GameRegistry[name:lower()] = entry
	if aliases then
		for _, alias in ipairs(aliases) do
			GameRegistry[alias:lower()] = entry
		end
	end
end

-- // ── Creatures of Sonaria ──────────────────────────────────────────
CoS = {
	DrinkLoop         = nil,
	AttackClosestLoop = nil,
	AttackSpeed       = 1.5,
	FoodLoop          = nil,
	LakeDragLoop      = nil,
	AutoFarmLoop      = nil,
	KillAllLoop       = nil,
	AggroLoop         = nil,
	Highlight         = nil,
	CamPart           = nil,
	ViewLoop          = nil,
	AutoSpawnLoop     = false,
}

ShutdownTerminal = function()
	ScriptAlive = false

	if Env.PoseidonShutdownTerminal == ShutdownTerminal then
		Env.PoseidonShutdownTerminal = nil
	end

	if CoS then
		CoS.DrinkLoop = nil
		CoS.AttackClosestLoop = nil
		CoS.FoodLoop = nil
		CoS.LakeDragLoop = nil
		CoS.AutoFarmLoop = nil
		CoS.KillAllLoop = nil
		CoS.AggroLoop = nil
		CoS.ViewLoop = nil
		CoS.AutoSpawnLoop = false

		if CoS.Highlight then
			CoS.Highlight:Destroy()
			CoS.Highlight = nil
		end

		if CoS.CamPart then
			CoS.CamPart:Destroy()
			CoS.CamPart = nil
		end
	end

	if BZ then
		BZ.AutoReloadLoop = nil
		BZ.GunLoop = nil
		BZ.MeleeLoop = nil
	end

	playerListOpen = false
	if PlayerListPanel then
		PlayerListPanel.Visible = false
	end

	if CoS_SeeSpecOpen and CoS_CloseSeeSpec then
		CoS_CloseSeeSpec()
	end

	if CoS_KOActive and CleanupKO then
		CleanupKO()
	end

	if _G.PoseidonFlyConn then
		_G.PoseidonFlyConn:Disconnect()
		_G.PoseidonFlyConn = nil
	end

	local char = LocalPlayer.Character
	if char then
		local hum = char:FindFirstChildOfClass("Humanoid")
		local root = char:FindFirstChild("HumanoidRootPart")
		if hum then
			hum.PlatformStand = false
		end
		if root then
			root.AssemblyLinearVelocity = Vector3.zero
		end
	end

	pcall(function()
		workspace.CurrentCamera.CameraType = Enum.CameraType.Custom
	end)
end

Env.PoseidonShutdownTerminal = ShutdownTerminal

task.spawn(function()
	local VIM = game:GetService("VirtualInputManager")
	local AUTO_SPAWN_CLICK_X = 820
	local AUTO_SPAWN_CLICK_Y = 608

	while ScriptAlive do
		if CoS and CoS.AutoSpawnLoop then
			local chars = workspace:FindFirstChild("Characters")
			local myFolder = chars and chars:FindFirstChild(LocalPlayer.Name)

			if not myFolder then
				local spamTime = 0
				while ScriptAlive and CoS and CoS.AutoSpawnLoop and not myFolder and spamTime < 3 do
					pcall(function()
						VIM:SendMouseButtonEvent(AUTO_SPAWN_CLICK_X, AUTO_SPAWN_CLICK_Y, 0, true, game, 0)
						task.wait(0.05)
						VIM:SendMouseButtonEvent(AUTO_SPAWN_CLICK_X, AUTO_SPAWN_CLICK_Y, 0, false, game, 0)
					end)
					task.wait(0.1)
					spamTime += 0.15
					chars = workspace:FindFirstChild("Characters")
					myFolder = chars and chars:FindFirstChild(LocalPlayer.Name)
				end
				task.wait(2)
			else
				task.wait(1)
			end
		else
			task.wait(0.5)
		end
	end
end)

RegisterGame("Creatures of Sonaria", {"cos", "sonaria"}, {
	{ cmd = "attack",       desc = "Attack a player. Usage: attack closest / attack <name> / attack all if you buy a key", section = "COMBAT" },
	{ cmd = "attackspeed",  desc = "Set attack fire rate. Usage: attackspeed <0.1 - 1.5>", section = "COMBAT" },
	{ cmd = "aggro",        desc = "Automatically gain the aggression ailment. Usage: aggro", section = "COMBAT" },
	{ cmd = "killall",      desc = "Kill all players then kill yourself. Usage: killall", section = "COMBAT", paid = true },
	
	{ cmd = "seespec",      desc = "View any surrounding creatures stats. Usage: seespec", section = "QOL", paid = true },
	{ cmd = "keenobserver", desc = "Toggle player ailment observer. Usage: keenobserver", section = "QOL" },
	{ cmd = "spectate",     desc = "Spectate the player being attacked. Usage: spectate", section = "QOL" },
	
	{ cmd = "autofarm",     desc = "Auto farm shooms or shrines. Usage: autofarm shooms / autofarm shrine <name>", section = "UTILITY" },
	{ cmd = "trinkets",     desc = "Collect all spawned trinkets. Usage: trinkets", section = "UTILITY", paid = true },
	{ cmd = "drink",        desc = "Auto drink from nearest lake. Usage: drink", section = "UTILITY" },
	{ cmd = "speed",        desc = "Toggle swim state. Usage: speed", section = "UTILITY" },
	{ cmd = "food",         desc = "Collect carcasses. Usage: food bring / food eat", section = "UTILITY" },
	{ cmd = "materials",    desc = "Break all vegetation. Usage: materials all", section = "UTILITY" },
	{ cmd = "tpto",         desc = "Teleport to a player. Usage: tpto <name>", section = "UTILITY" },
	{ cmd = "autospawn",    desc = "Toggle auto spawner. Usage: autospawn", section = "UTILITY" },
	
	{ cmd = "burrow",       desc = "Create teleportation burrows. Usage: burrow (to create) / burrow portal (to enter). Hold E near marker. Max 4 burrows", section = "UTILITY", paid = true },
	{ cmd = "gacha",        desc = "Auto open gacha roll. Usage: gacha <Carnivores|Herbivores|Omnivores|SkyGacha|SeaGacha|SemiAquatic>", section = "UTILITY" },
	{ cmd = "story",        desc = "View your life path on death. Automatically tracks your journey. Usage: story", section = "QOL" },
})

RegisterCommand("autospawn", "Toggle auto spawner. Usage: autospawn", function(args, print, ok, err, warn, info)
	CoS.AutoSpawnLoop = not CoS.AutoSpawnLoop
	if CoS.AutoSpawnLoop then
		ok("Auto spawner enabled.")
	else
		ok("Auto spawner disabled.")
	end
end)

RegisterCommand("killall", "Kill all players using CharactersDamageRemote. Usage: killall", function(args, print, ok, err, warn, info)
	if not RequireAccess(print, err, info) then return end
	if CoS.KillAllLoop then
		CoS.KillAllLoop = nil
		ok("Killall stopped.")
		return
	end

	ok("Killall started.")
	CoS.KillAllLoop = true

	spawn(function()
		local Remotes = game:GetService("ReplicatedStorage"):WaitForChild("Remotes")

		local function getMyHealth()
			local charFolder = workspace:FindFirstChild("Characters")
			if not charFolder then return nil end
			local myFolder = charFolder:FindFirstChild(LocalPlayer.Name)
			if not myFolder then return nil end
			local data = myFolder:FindFirstChild("Data")
			if not data then return nil end
			return data:GetAttribute("h")
		end

		local function fireDamageRemote()
			pcall(function()
				local targets = {}
				for _, plr in ipairs(Players:GetPlayers()) do
					if plr ~= LocalPlayer and plr.Character then
						table.insert(targets, plr.Character)
					end
				end
				if #targets > 0 then
					Remotes:WaitForChild("CharactersDamageRemote"):FireServer(targets)
				end
			end)
		end

		info("Waiting 7 seconds before firing...")
		local waited = 0
		while CoS.KillAllLoop and waited < 7 do
			task.wait(1)
			waited += 1
		end

		task.delay(10, function()
			if CoS.KillAllLoop then
				spawn(function()
					local toggle = false
					while CoS.KillAllLoop do
						local charFolder = workspace:FindFirstChild("Characters")
						local myFolder = charFolder and charFolder:FindFirstChild(LocalPlayer.Name)

						if not charFolder or not myFolder then
							task.wait(0.25)
							continue
						end

						local health = getMyHealth()
						if health ~= nil and health <= 0 then
							CoS.KillAllLoop = nil
							break
						end

						pcall(function()
							if toggle then
								Remotes:WaitForChild("OxygenRemote"):FireServer()
							else
								Remotes:WaitForChild("DrownRemote"):FireServer()
							end
							toggle = not toggle
						end)

						task.wait(0.05)
					end
				end)
			end
		end)

		while CoS.KillAllLoop do
			local charFolder = workspace:FindFirstChild("Characters")
			local myFolder = charFolder and charFolder:FindFirstChild(LocalPlayer.Name)
			if not charFolder or not myFolder then
				info("Not in Characters folder, pausing...")
				repeat
					task.wait(1)
					charFolder = workspace:FindFirstChild("Characters")
					myFolder = charFolder and charFolder:FindFirstChild(LocalPlayer.Name)
				until (charFolder and myFolder) or not CoS.KillAllLoop
				if not CoS.KillAllLoop then break end
				info("Back in Characters folder, resuming...")
			end

			local health = getMyHealth()
			if health ~= nil and health <= 0 then
				ok("Health reached 0. Killall stopped.")
				CoS.KillAllLoop = nil
				break
			end

			for i = 1, 20 do
				if not CoS.KillAllLoop then break end
				charFolder = workspace:FindFirstChild("Characters")
				myFolder = charFolder and charFolder:FindFirstChild(LocalPlayer.Name)
				if not charFolder or not myFolder then break end
				local h = getMyHealth()
				if h ~= nil and h <= 0 then
					ok("Health reached 0. Killall stopped.")
					CoS.KillAllLoop = nil
					break
				end
				fireDamageRemote()
				task.wait(0.05)
			end

			if not CoS.KillAllLoop then break end

			info("Burst done, waiting 8 seconds...")
			waited = 0
			while CoS.KillAllLoop and waited < 8 do
				task.wait(0.05)
				waited += 0.05
				charFolder = workspace:FindFirstChild("Characters")
				myFolder = charFolder and charFolder:FindFirstChild(LocalPlayer.Name)
				if not charFolder or not myFolder then break end
				local h = getMyHealth()
				if h ~= nil and h <= 0 then
					ok("Health reached 0. Killall stopped.")
					CoS.KillAllLoop = nil
					break
				end
				fireDamageRemote()
			end
		end
	end)
end)

local RS = game:GetService("ReplicatedStorage")
local KOFolder = RS:FindFirstChild("PoseidonKO") or Instance.new("Folder")
KOFolder.Name = "PoseidonKO"
KOFolder.Parent = RS

local function BuildKOTemplate()
	local existing = KOFolder:FindFirstChild("TemplateKeenObserverUI")
	if existing then existing:Destroy() end

	local BB = Instance.new("BillboardGui")
	BB.Name = "TemplateKeenObserverUI"
	BB.Size = UDim2.new(0, 160, 0, 20)
	BB.StudsOffset = Vector3.new(0, 3, 0)
	BB.AlwaysOnTop = true
	BB.ResetOnSpawn = false
	BB.MaxDistance = 100
	BB.Parent = KOFolder

	local Container = Instance.new("Frame")
	Container.Name = "Container"
	Container.Size = UDim2.new(1, 0, 0, 0)
	Container.AutomaticSize = Enum.AutomaticSize.Y
	Container.BackgroundColor3 = Color3.fromRGB(6, 9, 14)
	Container.BorderSizePixel = 0
	Container.Parent = BB

	local ContCorner = Instance.new("UICorner")
	ContCorner.CornerRadius = UDim.new(0, 6)
	ContCorner.Parent = Container

	local ContStroke = Instance.new("UIStroke")
	ContStroke.Thickness = 1
	ContStroke.Color = Color3.fromRGB(20, 60, 60)
	ContStroke.Parent = Container

	local ContLayout = Instance.new("UIListLayout")
	ContLayout.SortOrder = Enum.SortOrder.LayoutOrder
	ContLayout.Padding = UDim.new(0, 1)
	ContLayout.Parent = Container

	local ContPad = Instance.new("UIPadding")
	ContPad.PaddingTop = UDim.new(0, 4)
	ContPad.PaddingBottom = UDim.new(0, 4)
	ContPad.PaddingLeft = UDim.new(0, 6)
	ContPad.PaddingRight = UDim.new(0, 6)
	ContPad.Parent = Container

	local AccentBar = Instance.new("Frame")
	AccentBar.Name = "AccentBar"
	AccentBar.Size = UDim2.new(1, 0, 0, 2)
	AccentBar.BackgroundColor3 = Color3.fromRGB(0, 210, 180)
	AccentBar.BorderSizePixel = 0
	AccentBar.LayoutOrder = 0
	AccentBar.Parent = Container

	local AccentGrad = Instance.new("UIGradient")
	AccentGrad.Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 120, 105)),
		ColorSequenceKeypoint.new(0.5, Color3.fromRGB(0, 210, 180)),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 120, 105)),
	})
	AccentGrad.Parent = AccentBar

	local NameRow = Instance.new("Frame")
	NameRow.Name = "Health"
	NameRow.Size = UDim2.new(1, 0, 0, 16)
	NameRow.BackgroundTransparency = 1
	NameRow.LayoutOrder = 1
	NameRow.Parent = Container

	local MoverLabel = Instance.new("TextLabel")
	MoverLabel.Name = "MoverLabel"
	MoverLabel.Size = UDim2.new(1, 0, 1, 0)
	MoverLabel.BackgroundTransparency = 1
	MoverLabel.TextColor3 = Color3.fromRGB(0, 210, 180)
	MoverLabel.TextSize = 10
	MoverLabel.Font = Enum.Font.GothamBold
	MoverLabel.Text = "Player"
	MoverLabel.TextXAlignment = Enum.TextXAlignment.Left
	MoverLabel.Parent = NameRow

	local HealthRow = Instance.new("Frame")
	HealthRow.Name = "HealthRow"
	HealthRow.Size = UDim2.new(1, 0, 0, 8)
	HealthRow.BackgroundColor3 = Color3.fromRGB(20, 30, 25)
	HealthRow.BorderSizePixel = 0
	HealthRow.LayoutOrder = 2
	HealthRow.Parent = Container

	local HealthBarCorner = Instance.new("UICorner")
	HealthBarCorner.CornerRadius = UDim.new(0, 3)
	HealthBarCorner.Parent = HealthRow

	local HealthBar = Instance.new("Frame")
	HealthBar.Name = "HealthBar"
	HealthBar.Size = UDim2.new(1, 0, 1, 0)
	HealthBar.BackgroundColor3 = Color3.fromRGB(50, 220, 150)
	HealthBar.BorderSizePixel = 0
	HealthBar.Parent = HealthRow

	local HealthBarCorner2 = Instance.new("UICorner")
	HealthBarCorner2.CornerRadius = UDim.new(0, 3)
	HealthBarCorner2.Parent = HealthBar

	local Div = Instance.new("Frame")
	Div.Name = "Divider"
	Div.Size = UDim2.new(1, 0, 0, 1)
	Div.BackgroundColor3 = Color3.fromRGB(20, 60, 60)
	Div.BorderSizePixel = 0
	Div.LayoutOrder = 3
	Div.Parent = Container

	local Ailments = Instance.new("Frame")
	Ailments.Name = "Ailments"
	Ailments.Size = UDim2.new(1, 0, 0, 0)
	Ailments.AutomaticSize = Enum.AutomaticSize.Y
	Ailments.BackgroundTransparency = 1
	Ailments.LayoutOrder = 4
	Ailments.Parent = Container

	local AilLayout = Instance.new("UIListLayout")
	AilLayout.SortOrder = Enum.SortOrder.LayoutOrder
	AilLayout.Padding = UDim.new(0, 1)
	AilLayout.Parent = Ailments

	local DefaultBtn = Instance.new("ImageButton")
	DefaultBtn.Name = "Default"
	DefaultBtn.Size = UDim2.new(1, 0, 0, 13)
	DefaultBtn.BackgroundColor3 = Color3.fromRGB(10, 14, 20)
	DefaultBtn.BorderSizePixel = 0
	DefaultBtn.AutoButtonColor = false
	DefaultBtn.Parent = Ailments

	local BtnCorner = Instance.new("UICorner")
	BtnCorner.CornerRadius = UDim.new(0, 3)
	BtnCorner.Parent = DefaultBtn

	local BtnStroke = Instance.new("UIStroke")
	BtnStroke.Thickness = 1
	BtnStroke.Color = Color3.fromRGB(20, 60, 60)
	BtnStroke.Parent = DefaultBtn

	local BtnLabel = Instance.new("TextLabel")
	BtnLabel.Name = "AilmentLabel"
	BtnLabel.Size = UDim2.new(1, 0, 1, 0)
	BtnLabel.BackgroundTransparency = 1
	BtnLabel.TextColor3 = Color3.fromRGB(70, 150, 140)
	BtnLabel.TextSize = 9
	BtnLabel.Font = Enum.Font.Code
	BtnLabel.Text = "Default"
	BtnLabel.TextXAlignment = Enum.TextXAlignment.Left
	BtnLabel.Parent = DefaultBtn

	return BB
end

BuildKOTemplate()

local CoS_KOActive = false
local CoS_KOConnections = {}
local KOHealthConnections = {}

local function CleanupKO()
	CoS_KOActive = false
	for _, conn in ipairs(CoS_KOConnections) do
		pcall(function() conn:Disconnect() end)
	end
	CoS_KOConnections = {}
	KOHealthConnections = {}

	local WorkspaceGui = LocalPlayer.PlayerGui:FindFirstChild("WorkspaceGui")
	if WorkspaceGui then
		for _, gui in ipairs(WorkspaceGui:GetChildren()) do
			if gui.Name:sub(-#"KeenObserverUI") == "KeenObserverUI" then
				gui:Destroy()
			end
		end
	end
end

local function SpawnKOForPlayer(plr, WorkspaceGui)
	pcall(function()
		if not plr.Character or not plr.Character:FindFirstChild("HumanoidRootPart") then return end

		local guiName = plr.Name .. "KeenObserverUI"
		local existing = WorkspaceGui:FindFirstChild(guiName)
		if existing then existing:Destroy() end

		if KOHealthConnections[plr.Name] then
			pcall(function() KOHealthConnections[plr.Name]:Disconnect() end)
			KOHealthConnections[plr.Name] = nil
		end

		local template = KOFolder:FindFirstChild("TemplateKeenObserverUI")
		if not template then return end

		local clone = template:Clone()
		clone.Name = guiName
		clone.Adornee = plr.Character:FindFirstChild("HumanoidRootPart")
		clone.MaxDistance = 100
		clone.Size = UDim2.new(0, 160, 0, 200)
		clone.Parent = WorkspaceGui

		local moverLabel = clone.Container.Health:FindFirstChild("MoverLabel")
		if moverLabel then
			moverLabel.Text = plr.DisplayName .. "  @" .. plr.Name
		end

		local healthBar = clone.Container.HealthRow:FindFirstChild("HealthBar")

		local WsChars = workspace:FindFirstChild("Characters")
		local charFolder = WsChars and WsChars:FindFirstChild(plr.Name)
		local dataFolder = charFolder and charFolder:FindFirstChild("Data")
		local ailFolder  = charFolder and charFolder:FindFirstChild("Ailments")

		local maxH = 10000
		local function UpdateHealth()
			if not healthBar or not healthBar.Parent then return end
			if dataFolder then
				local h = dataFolder:GetAttribute("h")
				if h then
					local pct = math.clamp(h / maxH, 0, 1)
					healthBar.Size = UDim2.new(pct, 0, 1, 0)
					local g = math.floor(220 * pct)
					local r = math.floor(255 * (1 - pct))
					healthBar.BackgroundColor3 = Color3.fromRGB(r, g + 50, 50)
				end
			end
		end

		UpdateHealth()

		if dataFolder then
			local conn = dataFolder.AttributeChanged:Connect(function(attr)
				if attr == "h" then task.defer(UpdateHealth) end
			end)
			KOHealthConnections[plr.Name] = conn
			table.insert(CoS_KOConnections, conn)
		end

		local AilmentsFrame = clone.Container:FindFirstChild("Ailments")
		if AilmentsFrame then
			for _, ch in ipairs(AilmentsFrame:GetChildren()) do
				if ch:IsA("ImageButton") then ch:Destroy() end
			end

			if ailFolder then
				local order = 0
				for attrName, attrVal in pairs(ailFolder:GetAttributes()) do
					if attrVal ~= nil then
						order += 1
						local DefaultBtn = KOFolder.TemplateKeenObserverUI.Container.Ailments:FindFirstChild("Default")
						if not DefaultBtn then continue end
						local btn = DefaultBtn:Clone()
						btn.Name = attrName
						btn.LayoutOrder = order
						local lbl = btn:FindFirstChild("AilmentLabel")
						if lbl then lbl.Text = attrName end
						btn.Parent = AilmentsFrame
					end
				end
			end
		end
	end)
end

RegisterCommand("keenobserver", "Toggle player ailment observer. Usage: keenobserver", function(args, print, ok, err, warn, info)
	if CoS_KOActive then
		CleanupKO()
		ok("Keen Observer stopped.")
		return
	end

	local WorkspaceGui = LocalPlayer.PlayerGui:FindFirstChild("WorkspaceGui")
	if not WorkspaceGui then
		err("WorkspaceGui not found in PlayerGui.")
		return
	end

	CoS_KOActive = true
	ok("Keen Observer started.")

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then SpawnKOForPlayer(plr, WorkspaceGui) end
	end

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local conn = plr.CharacterAdded:Connect(function()
				task.wait(1)
				if CoS_KOActive then SpawnKOForPlayer(plr, WorkspaceGui) end
			end)
			table.insert(CoS_KOConnections, conn)
		end
	end

	local addConn = Players.PlayerAdded:Connect(function(plr)
		task.wait(2)
		if CoS_KOActive then
			local conn = plr.CharacterAdded:Connect(function()
				task.wait(1)
				if CoS_KOActive then SpawnKOForPlayer(plr, WorkspaceGui) end
			end)
			table.insert(CoS_KOConnections, conn)
			SpawnKOForPlayer(plr, WorkspaceGui)
		end
	end)
	table.insert(CoS_KOConnections, addConn)

	local removeConn = Players.PlayerRemoving:Connect(function(plr)
		local guiName = plr.Name .. "KeenObserverUI"
		local gui = WorkspaceGui:FindFirstChild(guiName)
		if gui then gui:Destroy() end
	end)
	table.insert(CoS_KOConnections, removeConn)

	spawn(function()
		while CoS_KOActive do
			task.wait(3)
			if CoS_KOActive then
				for _, plr in ipairs(Players:GetPlayers()) do
					if plr ~= LocalPlayer then SpawnKOForPlayer(plr, WorkspaceGui) end
				end
			end
		end
	end)
end)

RegisterCommand("speed", "Toggle swim state. Usage: speed", function(args, print, ok, err, warn, info)
	if CoS.LakeDragLoop then
		CoS.LakeDragLoop = nil
		ok("Swim stopped.")
		return
	end
	ok("Swim started.")
	CoS.LakeDragLoop = true
	spawn(function()
		local SwimRemote = game:GetService("ReplicatedStorage"):WaitForChild("Remotes"):WaitForChild("Swim")
		while CoS.LakeDragLoop do
			pcall(function() SwimRemote:FireServer(true) end)
			task.wait(0.05)
		end
		ok("Swim stopped.")
	end)
end)

local CoS_Shrines = {
	hellion = Vector3.new(-1296, 252,   383),
	angelic = Vector3.new( 2143, 189, -1524),
	garra   = Vector3.new( 2334, 260,  1337),
	verdant = Vector3.new(  312, 329,  2243),
	boreal  = Vector3.new(-2259, 384, -1061),
	eigion  = Vector3.new( 1013,-502,   517),
	novus   = Vector3.new( 1132, 860,   821),
	ardor   = Vector3.new(  777, 205, -3425),
}
	if game.PlaceId == COS_PLACE_ID then
RegisterCommand("autofarm", "Auto farm shooms or shrines. Usage: autofarm shooms / autofarm shrine <name>", function(args, print, ok, err, warn, info)
	
	if not CoS then
		err("CoS state table is missing.")
		return
	end

	local mode = args[1] and args[1]:lower()

	if not mode then
		err("Usage: autofarm shooms / autofarm shrine <name>")
		return
	end

	if CoS.AutoFarmLoop then
		CoS.AutoFarmLoop = nil
		ok("Autofarm stopped.")
		return
	end

	if mode == "shooms" then
		ok("Autofarm shooms started.")
		CoS.AutoFarmLoop = true

		task.spawn(function()
			local VIM = game:GetService("VirtualInputManager")
			local TeleportService = game:GetService("TeleportService")
			local Remotes = game:GetService("ReplicatedStorage"):WaitForChild("Remotes")

			while CoS.AutoFarmLoop do
				local ShoomPiles = workspace:WaitForChild("Interactions"):WaitForChild("ShoomPiles")
				local piles = ShoomPiles:GetChildren()

				if #piles == 0 then
					info("No shoom piles found, waiting...")
					task.wait(13)
					continue
				end

				for _, shoom in ipairs(piles) do
					if not CoS.AutoFarmLoop then break end

					local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
					if not root then
						info("Character not found, firing SpawnRemote...")
						pcall(function()
							Remotes:WaitForChild("SpawnRemote"):InvokeServer("Slot1")
						end)
						task.wait(5)
						continue
					end

					local shoomPos
					if shoom:IsA("Model") and shoom.PrimaryPart then
						shoomPos = shoom.PrimaryPart.Position
					elseif shoom:IsA("BasePart") then
						shoomPos = shoom.Position
					end

					if shoomPos then
						root.CFrame = CFrame.new(shoomPos + Vector3.new(0, 100, 0))
						task.wait(0.6)
						root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
						if root then
							root.CFrame = CFrame.new(shoomPos + Vector3.new(0, 3, 0))
						end
					end

					info("Collecting: " .. shoom.Name)

					local timer = 0
					while timer < 0.8 do
						if not CoS.AutoFarmLoop then break end
						VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
						task.wait(0.05)
						VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
						task.wait(0.05)
						timer += 0.1
					end
				end

				if not CoS.AutoFarmLoop then break end

				info("All shooms collected, switching to a new server...")
				SaveResumeCommand("autofarm shooms")
				CoS.AutoFarmLoop = nil

				task.wait(1)
				task.spawn(function()
					local success, servers = pcall(function()
						return game:GetService("HttpService"):JSONDecode(
							game:GetService("HttpService"):GetAsync(
								"https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&limit=100"
							)
						)
					end)
					if success and servers and servers.data then
						local current = game.JobId
						local candidates = {}
						for _, s in ipairs(servers.data) do
							if s.id ~= current and s.playing and s.playing > 0 then
								table.insert(candidates, s.id)
							end
						end
						if #candidates > 0 then
							local picked = candidates[math.random(1, #candidates)]
							TeleportService:TeleportToPlaceInstance(game.PlaceId, picked, LocalPlayer)
						else
							TeleportService:Teleport(game.PlaceId, LocalPlayer)
						end
					else
						TeleportService:Teleport(game.PlaceId, LocalPlayer)
					end
				end)

				task.wait(8)
				break
			end

			ok("Autofarm shooms stopped.")
		end)

	elseif mode == "shrine" then
		local shrineName = args[2] and args[2]:lower()

		if not shrineName then
			err("Usage: autofarm shrine <name>")
			info("Available: hellion, angelic, garra, verdant, boreal, eigion, novus, ardor")
			return
		end

		local pos = CoS_Shrines[shrineName]
		if not pos then
			err("Unknown shrine: '" .. shrineName .. "'")
			info("Available: hellion, angelic, garra, verdant, boreal, eigion, novus, ardor")
			return
		end

		ok("Autofarm shrine started: " .. shrineName)
		CoS.AutoFarmLoop = true

		task.spawn(function()
			local VIM = game:GetService("VirtualInputManager")
			local RunService = game:GetService("RunService")
			local TeleportService = game:GetService("TeleportService")

			while CoS.AutoFarmLoop do
				local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
				if not root then
					task.wait(1)
					continue
				end

				root.CFrame = CFrame.new(pos + Vector3.new(0, 3, 0))
				task.wait(0.5)

				VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
				task.wait(0.1)
				VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)

				info("Shrine interacted: " .. shrineName)

				local fps = math.floor(1 / RunService.Heartbeat:Wait())
				if fps < 20 then
					warn("FPS dropped below 20 (" .. fps .. " fps), rejoining...")
					SaveResumeCommand("autofarm shrine " .. shrineName)
					CoS.AutoFarmLoop = nil
					task.wait(1)
					TeleportService:Teleport(game.PlaceId, LocalPlayer)
					break
				end

				task.wait(1.5)
			end

			ok("Autofarm shrine stopped.")
		end)

	else
		err("Unknown mode '" .. mode .. "'. Usage: autofarm shooms / autofarm shrine <name>")
		end
	end)
end

RegisterCommand("tpto", "Teleport to a player. Usage: tpto <name>", function(args, print, ok, err, warn, info)
	if #args == 0 then
		err("Usage: tpto <name>")
		return
	end

	local query = table.concat(args, " "):lower()
	local target = nil
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Name:lower():find(query, 1, true) then
			target = plr
			break
		end
	end

	if not target then
		err("Player not found: " .. query)
		return
	end

	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not root then
		err("Your character was not found.")
		return
	end

	local targetRoot = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
	if not targetRoot then
		err("Target character not found.")
		return
	end

	root.CFrame = CFrame.new(targetRoot.Position + Vector3.new(0, 60, 0))
	ok("Teleported to " .. target.Name)
end)

RegisterCommand("drink", "Auto drink from nearest lake. Usage: drink", function(args, print, ok, err, warn, info)
	if CoS.DrinkLoop then
		CoS.DrinkLoop = nil
		ok("Auto drink stopped.")
	else
		ok("Auto drink started.")
		CoS.DrinkLoop = true
		spawn(function()
			local Remote = game:GetService("ReplicatedStorage"):WaitForChild("Remotes"):WaitForChild("DrinkRemote")
			local Lakes = workspace:WaitForChild("Interactions"):WaitForChild("Lakes")
			while CoS.DrinkLoop do
				pcall(function()
					local lake = Lakes:FindFirstChildWhichIsA("Model")
					if lake then Remote:FireServer(lake) end
				end)
				task.wait(0.1)
			end
		end)
	end
end)

RegisterCommand("aggro", "Toggle aggression state. Usage: aggro", function(args, print, ok, err, warn, info)
	if CoS.AggroLoop then
		CoS.AggroLoop = nil
		ok("Aggro stopped.")
		return
	end
	ok("Aggro started.")
	CoS.AggroLoop = true
	spawn(function()
		local StateAilment = game:GetService("ReplicatedStorage"):WaitForChild("Remotes"):WaitForChild("StateAilment")
		while CoS.AggroLoop do
			pcall(function() StateAilment:FireServer("Aggression") end)
			info("Aggression fired.")
			local waited = 0
			while CoS.AggroLoop and waited < 15 do
				task.wait(1)
				waited += 1
			end
		end
		ok("Aggro stopped.")
	end)
end)

RegisterCommand("food", "Collect carcasses. Usage: food bring / food eat", function(args, print, ok, err, warn, info)
	local mode = args[1] and args[1]:lower()

	if not mode then
		err("Usage: food bring / food eat")
		return
	end

	if CoS.FoodLoop then
		CoS.FoodLoop = nil
		ok("Food collection stopped.")
		return
	end

	local validNames = { ["Ribs"] = true }

	local function isValidFood(item)
		if not item:IsA("Model") then return false end
		if validNames[item.Name] then return true end
		if item.Name:lower():find("carcass", 1, true) then return true end
		return false
	end

	if mode == "bring" then
		ok("Food bring started.")
		CoS.FoodLoop = true

		spawn(function()
			local VIM = game:GetService("VirtualInputManager")
			local Food = workspace:WaitForChild("Interactions"):WaitForChild("Food")

			local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
			if not root then
				err("Character not found.")
				CoS.FoodLoop = nil
				return
			end

			local originalCFrame = root.CFrame

			for _, item in ipairs(Food:GetChildren()) do
				if not CoS.FoodLoop then break end
				if isValidFood(item) then
					root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
					if not root then break end

					if item.PrimaryPart then
						root.CFrame = item.PrimaryPart.CFrame * CFrame.new(0, 3, 0)
					end

					local targetCFrame = root.CFrame * CFrame.new(0, 0, 10)
					local tween = TweenService:Create(root, TweenInfo.new(0.5, Enum.EasingStyle.Linear), { CFrame = targetCFrame })
					tween:Play()
					tween.Completed:Wait()

					task.wait(0.8)

					VIM:SendKeyEvent(true, Enum.KeyCode.Y, false, game)
					task.wait(0.05)
					VIM:SendKeyEvent(false, Enum.KeyCode.Y, false, game)

					task.wait(1)

					root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
					if root then root.CFrame = originalCFrame end

					task.wait(2)

					VIM:SendKeyEvent(true, Enum.KeyCode.Y, false, game)
					task.wait(0.05)
					VIM:SendKeyEvent(false, Enum.KeyCode.Y, false, game)

					task.wait(1)
					info("Collected and dropped: " .. item.Name)
				end
			end

			ok("All carcasses brought.")
			CoS.FoodLoop = nil
		end)

	elseif mode == "eat" then
		ok("Food eat started.")
		CoS.FoodLoop = true

		spawn(function()
			local VIM = game:GetService("VirtualInputManager")
			local Food = workspace:WaitForChild("Interactions"):WaitForChild("Food")
			local FoodRemote = game:GetService("ReplicatedStorage"):WaitForChild("Remotes"):WaitForChild("Food")

			local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
			if not root then
				err("Character not found.")
				CoS.FoodLoop = nil
				return
			end

			local originalCFrame = root.CFrame

			local dietType = nil
			pcall(function()
				local hud = LocalPlayer.PlayerGui:WaitForChild("HUDGui", 5)
				local label = hud.BottomFrame.Other.DietType.HoverLabel
				dietType = label.Text
			end)

			info("Diet detected: " .. (dietType or "unknown"))

			if dietType == "Herbivore" then
				local foodTypes = {"Fruit", "Grass", "Berries"}
				local foodItems = {}
				for _, foodName in ipairs(foodTypes) do
					local item = Food:FindFirstChild(foodName)
					if item then foodItems[foodName] = item end
				end

				while CoS.FoodLoop do
					for _, foodName in ipairs(foodTypes) do
						if not CoS.FoodLoop then break end

						local foodItem = foodItems[foodName] or Food:FindFirstChild(foodName)
						if not foodItem then
							warn("Could not find: " .. foodName)
							task.wait(1)
							continue
						end

						root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
						if not root then break end

						local targetPos = foodItem:IsA("Model") and foodItem.PrimaryPart and foodItem.PrimaryPart.Position
							or foodItem:IsA("BasePart") and foodItem.Position

						if targetPos then
							root.CFrame = CFrame.new(targetPos + Vector3.new(0, 3, 0))
						end

						task.wait(0.5)
						pcall(function() FoodRemote:FireServer(foodItem) end)
						info("Ate: " .. foodName)

						local waited = 0
						while CoS.FoodLoop and waited < 5 do
							task.wait(1)
							waited += 1
						end
					end

					root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
					if root then root.CFrame = originalCFrame end
					info("Returned to original position.")
					task.wait(1)
				end

						elseif dietType == "Carnivore" or dietType == "Omnivore" then
				local currentRun = {}
				CoS.FoodLoop = currentRun

				while CoS.FoodLoop == currentRun do
					local items = Food:GetChildren()
					local found = false

					for _, item in ipairs(items) do
						if CoS.FoodLoop ~= currentRun then break end
						if not isValidFood(item) then continue end

						found = true
						root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
						if not root then break end

						local targetPos = nil
						if item:IsA("Model") and item.PrimaryPart then
							targetPos = item.PrimaryPart.Position
						elseif item:IsA("BasePart") then
							targetPos = item.Position
						else
							for _, child in ipairs(item:GetDescendants()) do
								if child:IsA("BasePart") then
									targetPos = child.Position
									break
								end
							end
						end

						if not targetPos then
							warn("Skipping " .. item.Name .. " — no position found.")
							continue
						end

						if CoS.FoodLoop ~= currentRun then break end
						root.CFrame = CFrame.new(targetPos + Vector3.new(0, 3, 0))
						task.wait(0.3)
						if CoS.FoodLoop ~= currentRun then break end

						root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
						if not root then break end

						local eatTweenTarget = root.CFrame * CFrame.new(0, 0, 8)
						local eatTween = TweenService:Create(root, TweenInfo.new(0.4, Enum.EasingStyle.Linear), { CFrame = eatTweenTarget })
						eatTween:Play()
						eatTween.Completed:Wait()

						if CoS.FoodLoop ~= currentRun then break end

						task.wait(0.2)
						if CoS.FoodLoop ~= currentRun then break end

						VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
						task.wait(0.05)
						VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)

						info("Eating: " .. item.Name)

						local waited = 0
						while CoS.FoodLoop == currentRun and waited < 15 do
							task.wait(0.25)
							waited += 0.25
						end
					end

					if CoS.FoodLoop ~= currentRun then break end

					if not found then
						info("No matching food found — waiting 5s for respawn...")
						local waited = 0
						while CoS.FoodLoop == currentRun and waited < 5 do
							task.wait(0.25)
							waited += 0.25
						end
					end
				end

				if CoS.FoodLoop == currentRun then
					CoS.FoodLoop = nil
				end
				ok("Food eat stopped.")

			else
				err("Could not determine diet type: '" .. (dietType or "nil") .. "'")
				CoS.FoodLoop = nil
			end
		end)

	else
		err("Unknown mode '" .. mode .. "'.  Usage: food bring / food eat")
	end
end)

local CoS_SeeSpecPanel = nil
local CoS_SeeSpecBBs   = {}
local CoS_SeeSpecOpen  = false
local CoS_SeeSpecSort  = "threat"
local CoS_SeeSpecLastHP = {}

local function CoS_CloseSeeSpec()
	CoS_SeeSpecOpen = false
	if CoS_SeeSpecPanel then
		CoS_SeeSpecPanel:Destroy()
		CoS_SeeSpecPanel = nil
	end
	for _, bb in ipairs(CoS_SeeSpecBBs) do
		pcall(function() bb:Destroy() end)
	end
	CoS_SeeSpecBBs = {}
	CoS_SeeSpecLastHP = {}
end

local function CoS_GetSpec(plr)
	local spec = "Unknown"
	pcall(function()
		local ps = game:GetService("Players"):FindFirstChild(plr.Name)
		if not ps then return end
		local settings = ps:FindFirstChild("Settings")
		if not settings then return end
		local attr = settings:GetAttribute("Species")
			or settings:GetAttribute("Mover")
			or settings:GetAttribute("species")
			or settings:GetAttribute("mover")
		if attr and attr ~= "" then
			spec = tostring(attr)
			return
		end
		for _, child in ipairs(settings:GetChildren()) do
			local n = child.Name:lower()
			if n == "species" or n == "mover" or n == "creature" then
				spec = tostring(child.Value)
				return
			end
		end
		local attrs = settings:GetAttributes()
		local parts = {}
		for k, v in pairs(attrs) do
			table.insert(parts, k .. "=" .. tostring(v))
		end
		if #parts > 0 then spec = table.concat(parts, " | ") end
	end)
	return spec
end

local function CoS_GetStats(plr)
	local stats = {
		health       = nil,
		maxHealth    = nil,
		tier         = nil,
		weight       = nil,
		sprintSpeed  = nil,
		biteCooldown = nil,
		blockBleed   = nil,
		injuryAtk    = nil,
		abilities    = {},
		ailments     = {},
		raw          = {},
		hasAggro     = false,
		inCombat     = false,
	}

	pcall(function()
		local chars = workspace:FindFirstChild("Characters")
		if not chars then return end
		local charFolder = chars:FindFirstChild(plr.Name)
		if not charFolder then return end

		local dataFolder = charFolder:FindFirstChild("Data")
		if dataFolder then
			local allAttrs = dataFolder:GetAttributes()
			local knownKeys = {
				h=true, mh=true, w=true, ss=true,
				tier=true, bitecooldown=true, bite_cooldown=true,
				blockbleed=true, bleedblock=true, block_bleed=true,
				injuryattack=true, injury_attack=true, injuryatk=true,
				sprintspeed=true, maxhealth=true, maxh=true,
			}
			for k, v in pairs(allAttrs) do
				local kl = k:lower()
				if k == "h" then
					stats.health = tonumber(v)
				elseif k == "mh" or kl == "maxhealth" or kl == "maxh" then
					stats.maxHealth = tonumber(v)
				elseif kl == "tier" then
					stats.tier = tonumber(v)
				elseif k == "w" then
					stats.weight = tonumber(v)
				elseif k == "ss" or kl == "sprintspeed" then
					stats.sprintSpeed = tonumber(v)
				elseif kl == "bitecooldown" or kl == "bite_cooldown" then
					stats.biteCooldown = tonumber(v)
				elseif kl == "blockbleed" or kl == "bleedblock" or kl == "block_bleed" then
					stats.blockBleed = tonumber(v)
				elseif kl == "injuryattack" or kl == "injury_attack" or kl == "injuryatk" then
					stats.injuryAtk = tonumber(v)
				end
				if not knownKeys[kl] then
					if v == true then
						table.insert(stats.abilities, k)
					elseif type(v) == "number" and v ~= 0 then
						table.insert(stats.raw, k .. " " .. tostring(v))
					end
				end
			end
		end

		local ailFolder = charFolder:FindFirstChild("Ailments")
		if ailFolder then
			for k, v in pairs(ailFolder:GetAttributes()) do
				if v ~= nil and v ~= false and v ~= 0 then
					table.insert(stats.ailments, k)
					if k:lower() == "aggression" or k:lower() == "aggro" then
						stats.hasAggro = true
					end
				end
			end
		end
	end)

	if stats.health ~= nil then
		local last = CoS_SeeSpecLastHP[plr.Name]
		if last ~= nil and stats.health < last then
			stats.inCombat = true
		end
		CoS_SeeSpecLastHP[plr.Name] = stats.health
	end

	return stats
end

local function CoS_ThreatColor(theirStats, myStats)
	local function safeNum(v, default) return (type(v) == "number" and v or default) end
	local theirTier = safeNum(theirStats.tier,          1)
	local myTier    = safeNum(myStats.tier,             1)
	local theirHP   = safeNum(theirStats.health,     5000)
	local myHP      = safeNum(myStats.health,        5000)
	local theirBC   = safeNum(theirStats.biteCooldown, 1.5)
	local myBC      = safeNum(myStats.biteCooldown,    1.5)
	local theirW    = safeNum(theirStats.weight,       100)
	local myW       = safeNum(myStats.weight,          100)
	local theirSS   = safeNum(theirStats.sprintSpeed,   20)
	local mySS      = safeNum(myStats.sprintSpeed,      20)

	local theirAbilBonus = #theirStats.abilities * 0.15 + #theirStats.ailments * 0.05
	local myAbilBonus    = #myStats.abilities    * 0.15 + #myStats.ailments    * 0.05

	local function bcScore(bc) return math.clamp((1.5 - bc) / 1.3, 0, 1) end

	local theirScore = theirTier * 2
		+ (theirHP / 5000) * 1.5
		+ bcScore(theirBC) * 1.5
		+ (theirW  / 200)  * 0.5
		+ (theirSS / 40)   * 0.5
		+ theirAbilBonus

	local myScore = myTier * 2
		+ (myHP / 5000) * 1.5
		+ bcScore(myBC) * 1.5
		+ (myW  / 200)  * 0.5
		+ (mySS / 40)   * 0.5
		+ myAbilBonus

	local ratio = theirScore / math.max(myScore, 0.1)

	local color
	if ratio < 0.75 then
		color = Color3.fromRGB(50, 220, 100)
	elseif ratio < 1.15 then
		color = Color3.fromRGB(255, 190, 50)
	else
		color = Color3.fromRGB(255, 70, 90)
	end

	return theirScore, myScore, ratio, color
end

local function CoS_GetDistance(plr)
	local dist = math.huge
	pcall(function()
		local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
		local theirRoot = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
		if myRoot and theirRoot then
			dist = (myRoot.Position - theirRoot.Position).Magnitude
		end
	end)
	return dist
end

local function CoS_SpawnSpecBB(plr, specText, stats, threatColor, dist)
	pcall(function()
		if not plr.Character then return end
		local root = plr.Character:FindFirstChild("HumanoidRootPart")
		if not root then return end

		for i, bb in ipairs(CoS_SeeSpecBBs) do
			if bb.Name == plr.Name .. "_SeeSpec" then
				bb:Destroy()
				table.remove(CoS_SeeSpecBBs, i)
				break
			end
		end

		local abilParts = {}
		for _, a in ipairs(stats.abilities) do table.insert(abilParts, a) end
		for _, a in ipairs(stats.raw)       do table.insert(abilParts, a) end
		for _, a in ipairs(stats.ailments)  do table.insert(abilParts, "~"..a) end
		local abilLine = table.concat(abilParts, "  ·  ")

		local bbH = 64 + (#abilLine > 0 and 14 or 0)

		local BB = Instance.new("BillboardGui")
		BB.Name         = plr.Name .. "_SeeSpec"
		BB.Adornee      = root
		BB.Size         = UDim2.new(0, 210, 0, bbH)
		BB.StudsOffset  = Vector3.new(0, 5, 0)
		BB.AlwaysOnTop  = true
		BB.ResetOnSpawn = false
		BB.MaxDistance  = 120
		BB.Parent       = workspace

		local Cont = Instance.new("Frame")
		Cont.Size             = UDim2.new(1, 0, 1, 0)
		Cont.BackgroundColor3 = Color3.fromRGB(6, 9, 14)
		Cont.BorderSizePixel  = 0
		Cont.Parent           = BB
		Corner(6, Cont)

		local strokeColor = stats.inCombat
			and Color3.fromRGB(255, 70, 90)
			or  Color3.fromRGB(20, 60, 60)

		local ContStroke = Instance.new("UIStroke")
		ContStroke.Thickness = stats.inCombat and 2 or 1
		ContStroke.Color     = strokeColor
		ContStroke.Parent    = Cont

		local ABar = Instance.new("Frame")
		ABar.Size             = UDim2.new(1, 0, 0, 2)
		ABar.BackgroundColor3 = Color3.fromRGB(0, 210, 180)
		ABar.BorderSizePixel  = 0
		ABar.Parent           = Cont
		local ABarGrad = Instance.new("UIGradient")
		ABarGrad.Color = ColorSequence.new({
			ColorSequenceKeypoint.new(0,   Color3.fromRGB(0, 120, 105)),
			ColorSequenceKeypoint.new(0.5, Color3.fromRGB(0, 210, 180)),
			ColorSequenceKeypoint.new(1,   Color3.fromRGB(0, 120, 105)),
		})
		ABarGrad.Parent = ABar

		local nameText = plr.DisplayName .. "  @" .. plr.Name
		if stats.hasAggro   then nameText = "⚔ " .. nameText end
		if stats.inCombat   then nameText = "🔴 " .. nameText end

		local NameLbl = Instance.new("TextLabel")
		NameLbl.Size              = UDim2.new(1, -10, 0, 14)
		NameLbl.Position          = UDim2.new(0, 6, 0, 5)
		NameLbl.BackgroundTransparency = 1
		NameLbl.Text              = nameText
		NameLbl.TextColor3        = threatColor
		NameLbl.TextSize          = 10
		NameLbl.Font              = Enum.Font.GothamBold
		NameLbl.TextXAlignment    = Enum.TextXAlignment.Left
		NameLbl.TextTruncate      = Enum.TextTruncate.AtEnd
		NameLbl.Parent            = Cont

		local SpecLbl = Instance.new("TextLabel")
		SpecLbl.Size              = UDim2.new(1, -10, 0, 12)
		SpecLbl.Position          = UDim2.new(0, 6, 0, 21)
		SpecLbl.BackgroundTransparency = 1
		SpecLbl.Text              = specText .. "  ·  " .. (dist < math.huge and math.floor(dist).."st" or "?st")
		SpecLbl.TextColor3        = Color3.fromRGB(180, 240, 235)
		SpecLbl.TextSize          = 9
		SpecLbl.Font              = Enum.Font.Code
		SpecLbl.TextXAlignment    = Enum.TextXAlignment.Left
		SpecLbl.TextTruncate      = Enum.TextTruncate.AtEnd
		SpecLbl.Parent            = Cont

		local hp  = stats.health    and stats.health    or 0
		local mhp = stats.maxHealth and stats.maxHealth or math.max(hp, 1)
		local pct = math.clamp(hp / math.max(mhp, 1), 0, 1)
		local hbG = math.floor(220 * pct)
		local hbR = math.floor(255 * (1 - pct))

		local HBarBg = Instance.new("Frame")
		HBarBg.Size             = UDim2.new(1, -12, 0, 6)
		HBarBg.Position         = UDim2.new(0, 6, 0, 35)
		HBarBg.BackgroundColor3 = Color3.fromRGB(20, 30, 25)
		HBarBg.BorderSizePixel  = 0
		HBarBg.Parent           = Cont
		Corner(3, HBarBg)

		local HBar = Instance.new("Frame")
		HBar.Size             = UDim2.new(pct, 0, 1, 0)
		HBar.BackgroundColor3 = Color3.fromRGB(hbR, hbG + 50, 50)
		HBar.BorderSizePixel  = 0
		HBar.Parent           = HBarBg
		Corner(3, HBar)

		local t   = stats.tier         and ("T"..stats.tier)         or "T?"
		local bc  = stats.biteCooldown and string.format("BC%.2f", stats.biteCooldown) or "BC?"
		local ss  = stats.sprintSpeed  and ("SS"..stats.sprintSpeed) or "SS?"
		local bb2 = stats.blockBleed   and ("BB"..stats.blockBleed.."%") or nil
		local ia  = stats.injuryAtk    and ("IA"..stats.injuryAtk)       or nil

		local statParts = { t, bc, ss }
		if bb2 then table.insert(statParts, bb2) end
		if ia  then table.insert(statParts, ia)  end

		local StatsLbl = Instance.new("TextLabel")
		StatsLbl.Size              = UDim2.new(1, -10, 0, 12)
		StatsLbl.Position          = UDim2.new(0, 6, 0, 44)
		StatsLbl.BackgroundTransparency = 1
		StatsLbl.Text              = table.concat(statParts, "  ")
		StatsLbl.TextColor3        = Color3.fromRGB(70, 150, 140)
		StatsLbl.TextSize          = 9
		StatsLbl.Font              = Enum.Font.Code
		StatsLbl.TextXAlignment    = Enum.TextXAlignment.Left
		StatsLbl.TextTruncate      = Enum.TextTruncate.AtEnd
		StatsLbl.Parent            = Cont

		if #abilLine > 0 then
			local AbilLbl = Instance.new("TextLabel")
			AbilLbl.Size              = UDim2.new(1, -10, 0, 12)
			AbilLbl.Position          = UDim2.new(0, 6, 0, 58)
			AbilLbl.BackgroundTransparency = 1
			AbilLbl.Text              = abilLine
			AbilLbl.TextColor3        = Color3.fromRGB(255, 190, 50)
			AbilLbl.TextSize          = 8
			AbilLbl.Font              = Enum.Font.Code
			AbilLbl.TextXAlignment    = Enum.TextXAlignment.Left
			AbilLbl.TextTruncate      = Enum.TextTruncate.AtEnd
			AbilLbl.Parent            = Cont
		end

		table.insert(CoS_SeeSpecBBs, BB)
	end)
end

local function CoS_BuildSeeSpecPanel()
	if CoS_SeeSpecPanel then CoS_SeeSpecPanel:Destroy() end

	local PANEL_W2 = 240

	local Panel = Instance.new("Frame")
	Panel.Name             = "SeeSpecPanel"
	Panel.Size             = UDim2.new(0, PANEL_W2, 0, WIN_H)
	Panel.BackgroundColor3 = C.BgPanel
	Panel.BorderSizePixel  = 0
	Panel.ZIndex           = 2
	Panel.Parent           = Gui
	Corner(10, Panel)
	CoS_SeeSpecPanel = Panel

	local function UpdatePanelPos()
		Panel.Position = UDim2.new(
			Win.Position.X.Scale,
			Win.Position.X.Offset - PANEL_W2 - 4,
			Win.Position.Y.Scale,
			Win.Position.Y.Offset
		)
	end
	UpdatePanelPos()

RunService.RenderStepped:Connect(function()
	if CoS_SeeSpecOpen and Panel and Panel.Parent then
		UpdatePanelPos()
	end
end)

	local PStroke = Instance.new("UIStroke")
	PStroke.Thickness = 0
	PStroke.Parent    = Panel

	local PABar = Instance.new("Frame")
	PABar.Size             = UDim2.new(1, 0, 0, 2)
	PABar.BackgroundColor3 = C.Accent
	PABar.BorderSizePixel  = 0
	PABar.ZIndex           = 10
	PABar.Parent           = Panel
	local PABarGrad = Instance.new("UIGradient")
	PABarGrad.Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0,   C.AccentDim),
		ColorSequenceKeypoint.new(0.5, C.Accent),
		ColorSequenceKeypoint.new(1,   C.AccentDim),
	})
	PABarGrad.Parent = PABar

	local PTBar = Instance.new("Frame")
	PTBar.Size             = UDim2.new(1, 0, 0, 36)
	PTBar.Position         = UDim2.new(0, 0, 0, 2)
	PTBar.BackgroundColor3 = C.BgPanel
	PTBar.BorderSizePixel  = 0
	PTBar.ZIndex           = 3
	PTBar.Parent           = Panel

	local PTBarSep = Instance.new("Frame")
	PTBarSep.Size             = UDim2.new(1, 0, 0, 1)
	PTBarSep.Position         = UDim2.new(0, 0, 1, 0)
	PTBarSep.BackgroundColor3 = C.Border
	PTBarSep.BorderSizePixel  = 0
	PTBarSep.ZIndex           = 4
	PTBarSep.Parent           = PTBar

	local PTitleLbl = Instance.new("TextLabel")
	PTitleLbl.Size                = UDim2.new(1, -90, 1, 0)
	PTitleLbl.Position            = UDim2.new(0, 12, 0, 0)
	PTitleLbl.BackgroundTransparency = 1
	PTitleLbl.Text                = "SPECIES  ·  STATS"
	PTitleLbl.TextColor3          = C.Text
	PTitleLbl.TextSize            = 12
	PTitleLbl.Font                = Enum.Font.GothamBold
	PTitleLbl.TextXAlignment      = Enum.TextXAlignment.Left
	PTitleLbl.ZIndex              = 5
	PTitleLbl.Parent              = PTBar

	local SortBtn = Instance.new("TextButton")
	SortBtn.Size              = UDim2.new(0, 60, 0, 20)
	SortBtn.Position          = UDim2.new(1, -70, 0.5, -10)
	SortBtn.BackgroundColor3  = C.Muted
	SortBtn.BorderSizePixel   = 0
	SortBtn.Text              = CoS_SeeSpecSort == "threat" and "⚔ threat" or "📍 dist"
	SortBtn.TextColor3        = C.Text
	SortBtn.TextSize          = 10
	SortBtn.Font              = Enum.Font.GothamBold
	SortBtn.ZIndex            = 6
	SortBtn.Parent            = PTBar
	Corner(4, SortBtn)

	local PCount = Instance.new("TextLabel")
	PCount.Size                = UDim2.new(0, 0, 1, 0)
	PCount.AutomaticSize       = Enum.AutomaticSize.X
	PCount.Position            = UDim2.new(0, 12, 0, 0)
	PCount.BackgroundTransparency = 1
	PCount.Text                = ""
	PCount.TextColor3          = C.Muted
	PCount.TextSize            = 10
	PCount.Font                = Enum.Font.Code
	PCount.TextXAlignment      = Enum.TextXAlignment.Left
	PCount.ZIndex              = 5
	PCount.Parent              = PTBar

	local PScroll = Instance.new("ScrollingFrame")
	PScroll.Size                = UDim2.new(1, 0, 1, -39)
	PScroll.Position            = UDim2.new(0, 0, 0, 39)
	PScroll.BackgroundTransparency = 1
	PScroll.BorderSizePixel     = 0
	PScroll.ScrollBarThickness  = 3
	PScroll.ScrollBarImageColor3 = C.Muted
	PScroll.CanvasSize          = UDim2.new(0, 0, 0, 0)
	PScroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
	PScroll.ScrollingDirection  = Enum.ScrollingDirection.Y
	PScroll.ZIndex              = 3
	PScroll.Parent              = Panel

	local PLayout = Instance.new("UIListLayout")
	PLayout.SortOrder = Enum.SortOrder.LayoutOrder
	PLayout.Padding   = UDim.new(0, 0)
	PLayout.Parent    = PScroll

	local PPad = Instance.new("UIPadding")
	PPad.PaddingTop    = UDim.new(0, 8)
	PPad.PaddingBottom = UDim.new(0, 8)
	PPad.Parent        = PScroll

	local function Rebuild()
		for _, ch in ipairs(PScroll:GetChildren()) do
			if ch:IsA("Frame") then ch:Destroy() end
		end
		for _, bb in ipairs(CoS_SeeSpecBBs) do
			pcall(function() bb:Destroy() end)
		end
		CoS_SeeSpecBBs = {}

		local myStats = CoS_GetStats(LocalPlayer)

		local entries = {}
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
				local specText   = CoS_GetSpec(plr)
				local theirStats = CoS_GetStats(plr)
				local dist       = CoS_GetDistance(plr)
				local score, _, ratio, threatColor = CoS_ThreatColor(theirStats, myStats)
				table.insert(entries, {
					plr         = plr,
					specText    = specText,
					stats       = theirStats,
					dist        = dist,
					score       = score,
					ratio       = ratio,
					threatColor = threatColor,
				})
			end
		end

		if CoS_SeeSpecSort == "threat" then
			table.sort(entries, function(a, b) return a.ratio > b.ratio end)
		else
			table.sort(entries, function(a, b) return a.dist < b.dist end)
		end

		local redCount = 0
		local yellowCount = 0
		for _, e in ipairs(entries) do
			if e.ratio >= 1.15 then
				redCount += 1
			elseif e.ratio >= 0.75 then
				yellowCount += 1
			end
		end

		PTitleLbl.Text = "SPECIES  ·  STATS"
		PCount.Text    = ""

		if redCount > 0 then
			local warnRow = Instance.new("Frame")
			warnRow.Size               = UDim2.new(1, 0, 0, 24)
			warnRow.BackgroundColor3   = Color3.fromRGB(60, 10, 15)
			warnRow.BorderSizePixel    = 0
			warnRow.LayoutOrder        = 0
			warnRow.ZIndex             = 4
			warnRow.Parent             = PScroll
			Corner(4, warnRow)

			local warnStroke = Instance.new("UIStroke")
			warnStroke.Thickness = 1
			warnStroke.Color     = Color3.fromRGB(255, 70, 90)
			warnStroke.Parent    = warnRow

			local warnLbl = Instance.new("TextLabel")
			warnLbl.Size               = UDim2.new(1, -12, 1, 0)
			warnLbl.Position           = UDim2.new(0, 8, 0, 0)
			warnLbl.BackgroundTransparency = 1
			warnLbl.Text               = "⚠  " .. redCount .. " dangerous  ·  " .. yellowCount .. " even"
			warnLbl.TextColor3         = Color3.fromRGB(255, 70, 90)
			warnLbl.TextSize           = 10
			warnLbl.Font               = Enum.Font.GothamBold
			warnLbl.TextXAlignment     = Enum.TextXAlignment.Left
			warnLbl.Parent             = warnRow
		end

		local order = 1
		for _, e in ipairs(entries) do
			local plr         = e.plr
			local specText    = e.specText
			local theirStats  = e.stats
			local dist        = e.dist
			local threatColor = e.threatColor

			CoS_SpawnSpecBB(plr, specText, theirStats, threatColor, dist)

			local abilParts = {}
			for _, a in ipairs(theirStats.abilities) do table.insert(abilParts, a) end
			for _, a in ipairs(theirStats.raw)       do table.insert(abilParts, a) end
			for _, a in ipairs(theirStats.ailments)  do table.insert(abilParts, "~"..a) end
			local abilLine = table.concat(abilParts, "  ·  ")

			local hp  = theirStats.health    and math.floor(theirStats.health)   or "?"
			local mhp = theirStats.maxHealth and math.floor(theirStats.maxHealth) or nil
			local hpStr = mhp and (hp .. "/" .. mhp) or tostring(hp)

			local t   = theirStats.tier         and ("T"..theirStats.tier)                        or "T?"
			local bc  = theirStats.biteCooldown and string.format("BC%.2f", theirStats.biteCooldown) or "BC?"
			local ss  = theirStats.sprintSpeed  and ("SS"..theirStats.sprintSpeed)                or "SS?"
			local bb2 = theirStats.blockBleed   and ("BB"..theirStats.blockBleed.."%")            or nil
			local ia  = theirStats.injuryAtk    and ("IA"..theirStats.injuryAtk)                  or nil
			local w   = theirStats.weight       and ("W"..theirStats.weight)                       or nil
			local distStr = dist < math.huge and (math.floor(dist).."st") or "?st"

			local statParts = { t, "HP"..hpStr, bc, ss }
			if w   then table.insert(statParts, w)   end
			if bb2 then table.insert(statParts, bb2) end
			if ia  then table.insert(statParts, ia)  end
			table.insert(statParts, distStr)

			local rowH = 78 + (#abilLine > 0 and 14 or 0)

			local row = Instance.new("Frame")
			row.Size               = UDim2.new(1, 0, 0, rowH)
			row.BackgroundTransparency = 1
			row.BorderSizePixel    = 0
			row.LayoutOrder        = order
			row.ZIndex             = 4
			row.Parent             = PScroll

			if theirStats.inCombat then
				row.BackgroundColor3    = Color3.fromRGB(50, 8, 12)
				row.BackgroundTransparency = 0.3
			end

			local div = Instance.new("Frame")
			div.Size             = UDim2.new(1, -24, 0, 1)
			div.Position         = UDim2.new(0, 12, 1, -1)
			div.BackgroundColor3 = C.Border
			div.BorderSizePixel  = 0
			div.ZIndex           = 5
			div.Parent           = row

			local dot = Instance.new("Frame")
			dot.Size             = UDim2.new(0, 6, 0, 6)
			dot.Position         = UDim2.new(0, 12, 0, 12)
			dot.BackgroundColor3 = threatColor
			dot.BorderSizePixel  = 0
			dot.ZIndex           = 6
			dot.Parent           = row
			Corner(3, dot)

			local badgeOffset = 0
			if theirStats.inCombat then
				local combatTag = Instance.new("TextLabel")
				combatTag.Size               = UDim2.new(0, 40, 0, 12)
				combatTag.Position           = UDim2.new(1, -52 - badgeOffset, 0, 8)
				combatTag.BackgroundColor3   = Color3.fromRGB(180, 20, 30)
				combatTag.BorderSizePixel    = 0
				combatTag.Text               = "COMBAT"
				combatTag.TextColor3         = Color3.fromRGB(255, 200, 200)
				combatTag.TextSize           = 8
				combatTag.Font               = Enum.Font.GothamBold
				combatTag.ZIndex             = 7
				combatTag.Parent             = row
				Corner(3, combatTag)
				badgeOffset += 46
			end
			if theirStats.hasAggro then
				local aggroTag = Instance.new("TextLabel")
				aggroTag.Size               = UDim2.new(0, 36, 0, 12)
				aggroTag.Position           = UDim2.new(1, -48 - badgeOffset, 0, 8)
				aggroTag.BackgroundColor3   = Color3.fromRGB(140, 60, 0)
				aggroTag.BorderSizePixel    = 0
				aggroTag.Text               = "AGGRO"
				aggroTag.TextColor3         = Color3.fromRGB(255, 190, 50)
				aggroTag.TextSize           = 8
				aggroTag.Font               = Enum.Font.GothamBold
				aggroTag.ZIndex             = 7
				aggroTag.Parent             = row
				Corner(3, aggroTag)
			end

			local dispLbl = Instance.new("TextLabel")
			dispLbl.Size               = UDim2.new(1, -32, 0, 16)
			dispLbl.Position           = UDim2.new(0, 22, 0, 5)
			dispLbl.BackgroundTransparency = 1
			dispLbl.Text               = plr.DisplayName
			dispLbl.TextColor3         = threatColor
			dispLbl.TextSize           = 13
			dispLbl.Font               = Enum.Font.GothamBold
			dispLbl.TextXAlignment     = Enum.TextXAlignment.Left
			dispLbl.TextTruncate       = Enum.TextTruncate.AtEnd
			dispLbl.ZIndex             = 5
			dispLbl.Parent             = row

			local userLbl = Instance.new("TextLabel")
			userLbl.Size               = UDim2.new(1, -32, 0, 13)
			userLbl.Position           = UDim2.new(0, 22, 0, 22)
			userLbl.BackgroundTransparency = 1
			userLbl.Text               = "@" .. plr.Name
			userLbl.TextColor3         = C.Muted
			userLbl.TextSize           = 11
			userLbl.Font               = Enum.Font.Code
			userLbl.TextXAlignment     = Enum.TextXAlignment.Left
			userLbl.TextTruncate       = Enum.TextTruncate.AtEnd
			userLbl.ZIndex             = 5
			userLbl.Parent             = row

			local specLbl = Instance.new("TextLabel")
			specLbl.Size               = UDim2.new(1, -24, 0, 13)
			specLbl.Position           = UDim2.new(0, 12, 0, 37)
			specLbl.BackgroundTransparency = 1
			specLbl.Text               = specText
			specLbl.TextColor3         = C.Text
			specLbl.TextSize           = 11
			specLbl.Font               = Enum.Font.Code
			specLbl.TextXAlignment     = Enum.TextXAlignment.Left
			specLbl.TextTruncate       = Enum.TextTruncate.AtEnd
			specLbl.ZIndex             = 5
			specLbl.Parent             = row

			local pct = 0
			if theirStats.health and theirStats.maxHealth then
				pct = math.clamp(theirStats.health / math.max(theirStats.maxHealth, 1), 0, 1)
			elseif theirStats.health then
				pct = math.clamp(theirStats.health / 10000, 0, 1)
			end
			local hbG = math.floor(220 * pct)
			local hbR = math.floor(255 * (1 - pct))

			local HBarBg = Instance.new("Frame")
			HBarBg.Size             = UDim2.new(1, -24, 0, 5)
			HBarBg.Position         = UDim2.new(0, 12, 0, 52)
			HBarBg.BackgroundColor3 = Color3.fromRGB(20, 30, 25)
			HBarBg.BorderSizePixel  = 0
			HBarBg.Parent           = row
			Corner(2, HBarBg)

			local HBar = Instance.new("Frame")
			HBar.Size             = UDim2.new(pct, 0, 1, 0)
			HBar.BackgroundColor3 = Color3.fromRGB(hbR, hbG + 50, 50)
			HBar.BorderSizePixel  = 0
			HBar.Parent           = HBarBg
			Corner(2, HBar)

			local statLbl = Instance.new("TextLabel")
			statLbl.Size               = UDim2.new(1, -24, 0, 13)
			statLbl.Position           = UDim2.new(0, 12, 0, 59)
			statLbl.BackgroundTransparency = 1
			statLbl.Text               = table.concat(statParts, "  ")
			statLbl.TextColor3         = C.Dim
			statLbl.TextSize           = 10
			statLbl.Font               = Enum.Font.Code
			statLbl.TextXAlignment     = Enum.TextXAlignment.Left
			statLbl.TextTruncate       = Enum.TextTruncate.AtEnd
			statLbl.ZIndex             = 5
			statLbl.Parent             = row

			if #abilLine > 0 then
				local abilLbl = Instance.new("TextLabel")
				abilLbl.Size               = UDim2.new(1, -24, 0, 13)
				abilLbl.Position           = UDim2.new(0, 12, 0, 73)
				abilLbl.BackgroundTransparency = 1
				abilLbl.Text               = abilLine
				abilLbl.TextColor3         = Color3.fromRGB(255, 190, 50)
				abilLbl.TextSize           = 10
				abilLbl.Font               = Enum.Font.Code
				abilLbl.TextXAlignment     = Enum.TextXAlignment.Left
				abilLbl.TextTruncate       = Enum.TextTruncate.AtEnd
				abilLbl.ZIndex             = 5
				abilLbl.Parent             = row
			end

			local rowBtn = Instance.new("TextButton")
			rowBtn.Size               = UDim2.new(1, 0, 1, 0)
			rowBtn.BackgroundTransparency = 1
			rowBtn.Text               = ""
			rowBtn.ZIndex             = 8
			rowBtn.Parent             = row

			local capturedName = plr.Name
			rowBtn.MouseButton1Click:Connect(function()
				local current = InputBox.Text
				if current ~= "" and not current:match("%s$") then
					current = current .. " "
				end
				task.delay(0.05, function()
					InputBox.ClearTextOnFocus = false
					InputBox.Text = current .. capturedName
					InputBox:CaptureFocus()
					InputBox.CursorPosition = #InputBox.Text + 1
				end)
			end)

			order += 1
		end
	end

	SortBtn.MouseButton1Click:Connect(function()
		CoS_SeeSpecSort = CoS_SeeSpecSort == "threat" and "distance" or "threat"
		SortBtn.Text    = CoS_SeeSpecSort == "threat" and "⚔ threat" or "📍 dist"
		Rebuild()
	end)

	Rebuild()

	task.spawn(function()
		while CoS_SeeSpecOpen do
			task.wait(3)
			if CoS_SeeSpecOpen then Rebuild() end
		end
	end)
end

RegisterCommand("seespec", "[CoS] Show all nearby players species and stats. Usage: seespec", function(args, print, ok, err, warn, info)
	if not RequireAccess(print, err, info) then return end
	if CoS_SeeSpecOpen then
		CoS_CloseSeeSpec()
		ok("SeeSpec closed.")
		return
	end

	CoS_SeeSpecOpen = true
	CoS_BuildSeeSpecPanel()
	ok("SeeSpec opened.")
	info("Green = easy  |  Yellow = even  |  Red = dangerous")
	info("Sorted by threat by default — click the button to sort by distance")
	info("Abilities in yellow  ·  ailments prefixed ~  ·  click a row to paste username")
	info("Toggle off with: seespec")
end)

RegisterCommand("attack", "Attack a player. Usage: attack closest / attack all / attack <name>", function(args, print, ok, err, warn, info)
	local RunService = game:GetService("RunService")
	local Remotes = game:GetService("ReplicatedStorage"):WaitForChild("Remotes")
	local Workspace = game:GetService("Workspace")

	local mode = args[1] and args[1]:lower()

	if not mode then
		err("Usage: attack closest / attack all / attack <name>")
		return
	end

	if CoS.AttackClosestLoop then
		CoS.AttackClosestLoop = nil
		if CoS.Highlight then CoS.Highlight:Destroy() CoS.Highlight = nil end
	end

	if mode == "off" then
		ok("Attack stopped.")
		return
	end

	local function startLoop(getTarget)
		CoS.AttackClosestLoop = true
		local lastTarget = nil
		spawn(function()
			while CoS.AttackClosestLoop do
				RunService.Heartbeat:Wait()
				task.wait(CoS.AttackSpeed)
				pcall(function()
					local target, targetChar = getTarget()
					if target and targetChar then
						Remotes:WaitForChild("CharactersDamageRemote"):FireServer({ targetChar })
						if target ~= lastTarget then
							lastTarget = target
							info("Attacking: " .. (type(target) == "string" and target or target.Name))
						end
						if not CoS.Highlight then
							local highlight = Instance.new("Highlight")
							highlight.Name = "AttackClosestHighlight"
							highlight.FillColor = Color3.fromRGB(0, 136, 204)
							highlight.FillTransparency = 0.5
							highlight.OutlineColor = Color3.fromRGB(153, 204, 255)
							highlight.OutlineTransparency = 0.3
							highlight.Parent = Workspace
							CoS.Highlight = highlight
						end
						CoS.Highlight.Adornee = targetChar
					end
				end)
			end
			if CoS.Highlight then CoS.Highlight:Destroy() CoS.Highlight = nil end
		end)
	end

	if mode == "closest" then
		ok("Attacking closest player.")
		startLoop(function()
			local closest, closestChar = nil, nil
			local shortestDist = math.huge
			if LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
				for _, plr in ipairs(Players:GetPlayers()) do
					if plr ~= LocalPlayer and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
						local dist = (plr.Character.HumanoidRootPart.Position - LocalPlayer.Character.HumanoidRootPart.Position).Magnitude
						if dist < shortestDist then
							shortestDist = dist
							closest = plr
							closestChar = plr.Character
						end
					end
				end
			end
			return closest, closestChar
		end)

	elseif mode == "all" then
		if not RequireAccess(print, err, info) then return end
		ok("Attacking all players.")
		CoS.AttackClosestLoop = true
		spawn(function()
			while CoS.AttackClosestLoop do
				task.wait(CoS.AttackSpeed)
				pcall(function()
					local targets = {}
					for _, plr in ipairs(Players:GetPlayers()) do
						if plr ~= LocalPlayer and plr.Character then
							table.insert(targets, plr.Character)
						end
					end
					if #targets > 0 then
						Remotes:WaitForChild("CharactersDamageRemote"):FireServer(targets)
					end
				end)
			end
			if CoS.Highlight then CoS.Highlight:Destroy() CoS.Highlight = nil end
		end)

	else
		local query = table.concat(args, " "):lower()
		local target = nil
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= LocalPlayer and plr.Name:lower():find(query, 1, true) then
				target = plr
				break
			end
		end
		if not target then
			err("Player not found: " .. query)
			return
		end
		ok("Attacking: " .. target.Name)
		startLoop(function()
			return target, target.Character
		end)
	end
end)

RegisterCommand("attackspeed", "Set attack fire rate. Usage: attackspeed <0.1 - 1.5>", function(args, print, ok, err, warn, info)
	local val = tonumber(args[1])
	if not val then
		err("Usage: attackspeed <0.1 - 1.5>")
		return
	end
	if val < 0.1 or val > 1.5 then
		err("Value must be between 0.1 and 1.5")
		return
	end
	CoS.AttackSpeed = val
	ok("Attack speed set to " .. val)
end)

RegisterCommand("materials", "Break all vegetation. Usage: materials all", function(args, print, ok, err, warn, info)
	if args[1] == "all" then
		ok("Breaking all vegetation...")
		local Remote = game:GetService("ReplicatedStorage"):WaitForChild("Remotes"):WaitForChild("ResourceDamageRemote")
		local Vegetation = workspace:WaitForChild("Terrain"):WaitForChild("Vegetation")
		local count = 0

		spawn(function()
			for _, category in ipairs(Vegetation:GetChildren()) do
				for _, item in ipairs(category:GetChildren()) do
					count += 1
					spawn(function()
						for i = 1, 10 do
							pcall(function() Remote:FireServer({ item }) end)
							task.wait()
						end
					end)
				end
			end
			ok("Fired remote on " .. count .. " vegetation objects simultaneously.")
		end)
	else
		err("Usage: materials all")
	end
end)

RegisterCommand("trinkets", "[CoS] Collect all spawned trinkets. Usage: trinkets", function(args, print, ok, err, warn, info)
	if not RequireAccess(print, err, info) then return end
	local VIM = game:GetService("VirtualInputManager")
	local RunService = game:GetService("RunService")

	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not root then
		err("Character not found.")
		return
	end

	local savedCFrame = root.CFrame

	local trinketFolder = workspace:FindFirstChild("Event") and workspace.Event:FindFirstChild("SpawnedTrinketModels")
	if not trinketFolder then
		err("Could not find workspace.Event.SpawnedTrinketModels.")
		return
	end

	local trinkets = trinketFolder:GetChildren()
	if #trinkets == 0 then
		warn("No trinkets found.")
		return
	end

	ok("Found " .. #trinkets .. " trinket(s). Starting collection...")

	for _, trinket in ipairs(trinkets) do
		root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
		if not root then
			warn("Character lost, stopping.")
			break
		end

		local trinketPos
		if trinket:IsA("Model") and trinket.PrimaryPart then
			trinketPos = trinket.PrimaryPart.Position
		elseif trinket:IsA("BasePart") then
			trinketPos = trinket.Position
		else
			for _, child in ipairs(trinket:GetDescendants()) do
				if child:IsA("BasePart") then
					trinketPos = child.Position
					break
				end
			end
		end

		if not trinketPos then
			warn("Skipping " .. trinket.Name .. " — no position found.")
			continue
		end

		root.CFrame = CFrame.new(trinketPos + Vector3.new(0, 2, 0))
		info("Collecting: " .. trinket.Name)
		task.wait(0.2)

		local elapsed = 0
		local spamConn
		spamConn = RunService.Heartbeat:Connect(function(dt)
			VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
			VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
			elapsed += dt
		end)

		task.wait(3)

		spamConn:Disconnect()
		VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
		task.wait(0.1)
	end

	root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if root then
		root.CFrame = savedCFrame
	end

	ok("All trinkets collected. Returned to original position.")
end)

RegisterCommand("spectate", "Spectate the player being attacked. Usage: spectate", function(args, print, ok, err, warn, info)
	if CoS.ViewLoop then
		CoS.ViewLoop = nil
		ok("Spectate stopped.")
		game:GetService("Workspace").CurrentCamera.CameraType = Enum.CameraType.Custom
		if CoS.CamPart then CoS.CamPart:Destroy() CoS.CamPart = nil end
	else
		ok("Spectate started.")
		CoS.ViewLoop = true
		spawn(function()
			local Workspace = game:GetService("Workspace")
			local RunService = game:GetService("RunService")
			local Mouse = LocalPlayer:GetMouse()

			local camPart = Instance.new("Part")
			camPart.Name = "PoseidonCamPart"
			camPart.Size = Vector3.new(0.1, 0.1, 0.1)
			camPart.Anchored = true
			camPart.CanCollide = false
			camPart.Transparency = 1
			camPart.Parent = Workspace
			CoS.CamPart = camPart

			Workspace.CurrentCamera.CameraType = Enum.CameraType.Scriptable

			local yaw = 0
			local pitch = -45
			local sensitivity = 0.4
			local distance = 40
			local lastX = Mouse.X
			local lastY = Mouse.Y

			local scrollConn = Mouse.WheelForward:Connect(function()
				distance = math.clamp(distance - 5, 5, 200)
			end)
			local scrollBackConn = Mouse.WheelBackward:Connect(function()
				distance = math.clamp(distance + 5, 5, 200)
			end)

			while CoS.ViewLoop do
				RunService.Heartbeat:Wait()
				pcall(function()
					local holding = UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
					if holding then
						local dx = Mouse.X - lastX
						local dy = Mouse.Y - lastY
						yaw   = yaw   - dx * sensitivity
						pitch = math.clamp(pitch - dy * sensitivity, -89, 0)
					end
					lastX = Mouse.X
					lastY = Mouse.Y

					if CoS.Highlight and CoS.Highlight.Adornee and CoS.Highlight.Adornee:FindFirstChild("HumanoidRootPart") then
						local targetPos = CoS.Highlight.Adornee.HumanoidRootPart.Position
						local yawRad   = math.rad(yaw)
						local pitchRad = math.rad(pitch)
						local offset = Vector3.new(
							distance * math.cos(pitchRad) * math.sin(yawRad),
							distance * math.sin(-pitchRad),
							distance * math.cos(pitchRad) * math.cos(yawRad)
						)
						local camPos = targetPos + offset
						camPart.CFrame = CFrame.new(camPos)
						Workspace.CurrentCamera.CFrame = CFrame.new(camPos, targetPos)
					end
				end)
			end

			scrollConn:Disconnect()
			scrollBackConn:Disconnect()
			Workspace.CurrentCamera.CameraType = Enum.CameraType.Custom
			if CoS.CamPart then CoS.CamPart:Destroy() CoS.CamPart = nil end
		end)
	end
end)

-- // ── CoS Gacha Command ──────────────────────────────────────────────
RegisterCommand("gacha", "Auto open gacha roll", function(args, print, ok, err)
	if #args == 0 then
		err("Usage: gacha <Carnivores|Herbivores|Omnivores|SkyGacha|SeaGacha|SemiAquatic>")
		return
	end
	
	local gachaType = args[1]
	local validGachas = {
		"Carnivores", "Herbivores", "Omnivores", 
		"SkyGacha", "SeaGacha", "SemiAquatic"
	}
	
	local found = false
	for _, gacha in ipairs(validGachas) do
		if gacha:lower() == gachaType:lower() then
			found = true
			gachaType = gacha
			break
		end
	end
	
	if not found then
		err("Invalid gacha type. Valid options: " .. table.concat(validGachas, ", "))
		return
	end
	
	pcall(function()
		local args_send = { gachaType, 1 }
		game:GetService("ReplicatedStorage"):WaitForChild("Remotes"):WaitForChild("PurchaseItemRemote"):InvokeServer(unpack(args_send))
		ok("Gacha roll opened: " .. gachaType)
	end)
end)

-- // ── CoS Burrow Command ─────────────────────────────────────────────
local BurrowLocations = {}
local BurrowActive = false
local BurrowEntrancePart = nil
local BurrowChamberConnection = nil

RegisterCommand("burrow", "Create teleportation burrows", function(args, print, ok, err)
	if #args == 0 then
		if BurrowActive then
			err("Burrow already active. Type 'burrow portal' to see available portals.")
			return
		end
		
		if #BurrowLocations >= 4 then
			err("Maximum 4 burrows reached. Clear some first.")
			return
		end
		
		local char = LocalPlayer.Character
		if not char or not char:FindFirstChild("HumanoidRootPart") then
			err("Character not found.")
			return
		end
		
		local pos = char.HumanoidRootPart.Position
		table.insert(BurrowLocations, pos)
		ok("Burrow #" .. #BurrowLocations .. " created at: " .. string.format("%.0f, %.0f, %.0f", pos.X, pos.Y, pos.Z))
		
	elseif args[1]:lower() == "portal" then
		if not BurrowActive then
			if #BurrowLocations == 0 then
				err("No burrows created yet. Create one first with: burrow")
				return
			end
			
			BurrowActive = true
			
			local portalUI = Instance.new("Frame")
			portalUI.Name = "BurrowPortalUI"
			portalUI.Size = UDim2.new(0, 300, 0, 0)
			portalUI.AutomaticSize = Enum.AutomaticSize.Y
			portalUI.BackgroundColor3 = Color3.fromRGB(30, 30, 35)
			portalUI.BorderSizePixel = 0
			portalUI.Position = UDim2.new(0.5, -150, 0.1, 0)
			portalUI.Parent = Gui
			
			local UICorner = Instance.new("UICorner")
			UICorner.CornerRadius = UDim.new(0, 8)
			UICorner.Parent = portalUI
			
			local UIStroke = Instance.new("UIStroke")
			UIStroke.Thickness = 2
			UIStroke.Color = C.Accent
			UIStroke.Parent = portalUI
			
			local titleLabel = Instance.new("TextLabel")
			titleLabel.Size = UDim2.new(1, 0, 0, 30)
			titleLabel.BackgroundColor3 = C.Accent
			titleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
			titleLabel.TextSize = 16
			titleLabel.Font = Enum.Font.GothamBold
			titleLabel.Text = "Select Burrow Portal"
			titleLabel.BorderSizePixel = 0
			titleLabel.Parent = portalUI
			
			local layout = Instance.new("UIListLayout")
			layout.Padding = UDim.new(0, 4)
			layout.SortOrder = Enum.SortOrder.LayoutOrder
			layout.Parent = portalUI
			
			local padding = Instance.new("UIPadding")
			padding.PaddingTop = UDim.new(0, 8)
			padding.PaddingBottom = UDim.new(0, 8)
			padding.PaddingLeft = UDim.new(0, 8)
			padding.PaddingRight = UDim.new(0, 8)
			padding.Parent = portalUI
			
			for idx, loc in ipairs(BurrowLocations) do
				local btn = Instance.new("TextButton")
				btn.Size = UDim2.new(1, 0, 0, 35)
				btn.BackgroundColor3 = Color3.fromRGB(50, 50, 60)
				btn.TextColor3 = Color3.fromRGB(150, 200, 255)
				btn.TextSize = 14
				btn.Font = Enum.Font.Gotham
				btn.Text = "Portal #" .. idx
				btn.BorderSizePixel = 0
				btn.Parent = portalUI
				
				local btnCorner = Instance.new("UICorner")
				btnCorner.CornerRadius = UDim.new(0, 6)
				btnCorner.Parent = btn
				
				btn.MouseButton1Click:Connect(function()
					local char = LocalPlayer.Character
					if char and char:FindFirstChild("HumanoidRootPart") then
						char.HumanoidRootPart.CFrame = CFrame.new(loc)
						portalUI:Destroy()
						BurrowActive = false
						ok("Teleported to burrow #" .. idx)
					end
				end)
			end
			
			ok("Burrow portal menu opened with " .. #BurrowLocations .. " locations")
		else
			err("Already showing burrow portal menu.")
		end
	else
		err("Usage: burrow (to create) / burrow portal (to teleport)")
	end
end)

-- // ── CoS Story Command ──────────────────────────────────────────────
local LifePath = {}
local PathTracking = false
local LastTrackPos = nil

-- Auto-start tracking when player gets character
LocalPlayer.CharacterAdded:Connect(function(char)
	PathTracking = true
	LifePath = {}
	LastTrackPos = nil
end)

-- If player already has character, start tracking now
if LocalPlayer.Character then
	PathTracking = true
end
local LastTrackPos = nil

task.spawn(function()
	while true do
		task.wait(0.5)
		if PathTracking then
			local char = LocalPlayer.Character
			if char and char:FindFirstChild("HumanoidRootPart") then
				local pos = char.HumanoidRootPart.Position
				if not LastTrackPos or (pos - LastTrackPos).Magnitude > 10 then
					table.insert(LifePath, pos)
					LastTrackPos = pos
				end
			end
		end
	end
end)

RegisterCommand("story", "View your life path", function(args, print, ok, err)
	if #LifePath == 0 then
		err("No path recorded yet. Die to see your story.")
		return
	end
	
	ok("Life path recorded with " .. #LifePath .. " waypoints. Displays on death.")
end)

-- Death detection for CoS
task.spawn(function()
	while true do
		task.wait(1)
		local char = LocalPlayer.Character
		
		if char then
			local healthAttr = char:GetAttribute("h")
			
			-- Player is dead (h = 0 or nil)
			if healthAttr == 0 or healthAttr == nil then
				if PathTracking then
					PathTracking = false
					
					if #LifePath > 0 then
						pcall(function()
							PrintBlank()
							PrintLine("  LIFE ENDED", C.Yellow)
							PrintDiv()
							PrintLine("  Path recorded: " .. #LifePath .. " waypoints", C.Text)
							PrintBlank()
						end)
					end
				end
			-- Player is alive (h > 0)
			elseif healthAttr and healthAttr > 0 then
				if not PathTracking then
					PathTracking = true
					LifePath = {}
					LastTrackPos = nil
				end
			end
		end
	end
end)

-- // ── Blood Zone ────────────────────────────────────────────────────
RegisterGame("Blood Zone", {"bz", "bloodzone"}, {
	{ cmd = "aimlock",    desc = "Toggle aimlock (hold RMB to aim at nearest player). Usage: aimlock [fov <deg>] [smooth <0.05-1>]", section = "COMBAT", paid = true },
	{ cmd = "autoreload", desc = "Loop auto reload on equipped gun tool. Usage: autoreload", section = "COMBAT", paid = true },
	{ cmd = "loopgun",    desc = "Loop gun stat modifier (Recoil/Spread/ReloadTime/ShootTime = 0). Usage: loopgun", section = "COMBAT", paid = true },
	{ cmd = "loopmelee",  desc = "Loop melee modifier (SwingTimer = 0). Usage: loopmelee", section = "COMBAT", paid = true },
	{ cmd = "numofshots", desc = "Set NumberOfShots on gun tools (1-30). Usage: numofshots <1-30>", section = "COMBAT", paid = true },
})

BZ = {
	AutoReloadLoop = nil,
	GunLoop        = nil,
	MeleeLoop      = nil,
	NumOfShots     = nil,
}

local function IsGunTool(tool)
	local settings = tool:FindFirstChild("Settings")
	if not settings then return false end
	local svc = settings:FindFirstChild("Service")
	if svc and tostring(svc.Value):lower():find("gun") then return true end
	local gt = settings:FindFirstChild("GunType")
	if gt then return true end
	if settings:FindFirstChild("ReloadTime") or settings:FindFirstChild("ShootTime") then return true end
	return false
end

local function IsMeleeTool(tool)
	if tool:FindFirstChild("SwingTimer") then return true end
	local damage = tool:FindFirstChild("Damage")
	if damage then
		if damage:IsA("NumberValue") or damage:IsA("IntValue") then
			damage.Value = 999
		end
		return true
	end
	local settings = tool:FindFirstChild("Settings")
	if settings then
		local svc = settings:FindFirstChild("Service")
		if svc and tostring(svc.Value):lower():find("melee") then return true end
	end
	local svcAttr = tool:GetAttribute("Service")
	if svcAttr and tostring(svcAttr):lower():find("melee") then return true end
	return false
end

local function ApplyGun(tool)
	local settings = tool:FindFirstChild("Settings")
	if not settings then return end
	local function zero(name)
		local v = settings:FindFirstChild(name)
		if v and (v:IsA("NumberValue") or v:IsA("IntValue")) then v.Value = 0 end
	end
	zero("Recoil")
	zero("ReloadTime")
	zero("ShootTime")
	zero("Spread")
	if BZ.NumOfShots then
		local ns = settings:FindFirstChild("NumberOfShots")
		if ns and (ns:IsA("NumberValue") or ns:IsA("IntValue")) then
			ns.Value = BZ.NumOfShots
		end
	end
end

local function ApplyMelee(tool)
	local function zeroSwing(parent)
		local sw = parent:FindFirstChild("SwingTimer")
		if sw and (sw:IsA("NumberValue") or sw:IsA("IntValue")) then sw.Value = 0 end
	end
	zeroSwing(tool)
	local settings = tool:FindFirstChild("Settings")
	if settings then zeroSwing(settings) end
end

local function ScanTools(doGun, doMelee)
	local Backpack  = LocalPlayer:FindFirstChild("Backpack")
	local Character = LocalPlayer.Character
	local containers = {}
	if Backpack  then table.insert(containers, Backpack)  end
	if Character then table.insert(containers, Character) end
	for _, container in ipairs(containers) do
		for _, tool in ipairs(container:GetChildren()) do
			if tool:IsA("Tool") then
				if doGun   and IsGunTool(tool)   then pcall(ApplyGun,   tool) end
				if doMelee and IsMeleeTool(tool) then pcall(ApplyMelee, tool) end
			end
		end
	end
end

RegisterCommand("autoreload", "[BZ] Loop auto reload on equipped gun tool. Usage: autoreload", function(args, print, ok, err, warn, info)
	if not RequireAccess(print, err, info) then return end
	if BZ.AutoReloadLoop then
		BZ.AutoReloadLoop = nil
		ok("Auto reload stopped.")
		return
	end
	BZ.AutoReloadLoop = true
	ok("Auto reload started.")
	spawn(function()
		while BZ.AutoReloadLoop do
			pcall(function()
				local char = LocalPlayer.Character
				if not char then return end
				for _, tool in ipairs(char:GetChildren()) do
					if tool:IsA("Tool") then
						local reloadRemote = tool:FindFirstChild("ReloadGun")
						if reloadRemote and reloadRemote:IsA("RemoteEvent") then
							reloadRemote:FireServer()
						end
					end
				end
			end)
			task.wait(0.5)
		end
	end)
end)

RegisterCommand("aimlock", "[BZ] Toggle aimlock (hold RMB to aim at nearest player). Usage: aimlock [fov <deg>] [smooth <0.05-1>]", function(args, print, ok, err, warn, info)
if not RequireAccess(print, err, info) then return end
	if args[1] then
		local sub = args[1]:lower()
		if sub == "fov" then
			local v = tonumber(args[2])
			if not v or v < 1 or v > 180 then
				err("Usage: aimlock fov <1-180>")
				return
			end
			CA.FovDeg = v
			ok("aimlock FOV set to " .. v .. "°")
			return
		elseif sub == "smooth" then
			local v = tonumber(args[2])
			if not v or v < 0.05 or v > 1 then
				err("Usage: aimlock smooth <0.05-1>  (lower = smoother)")
				return
			end
			CA.Smooth = v
			ok("aimlock smoothness set to " .. v)
			return
		end
	end

	-- Toggle off
	if CA.Active then
		CA.Active = false
		pcall(function() RunService:UnbindFromRenderStep(CA.BindName) end)
		pcall(function() RunService:UnbindFromRenderStep(CA.BindName .. "_circle") end)
		if CA.Circle then
			pcall(function() CA.Circle:Remove() end)
			CA.Circle = nil
		end
		ok("Aimlock OFF.")
		return
	end

	-- Toggle on
	CA.Active = true
	ok("Aimlock ON. Hold RMB to aim at nearest player in FOV.")
	info("Adjust with:  Aimlock fov <deg>  /  Aimlock smooth <0.05-1>")
	info("Current settings — FOV: " .. CA.FovDeg .. "°   Smoothness: " .. CA.Smooth)

	CA.Circle              = Drawing.new("Circle")
	CA.Circle.Visible      = false
	CA.Circle.Radius       = 0
	CA.Circle.Color        = Color3.fromRGB(0, 210, 180)
	CA.Circle.Thickness    = 1.5
	CA.Circle.Filled       = false
	CA.Circle.NumSides     = 64

	local holdingRMB = false

	UserInputService.InputBegan:Connect(function(input)
		if not CA.Active then return end
		if input.UserInputType == Enum.UserInputType.MouseButton2 then
			holdingRMB = true
		end
	end)

	UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton2 then
			holdingRMB = false
		end
	end)

	local function getClosestInFOV()
		local cam     = workspace.CurrentCamera
		local camCF   = cam.CFrame
		local camPos  = camCF.Position
		local camLook = camCF.LookVector
		local fovRad  = math.rad(CA.FovDeg)
		local best, bestDist = nil, math.huge

		for _, plr in ipairs(Players:GetPlayers()) do
			if plr == LocalPlayer then continue end
			if not plr.Character then continue end
			local root = plr.Character:FindFirstChild("Head")
			if not root then continue end

			local toTarget = (root.Position - camPos)
			local dist     = toTarget.Magnitude
			local dot      = camLook:Dot(toTarget.Unit)

			if dot > 0 and math.acos(math.clamp(dot, -1, 1)) <= fovRad and dist < bestDist then
				best     = plr
				bestDist = dist
			end
		end

		return best
	end

	local function getPredictedPosition(root)
		local velocity = root.AssemblyLinearVelocity
		local cam      = workspace.CurrentCamera
		local dist     = (root.Position - cam.CFrame.Position).Magnitude
		local leadTime = math.clamp((dist / 120) * 0.25, 0.05, 0.35)
		local flatVel  = Vector3.new(velocity.X, 0, velocity.Z)
		local speed    = flatVel.Magnitude
		local dampened = flatVel * math.clamp(speed / 16, 0, 1)
		return root.Position + dampened * leadTime
	end

	local function getFOVRadius()
		local cam    = workspace.CurrentCamera
		local vp     = cam.ViewportSize
		local center = Vector2.new(vp.X / 2, vp.Y / 2)
		local fovRad = math.rad(CA.FovDeg)
		local edgeWorld = cam.CFrame.Position
			+ cam.CFrame.LookVector * 10
			+ cam.CFrame.RightVector * (math.tan(fovRad) * 10)
		local edgeScreen, onScreen = cam:WorldToViewportPoint(edgeWorld)
		if not onScreen then return center, 0 end
		local radius = (Vector2.new(edgeScreen.X, edgeScreen.Y) - center).Magnitude
		return center, radius
	end

	RunService:BindToRenderStep(CA.BindName .. "_circle", Enum.RenderPriority.Camera.Value - 1, function()
		if not CA.Active then
			if CA.Circle then CA.Circle.Visible = false end
			RunService:UnbindFromRenderStep(CA.BindName .. "_circle")
			return
		end
		if not CA.Circle then return end
		local center, radius = getFOVRadius()
		CA.Circle.Position   = center
		CA.Circle.Radius     = radius
		CA.Circle.Visible    = true
	end)

	RunService:BindToRenderStep(CA.BindName, Enum.RenderPriority.Camera.Value, function()
		if not CA.Active then
			RunService:UnbindFromRenderStep(CA.BindName)
			return
		end

		if not holdingRMB then return end

		local cam    = workspace.CurrentCamera
		local target = getClosestInFOV()
		if not target or not target.Character then return end

		local root = target.Character:FindFirstChild("Head")
		if not root then return end

		local predicted = getPredictedPosition(root)
		local camCF     = cam.CFrame
		local dir       = (predicted - camCF.Position).Unit
		local newCF     = CFrame.lookAt(camCF.Position, camCF.Position + dir)
		cam.CFrame      = camCF:Lerp(newCF, CA.Smooth)
	end)
end)

RegisterCommand("loopgun", "[BZ] Loop gun stat modifier (Recoil/Spread/ReloadTime/ShootTime = 0). Usage: loopgun", function(args, print, ok, err, warn, info)
	if not RequireAccess(print, err, info) then return end
	if BZ.GunLoop then
		BZ.GunLoop = nil
		ok("Gun modifier loop stopped.")
		return
	end
	BZ.GunLoop = true
	ok("Gun modifier loop started. Recoil, Spread, ReloadTime, ShootTime will be set to 0.")
	if BZ.NumOfShots then
		info("NumberOfShots will also be set to " .. BZ.NumOfShots .. ".")
	end
	spawn(function()
		while BZ.GunLoop do
			ScanTools(true, false)
			task.wait(0.2)
		end
	end)
end)

RegisterCommand("loopmelee", "[BZ] Loop melee modifier (SwingTimer = 0). Usage: loopmelee", function(args, print, ok, err, warn, info)
	if not RequireAccess(print, err, info) then return end
	if BZ.MeleeLoop then
		BZ.MeleeLoop = nil
		ok("Melee modifier loop stopped.")
		return
	end
	BZ.MeleeLoop = true
	ok("Melee modifier loop started. SwingTimer will be set to 0.")
	spawn(function()
		while BZ.MeleeLoop do
			ScanTools(false, true)
			task.wait(0.2)
		end
	end)
end)

RegisterCommand("numofshots", "[BZ] Set NumberOfShots on gun tools (1-30). Usage: numofshots <1-30>", function(args, print, ok, err, warn, info)
	if not RequireAccess(print, err, info) then return end
	local val = tonumber(args[1])
	if not val then
		err("Usage: numofshots <1-30>")
		return
	end
	val = math.floor(val)
	if val < 1 or val > 30 then
		err("Value must be between 1 and 30.")
		return
	end
	BZ.NumOfShots = val
	ok("NumberOfShots set to " .. val .. ".")
	ScanTools(true, false)
	info("Applied to all current gun tools.")
end)

-- // ── Dog Pound ─────────────────────────────────────────────────────
RegisterGame("Dog Pound", {"dp", "dogpound"}, {
	{ cmd = "escape",      desc = "Touch the Escape Area to escape. Usage: escape", section = "UTILITY" },
	{ cmd = "switch",      desc = "Switch to the opposite team. Usage: switch", section = "UTILITY" },
	{ cmd = "muzzleleash", desc = "Muzzle and leash a random Dog team player. Usage: muzzleleash", section = "COMBAT" },
	{ cmd = "arrest",      desc = "Arrest all players on StrayDogs team. Usage: arrest", section = "COMBAT" },
	{ cmd = "rifle",       desc = "Teleport to rifle location and hold E. Usage: rifle", section = "UTILITY" },
	{ cmd = "fly",         desc = "Toggle flying. Usage: fly", section = "QOL" },
	{ cmd = "redoor",      desc = "Remove all Doors in workspace. Usage: redoor", section = "UTILITY" },
	{ cmd = "rekickpart",  desc = "Removes all kick parts. Usage: rekickpart", section = "UTILITY" },
	{ cmd = "ip",          desc = "Sets all ProximityPrompt HoldDuration to 0. Usage: ip", section = "UTILITY" },
	{ cmd = "reradios",    desc = "Deletes radios. Usage: reradios", section = "UTILITY" },
})

local DP = {
	EscapeLoop = nil,
}

RegisterCommand("muzzleleash", "[DP] Muzzle and leash a random Dog team player. Usage: muzzleleash", function(args, print, ok, err, warn, info)
	local VIM = game:GetService("VirtualInputManager")
	local Teams = game:GetService("Teams")
	local RunService = game:GetService("RunService")

	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not root then err("Character not found.") return end

	local savedCFrame = root.CFrame

	local dogsTeam = nil
	for _, team in ipairs(Teams:GetTeams()) do
		if team.Name == "Dogs" then dogsTeam = team break end
	end
	if not dogsTeam then err("Could not find 'Dogs' team.") return end

	local targets = {}
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Team == dogsTeam and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
			table.insert(targets, plr)
		end
	end
	if #targets == 0 then warn("No players found on Dogs team.") return end

	local target = targets[math.random(1, #targets)]
	info("Targeting: " .. target.Name)

	local tRoot = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
	if not tRoot then err("Target character not found.") return end

	local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
	local oldJumpPower = hum and hum.JumpPower or 50
	local oldJumpHeight = hum and hum.JumpHeight or 7.2
	if hum then hum.JumpPower = 0 hum.JumpHeight = 0 end

	root.CFrame = CFrame.new(tRoot.Position)
	task.wait(0.2)

	VIM:SendKeyEvent(true, Enum.KeyCode.Two, false, game)
	task.wait(0.1)
	VIM:SendKeyEvent(false, Enum.KeyCode.Two, false, game)
	task.wait(0.3)

	info("Muzzling: " .. target.Name)
	VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
	task.wait(0.05)
	VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
	task.wait(0.05)

	local muzzleConn
	muzzleConn = RunService.Heartbeat:Connect(function(dt)
		local tRoot2 = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
		if tRoot2 then root.CFrame = root.CFrame:Lerp(CFrame.new(tRoot2.Position), math.min(dt * 12, 1)) end
		VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
	end)
	task.wait(2)
	VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
	muzzleConn:Disconnect()
	task.wait(0.2)

	VIM:SendKeyEvent(true, Enum.KeyCode.Three, false, game)
	task.wait(0.1)
	VIM:SendKeyEvent(false, Enum.KeyCode.Three, false, game)
	task.wait(0.3)

	info("Leashing: " .. target.Name)
	VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
	task.wait(0.05)
	VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
	task.wait(0.05)

	local leashConn
	leashConn = RunService.Heartbeat:Connect(function(dt)
		local tRoot3 = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
		if tRoot3 then root.CFrame = root.CFrame:Lerp(CFrame.new(tRoot3.Position), math.min(dt * 12, 1)) end
		VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
	end)
	task.wait(2)
	VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
	leashConn:Disconnect()
	task.wait(0.2)

	local escapeArea = nil
	local function SearchFor(parent)
		for _, child in ipairs(parent:GetChildren()) do
			if child.Name == "EscapeArea" then escapeArea = child return end
			SearchFor(child)
			if escapeArea then return end
		end
	end
	SearchFor(workspace)

	if not escapeArea then
		err("Could not find 'Escape Area' in workspace.")
		if hum then hum.JumpPower = oldJumpPower hum.JumpHeight = oldJumpHeight end
		root.CFrame = savedCFrame
		return
	end

	local escapePos
	if escapeArea:IsA("Model") and escapeArea.PrimaryPart then
		escapePos = escapeArea.PrimaryPart.Position
	elseif escapeArea:IsA("BasePart") then
		escapePos = escapeArea.Position
	end

	if not escapePos then
		err("Escape Area has no usable position.")
		if hum then hum.JumpPower = oldJumpPower hum.JumpHeight = oldJumpHeight end
		root.CFrame = savedCFrame
		return
	end

	info("Tweening to Escape Area...")
	local arrived = false
	local tweenConn
	tweenConn = RunService.Heartbeat:Connect(function(dt)
		local dist = (root.Position - escapePos).Magnitude
		if dist > 1 then
			root.CFrame = root.CFrame:Lerp(CFrame.new(escapePos + Vector3.new(0, 2, 0)), math.min(dt * 12, 1))
		else
			arrived = true
			tweenConn:Disconnect()
		end
	end)

	local timeout = 0
	repeat task.wait(0.1) timeout += 0.1 until arrived or timeout >= 10
	tweenConn:Disconnect()
	ok("Arrived at Escape Area.")
	task.wait(0.5)

	info("Unleashing player...")
	VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
	task.wait(0.1)
	VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
	task.wait(1)

	if hum then hum.JumpPower = oldJumpPower hum.JumpHeight = oldJumpHeight end
	root.CFrame = savedCFrame
	ok("Returned to original position.")
end)

RegisterCommand("switch", "[DP] Switch to the opposite team. Usage: switch", function(args, print, ok, err, warn, info)
	local JoinTeam = game:GetService("ReplicatedStorage"):WaitForChild("RemoteEvents"):WaitForChild("Miscs"):WaitForChild("JoinTeam")
	local currentTeam = LocalPlayer.Team
	if not currentTeam then err("You are not on a team.") return end
	if currentTeam.Name == "Guards" then
		JoinTeam:FireServer("Dogs")
		ok("Switched from Guards to Dogs.")
	elseif currentTeam.Name == "Dogs" then
		JoinTeam:FireServer("Guards")
		ok("Switched from Dogs to Guards.")
	else
		err("You are not on Guards or Dogs team. Current team: " .. currentTeam.Name)
	end
end)

RegisterCommand("escape", "[DP] Teleport to Escape Area then return. Usage: escape", function(args, print, ok, err, warn, info)
	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not root then err("Character not found.") return end

	local savedCFrame = root.CFrame

	local escapeArea = nil
	local function SearchFor(parent)
		for _, child in ipairs(parent:GetChildren()) do
			if child.Name == "EscapeArea" then escapeArea = child return end
			SearchFor(child)
			if escapeArea then return end
		end
	end
	SearchFor(workspace)

	if not escapeArea then err("Could not find 'EscapeArea' in workspace.") return end

	local targetPos
	if escapeArea:IsA("Model") and escapeArea.PrimaryPart then
		targetPos = escapeArea.PrimaryPart.Position
	elseif escapeArea:IsA("BasePart") then
		targetPos = escapeArea.Position
	else
		err("EscapeArea found but has no usable position.")
		return
	end

	root.CFrame = CFrame.new(targetPos + Vector3.new(0, 3, 0))
	ok("Teleported to EscapeArea.")
	task.wait(0.5)
	root.CFrame = savedCFrame
	ok("Returned to original position.")
end)

RegisterCommand("arrest", "[DP] Arrest all players on StrayDogs team. Usage: arrest", function(args, print, ok, err, warn, info)
	local VIM = game:GetService("VirtualInputManager")
	local Teams = game:GetService("Teams")
	local RunService = game:GetService("RunService")

	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not root then err("Character not found.") return end

	local savedCFrame = root.CFrame

	local muzzle = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Muzzle")
	if not muzzle then err("You must have the 'Muzzle' tool equipped.") return end

	local strayDogsTeam = nil
	for _, team in ipairs(Teams:GetTeams()) do
		if team.Name == "StrayDogs" then strayDogsTeam = team break end
	end
	if not strayDogsTeam then err("Could not find 'StrayDogs' team.") return end

	local targets = {}
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Team == strayDogsTeam then
			table.insert(targets, plr)
		end
	end
	if #targets == 0 then warn("No players found on StrayDogs team.") return end

	ok("Found " .. #targets .. " player(s) on StrayDogs. Starting arrest...")

	for _, target in ipairs(targets) do
		local targetRoot = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
		if not targetRoot then warn("Skipping " .. target.Name .. " — character not found.") continue end

		local prompt = nil
		for _, child in ipairs(target.Character:GetDescendants()) do
			if child:IsA("ProximityPrompt") and child.Name == "MuzzleProximityPrompt" then
				prompt = child break
			end
		end
		if not prompt then warn("Skipping " .. target.Name .. " — MuzzleProximityPrompt not found.") continue end

		info("Arresting: " .. target.Name)

		local tRoot = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
		if tRoot then root.CFrame = CFrame.new(tRoot.Position) end
		task.wait(0.2)

		VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
		task.wait(0.05)
		VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
		task.wait(0.05)

		local elapsed = 0
		local trackConn
		trackConn = RunService.Heartbeat:Connect(function(dt)
			local tRoot2 = target.Character and target.Character:FindFirstChild("HumanoidRootPart")
			if tRoot2 then root.CFrame = root.CFrame:Lerp(CFrame.new(tRoot2.Position), math.min(dt * 12, 1)) end
			VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
			elapsed += dt
		end)
		task.wait(2)
		VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
		trackConn:Disconnect()
		task.wait(0.1)
	end

	root.CFrame = savedCFrame
	ok("All players arrested. Returned to original position.")
end)

RegisterCommand("fly", "Toggle flying. Usage: fly / fly speed <value>", function(args, print, ok, err, warn, info)
	local RunService = game:GetService("RunService")
	local UIS = game:GetService("UserInputService")

	if args[1] and args[1]:lower() == "speed" then
		local val = tonumber(args[2])
		if not val then err("Usage: fly speed <value>") return end
		_G.PoseidonFlySpeed = val
		ok("Fly speed set to " .. val)
		return
	end

	if _G.PoseidonFlyConn then
		_G.PoseidonFlyConn:Disconnect()
		_G.PoseidonFlyConn = nil
		local char = LocalPlayer.Character
		if char then
			local hum = char:FindFirstChildOfClass("Humanoid")
			local root = char:FindFirstChild("HumanoidRootPart")
			if hum then hum.PlatformStand = false end
			if root then root.AssemblyLinearVelocity = Vector3.zero end
		end
		ok("Fly stopped.")
		return
	end

	local char = LocalPlayer.Character
	if not char then err("Character not found.") return end
	local hum  = char:FindFirstChildOfClass("Humanoid")
	local root = char:FindFirstChild("HumanoidRootPart")
	if not hum or not root then err("Humanoid or HumanoidRootPart not found.") return end

	_G.PoseidonFlySpeed = _G.PoseidonFlySpeed or 60
	hum.PlatformStand = true
	ok("Flying! WASD to move, Space to go up, Shift to go down. Use: fly to stop.")
	info("Use: fly speed <value> to change speed. Current: " .. _G.PoseidonFlySpeed)

	_G.PoseidonFlyConn = RunService.Heartbeat:Connect(function(dt)
		local char2 = LocalPlayer.Character
		if not char2 then return end
		local root2 = char2:FindFirstChild("HumanoidRootPart")
		local hum2  = char2:FindFirstChildOfClass("Humanoid")
		if not root2 or not hum2 then return end

		local cam    = workspace.CurrentCamera
		local speed  = _G.PoseidonFlySpeed
		local moveVec = Vector3.zero

		local camLook  = Vector3.new(cam.CFrame.LookVector.X,  0, cam.CFrame.LookVector.Z).Unit
		local camRight = Vector3.new(cam.CFrame.RightVector.X, 0, cam.CFrame.RightVector.Z).Unit

		if UIS:IsKeyDown(Enum.KeyCode.W) then moveVec = moveVec + camLook  end
		if UIS:IsKeyDown(Enum.KeyCode.S) then moveVec = moveVec - camLook  end
		if UIS:IsKeyDown(Enum.KeyCode.D) then moveVec = moveVec + camRight end
		if UIS:IsKeyDown(Enum.KeyCode.A) then moveVec = moveVec - camRight end
		if UIS:IsKeyDown(Enum.KeyCode.Space)     then moveVec = moveVec + Vector3.new(0, 1, 0) end
		if UIS:IsKeyDown(Enum.KeyCode.LeftShift) then moveVec = moveVec - Vector3.new(0, 1, 0) end

		if moveVec.Magnitude > 0 then moveVec = moveVec.Unit end
		root2.AssemblyLinearVelocity = moveVec * speed
		hum2.PlatformStand = true
	end)
end)

RegisterCommand("rifle", "[DP] Teleport to rifle location, hold E, then return. Usage: rifle", function(args, print, ok, err, warn, info)
	local VIM = game:GetService("VirtualInputManager")
	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not root then err("Character not found.") return end

	local savedCFrame = root.CFrame
	local riflePos = Vector3.new(-930, 32, -727)
	root.CFrame = CFrame.new(riflePos)
	ok("Teleported to rifle location.")
	task.wait(0.7)
	VIM:SendKeyEvent(true, Enum.KeyCode.E, false, game)
	ok("Holding E...")
	task.wait(0.5)
	VIM:SendKeyEvent(false, Enum.KeyCode.E, false, game)
	ok("Released E.")
	task.wait(0.1)
	root.CFrame = savedCFrame
	ok("Returned to original position.")
end)

RegisterCommand("rekickpart", "[DP] Removes NonVetKickDog + all NonVet* parts in Vets/Important.", function(args, print, ok, err, warn, info)
	local map = workspace:FindFirstChild("Map")
	if not map then err("Map not found.") return end

	local vets = map:FindFirstChild("Vets")
	local important = vets and vets:FindFirstChild("Important")
	if not important then err("Vets/Important not found.") return end

	local removed = 0

	for _, obj in ipairs(important:GetDescendants()) do
		if obj.Name == "NonVetKickDog" or string.sub(obj.Name, 1, 6) == "NonVet" then
			obj:Destroy()
			removed += 1
		end
	end

	ok("Removed " .. removed .. " NonVet objects.")
end)

RegisterCommand("ip", "[DP] Sets all current + new ProximityPrompt HoldDuration to 0. (doesnt work for muzzles)", function(args, print, ok, err, warn, info)
	if _G.IP_Connection then
		_G.IP_Connection:Disconnect()
		_G.IP_Connection = nil
		ok("Instant ProximityPrompt disabled.")
		return
	end

	local function apply(prompt)
		if prompt:IsA("ProximityPrompt") then
			prompt.HoldDuration = 0
		end
	end

	-- apply to existing prompts
	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj:IsA("ProximityPrompt") then
			obj.HoldDuration = 0
		end
	end

	-- listen for new ones
	_G.IP_Connection = workspace.DescendantAdded:Connect(function(obj)
		if obj:IsA("ProximityPrompt") then
			obj.HoldDuration = 0
		end
	end)

	ok("Instant ProximityPrompt enabled (event-based).")
end)

RegisterCommand("reradios", "[DP] Deletes workspace.Radios and contents.", function(args, print, ok, err, warn, info)
	local radios = workspace:FindFirstChild("Radios")
	if not radios then err("Radios folder not found.") return end

	local count = 0
	for _, obj in ipairs(radios:GetDescendants()) do
		count += 1
		obj:Destroy()
	end

	radios:Destroy()

	ok("Removed Radios folder and " .. count .. " descendants.")
end)

RegisterCommand("redoor", "[DP] Remove all Doors in workspace. Usage: redoor", function(args, print, ok, err, warn, info)
	local count = 0
	local function RemoveDoors(parent)
		for _, child in ipairs(parent:GetChildren()) do
			if child.Name == "Door" and (child:IsA("Model") or child:IsA("Folder")) then
				child:Destroy()
				count += 1
			else
				RemoveDoors(child)
			end
		end
	end
	RemoveDoors(workspace)
	ok("Removed " .. count .. " Door instance(s) from workspace.")
end)

-- // ── GameMap Building Autofarm ─────────────────────────────────────
RegisterGame("Attack on Kaiju", {"aok", "ak"}, {
	{ cmd = "buildingfarm", desc = "Autofarm buildings all with noclip. Usage: buildingfarm", section = "UTILITY" },
	{ cmd = "tpbz",         desc = "Teleport to an active BattleZone. Usage: tpbz", section = "UTILITY" },
	{ cmd = "debug",        desc = "Display all attributes on your active projectiles. Usage: debug", section = "UTILITY" },
	{ cmd = "aimlock",      desc = "Toggle aimlock (hold RMB to snap to nearest player). Usage: aimlock", section = "COMBAT" },
	{ cmd = "spam",         desc = "Spam beam at closest or locked player. Usage: spam / spam set", section = "COMBAT", paid = true },
	{ cmd = "autoblock",    desc = "Auto hold F when a player is within range. Usage: autoblock / autoblock range <studs>", section = "COMBAT" },
})

local GM = {
	BuildingFarmLoop = nil,
	NoclipLoop       = nil,
}

local AF = {
	Active      = false,
	BindName    = "PoseidonAutoF",
	Range       = 10,
	KeybindConn = nil,
}

RegisterCommand("autoblock", "[AoK] Auto spam SkillRequest F when a player is within range. Usage: autof / autof range <studs>", function(args, print, ok, err, warn, info)
	if args[1] then
		local sub = args[1]:lower()
		if sub == "range" then
			local v = tonumber(args[2])
			if not v or v < 1 then
				err("Usage: autof range <studs>")
				return
			end
			AF.Range = v
			ok("Auto F range set to " .. v .. " studs.")
			return
		end
	end

	-- Toggle off
	if AF.Active then
		AF.Active = false
		pcall(function() RunService:UnbindFromRenderStep(AF.BindName) end)
		if AF.KeybindConn then
			AF.KeybindConn:Disconnect()
			AF.KeybindConn = nil
		end
		ok("Auto F OFF.")
		return
	end

	-- Toggle on
	AF.Active = true
	ok("Auto F ON. Will spam SkillRequest F when a player is within " .. AF.Range .. " studs.")
	info("Press P to toggle off without typing the command.")

	local SkillEvent = game:GetService("ReplicatedStorage")
		:WaitForChild("Events")
		:WaitForChild("SkillRequestEvent")

	local function fireSkill(targetRoot)
		local cf = CFrame.new(
			targetRoot.Position.X,
			targetRoot.Position.Y,
			targetRoot.Position.Z,
			-0.9999783039093018, -0.00009135137224802747, -0.006591825745999813,
			-7.275957614183426e-12, 0.9999040961265564, -0.013856949284672737,
			0.006592458579689264, -0.013856648467481136, -0.9998823404312134
		)
		pcall(function()
			SkillEvent:FireServer("SkillRequest", 2, { "F", cf })
		end)
	end

	-- P keybind to toggle off
	AF.KeybindConn = UserInputService.InputBegan:Connect(function(input, gpe)
		if gpe then return end
		if input.KeyCode == Enum.KeyCode.P and AF.Active then
			AF.Active = false
			pcall(function() RunService:UnbindFromRenderStep(AF.BindName) end)
			if AF.KeybindConn then
				AF.KeybindConn:Disconnect()
				AF.KeybindConn = nil
			end
			ok("Auto F toggled OFF via P key.")
		end
	end)

	RunService:BindToRenderStep(AF.BindName, Enum.RenderPriority.Input.Value, function()
		if not AF.Active then
			RunService:UnbindFromRenderStep(AF.BindName)
			return
		end

		local chars = workspace:FindFirstChild("Characters")
		if not chars then return end

		local myFolder = chars:FindFirstChild(LocalPlayer.Name)
		if not myFolder then return end

		local myRoot = nil
		for _, part in ipairs(myFolder:GetDescendants()) do
			if part:IsA("BasePart") and part.Name == "HumanoidRootPart" then
				myRoot = part
				break
			end
		end
		if not myRoot then return end

		for _, folder in ipairs(chars:GetChildren()) do
			if folder.Name == LocalPlayer.Name then continue end

			local theirRoot = nil
			for _, part in ipairs(folder:GetDescendants()) do
				if part:IsA("BasePart") and part.Name == "HumanoidRootPart" then
					theirRoot = part
					break
				end
			end

			if theirRoot and (theirRoot.Position - myRoot.Position).Magnitude <= AF.Range then
				fireSkill(theirRoot)
			end
		end
	end)
end)

local BEEM = {
	Active          = false,
	BindName        = "PoseidonBeem",
	FollowName      = "PoseidonBeemFollow",
	ProjectileName  = "PoseidonBeemProjectiles",

	Target          = nil,
	Highlight       = nil,
	SetMode         = false,
	ClickConn       = nil,
	KeybindConn     = nil,

	OffsetStuds     = 50,

	PlatformName    = "PoseidonBeemPlatform",
	Platform        = nil,

	PhaseParts      = {},
}

local BeemDestroyPlatform
local BeemRestorePhasedParts

local function BeemCleanup()
	BEEM.Active  = false
	BEEM.SetMode = false

	if BEEM.ClickConn then
		BEEM.ClickConn:Disconnect()
		BEEM.ClickConn = nil
	end

	if BEEM.KeybindConn then
		BEEM.KeybindConn:Disconnect()
		BEEM.KeybindConn = nil
	end

	if BEEM.Highlight then
		BEEM.Highlight:Destroy()
		BEEM.Highlight = nil
	end

	if BeemDestroyPlatform then
		BeemDestroyPlatform()
	end

	if BeemRestorePhasedParts then
		BeemRestorePhasedParts()
	end

	BEEM.Target = nil

	pcall(function() RunService:UnbindFromRenderStep(BEEM.BindName) end)
	pcall(function() RunService:UnbindFromRenderStep(BEEM.FollowName) end)
	pcall(function() RunService:UnbindFromRenderStep(BEEM.ProjectileName) end)

	local char = LocalPlayer.Character
	if char then
		local hum = char:FindFirstChildOfClass("Humanoid")
		if hum then
			hum.PlatformStand = false
			hum:ChangeState(Enum.HumanoidStateType.GettingUp)
		end

		for _, p in ipairs(char:GetDescendants()) do
			if p:IsA("BasePart") then
				p.CanCollide = true
			end
		end
	end
end

local function BeemApplyHighlight(character)
	if BEEM.Highlight then
		BEEM.Highlight:Destroy()
		BEEM.Highlight = nil
	end
	if not character then return end
	local hl               = Instance.new("Highlight")
	hl.Name                = "PoseidonBeemHighlight"
	hl.Adornee             = character
	hl.FillColor           = Color3.fromRGB(0, 210, 180)
	hl.FillTransparency    = 0.5
	hl.OutlineColor        = Color3.fromRGB(0, 210, 180)
	hl.OutlineTransparency = 0
	hl.Parent              = workspace
	BEEM.Highlight         = hl
end

local function BeemGetClosest()
	local chars = workspace:FindFirstChild("Characters")
	if not chars then return nil, nil end

	local myFolder = chars:FindFirstChild(LocalPlayer.Name)
	if not myFolder then return nil, nil end

	local myRoot = nil
	for _, part in ipairs(myFolder:GetDescendants()) do
		if part:IsA("BasePart") and part.Name == "HumanoidRootPart" then
			myRoot = part
			break
		end
	end
	if not myRoot then return nil, nil end

	local best, bestFolder, bestDist = nil, nil, math.huge
	for _, folder in ipairs(chars:GetChildren()) do
		if folder.Name == LocalPlayer.Name then continue end
		local theirRoot = nil
		for _, part in ipairs(folder:GetDescendants()) do
			if part:IsA("BasePart") and part.Name == "HumanoidRootPart" then
				theirRoot = part
				break
			end
		end
		
local char = LocalPlayer.Character
if char then
	local hum = char:FindFirstChildOfClass("Humanoid")
	if hum then
		hum.PlatformStand = false
		hum:ChangeState(Enum.HumanoidStateType.GettingUp)
	end

	for _, p in ipairs(char:GetDescendants()) do
		if p:IsA("BasePart") then
			p.CanCollide = true
		end
	end
end

		if theirRoot then
			local dist = (theirRoot.Position - myRoot.Position).Magnitude
			if dist < bestDist then
				bestDist   = dist
				best       = theirRoot
				bestFolder = folder
			end
		end
	end
	return best, bestFolder
end

local function BeemGetCharacterContainerFromRoot(root)
	local chars = workspace:FindFirstChild("Characters")
	if not chars or not root then return nil end

	local node = root
	while node and node ~= workspace do
		if node.Parent == chars then
			return node
		end
		node = node.Parent
	end

	return nil
end

local function BeemRemoveTouchedWorldParts(targetRoot)
	local chars = workspace:FindFirstChild("Characters")
	local targetChar = BeemGetCharacterContainerFromRoot(targetRoot)
	if not targetRoot or not targetChar then return end

	local parts = {}

	for _, bodyPart in ipairs(targetChar:GetDescendants()) do
		if bodyPart:IsA("BasePart") then
			for _, touched in ipairs(bodyPart:GetTouchingParts()) do
				parts[touched] = true
			end
		end
	end

	for part in pairs(parts) do
		if part
			and part:IsA("BasePart")
			and part.Parent
			and not part:IsDescendantOf(targetChar)
			and not (chars and part:IsDescendantOf(chars))
			and part ~= workspace.Terrain
		then
			pcall(function()
				part:Destroy()
			end)
		end
	end
end

local function BeemGetTargetCharacter()
	local chars = workspace:FindFirstChild("Characters")
	local targetRoot = BEEM.Target
	if not chars or not targetRoot then return nil end

	local node = targetRoot
	while node and node ~= workspace do
		if node.Parent == chars then
			return node
		end
		node = node.Parent
	end

	return nil
end

local function BeemGetOwnedProjectiles()
	local storage = workspace:FindFirstChild("MaliciousStorage")
	local projectiles = storage and storage:FindFirstChild("Projectiles")
	if not projectiles then return {} end

	local found = {}
	local myName = LocalPlayer.Name

	local function scan(obj)
		local creator = obj:GetAttribute("Creator")
		if creator and tostring(creator) == myName then
			table.insert(found, obj)
		end

		for _, child in ipairs(obj:GetChildren()) do
			scan(child)
		end
	end

	scan(projectiles)
	return found
end

local function BeemMakeProjectilesPassThrough()
	for _, proj in ipairs(BeemGetOwnedProjectiles()) do
		if proj:IsA("BasePart") then
			proj.CanCollide = false
			proj.CanTouch = false
			proj.CanQuery = false
		end

		for _, inst in ipairs(proj:GetDescendants()) do
			if inst:IsA("BasePart") then
				inst.CanCollide = false
				inst.CanTouch = false
				inst.CanQuery = false
			elseif inst:IsA("ParticleEmitter") or inst:IsA("Beam") or inst:IsA("Trail") then
				inst.Enabled = true
			end
		end
	end
end

local function BeemPhaseNonTargetParts(targetRoot)
	local chars = workspace:FindFirstChild("Characters")
	local targetChar = BeemGetTargetCharacter()
	if not targetRoot or not targetChar then return end

	local myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")

	local centers = { targetRoot.Position }
	if myRoot then
		table.insert(centers, myRoot.Position)
	end

	for _, center in ipairs(centers) do
		for _, part in ipairs(workspace:GetPartBoundsInRadius(center, math.max(BEEM.OffsetStuds or 50, 80))) do
			if part:IsA("BasePart")
				and part.Parent
				and part ~= workspace.Terrain
				and not part:IsDescendantOf(targetChar)
				and not (chars and part:IsDescendantOf(chars))
				and not part.Name:find(BEEM.PlatformName)
			then
				if not BEEM.PhaseParts[part] then
					BEEM.PhaseParts[part] = {
						CanCollide = part.CanCollide,
						CanTouch = part.CanTouch,
						CanQuery = part.CanQuery,
					}
				end

				part.CanCollide = false
				part.CanTouch = false
				part.CanQuery = false
			end
		end
	end
end

BeemRestorePhasedParts = function()
	for part, old in pairs(BEEM.PhaseParts or {}) do
		if part and part.Parent then
			pcall(function()
				part.CanCollide = old.CanCollide
				part.CanTouch = old.CanTouch
				part.CanQuery = old.CanQuery
			end)
		end
	end

	BEEM.PhaseParts = {}
end

BeemDestroyPlatform = function()
	if BEEM.Platform then
		pcall(function()
			BEEM.Platform:Destroy()
		end)
		BEEM.Platform = nil
	end
end

local function BeemEnsurePlatform(myRoot)
	if not myRoot then return end

	if not BEEM.Platform or not BEEM.Platform.Parent then
		local p = Instance.new("Part")
		p.Name = BEEM.PlatformName
		p.Size = Vector3.new(16, 1, 16)
		p.Anchored = true
		p.CanCollide = true
		p.CanTouch = false
		p.CanQuery = true
		p.Transparency = 0.35
		p.Material = Enum.Material.ForceField
		p.Color = Color3.fromRGB(0, 210, 180)
		p.Parent = workspace

		BEEM.Platform = p
	end

	BEEM.Platform.CFrame = CFrame.new(myRoot.Position.X, myRoot.Position.Y - 4, myRoot.Position.Z)
end

local function BeemIsGrounded(root)
	if not root then return false end

	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude

	local ignore = {}

	if LocalPlayer.Character then
		table.insert(ignore, LocalPlayer.Character)
	end

	local chars = workspace:FindFirstChild("Characters")
	if chars then
		table.insert(ignore, chars)
	end

	local storage = workspace:FindFirstChild("MaliciousStorage")
	if storage then
		table.insert(ignore, storage)
	end

	params.FilterDescendantsInstances = ignore

	local result = workspace:Raycast(root.Position, Vector3.new(0, -8, 0), params)
	return result ~= nil or (BEEM.Platform and BEEM.Platform.Parent ~= nil)
end

local function BeemDestroyPlatform()
	if BEEM.Platform then
		pcall(function()
			BEEM.Platform:Destroy()
		end)
		BEEM.Platform = nil
	end
end

local function BeemEnsurePlatform(myRoot)
	if not myRoot then return end

	if not BEEM.Platform or not BEEM.Platform.Parent then
		local p = Instance.new("Part")
		p.Name = BEEM.PlatformName
		p.Size = Vector3.new(16, 1, 16)
		p.Anchored = true
		p.CanCollide = true
		p.CanTouch = false
		p.CanQuery = false
		p.Transparency = 0.35
		p.Material = Enum.Material.ForceField
		p.Color = Color3.fromRGB(0, 210, 180)
		p.Parent = workspace

		BEEM.Platform = p
	end

	BEEM.Platform.CFrame = CFrame.new(myRoot.Position.X, myRoot.Position.Y - 4, myRoot.Position.Z)
end


local function BeemPhaseNonTargetParts(targetRoot)
	local chars = workspace:FindFirstChild("Characters")
	local targetChar = BeemGetTargetCharacter()
	if not targetRoot or not targetChar then return end

	local myRoot = nil
	pcall(function()
		myRoot = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	end)

	local centers = { targetRoot.Position }
	if myRoot then
		table.insert(centers, myRoot.Position)
	end

	for _, center in ipairs(centers) do
		for _, part in ipairs(workspace:GetPartBoundsInRadius(center, math.max(BEEM.OffsetStuds or 50, 80))) do
			if part:IsA("BasePart")
				and part.Parent
				and part ~= workspace.Terrain
				and not part:IsDescendantOf(targetChar)
				and not (chars and part:IsDescendantOf(chars))
				and not part.Name:find("PoseidonBeemPlatform")
			then
				if not BEEM.PhaseParts[part] then
					BEEM.PhaseParts[part] = {
						CanCollide = part.CanCollide,
						CanTouch = part.CanTouch,
						CanQuery = part.CanQuery,
					}
				end

				part.CanCollide = false
				part.CanTouch = false
				part.CanQuery = false
			end
		end
	end
end

local function BeemRestorePhasedParts()
	for part, old in pairs(BEEM.PhaseParts) do
		if part and part.Parent then
			pcall(function()
				part.CanCollide = old.CanCollide
				part.CanTouch = old.CanTouch
				part.CanQuery = old.CanQuery
			end)
		end
	end

	BEEM.PhaseParts = {}
end

RegisterCommand("spam", "[AoK] Spam beam at closest or locked player every 0.1s with X cycle. Usage: spam / spam set", function(args, print, ok, err, warn, info)
if not RequireAccess(print, err, info) then return end
	local SkillEvent = game:GetService("ReplicatedStorage")
		:WaitForChild("Events")
		:WaitForChild("SkillRequestEvent")

	local VIM = game:GetService("VirtualInputManager")

		if args[1] and args[1]:lower() == "studs" then
		local v = tonumber(args[2])
		if not v or v < 1 or v > 500 then
			err("Usage: spam studs <1-500>")
			return
		end

		BEEM.OffsetStuds = v
		ok("spam follow studs set to " .. v .. ".")
		return
	end

	-- beem set
	if args[1] and args[1]:lower() == "set" then
		if BEEM.SetMode then
			BEEM.SetMode = false
			if BEEM.ClickConn then
				BEEM.ClickConn:Disconnect()
				BEEM.ClickConn = nil
			end
			ok("spam set mode cancelled.")
			return
		end

		BEEM.SetMode = true
		ok("spam set mode ON. Click a character in the game to lock onto them.")

		BEEM.ClickConn = UserInputService.InputBegan:Connect(function(input, gpe)
			if gpe then return end
			if input.UserInputType ~= Enum.UserInputType.MouseButton1 then return end
			if not BEEM.SetMode then return end

			local mouse  = LocalPlayer:GetMouse()
			local target = mouse.Target
			if not target then return end

			local chars = workspace:FindFirstChild("Characters")
			if not chars then return end

			local foundRoot = nil
			local foundChar = nil
			local part      = target
			while part and part ~= workspace do
				if part.Parent == chars and part.Name ~= LocalPlayer.Name then
					for _, p in ipairs(part:GetDescendants()) do
						if p:IsA("BasePart") and p.Name == "HumanoidRootPart" then
							foundRoot = p
							foundChar = part
							break
						end
					end
					break
				end
				part = part.Parent
			end

			if not foundRoot then
				warn("Could not find a valid character. Click directly on a player model.")
				return
			end

			BEEM.SetMode = false
			BEEM.ClickConn:Disconnect()
			BEEM.ClickConn = nil
			BEEM.Target    = foundRoot

			BeemApplyHighlight(foundChar)
			ok("spam locked onto: " .. foundChar.Name)
			info("Run 'spam' to start firing, or 'spam set' again to change target.")
		end)

		return
	end

	-- Toggle off
	if BEEM.Active then
		BeemCleanup()
		ok("spam OFF.")
		return
	end

	-- Toggle on
	BEEM.Active = true
	ok("spam ON. Following target 10 studs below and firing every 0.1s.")
	info("Press P to stop. Use 'spam set' to lock a target.")

	-- P keybind
	BEEM.KeybindConn = UserInputService.InputBegan:Connect(function(input, gpe)
		if gpe then return end
		if input.KeyCode == Enum.KeyCode.P and BEEM.Active then
			BeemCleanup()
			ok("spam toggled OFF via P key.")
		end
	end)

	local function getTargetRoot()
		local t = BEEM.Target
		if not t or not t.Parent then
			BEEM.Target = nil
			if BEEM.Highlight then
				BEEM.Highlight:Destroy()
				BEEM.Highlight = nil
			end
			local root, folder = BeemGetClosest()
			if root and folder then
				BEEM.Target = root
				BeemApplyHighlight(folder)
			end
			return root
		end
		return t
	end

	local function getMyRoot()
		local chars    = workspace:FindFirstChild("Characters")
		if not chars then return nil end
		local myFolder = chars:FindFirstChild(LocalPlayer.Name)
		if not myFolder then return nil end
		for _, part in ipairs(myFolder:GetDescendants()) do
			if part:IsA("BasePart") and part.Name == "HumanoidRootPart" then
				return part
			end
		end
		return nil
	end

	local function fireBeem(targetRoot)
		if not targetRoot then return false end
		local pos = targetRoot.Position
		local cf  = CFrame.new(
			pos.X, pos.Y, pos.Z,
			-0.8494877219200134, -0.1387784630060196,  0.509029746055603,
			-0,                   0.9647868871688843,   0.26303303241729736,
			-0.5276085138320923,  0.22344332933425903, -0.8195745348930359
		)
		local success = pcall(function()
			SkillEvent:FireServer("SkillRequest", 4, { "One", cf }, 1)
		end)
		return success
	end

		local function fireX(targetRoot)
		local myRoot = getMyRoot()
		if not BeemIsGrounded(myRoot) then
			warn("X skipped: not standing on anything.")
			return false
		end

		local success = pcall(function()
			VIM:SendKeyEvent(true, Enum.KeyCode.X, false, game)
			task.wait(2)
			VIM:SendKeyEvent(false, Enum.KeyCode.X, false, game)
		end)

		return success
	end

	-- Follower loop — runs every frame, smoothly keeps us 10 studs below target
		RunService:BindToRenderStep(BEEM.FollowName, Enum.RenderPriority.Character.Value, function()
		if not BEEM.Active then
			RunService:UnbindFromRenderStep(BEEM.FollowName)
			return
		end

		local myRoot     = getMyRoot()
		local targetRoot = getTargetRoot()
		if not myRoot or not targetRoot then return end

		local targetPos = targetRoot.Position + Vector3.new(0, -BEEM.OffsetStuds, 0)

		myRoot.AssemblyLinearVelocity = Vector3.zero
		myRoot.AssemblyAngularVelocity = Vector3.zero
		myRoot.CFrame = CFrame.new(targetPos, targetRoot.Position)

		local char = LocalPlayer.Character
		if char then
			local hum = char:FindFirstChildOfClass("Humanoid")
			if hum then
				hum.PlatformStand = true
				hum:ChangeState(Enum.HumanoidStateType.Physics)
			end

			for _, p in ipairs(char:GetDescendants()) do
				if p:IsA("BasePart") then
					p.CanCollide = false
				end
			end
		end

		BeemEnsurePlatform(myRoot)
		BeemPhaseNonTargetParts(targetRoot)
	end)

RunService:BindToRenderStep(BEEM.ProjectileName, Enum.RenderPriority.Last.Value, function()
	if not BEEM.Active then
		RunService:UnbindFromRenderStep(BEEM.ProjectileName)
		BeemRestorePhasedParts()
		return
	end

	local targetRoot = BEEM.Target
	if targetRoot and targetRoot.Parent then
		BeemPhaseNonTargetParts(targetRoot)
	end

	BeemMakeProjectilesPassThrough()
end)

	-- Main cycle loop
	task.spawn(function()
		while BEEM.Active do
			-- Phase 1: beam for 10s
			info("spam phase: beam 10s")
			local t0 = tick()
			while BEEM.Active and (tick() - t0) < 10 do
				local tr = getTargetRoot()
				fireBeem(tr)
				task.wait(0.1)
			end
			if not BEEM.Active then break end

			-- Phase 2: fire X (hold for 2s)
		info("spam phase: holding X")
		fireX(getTargetRoot())
			task.wait(0.2)
			if not BEEM.Active then break end

			-- Phase 3: beam for 8s
			info("spam phase: beam 8s")
			local t1 = tick()
			while BEEM.Active and (tick() - t1) < 8 do
				local tr2 = getTargetRoot()
				fireBeem(tr2)
				task.wait(0.1)
			end
			if not BEEM.Active then break end

			-- Phase 4: fire X again
			info("spam phase: firing X again")
			tr = getTargetRoot()
			xOk = fireX(tr)
			if not xOk then
				warn("X failed, retrying remote...")
				fireX(tr)
			end
			task.wait(0.1)
		end
	end)
end)

	if game.PlaceId == AOK_PLACE_ID then
RegisterCommand("autofarm", "[GM] Autofarm all buildings in the game with noclip + key spam. Usage: autofarm", function(args, print, ok, err, warn, info)
	print("AOK AUTOFARM RUNNING")
	local VIM = game:GetService("VirtualInputManager")
	local RunService = game:GetService("RunService")

	-- Toggle off
	if GM.BuildingFarmLoop then
		GM.BuildingFarmLoop = nil
		GM.NoclipLoop = nil
		ok("Building autofarm stopped.")
		return
	end

	local GameMap = workspace:FindFirstChild("GameMap")
	if not GameMap then err("Could not find 'GameMap' in workspace.") return end

	local Props = GameMap:FindFirstChild("Props")
	if not Props then err("Could not find 'Props' inside GameMap.") return end

	local function getBuildings()
		local buildings = {}
		for _, cityFolder in ipairs(Props:GetChildren()) do
			if cityFolder.Name:lower():match("^city") then
				for _, child in ipairs(cityFolder:GetChildren()) do
					local part = nil
					if child:IsA("Model") then
						part = child.PrimaryPart or child:FindFirstChildWhichIsA("BasePart")
					elseif child:IsA("BasePart") then
						part = child
					end
					if part then
						table.insert(buildings, part)
					end
				end
			end
		end
		return buildings
	end

	local function findRechargeText(parent)
		for _, child in ipairs(parent:GetChildren()) do
			if child:IsA("TextLabel") and child.Name == "RechargeText" then
				return child
			end
			local found = findRechargeText(child)
			if found then return found end
		end
		return nil
	end

	local buildings = getBuildings()
	if #buildings == 0 then err("No buildings found in the game* folders.") return end

	ok("Building autofarm started! Found " .. #buildings .. " building(s).")
	info("Noclip ON. Spamming MB1 > Key1 > Key3. Press P to toggle off.")

	GM.BuildingFarmLoop = true
	GM.NoclipLoop = true

	-- P key toggle
	local pKeyConn
	pKeyConn = UserInputService.InputBegan:Connect(function(input, gpe)
		if gpe then return end
		if input.KeyCode == Enum.KeyCode.P then
			if GM.BuildingFarmLoop then
				GM.BuildingFarmLoop = nil
				GM.NoclipLoop = nil
				pKeyConn:Disconnect()
				ok("Building autofarm toggled OFF via P key.")
			end
		end
	end)

	-- Noclip loop
	task.spawn(function()
		while GM.NoclipLoop do
			RunService.Stepped:Wait()
			local char = LocalPlayer.Character
			if char then
				for _, p in ipairs(char:GetDescendants()) do
					if p:IsA("BasePart") then
						p.CanCollide = false
					end
				end
			end
		end
	end)

	task.spawn(function()
		while GM.BuildingFarmLoop do
			-- Check RechargeText
			local rechargeText = nil
			pcall(function()
				local playerGui   = LocalPlayer:FindFirstChild("PlayerGui")
				local mainGui     = playerGui and playerGui:FindFirstChild("MainGui")
				local playableGui = mainGui and mainGui:FindFirstChild("PlayableGUI")
				if playableGui then
					rechargeText = findRechargeText(playableGui)
				end
			end)

			if rechargeText and rechargeText.Visible then
				info("RechargeText visible — holding X for 6 seconds...")
				pcall(function()
					VIM:SendKeyEvent(true, Enum.KeyCode.X, false, game)
					task.wait(6)
					VIM:SendKeyEvent(false, Enum.KeyCode.X, false, game)
				end)
				info("Done holding X, resuming spam.")
				continue
			end

			-- MB1 first
			pcall(function()
				local mp = UserInputService:GetMouseLocation()
				VIM:SendMouseButtonEvent(mp.X, mp.Y, 0, true,  game, 1)
				VIM:SendMouseButtonEvent(mp.X, mp.Y, 0, false, game, 1)
			end)
			task.wait(0.01)

			-- Key 1 + SkillRequest fire at each building position
			pcall(function()
				VIM:SendKeyEvent(true,  Enum.KeyCode.One, false, game)
				VIM:SendKeyEvent(false, Enum.KeyCode.One, false, game)

				local currentBuildings = getBuildings()
				for _, part in ipairs(currentBuildings) do
					pcall(function()
						local pos = part.Position
						game:GetService("ReplicatedStorage")
							:WaitForChild("Events")
							:WaitForChild("SkillRequestEvent")
							:FireServer(
								"SkillRequest",
								462,
								{
									"One",
									CFrame.new(
										pos.X, pos.Y, pos.Z,
										-0.05346023291349411, -0.32561352849006653,  0.9439904093742371,
										-1.8626449271863521e-09, 0.9453422427177429,  0.3260798454284668,
										-0.9985699653625488,  0.017432302236557007, -0.05053821951150894
									)
								},
								1
							)
					end)
				end
			end)
			task.wait(0.01)

			-- Key 3
			pcall(function()
				VIM:SendKeyEvent(true,  Enum.KeyCode.Three, false, game)
				VIM:SendKeyEvent(false, Enum.KeyCode.Three, false, game)
			end)

			task.wait(0.05)
		end
	end)

	-- Building tween loop with auto-spawn
	task.spawn(function()
		while GM.BuildingFarmLoop do
			-- Check Characters folder, fire remote if not in it
			local chars    = workspace:FindFirstChild("Characters")
			local myFolder = chars and chars:FindFirstChild(LocalPlayer.Name)

			if not myFolder then
				info("Not in Characters, firing SelectCharacter remote...")
				pcall(function()
					game:GetService("ReplicatedStorage")
						:WaitForChild("Events")
						:WaitForChild("SelectCharacter")
						:FireServer("Kaiju", "EastCity")
				end)
				task.wait(3)
				continue
			end

			local currentBuildings = getBuildings()
			if #currentBuildings == 0 then
				warn("No buildings found, waiting 2s...")
				task.wait(2)
				continue
			end

			for _, part in ipairs(currentBuildings) do
				if not GM.BuildingFarmLoop then break end

				-- Re-check Characters mid-loop
				chars    = workspace:FindFirstChild("Characters")
				myFolder = chars and chars:FindFirstChild(LocalPlayer.Name)
				if not myFolder then
					info("Left Characters mid-farm, re-spawning...")
					break
				end

				local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
				if not root then
					warn("HumanoidRootPart not found, waiting...")
					task.wait(1)
					break
				end

				-- Tween to building
				local tweenDone = false
				local goal  = { CFrame = CFrame.new(part.Position + Vector3.new(0, 3, 0)) }
				local tween = TweenService:Create(
					root,
					TweenInfo.new(0.15, Enum.EasingStyle.Linear),
					goal
				)
				tween.Completed:Connect(function() tweenDone = true end)
				tween:Play()

				local elapsed = 0
				repeat task.wait(0.05) elapsed += 0.05 until tweenDone or elapsed >= 1

				task.wait(0.08)
			end
		end

		GM.NoclipLoop = nil
		ok("Building autofarm fully stopped.")
		end)
	end)
end

RegisterCommand("tpbz", "[AoK] Teleport to an active BattleZone. Usage: tpbz", function(args, print, ok, err, warn, info)
	local MaliciousStorage = workspace:FindFirstChild("MaliciousStorage")
	if not MaliciousStorage then
		err("Could not find 'MaliciousStorage' in workspace.")
		return
	end

	local LocalBattleZones = MaliciousStorage:FindFirstChild("LocalBattleZones")
	if not LocalBattleZones then
		err("Could not find 'LocalBattleZones' inside MaliciousStorage.")
		return
	end

	-- Find any part whose name starts with "BattleZone_" followed by a number
	local found = nil
	for _, child in ipairs(LocalBattleZones:GetChildren()) do
		if child.Name:match("^BattleZone_%d+$") then
			found = child
			break
		end
	end

	if not found then
		warn("No active BattleZone found. (Looking for parts named BattleZone_<number>)")
		info("Available children in LocalBattleZones: " .. tostring(#LocalBattleZones:GetChildren()))
		for _, child in ipairs(LocalBattleZones:GetChildren()) do
			info("  — " .. child.Name .. " [" .. child.ClassName .. "]")
		end
		return
	end

	local targetPos
	if found:IsA("BasePart") then
		targetPos = found.Position
	elseif found:IsA("Model") then
		targetPos = found.PrimaryPart and found.PrimaryPart.Position
			or (found:FindFirstChildWhichIsA("BasePart") and found:FindFirstChildWhichIsA("BasePart").Position)
	end

	if not targetPos then
		err("Found '" .. found.Name .. "' but could not resolve a position.")
		return
	end

	local root = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
	if not root then
		err("Your character was not found.")
		return
	end

	root.CFrame = CFrame.new(targetPos + Vector3.new(0, 5, 0))
	ok("Teleported to " .. found.Name .. " at " .. tostring(math.floor(targetPos.X)) .. ", " .. tostring(math.floor(targetPos.Y)) .. ", " .. tostring(math.floor(targetPos.Z)))
end)

RegisterCommand("debug", "[AoK] Display all attributes on your active projectiles. Usage: pjinfo", function(args, print, ok, err, warn, info)
	local MaliciousStorage = workspace:FindFirstChild("MaliciousStorage")
	if not MaliciousStorage then
		err("Could not find 'MaliciousStorage' in workspace.")
		return
	end

	local Projectiles = MaliciousStorage:FindFirstChild("Projectiles")
	if not Projectiles then
		err("Could not find 'Projectiles' inside MaliciousStorage.")
		return
	end

	local myName = LocalPlayer.Name
	local found = {}

	local function ScanForProjectiles(parent)
		for _, child in ipairs(parent:GetChildren()) do
			local creatorAttr = child:GetAttribute("Creator")
			if creatorAttr and tostring(creatorAttr) == myName then
				table.insert(found, child)
			end
			-- Also scan model children in case it's nested
			if child:IsA("Model") then
				for _, part in ipairs(child:GetDescendants()) do
					if part:IsA("BasePart") or part:IsA("Model") then
						local c2 = part:GetAttribute("Creator")
						if c2 and tostring(c2) == myName then
							-- avoid duplicates if already added parent model
							local alreadyAdded = false
							for _, f in ipairs(found) do if f == child then alreadyAdded = true break end end
							if not alreadyAdded then
								table.insert(found, part)
							end
						end
					end
				end
			end
		end
	end

	ScanForProjectiles(Projectiles)

	if #found == 0 then
		warn("No projectiles found with Creator = '" .. myName .. "'.")
		info("Make sure you have an active projectile in the scene when running this command.")
		return
	end

	ok("Found " .. #found .. " projectile(s) belonging to " .. myName .. ":")

	for i, proj in ipairs(found) do
		PrintLine("", C.Text)
		PrintLine("  ── Projectile " .. i .. ": " .. proj.Name .. " [" .. proj.ClassName .. "]", C.Accent)

		local attrs = proj:GetAttributes()
		local attrList = {}
		for k, v in pairs(attrs) do
			table.insert(attrList, { key = k, val = v })
		end
		table.sort(attrList, function(a, b) return a.key < b.key end)

		if #attrList == 0 then
			info("  (no attributes found)")
		else
			for _, entry in ipairs(attrList) do
				local typeStr = type(entry.val)
				local valStr

				if typeStr == "boolean" then
					valStr = tostring(entry.val)
					-- Highlight boolean attributes in yellow
					PrintLine(string.format("  %-28s [bool]    %s", entry.key, valStr), C.Yellow)
				elseif typeStr == "number" then
					valStr = tostring(entry.val)
					PrintLine(string.format("  %-28s [number]  %s", entry.key, valStr), C.Text)
				elseif typeStr == "string" then
					PrintLine(string.format("  %-28s [string]  %s", entry.key, entry.val), C.Text)
				else
					-- Vector3, CFrame, Color3, etc.
					valStr = tostring(entry.val)
					PrintLine(string.format("  %-28s [%s]  %s", entry.key, typeStr, valStr), C.Dim)
				end
			end
		end
	end

	PrintLine("", C.Text)
	info("Boolean attributes are shown in yellow above.")
end)

local CA = {
	Active   = false,
	FovDeg   = 100,
	Smooth   = 0.3,
	BindName = "PoseidonCameraAssist",
	Circle   = nil,
}

RegisterCommand("aimlock", "[AoK] Toggle aimlock (hold RMB to aim at nearest player). Usage: aimlock [fov <deg>] [smooth <0.05-1>]", function(args, print, ok, err, warn, info)
	if args[1] then
		local sub = args[1]:lower()
		if sub == "fov" then
			local v = tonumber(args[2])
			if not v or v < 1 or v > 180 then
				err("Usage: aimlock fov <1-180>")
				return
			end
			CA.FovDeg = v
			ok("aimlock FOV set to " .. v .. "°")
			return
		elseif sub == "smooth" then
			local v = tonumber(args[2])
			if not v or v < 0.05 or v > 1 then
				err("Usage: aimlock smooth <0.05-1>  (lower = smoother)")
				return
			end
			CA.Smooth = v
			ok("aimlock smoothness set to " .. v)
			return
		end
	end

	-- Toggle off
	if CA.Active then
		CA.Active = false
		pcall(function() RunService:UnbindFromRenderStep(CA.BindName) end)
		pcall(function() RunService:UnbindFromRenderStep(CA.BindName .. "_circle") end)
		if CA.Circle then
			pcall(function() CA.Circle:Remove() end)
			CA.Circle = nil
		end
		ok("Aimlock OFF.")
		return
	end

	-- Toggle on
	CA.Active = true
	ok("Aimlock ON. Hold RMB to aim at nearest player in FOV.")
	info("Adjust with:  Aimlock fov <deg>  /  Aimlock smooth <0.05-1>")
	info("Current settings — FOV: " .. CA.FovDeg .. "°   Smoothness: " .. CA.Smooth)

	CA.Circle              = Drawing.new("Circle")
	CA.Circle.Visible      = false
	CA.Circle.Radius       = 0
	CA.Circle.Color        = Color3.fromRGB(0, 210, 180)
	CA.Circle.Thickness    = 1.5
	CA.Circle.Filled       = false
	CA.Circle.NumSides     = 64

	local holdingRMB = false

	UserInputService.InputBegan:Connect(function(input)
		if not CA.Active then return end
		if input.UserInputType == Enum.UserInputType.MouseButton2 then
			holdingRMB = true
		end
	end)

	UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton2 then
			holdingRMB = false
		end
	end)

	local function getClosestInFOV()
		local cam     = workspace.CurrentCamera
		local camCF   = cam.CFrame
		local camPos  = camCF.Position
		local camLook = camCF.LookVector
		local fovRad  = math.rad(CA.FovDeg)
		local best, bestDist = nil, math.huge

		for _, plr in ipairs(Players:GetPlayers()) do
			if plr == LocalPlayer then continue end
			if not plr.Character then continue end
			local root = plr.Character:FindFirstChild("HumanoidRootPart")
			if not root then continue end

			local toTarget = (root.Position - camPos)
			local dist     = toTarget.Magnitude
			local dot      = camLook:Dot(toTarget.Unit)

			if dot > 0 and math.acos(math.clamp(dot, -1, 1)) <= fovRad and dist < bestDist then
				best     = plr
				bestDist = dist
			end
		end

		return best
	end

	local function getPredictedPosition(root)
		local velocity = root.AssemblyLinearVelocity
		local cam      = workspace.CurrentCamera
		local dist     = (root.Position - cam.CFrame.Position).Magnitude
		local leadTime = math.clamp((dist / 120) * 0.25, 0.05, 0.35)
		local flatVel  = Vector3.new(velocity.X, 0, velocity.Z)
		local speed    = flatVel.Magnitude
		local dampened = flatVel * math.clamp(speed / 16, 0, 1)
		return root.Position + dampened * leadTime
	end

	local function getFOVRadius()
		local cam    = workspace.CurrentCamera
		local vp     = cam.ViewportSize
		local center = Vector2.new(vp.X / 2, vp.Y / 2)
		local fovRad = math.rad(CA.FovDeg)
		local edgeWorld = cam.CFrame.Position
			+ cam.CFrame.LookVector * 10
			+ cam.CFrame.RightVector * (math.tan(fovRad) * 10)
		local edgeScreen, onScreen = cam:WorldToViewportPoint(edgeWorld)
		if not onScreen then return center, 0 end
		local radius = (Vector2.new(edgeScreen.X, edgeScreen.Y) - center).Magnitude
		return center, radius
	end

	RunService:BindToRenderStep(CA.BindName .. "_circle", Enum.RenderPriority.Camera.Value - 1, function()
		if not CA.Active then
			if CA.Circle then CA.Circle.Visible = false end
			RunService:UnbindFromRenderStep(CA.BindName .. "_circle")
			return
		end
		if not CA.Circle then return end
		local center, radius = getFOVRadius()
		CA.Circle.Position   = center
		CA.Circle.Radius     = radius
		CA.Circle.Visible    = true
	end)

	RunService:BindToRenderStep(CA.BindName, Enum.RenderPriority.Camera.Value, function()
		if not CA.Active then
			RunService:UnbindFromRenderStep(CA.BindName)
			return
		end

		if not holdingRMB then return end

		local cam    = workspace.CurrentCamera
		local target = getClosestInFOV()
		if not target or not target.Character then return end

		local root = target.Character:FindFirstChild("HumanoidRootPart")
		if not root then return end

		local predicted = getPredictedPosition(root)
		local camCF     = cam.CFrame
		local dir       = (predicted - camCF.Position).Unit
		local newCF     = CFrame.lookAt(camCF.Position, camCF.Position + dir)
		cam.CFrame      = camCF:Lerp(newCF, CA.Smooth)
	end)
end)

-- // ── Michaels Zombies ─────────────────────────────────────────────
RegisterGame("Michaels Zombies", {"mz", "michaelz"}, {
	{ cmd = "mysterybox", desc = "Highlight the active mystery box. Usage: mysterybox", section = "QOL" },
	{ cmd = "autob",      desc = "Auto repair barricades. Usage: autob", section = "UTILITY" },
	{ cmd = "headshot",   desc = "Auto aim at zombie heads when holding RMB. Usage: headshot", section = "COMBAT" },
})

RegisterCommand("mysterybox", "Highlight active mystery box", function(args, print, ok, err)
    local mapComponents = workspace:FindFirstChild("_MapComponents")
    if not mapComponents then
        err("_MapComponents not found.")
        return
    end

    local box = mapComponents:FindFirstChild("MysteryBox")
    if not box then
        err("Mystery Box not found.")
        return
    end

    local highlight = box:FindFirstChild("PoseidonHighlight")

    if highlight then
        highlight:Destroy()
        ok("Mystery box highlight disabled.")
        return
    end

    highlight = Instance.new("Highlight")
    highlight.Name = "PoseidonHighlight"
	highlight.OutlineColor        = Color3.fromRGB(0, 210, 180)
	highlight.FillColor           = Color3.fromRGB(0, 210, 180)
    highlight.FillTransparency = 0.5
    highlight.OutlineTransparency = 0
    highlight.Parent = box

    ok("Mystery box highlight enabled.")

    task.spawn(function()
        while highlight and highlight.Parent do
            task.wait(0.25)

            local char = game.Players.LocalPlayer.Character
            local root = char and char:FindFirstChild("HumanoidRootPart")
            local primary = box.PrimaryPart or box:FindFirstChildWhichIsA("BasePart")

            if not root or not primary then
                continue
            end

            local distance = (root.Position - primary.Position).Magnitude

            if distance <= 10 then
                highlight.Enabled = false
            else
                highlight.Enabled = true
            end
        end
    end)
end)

RegisterCommand("autob", "Auto repair barricades", function(args, print, ok, err)
    local args_to_send = {
        {
            workspace:WaitForChild("_Barriers"):WaitForChild("YouCanEditMe"):WaitForChild("FixBarrier")
        }
    }
    game:GetService("Players").LocalPlayer.Character:WaitForChild("Remotes"):WaitForChild("Interact"):FireServer(unpack(args_to_send))
    ok("Auto barricade command sent.")
end)

RegisterCommand("headshot", "Auto aim at zombie heads when holding RMB", function(args, print, ok, err)
    local UserInputService = game:GetService("UserInputService")
    local RunService = game:GetService("RunService")
    local Players = game:GetService("Players")
    local LocalPlayer = Players.LocalPlayer
    
    local HeadshotActive = true
    local HeadshotConnection = nil
    
    local function getClosestZombieHead()
        local bestZombie = nil
        local bestDist = math.huge
        local cam = workspace.CurrentCamera
        
        local ignoreFolder = workspace:FindFirstChild("Ignore")
        if not ignoreFolder then return nil end
        
        local zombiesFolder = ignoreFolder:FindFirstChild("Zombies")
        if not zombiesFolder then return nil end
        
        for _, zombieFolder in pairs(zombiesFolder:GetChildren()) do
            local humanoid = zombieFolder:FindFirstChild("Humanoid")
            local head = zombieFolder:FindFirstChild("Head")
            
            if humanoid and head then
                local charRoot = zombieFolder:FindFirstChild("HumanoidRootPart")
                if charRoot then
                    local dist = (head.Position - cam.CFrame.Position).Magnitude
                    if dist < bestDist then
                        bestDist = dist
                        bestZombie = head
                    end
                end
            end
        end
        
        return bestZombie
    end
    
    local function aimAtZombieHead()
        if not HeadshotActive then return end
        
        local holdingRMB = UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
        if not holdingRMB then return end
        
        local cam = workspace.CurrentCamera
        local targetHead = getClosestZombieHead()
        
        if targetHead then
            local camCF = cam.CFrame
            local dir = (targetHead.Position - camCF.Position).Unit
            local newCF = CFrame.lookAt(camCF.Position, camCF.Position + dir)
            cam.CFrame = camCF:Lerp(newCF, 0.1)
        end
    end
    
    HeadshotConnection = RunService.RenderStepped:Connect(aimAtZombieHead)
    
    ok("Headshot auto-aim enabled. Hold RMB to aim at zombie heads.")
    
    task.spawn(function()
        while HeadshotActive do
            task.wait(0.1)
        end
        if HeadshotConnection then
            HeadshotConnection:Disconnect()
        end
    end)
end)

-- [Place this BEFORE the final "return" statement at the very end of poseidonCMDSOURCE.txt]

-- // ── Death in the Box ─────────────────────────────────────────────
RegisterGame("Death in the Box", {"ditb", "deathbox"}, {
	{ cmd = "showcards",   desc = "Display all players' held cards above their heads. Usage: showcards", section = "QOL" },
	{ cmd = "autosaw",     desc = "Toggle auto saw mode. Usage: autosaw / autosaw speed <0.05-0.5>", section = "UTILITY" },
	{ cmd = "quicktime",   desc = "Auto react to quicktime prompts. Usage: quicktime / quicktime accuracy <0.1-0.9>", section = "COMBAT" },
	{ cmd = "splitsteal",  desc = "Display Split/Steal choices above player nametags. Usage: splitsteal", section = "QOL" },
	{ cmd = "befriendly",  desc = "Auto send friendly messages to chat. Usage: befriendly <interval>", section = "QOL" },
	{ cmd = "cardinfo",    desc = "Display all card information in terminal. Usage: cardinfo", section = "QOL" },
})

local DITB = {
	ShowCardsActive           = false,
	CardBillboards            = {},
	AutoSawActive             = false,
	AutoSawLoop               = nil,
	QuickTimeActive           = false,
	QuickTimeLoop             = nil,
	SplitStealActive          = false,        -- ADD THIS
	SplitStealIndicators      = {},           -- ADD THIS
	BeFriendlyActive          = false,
	BeFriendlyLoop            = nil,
	BeFriendlyMessages = {
		"hey",
		"sup",
		"hiii",
		":)",
		"good luck!",
		"nice try",
		"rip",
		"oof",
		"gl",
		"let's go",
		"yo",
		"hey everyone",
		"anyone here?",
		"this is fun",
		"lol",
		"ok",
		"cool",
		"wow",
	},
}

-- // ── Death in the Box - Card Helpers ─────────────────────────────
local function GetPlayerCharacterFolder(playerName)
	local chars = workspace:FindFirstChild(playerName)
	if chars then return chars end
	
	for _, obj in ipairs(workspace:GetChildren()) do
		if obj.Name == playerName and obj:IsA("Folder") then
			return obj
		end
	end
	
	return nil
end

local function GetPlayerCards(playerName)
	local charFolder = GetPlayerCharacterFolder(playerName)
	if not charFolder then return {} end
	
	local cardsFolder = charFolder:FindFirstChild("Cards")
	if not cardsFolder then return {} end
	
	local cards = {}
	for _, cardFolder in ipairs(cardsFolder:GetChildren()) do
		if cardFolder:IsA("Folder") then
			local description = cardFolder:FindFirstChild("Description")
			local properties = cardFolder:FindFirstChild("Properties")
			local icon = cardFolder:FindFirstChild("Icon")
			
			table.insert(cards, {
				name = cardFolder.Name,
				description = description and description.Value or "",
				properties = properties and properties.Value or "",
				icon = icon,
				folder = cardFolder,
			})
		end
	end
	
	return cards
end

local function GetPlayerRoot(playerName)
	local charFolder = GetPlayerCharacterFolder(playerName)
	if not charFolder then return nil end
	
	local head = charFolder:FindFirstChild("Head")
	if head then return head end
	
	local root = charFolder:FindFirstChild("HumanoidRootPart")
	if root then return root end
	
	for _, part in ipairs(charFolder:GetDescendants()) do
		if part:IsA("BasePart") then
			return part
		end
	end
	
	return nil
end

local function CleanupCardDisplays()
	for _, bb in ipairs(DITB.CardBillboards) do
		pcall(function() bb:Destroy() end)
	end
	DITB.CardBillboards = {}
end

local function CreateCardBillboard(playerName, cardIndex, cardData)
	if not cardData.icon or not cardData.icon.Parent then return nil end
	
	local root = GetPlayerRoot(playerName)
	if not root then return nil end
	
	local offsetY = 4 + ((cardIndex - 1) * 1.3)
	
	local bb = Instance.new("BillboardGui")
	bb.Name = playerName .. "_Card_" .. cardIndex .. "_BB"
	bb.Size = UDim2.new(0, 100, 0, 120)
	bb.StudsOffset = Vector3.new(0, offsetY, 0)
	bb.MaxDistance = 100
	bb.AlwaysOnTop = true
	bb.ResetOnSpawn = false
	bb.Adornee = root
	bb.Parent = workspace
	
	local container = Instance.new("Frame")
	container.Size = UDim2.new(1, 0, 1, 0)
	container.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
	container.BorderSizePixel = 0
	container.Parent = bb
	
	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, 6)
	corner.Parent = container
	
	local stroke = Instance.new("UIStroke")
	stroke.Thickness = 1
	stroke.Color = Color3.fromRGB(0, 210, 180)
	stroke.Parent = container
	
	local nameLabel = Instance.new("TextLabel")
	nameLabel.Size = UDim2.new(1, -4, 0, 16)
	nameLabel.Position = UDim2.new(0, 2, 0, 2)
	nameLabel.BackgroundTransparency = 1
	nameLabel.Text = cardData.name
	nameLabel.TextColor3 = Color3.fromRGB(0, 210, 180)
	nameLabel.TextSize = 11
	nameLabel.Font = Enum.Font.GothamBold
	nameLabel.TextXAlignment = Enum.TextXAlignment.Center
	nameLabel.TextScaled = true
	nameLabel.Parent = container
	
	local imageFrame = Instance.new("Frame")
	imageFrame.Size = UDim2.new(1, -4, 0, 80)
	imageFrame.Position = UDim2.new(0, 2, 0, 20)
	imageFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
	imageFrame.BorderSizePixel = 0
	imageFrame.Parent = container
	
	local imgCorner = Instance.new("UICorner")
	imgCorner.CornerRadius = UDim.new(0, 4)
	imgCorner.Parent = imageFrame
	
	if cardData.icon:FindFirstChildWhichIsA("ImageLabel") then
		local imgLabel = cardData.icon:FindFirstChildWhichIsA("ImageLabel"):Clone()
		imgLabel.Size = UDim2.new(1, 0, 1, 0)
		imgLabel.Position = UDim2.new(0, 0, 0, 0)
		imgLabel.Parent = imageFrame
	end
	
	table.insert(DITB.CardBillboards, bb)
	return bb
end

local function UpdatePlayerCardDisplay(playerName)
	local cards = GetPlayerCards(playerName)
	
	for i = #DITB.CardBillboards, 1, -1 do
		local bb = DITB.CardBillboards[i]
		if bb.Name:match("^" .. playerName .. "_Card_") then
			pcall(function() bb:Destroy() end)
			table.remove(DITB.CardBillboards, i)
		end
	end
	
	for cardIndex, cardData in ipairs(cards) do
		CreateCardBillboard(playerName, cardIndex, cardData)
	end
	
	if #cards > 0 then
		info(playerName .. " - " .. #cards .. " card" .. (#cards > 1 and "s" or ""))
	end
end

RegisterCommand("showcards", "Display all players' held cards above their heads. Usage: showcards", function(args, print, ok, err, warn, info)
	if DITB.ShowCardsActive then
		CleanupCardDisplays()
		DITB.ShowCardsActive = false
		ok("Card display disabled.")
		return
	end
	
	DITB.ShowCardsActive = true
	ok("Card display enabled.")
	
	local function UpdatePlayerCardDisplay(playerName)
		local charFolder = GetPlayerCharacterFolder(playerName)
		if not charFolder then return end
		
		local cardsFolder = charFolder:FindFirstChild("Cards")
		if not cardsFolder then return end
		
		local cards = GetPlayerCards(playerName)
		
		-- Remove old billboard for this player
		for i = #DITB.CardBillboards, 1, -1 do
			local bb = DITB.CardBillboards[i]
			if bb.Name == playerName .. "_CardsBB" then
				pcall(function() bb:Destroy() end)
				table.remove(DITB.CardBillboards, i)
			end
		end
		
		if #cards == 0 then return end
		
		local root = GetPlayerRoot(playerName)
		if not root then return end
		
		-- Create ONE billboard with all card names
		local bb = Instance.new("BillboardGui")
		bb.Name = playerName .. "_CardsBB"
		bb.Size = UDim2.new(0, 120, 0, (#cards * 20) + 10)
		bb.StudsOffset = Vector3.new(0, 4, 0)
		bb.MaxDistance = 100
		bb.AlwaysOnTop = true
		bb.ResetOnSpawn = false
		bb.Adornee = root
		bb.Parent = workspace
		
		local container = Instance.new("Frame")
		container.Size = UDim2.new(1, 0, 1, 0)
		container.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
		container.BorderSizePixel = 0
		container.Parent = bb
		
		local corner = Instance.new("UICorner")
		corner.CornerRadius = UDim.new(0, 6)
		corner.Parent = container
		
		local stroke = Instance.new("UIStroke")
		stroke.Thickness = 1
		stroke.Color = Color3.fromRGB(0, 210, 180)
		stroke.Parent = container
		
		-- Add all card names as text
		for cardIndex, cardData in ipairs(cards) do
			local cardLabel = Instance.new("TextLabel")
			cardLabel.Size = UDim2.new(1, -4, 0, 18)
			cardLabel.Position = UDim2.new(0, 2, 0, 2 + ((cardIndex - 1) * 20))
			cardLabel.BackgroundTransparency = 1
			cardLabel.Text = cardData.name
			cardLabel.TextColor3 = Color3.fromRGB(0, 210, 180)
			cardLabel.TextSize = 11
			cardLabel.Font = Enum.Font.GothamBold
			cardLabel.TextXAlignment = Enum.TextXAlignment.Center
			cardLabel.TextScaled = true
			cardLabel.Parent = container
		end
		
		table.insert(DITB.CardBillboards, bb)
	end
	
	-- Listen for new players
	local function SetupListeners()
		for _, plr in ipairs(Players:GetPlayers()) do
			if plr ~= LocalPlayer then
				local charFolder = GetPlayerCharacterFolder(plr.Name)
				if charFolder then
					local cardsFolder = charFolder:FindFirstChild("Cards")
					if cardsFolder then
						cardsFolder.ChildAdded:Connect(function(card)
							if DITB.ShowCardsActive then
								task.wait(0.1)
								UpdatePlayerCardDisplay(plr.Name)
							end
						end)
						
						cardsFolder.ChildRemoved:Connect(function(card)
							if DITB.ShowCardsActive then
								UpdatePlayerCardDisplay(plr.Name)
							end
						end)
					end
				end
			end
		end
	end
	
	SetupListeners()
	
	-- Initial scan
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			UpdatePlayerCardDisplay(plr.Name)
		end
	end
	
	-- Main update loop
	task.spawn(function()
		while DITB.ShowCardsActive do
			task.wait(2)
			if DITB.ShowCardsActive then
				for _, plr in ipairs(Players:GetPlayers()) do
					if plr ~= LocalPlayer then
						UpdatePlayerCardDisplay(plr.Name)
					end
				end
			end
		end
		CleanupCardDisplays()
		ok("Card display stopped.")
	end)
end)

RegisterCommand("cardinfo", "Display all card information in terminal. Usage: cardinfo", function(args, print, ok, err, warn, info)
	PrintBlank()
	PrintLine("  Card Information", C.Accent)
	PrintDiv()
	
	local foundAny = false
	
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			local cards = GetPlayerCards(plr.Name)
			
			if #cards > 0 then
				foundAny = true
				PrintBlank()
				PrintLine("  " .. plr.Name .. " (" .. #cards .. " card" .. (#cards > 1 and "s" or "") .. ")", C.Text)
				PrintLine("  " .. string.rep("─", #plr.Name + 10), C.Muted)
				
				for _, cardData in ipairs(cards) do
					PrintLine("    • " .. cardData.name, C.Accent)
					if cardData.description ~= "" then
						PrintLine("      Description: " .. cardData.description, C.Dim)
					end
					if cardData.properties ~= "" then
						PrintLine("      Properties: " .. cardData.properties, C.Dim)
					end
				end
			end
		end
	end
	
	if not foundAny then
		PrintWarn("No cards found on any players.")
	end
	
	PrintBlank()
	PrintInfo("Use 'showcards' to display cards visually above players.")
	PrintBlank()
end)

RegisterCommand("autodefuse", "Auto defuse the bomb by cutting the correct wire. Usage: autodefuse", function(args, print, ok, err, warn, info)
	if DITB.AutoDefuseActive then
		DITB.AutoDefuseActive = false
		ok("Auto defuse disabled.")
		return
	end
	
	DITB.AutoDefuseActive = true
	ok("Auto defuse enabled. Waiting for bomb...")
	
	local function FindCorrectWire()
		local disarmBomb = workspace:FindFirstChild("DisarmBomb")
		if not disarmBomb then return nil end
		
		local wires = disarmBomb:FindFirstChild("Wires")
		if not wires then return nil end
		
		-- Check each wire color
		for _, wire in ipairs(wires:GetChildren()) do
			if wire:IsA("Folder") then
				local bad = wire:FindFirstChild("bad")
				-- The correct wire has Active = false
				if bad and bad:FindFirstChild("Active") then
					local activeValue = bad.Active
					if activeValue == false then
						return wire.Name -- This is the correct wire
					end
				end
			end
		end
		
		return nil
	end
	
	task.spawn(function()
		while DITB.AutoDefuseActive do
			local disarmBomb = workspace:FindFirstChild("DisarmBomb")
			
			if disarmBomb then
				local playerChosen = disarmBomb:FindFirstChild("PlayerChosen")
				local isActive = disarmBomb:FindFirstChild("isActive")
				
				-- Check if it's your turn and bomb is active
				if playerChosen and playerChosen.Value == LocalPlayer and isActive and isActive.Value then
					local correctWire = FindCorrectWire()
					
					if correctWire then
						ok("Cutting correct wire: " .. correctWire)
						pcall(function()
							game:GetService("ReplicatedStorage"):WaitForChild("Remote"):WaitForChild("CutWire"):FireServer(correctWire)
						end)
						task.wait(1)
					else
						warn("Could not determine correct wire")
					end
				end
			end
			
			task.wait(0.1)
		end
		ok("Auto defuse stopped.")
	end)
end)

RegisterCommand("wirecheck", "Show which wire is safe to cut. Usage: wirecheck", function(args, print, ok, err, warn, info)
	PrintBlank()
	PrintLine("  Wire Status", C.Accent)
	PrintDiv()
	
	local disarmBomb = workspace:FindFirstChild("DisarmBomb")
	if not disarmBomb then
		PrintErr("DisarmBomb not found in workspace.")
		PrintBlank()
		return
	end
	
	local wires = disarmBomb:FindFirstChild("Wires")
	if not wires then
		PrintErr("Wires folder not found.")
		PrintBlank()
		return
	end
	
	local correctWire = nil
	
	for _, wire in ipairs(wires:GetChildren()) do
		if wire:IsA("Folder") then
			local bad = wire:FindFirstChild("bad")
			if bad and bad:FindFirstChild("Active") then
				local isWrong = bad.Active
				local status = isWrong and "❌ WRONG" or "✓ CORRECT"
				local color = isWrong and C.Red or C.Green
				
				PrintLine("  " .. wire.Name .. "  " .. status, color)
				
				if not isWrong then
					correctWire = wire.Name
				end
			end
		end
	end
	
	PrintBlank()
	if correctWire then
		PrintOk("Cut the " .. correctWire .. " wire!")
	end
	PrintBlank()
end)

RegisterCommand("nocturnal", "Toggle night vision - see in the dark. Usage: nocturnal", function(args, print, ok, err, warn, info)
	if DITB.NocturnalActive then
		DITB.NocturnalActive = false
		
		-- Restore normal fog
		pcall(function()
			game.Lighting.FogEnd = 100000
			game.Lighting.ColorCorrection.TintColor = Color3.fromRGB(255, 255, 255)
		end)
		
		ok("Night vision disabled.")
		return
	end
	
	DITB.NocturnalActive = true
	ok("Night vision enabled. You can now see in the dark.")
	
	-- Apply night vision settings
	pcall(function()
		game.Lighting.FogEnd = 45
		game.Lighting.ColorCorrection.TintColor = Color3.fromRGB(122, 206, 116)
	end)
	
	-- Keep night vision active
	task.spawn(function()
		while DITB.NocturnalActive do
			pcall(function()
				game.Lighting.FogEnd = 45
				game.Lighting.ColorCorrection.TintColor = Color3.fromRGB(122, 206, 116)
			end)
			task.wait(0.5)
		end
	end)
end)

RegisterCommand("autosaw", "Toggle auto saw mode. Rapidly clicks saw buttons. Usage: autosaw / autosaw speed <0.05-0.5>", function(args, print, ok, err, warn, info)
	if DITB.AutoSawActive then
		DITB.AutoSawActive = false
		if DITB.AutoSawLoop then
			DITB.AutoSawLoop = nil
		end
		ok("Auto saw disabled.")
		return
	end

	local speed = 0.08
	
	if args[1] then
		local sub = args[1]:lower()
		if sub == "speed" then
			local v = tonumber(args[2])
			if not v or v < 0.05 or v > 0.5 then
				err("Usage: autosaw speed <0.05-0.5>")
				return
			end
			speed = v
			ok("Auto saw speed set to " .. v .. " seconds")
			return
		end
	end

	DITB.AutoSawActive = true
	ok("Auto saw enabled. Speed: " .. speed .. "s between button clicks")
	info("Will click Crit/React buttons when Saw UI appears")

	DITB.AutoSawLoop = true
	task.spawn(function()
		while DITB.AutoSawActive and DITB.AutoSawLoop do
			-- Find the Saw UI
			local playerGui = LocalPlayer:FindFirstChild("PlayerGui")
			if playerGui then
				local delayedSaw = playerGui:FindFirstChild("DelayedSaw")
				
				if delayedSaw then
					local critBtn = delayedSaw:FindFirstChild("Crit")
					local reactBtn = delayedSaw:FindFirstChild("React")
					
					-- Click Crit button if visible
					if critBtn and critBtn.Visible then
						pcall(function()
							critBtn:GetPropertyChangedSignal("Parent"):Wait(0.001)
							critBtn.MouseButton1Up:Fire()
							info("Clicked Crit button")
						end)
					end
					
					-- Click React button if visible
					if reactBtn and reactBtn.Visible then
						pcall(function()
							reactBtn:GetPropertyChangedSignal("Parent"):Wait(0.001)
							reactBtn.MouseButton1Up:Fire()
							info("Clicked React button")
						end)
					end
				end
			end
			
			task.wait(speed)
		end
		ok("Auto saw stopped.")
	end)
end)

RegisterCommand("quicktime", "Auto react to quicktime prompts by clicking buttons. Usage: quicktime / quicktime accuracy <0.1-0.9>", function(args, print, ok, err, warn, info)
	if DITB.QuickTimeActive then
		DITB.QuickTimeActive = false
		if DITB.QuickTimeLoop then
			DITB.QuickTimeLoop = nil
		end
		ok("QuickTime auto-react disabled.")
		return
	end

	local accuracy = 0.7
	
	if args[1] then
		local sub = args[1]:lower()
		if sub == "accuracy" then
			local v = tonumber(args[2])
			if not v or v < 0.1 or v > 0.9 then
				err("Usage: quicktime accuracy <0.1-0.9>")
				return
			end
			accuracy = v
			ok("QuickTime accuracy set to " .. math.floor(v * 100) .. "%")
			return
		end
	end

	DITB.QuickTimeActive = true
	ok("QuickTime auto-react enabled. Accuracy: " .. math.floor(accuracy * 100) .. "%")
	info("Will click React/Wrong buttons when QuickTime UI appears")

	DITB.QuickTimeLoop = true
	task.spawn(function()
		while DITB.QuickTimeActive and DITB.QuickTimeLoop do
			-- Find the QuickTime UI
			local playerGui = LocalPlayer:FindFirstChild("PlayerGui")
			if playerGui then
				local quickTime = playerGui:FindFirstChild("QuickTime")
				
				if quickTime then
					local reactBtn = quickTime:FindFirstChild("React")
					local wrongBtn = quickTime:FindFirstChild("Wrong")
					
					-- Randomly choose React or Wrong button based on accuracy
					if math.random() <= accuracy then
						-- Click React button (correct)
						if reactBtn and reactBtn.Visible then
							pcall(function()
								reactBtn.MouseButton1Up:Fire()
								info("QuickTime - Clicked React (correct)")
							end)
						end
					else
						-- Click Wrong button (miss intentionally)
						if wrongBtn and wrongBtn.Visible then
							pcall(function()
								wrongBtn.MouseButton1Up:Fire()
								info("QuickTime - Clicked Wrong (missed)")
							end)
						end
					end
				end
			end
			
			task.wait(0.05)
		end
		ok("QuickTime auto-react stopped.")
	end)
end)

RegisterCommand("splitsteal", "Display Split/Steal choices above player nametags. Usage: splitsteal", function(args, print, ok, err, warn, info)
	if DITB.SplitStealActive then
		CleanupSplitStealDisplay()
		DITB.SplitStealActive = false
		ok("Split/Steal display disabled.")
		return
	end
	
	DITB.SplitStealActive = true
	ok("Split/Steal display enabled. Showing player choices above nametags...")
	info("Red = Steal  |  Green = Split")
	
	-- Helper to get all players in SplitOrSteal
	local function GetSplitStealPlayers()
		local splitOrSteal = workspace:FindFirstChild("SplitOrSteal")
		if not splitOrSteal then return {}, {} end
		
		local splits = {}
		local steals = {}
		
		-- Check Player1 folder (Split)
		local player1 = splitOrSteal:FindFirstChild("Player1")
		if player1 then
			for _, child in ipairs(player1:GetChildren()) do
				if child:IsA("Folder") then
					table.insert(splits, child.Name)
				end
			end
		end
		
		-- Check Player2 folder (Steal)
		local player2 = splitOrSteal:FindFirstChild("Player2")
		if player2 then
			for _, child in ipairs(player2:GetChildren()) do
				if child:IsA("Folder") then
					table.insert(steals, child.Name)
				end
			end
		end
		
		return splits, steals
	end
	
	-- Helper to find player's nametag
	local function GetPlayerNametag(playerName)
		local splitOrSteal = workspace:FindFirstChild("SplitOrSteal")
		if not splitOrSteal then return nil end
		
		local nametags = splitOrSteal:FindFirstChild("Nametags")
		if not nametags then return nil end
		
		for _, nametag in ipairs(nametags:GetChildren()) do
			if nametag.Name == playerName then
				return nametag
			end
		end
		return nil
	end
	
	-- Create indicator above player nametag
	local function CreateChoiceIndicator(playerName, choice)
		local nametag = GetPlayerNametag(playerName)
		if not nametag or not nametag.Adornee then return nil end
		
		-- Create billboard GUI above nametag
		local bb = Instance.new("BillboardGui")
		bb.Name = playerName .. "_ChoiceIndicator"
		bb.Size = UDim2.new(0, 60, 0, 30)
		bb.StudsOffset = Vector3.new(0, 3.5, 0)
		bb.MaxDistance = 150
		bb.AlwaysOnTop = true
		bb.ResetOnSpawn = false
		bb.Adornee = nametag.Adornee
		bb.Parent = workspace
		
		-- Color based on choice
		local bgColor = choice == "Split" and Color3.fromRGB(50, 200, 50) or Color3.fromRGB(255, 80, 80)
		local choiceSymbol = choice == "Split" and "✓ SPLIT" or "✕ STEAL"
		
		-- Container
		local container = Instance.new("Frame")
		container.Size = UDim2.new(1, 0, 1, 0)
		container.BackgroundColor3 = bgColor
		container.BorderSizePixel = 0
		container.Parent = bb
		
		local corner = Instance.new("UICorner")
		corner.CornerRadius = UDim.new(0, 4)
		corner.Parent = container
		
		-- Text label
		local textLabel = Instance.new("TextLabel")
		textLabel.Size = UDim2.new(1, 0, 1, 0)
		textLabel.BackgroundTransparency = 1
		textLabel.Text = choiceSymbol
		textLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
		textLabel.TextSize = 12
		textLabel.Font = Enum.Font.GothamBold
		textLabel.TextXAlignment = Enum.TextXAlignment.Center
		textLabel.TextYAlignment = Enum.TextYAlignment.Center
		textLabel.Parent = container
		
		table.insert(DITB.SplitStealIndicators, bb)
		return bb
	end
	
	-- Update all indicators
	local function UpdateIndicators()
		-- Remove old indicators
		for i = #DITB.SplitStealIndicators, 1, -1 do
			local bb = DITB.SplitStealIndicators[i]
			if bb and bb.Parent then
				pcall(function() bb:Destroy() end)
			end
			table.remove(DITB.SplitStealIndicators, i)
		end
		
		-- Get current choices
		local splits, steals = GetSplitStealPlayers()
		
		-- Create indicators for splits (green)
		for _, playerName in ipairs(splits) do
			CreateChoiceIndicator(playerName, "Split")
		end
		
		-- Create indicators for steals (red)
		for _, playerName in ipairs(steals) do
			CreateChoiceIndicator(playerName, "Steal")
		end
		
		-- Print summary
		if #splits > 0 or #steals > 0 then
			local splitStr = #splits > 0 and table.concat(splits, ", ") or "None"
			local stealStr = #steals > 0 and table.concat(steals, ", ") or "None"
			info("Splits: " .. splitStr .. "  |  Steals: " .. stealStr)
		end
	end
	
	-- Listen for SplitOrSteal changes
	local function SetupListeners()
		local splitOrSteal = workspace:FindFirstChild("SplitOrSteal")
		if not splitOrSteal then
			task.wait(1)
			if DITB.SplitStealActive then
				SetupListeners()
			end
			return
		end
		
		-- Listen for Player1 changes (Split)
		local player1 = splitOrSteal:FindFirstChild("Player1")
		if player1 then
			player1.ChildAdded:Connect(function(child)
				if DITB.SplitStealActive then
					task.wait(0.1)
					UpdateIndicators()
					info(child.Name .. " chose SPLIT")
				end
			end)
			
			player1.ChildRemoved:Connect(function(child)
				if DITB.SplitStealActive then
					UpdateIndicators()
				end
			end)
		end
		
		-- Listen for Player2 changes (Steal)
		local player2 = splitOrSteal:FindFirstChild("Player2")
		if player2 then
			player2.ChildAdded:Connect(function(child)
				if DITB.SplitStealActive then
					task.wait(0.1)
					UpdateIndicators()
					info(child.Name .. " chose STEAL")
				end
			end)
			
			player2.ChildRemoved:Connect(function(child)
				if DITB.SplitStealActive then
					UpdateIndicators()
				end
			end)
		end
	end
	
	SetupListeners()
	UpdateIndicators()
	
	-- Update loop
	task.spawn(function()
		while DITB.SplitStealActive do
			task.wait(2)
			if DITB.SplitStealActive then
				UpdateIndicators()
			end
		end
	end)
end)

-- Cleanup function
local function CleanupSplitStealDisplay()
	for i = #DITB.SplitStealIndicators, 1, -1 do
		local bb = DITB.SplitStealIndicators[i]
		if bb and bb.Parent then
			pcall(function() bb:Destroy() end)
		end
		table.remove(DITB.SplitStealIndicators, i)
	end
	DITB.SplitStealIndicators = {}
end


RegisterCommand("befriendly", "Auto send friendly messages to chat. Usage: befriendly <interval in seconds>", function(args, print, ok, err, warn, info)
	local interval = 15 -- Default interval in seconds
	
	if args[1] then
		local v = tonumber(args[1])
		if v and v >= 5 then
			interval = v
		else
			err("Usage: befriendly <interval in seconds, minimum 5>")
			return
		end
	end
	
	if DITB.BeFriendlyActive then
		DITB.BeFriendlyActive = false
		if DITB.BeFriendlyLoop then
			DITB.BeFriendlyLoop = nil
		end
		ok("Be friendly disabled.")
		return
	end
	
	DITB.BeFriendlyActive = true
	ok("Be friendly enabled. Sending messages every " .. interval .. " seconds.")
	info("Messages will be randomly selected from a friendly list.")
	
	local ChatService = game:GetService("Chat")
	
	DITB.BeFriendlyLoop = true
	task.spawn(function()
		while DITB.BeFriendlyActive and DITB.BeFriendlyLoop do
			task.wait(interval)
			
			if DITB.BeFriendlyActive then
				local randomMsg = DITB.BeFriendlyMessages[math.random(1, #DITB.BeFriendlyMessages)]
				pcall(function()
					ChatService:Chat(LocalPlayer.Character.Head, randomMsg, Enum.ChatColor.Blue)
				end)
				info("Sent: " .. randomMsg)
			end
		end
	end)
end)


-- // ── Criminality ───────────────────────────────────────────────────
RegisterGame("Criminality", {"crim", "criminality"}, {})

-- // ── Game commands ─────────────────────────────────────────────────
RegisterCommand("games", "List all supported games", function(args, print, ok, err, warn, info)
	PrintBlank()
	PrintLine("  Supported Games", C.Accent)
	PrintBlank()
	local seen = {}
	for key, entry in pairs(GameRegistry) do
		if not seen[entry.name] then
			seen[entry.name] = true
			PrintLine("  " .. entry.name .. "   " .. tostring(#entry.commands) .. " Command(s)", C.Text)
		end
	end
	PrintBlank()
	PrintLine("  Usage: game <name>   —   e.g.  game cos", C.Dim)
	PrintBlank()
end)

RegisterCommand("game", "Show commands for a supported game. Usage: game <name>", function(args, print, ok, err, warn, info)
	if #args == 0 then
		PrintErr("Usage: game <name>  —  e.g.  game blood zone")
		return
	end
	local query = table.concat(args, " "):lower()
	local entry = GameRegistry[query]
	if not entry then
		PrintErr("Game not found: '" .. query .. "'  —  type 'games' to list supported games")
		return
	end
	PrintBlank()
	PrintLine("  " .. entry.name, C.Accent)
	PrintDiv()
	if #entry.commands == 0 then
		PrintLine("  No commands registered yet for this game.", C.Dim)
	else
		local sections = {}
		for _, c in ipairs(entry.commands) do
			local section = c.section or "GENERAL"
			if not sections[section] then
				sections[section] = {}
			end
			table.insert(sections[section], c)
		end
		
		for _, section in ipairs({"COMBAT", "QOL", "UTILITY", "GENERAL"}) do
			if sections[section] then
				PrintBlank()
				PrintLine("  " .. section, C.Accent)
				for _, c in ipairs(sections[section]) do
					local prefix = (c.paid and "[PAID] " or "")
					local prefix_color = (c.paid and C.Yellow or C.Text)
					local cmd_display = prefix .. c.cmd
					PrintLine(string.format("  %s | %s", cmd_display, c.desc), (c.paid and C.Yellow or C.Text))
				end
			end
		end
	end
	PrintBlank()
end)

-- // ── Auto-resume on rejoin ─────────────────────────────────────────
task.delay(8, function()
	local function waitForCharacter()
		local timeout = 30
		local elapsed = 0
		while elapsed < timeout do
			local chars = workspace:FindFirstChild("Characters")
			if chars and chars:FindFirstChild(LocalPlayer.Name) then return true end
			task.wait(1)
			elapsed += 1
		end
		return false
	end

	local resumed = LoadResumeCommand()
	if resumed and resumed ~= "" then
		local ready = waitForCharacter()
		if not ready then
			PrintWarn("Character did not appear in time, skipping resume prompt.")
			return
		end

		task.wait(2)

		if AutoResumeEnabled then
			PrintOk("Auto-resuming: " .. resumed)
			ClearResumeCommand()
			Execute(resumed)
			return
		end

		lineOrder += 1
		local promptFrame = Instance.new("Frame")
		promptFrame.Size               = UDim2.new(1, 0, 0, 0)
		promptFrame.AutomaticSize      = Enum.AutomaticSize.Y
		promptFrame.BackgroundColor3   = C.Bg
		promptFrame.BorderSizePixel    = 0
		promptFrame.LayoutOrder        = lineOrder
		promptFrame.ZIndex             = 3
		promptFrame.Parent             = Output
		Corner(6, promptFrame)

		local promptStroke = Instance.new("UIStroke")
		promptStroke.Thickness = 1
		promptStroke.Color     = C.Border
		promptStroke.Parent    = promptFrame

		local promptPad = Instance.new("UIPadding")
		promptPad.PaddingTop    = UDim.new(0, 8)
		promptPad.PaddingBottom = UDim.new(0, 8)
		promptPad.PaddingLeft   = UDim.new(0, 10)
		promptPad.PaddingRight  = UDim.new(0, 10)
		promptPad.Parent        = promptFrame

		local promptLayout = Instance.new("UIListLayout")
		promptLayout.SortOrder = Enum.SortOrder.LayoutOrder
		promptLayout.Padding   = UDim.new(0, 6)
		promptLayout.Parent    = promptFrame

		local promptLbl = Instance.new("TextLabel")
		promptLbl.Size               = UDim2.new(1, 0, 0, 0)
		promptLbl.AutomaticSize      = Enum.AutomaticSize.Y
		promptLbl.BackgroundTransparency = 1
		promptLbl.Text               = "  [ INFO ]  Resume last command?   » " .. resumed
		promptLbl.TextColor3         = C.Yellow
		promptLbl.TextSize           = 13
		promptLbl.Font               = Enum.Font.Code
		promptLbl.TextXAlignment     = Enum.TextXAlignment.Left
		promptLbl.TextWrapped        = true
		promptLbl.LayoutOrder        = 1
		promptLbl.ZIndex             = 4
		promptLbl.Parent             = promptFrame

		local divider = Instance.new("Frame")
		divider.Size               = UDim2.new(1, 0, 0, 1)
		divider.BackgroundColor3   = C.Border
		divider.BorderSizePixel    = 0
		divider.LayoutOrder        = 2
		divider.ZIndex             = 4
		divider.Parent             = promptFrame

		local hintLbl = Instance.new("TextLabel")
		hintLbl.Size               = UDim2.new(1, 0, 0, 0)
		hintLbl.AutomaticSize      = Enum.AutomaticSize.Y
		hintLbl.BackgroundTransparency = 1
		hintLbl.Text               = "  Type [Y] to resume or [N] to dismiss."
		hintLbl.TextColor3         = C.Dim
		hintLbl.TextSize           = 12
		hintLbl.Font               = Enum.Font.Code
		hintLbl.TextXAlignment     = Enum.TextXAlignment.Left
		hintLbl.TextWrapped        = true
		hintLbl.LayoutOrder        = 3
		hintLbl.ZIndex             = 4
		hintLbl.Parent             = promptFrame

		local handled = false
		local resumeConn

		local function ClosePrompt()
			if handled then return end
			handled = true
			if resumeConn then
				resumeConn:Disconnect()
				resumeConn = nil
			end
			Tween(promptFrame, { Size = UDim2.new(1, 0, 0, 0) }, 0.15)
			task.delay(0.2, function()
				if promptFrame then
					promptFrame:Destroy()
				end
			end)
		end

		resumeConn = UserInputService.InputBegan:Connect(function(input, gpe)
			if gpe or handled then return end
			if input.KeyCode == Enum.KeyCode.Y then
				ClosePrompt()
				task.wait(0.05)
				PrintOk("Resuming: " .. resumed)
				ClearResumeCommand()
				Execute(resumed)
			elseif input.KeyCode == Enum.KeyCode.N then
				ClosePrompt()
				ClearResumeCommand()
				PrintInfo("Resume dismissed.")
			end
		end)

		task.defer(function()
			Output.CanvasPosition = Vector2.new(0, math.huge)
		end)
	end
end)

-- // ── Public API ────────────────────────────────────────────────────
return {
	Print           = PrintLine,
	PrintOk         = PrintOk,
	PrintErr        = PrintErr,
	PrintWarn       = PrintWarn,
	PrintInfo       = PrintInfo,
	PrintBlank      = PrintBlank,
	PrintDivider    = PrintDiv,
	Execute         = Execute,
	RegisterCommand = RegisterCommand,
	Colors          = C,
}
