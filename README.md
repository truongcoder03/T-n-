local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Cấu hình thông tin chủ script
local OWNER_NAME = "TRUONGCODER_03"
local SCRIPT_NAME = "TRUONGCODER_03 HUB"

if playerGui:FindFirstChild("TruongCoderBannerUI") then
	playerGui.TruongCoderBannerUI:Destroy()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "TruongCoderBannerUI"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.DisplayOrder = 999
screenGui.Parent = playerGui

-- Hàm kéo thả mượt cho cả Mobile & PC (phân biệt bấm nhẹ với kéo)
local function makeDraggable(frame, dragHandle, onDragStart, onDragEnd)
	dragHandle = dragHandle or frame
	local dragging = false
	local moved = false
	local dragInput, dragStart, startPos

	dragHandle.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			moved = false
			dragStart = input.Position
			startPos = frame.Position
			if onDragStart then onDragStart() end

			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
					if onDragEnd then
						onDragEnd(frame.Position, moved)
					end
				end
			end)
		end
	end)

	dragHandle.InputChanged:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
			dragInput = input
		end
	end)

	UserInputService.InputChanged:Connect(function(input)
		if dragging and input == dragInput then
			local delta = input.Position - dragStart
			if delta.Magnitude > 6 then
				moved = true
			end
			frame.Position = UDim2.new(
				startPos.X.Scale,
				startPos.X.Offset + delta.X,
				startPos.Y.Scale,
				startPos.Y.Offset + delta.Y
			)
		end
	end)
end

-- Lấy avatar người chơi
local avatarUrl = ""
task.spawn(function()
	local ok, content = pcall(function()
		return Players:GetUserThumbnailAsync(
			player.UserId,
			Enum.ThumbnailType.HeadShot,
			Enum.ThumbnailSize.Size150x150
		)
	end)
	if ok and content then
		avatarUrl = content
	end
end)

-- =========================================================
-- 1. BẢNG CHÀO MỪNG HIỆU ỨNG CỬA MỞ 2 CÁNH
-- =========================================================
local welcomeBox = Instance.new("Frame")
welcomeBox.Name = "WelcomeDoorBox"
welcomeBox.Size = UDim2.new(0, 385, 0, 140)
welcomeBox.Position = UDim2.new(0.5, 0, 0.5, 0)
welcomeBox.AnchorPoint = Vector2.new(0.5, 0.5)
welcomeBox.BackgroundColor3 = Color3.fromRGB(16, 18, 26)
welcomeBox.BorderSizePixel = 0
welcomeBox.ClipsDescendants = true
welcomeBox.Parent = screenGui

Instance.new("UICorner", welcomeBox).CornerRadius = UDim.new(0, 20)
local wStroke = Instance.new("UIStroke", welcomeBox)
wStroke.Color = Color3.fromRGB(90, 220, 255)
wStroke.Thickness = 2

local wGrad = Instance.new("UIGradient", welcomeBox)
wGrad.Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(20, 22, 34)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(40, 26, 58)),
})
wGrad.Rotation = 30

local wAvatarFrame = Instance.new("Frame")
wAvatarFrame.Size = UDim2.new(0, 74, 0, 74)
wAvatarFrame.Position = UDim2.new(0, 20, 0.5, -37)
wAvatarFrame.BackgroundColor3 = Color3.fromRGB(35, 40, 58)
wAvatarFrame.BorderSizePixel = 0
wAvatarFrame.Parent = welcomeBox

Instance.new("UICorner", wAvatarFrame).CornerRadius = UDim.new(1, 0)
local wAvStroke = Instance.new("UIStroke", wAvatarFrame)
wAvStroke.Color = Color3.fromRGB(255, 215, 110)
wAvStroke.Thickness = 2

local wAvatarImg = Instance.new("ImageLabel")
wAvatarImg.Size = UDim2.new(1, 0, 1, 0)
wAvatarImg.BackgroundTransparency = 1
wAvatarImg.ScaleType = Enum.ScaleType.Crop
wAvatarImg.Parent = wAvatarFrame

local wWelcomeTitle = Instance.new("TextLabel")
wWelcomeTitle.Size = UDim2.new(1, -112, 0, 26)
wWelcomeTitle.Position = UDim2.new(0, 106, 0, 20)
wWelcomeTitle.BackgroundTransparency = 1
wWelcomeTitle.Text = "CHÀO MỪNG " .. string.upper(player.DisplayName)
wWelcomeTitle.TextColor3 = Color3.fromRGB(255, 220, 115)
wWelcomeTitle.TextSize = 18
wWelcomeTitle.Font = Enum.Font.GothamBlack
wWelcomeTitle.TextXAlignment = Enum.TextXAlignment.Left
wWelcomeTitle.TextTruncate = Enum.TextTruncate.AtEnd
wWelcomeTitle.Parent = welcomeBox

local wSubText = Instance.new("TextLabel")
wSubText.Size = UDim2.new(1, -112, 0, 22)
wSubText.Position = UDim2.new(0, 106, 0, 49)
wSubText.BackgroundTransparency = 1
wSubText.Text = "Đang khởi chạy " .. SCRIPT_NAME .. " ✨"
wSubText.TextColor3 = Color3.fromRGB(165, 235, 255)
wSubText.TextSize = 14
wSubText.Font = Enum.Font.GothamMedium
wSubText.TextXAlignment = Enum.TextXAlignment.Left
wSubText.Parent = welcomeBox

local wOwnerBadge = Instance.new("TextLabel")
wOwnerBadge.Size = UDim2.new(1, -112, 0, 22)
wOwnerBadge.Position = UDim2.new(0, 106, 0, 75)
wOwnerBadge.BackgroundTransparency = 1
wOwnerBadge.Text = "⚡ Chủ Script: " .. OWNER_NAME
wOwnerBadge.TextColor3 = Color3.fromRGB(140, 255, 175)
wOwnerBadge.TextSize = 13
wOwnerBadge.Font = Enum.Font.GothamBold
wOwnerBadge.TextXAlignment = Enum.TextXAlignment.Left
wOwnerBadge.TextTruncate = Enum.TextTruncate.AtEnd
wOwnerBadge.Parent = welcomeBox

-- 2 cánh cửa mở ra hai bên
local leftDoor = Instance.new("Frame")
leftDoor.Name = "LeftDoor"
leftDoor.Size = UDim2.new(0.5, 0, 1, 0)
leftDoor.Position = UDim2.new(0, 0, 0, 0)
leftDoor.BackgroundColor3 = Color3.fromRGB(26, 30, 44)
leftDoor.BorderSizePixel = 0
leftDoor.ZIndex = 5
leftDoor.Parent = welcomeBox

local leftLine = Instance.new("Frame")
leftLine.Size = UDim2.new(0, 2, 1, 0)
leftLine.Position = UDim2.new(1, -2, 0, 0)
leftLine.BackgroundColor3 = Color3.fromRGB(90, 220, 255)
leftLine.BorderSizePixel = 0
leftLine.ZIndex = 6
leftLine.Parent = leftDoor

local rightDoor = Instance.new("Frame")
rightDoor.Name = "RightDoor"
rightDoor.Size = UDim2.new(0.5, 0, 1, 0)
rightDoor.Position = UDim2.new(0.5, 0, 0, 0)
rightDoor.BackgroundColor3 = Color3.fromRGB(26, 30, 44)
rightDoor.BorderSizePixel = 0
rightDoor.ZIndex = 5
rightDoor.Parent = welcomeBox

local rightLine = Instance.new("Frame")
rightLine.Size = UDim2.new(0, 2, 1, 0)
rightLine.Position = UDim2.new(0, 0, 0, 0)
rightLine.BackgroundColor3 = Color3.fromRGB(90, 220, 255)
rightLine.BorderSizePixel = 0
rightLine.ZIndex = 6
rightLine.Parent = rightDoor

-- =========================================================
-- 2. BẢNG TÊN GÓC TRÁI VIỀN CHẠY MÀU (NHẤN ĐỂ THU/MỞ)
-- =========================================================
local basePosition = UDim2.new(0, 16, 0, 118)
local FULL_SIZE = UDim2.new(0, 285, 0, 84)
local MINI_SIZE = UDim2.new(0, 54, 0, 54)

local rainbowColors = ColorSequence.new({
	ColorSequenceKeypoint.new(0, Color3.fromRGB(90, 220, 255)),
	ColorSequenceKeypoint.new(0.35, Color3.fromRGB(255, 110, 210)),
	ColorSequenceKeypoint.new(0.7, Color3.fromRGB(255, 215, 100)),
	ColorSequenceKeypoint.new(1, Color3.fromRGB(90, 220, 255)),
})

local bannerFrame = Instance.new("Frame")
bannerFrame.Name = "PlayerBanner"
bannerFrame.Size = FULL_SIZE
bannerFrame.Position = basePosition
bannerFrame.BackgroundColor3 = Color3.fromRGB(20, 22, 30)
bannerFrame.BackgroundTransparency = 0.08
bannerFrame.BorderSizePixel = 0
bannerFrame.ClipsDescendants = true
bannerFrame.Visible = false
bannerFrame.Parent = screenGui

local bannerCorner = Instance.new("UICorner", bannerFrame)
bannerCorner.CornerRadius = UDim.new(0, 16)

local bStroke = Instance.new("UIStroke", bannerFrame)
bStroke.Thickness = 2.2
bStroke.Color = Color3.fromRGB(255, 255, 255)

local borderGradient = Instance.new("UIGradient", bStroke)
borderGradient.Color = rainbowColors

-- Khung nội dung bên trong (ẩn khi thu gọn thành vòng tròn)
local contentHolder = Instance.new("Frame")
contentHolder.Name = "ContentHolder"
contentHolder.Size = UDim2.new(1, 0, 1, 0)
contentHolder.BackgroundTransparency = 1
contentHolder.Parent = bannerFrame

local bAvatarFrame = Instance.new("Frame")
bAvatarFrame.Size = UDim2.new(0, 62, 0, 62)
bAvatarFrame.Position = UDim2.new(0, 10, 0.5, -31)
bAvatarFrame.BackgroundColor3 = Color3.fromRGB(36, 150, 160)
bAvatarFrame.BorderSizePixel = 0
bAvatarFrame.Parent = contentHolder

Instance.new("UICorner", bAvatarFrame).CornerRadius = UDim.new(1, 0)
local bAvStroke = Instance.new("UIStroke", bAvatarFrame)
bAvStroke.Color = Color3.fromRGB(255, 215, 110)
bAvStroke.Thickness = 1.6

local bAvatarImg = Instance.new("ImageLabel")
bAvatarImg.Size = UDim2.new(1, 0, 1, 0)
bAvatarImg.BackgroundTransparency = 1
bAvatarImg.ScaleType = Enum.ScaleType.Crop
bAvatarImg.Parent = bAvatarFrame

local bName = Instance.new("TextLabel")
bName.Size = UDim2.new(1, -92, 0, 22)
bName.Position = UDim2.new(0, 82, 0, 10)
bName.BackgroundTransparency = 1
bName.Text = "★ " .. player.DisplayName
bName.TextColor3 = Color3.fromRGB(255, 215, 110)
bName.TextSize = 16
bName.Font = Enum.Font.GothamBold
bName.TextXAlignment = Enum.TextXAlignment.Left
bName.TextTruncate = Enum.TextTruncate.AtEnd
bName.Parent = contentHolder

local bUser = Instance.new("TextLabel")
bUser.Size = UDim2.new(1, -92, 0, 18)
bUser.Position = UDim2.new(0, 82, 0, 33)
bUser.BackgroundTransparency = 1
bUser.Text = "@" .. player.Name
bUser.TextColor3 = Color3.fromRGB(165, 170, 190)
bUser.TextSize = 13
bUser.Font = Enum.Font.GothamMedium
bUser.TextXAlignment = Enum.TextXAlignment.Left
bUser.TextTruncate = Enum.TextTruncate.AtEnd
bUser.Parent = contentHolder

local bOwner = Instance.new("TextLabel")
bOwner.Size = UDim2.new(1, -92, 0, 20)
bOwner.Position = UDim2.new(0, 82, 0, 54)
bOwner.BackgroundTransparency = 1
bOwner.Text = "⚡ " .. OWNER_NAME
bOwner.TextColor3 = Color3.fromRGB(115, 235, 175)
bOwner.TextSize = 12
bOwner.Font = Enum.Font.GothamBold
bOwner.TextXAlignment = Enum.TextXAlignment.Left
bOwner.TextTruncate = Enum.TextTruncate.AtEnd
bOwner.Parent = contentHolder

-- Icon avatar hiện khi thu gọn thành nút tròn
local miniAvatarImg = Instance.new("ImageLabel")
miniAvatarImg.Name = "MiniAvatar"
miniAvatarImg.Size = UDim2.new(1, 0, 1, 0)
miniAvatarImg.BackgroundTransparency = 1
miniAvatarImg.ScaleType = Enum.ScaleType.Crop
miniAvatarImg.Visible = false
miniAvatarImg.Parent = bannerFrame

-- Nút trong suốt phủ bề mặt để bắt click mở/thu mà vẫn cho kéo thả
local toggleTrigger = Instance.new("TextButton")
toggleTrigger.Name = "ToggleTrigger"
toggleTrigger.Size = UDim2.new(1, 0, 1, 0)
toggleTrigger.BackgroundTransparency = 1
toggleTrigger.Text = ""
toggleTrigger.ZIndex = 10
toggleTrigger.Parent = bannerFrame

local isExpanded = true
local isAnimatingSize = false
local isDragging = false
local animClock = 0

local function setExpandedState(expand)
	if isAnimatingSize then return end
	isAnimatingSize = true
	isExpanded = expand

	if expand then
		miniAvatarImg.Visible = false
		local tweenCorner = TweenService:Create(bannerCorner, TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { CornerRadius = UDim.new(0, 16) })
		local tweenSize = TweenService:Create(bannerFrame, TweenInfo.new(0.25, Enum.EasingStyle.Back, Enum.EasingDirection.Out), { Size = FULL_SIZE })
		tweenCorner:Play()
		tweenSize:Play()
		tweenSize.Completed:Connect(function()
			contentHolder.Visible = true
			isAnimatingSize = false
		end)
	else
		contentHolder.Visible = false
		local tweenCorner = TweenService:Create(bannerCorner, TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), { CornerRadius = UDim.new(1, 0) })
		local tweenSize = TweenService:Create(bannerFrame, TweenInfo.new(0.22, Enum.EasingStyle.Quad, Enum.EasingDirection.In), { Size = MINI_SIZE })
		tweenCorner:Play()
		tweenSize:Play()
		tweenSize.Completed:Connect(function()
			miniAvatarImg.Visible = true
			isAnimatingSize = false
		end)
	end
end

-- Viền chạy màu & chuyển động nhấp nhô nhẹ
RunService.RenderStepped:Connect(function(dt)
	if not screenGui.Parent then return end
	animClock += dt

	borderGradient.Rotation = (animClock * 95) % 360

	if bannerFrame.Visible and not isDragging then
		local bobOffset = math.sin(animClock * 2.4) * 3
		bannerFrame.Position = UDim2.new(
			basePosition.X.Scale,
			basePosition.X.Offset,
			basePosition.Y.Scale,
			basePosition.Y.Offset + bobOffset
		)
	end
end)

local wasDragged = false
makeDraggable(bannerFrame, toggleTrigger, function()
	isDragging = true
	wasDragged = false
end, function(finalPos, moved)
	basePosition = finalPos
	wasDragged = moved
	isDragging = false
end)

-- Nhấn nhẹ (không kéo) sẽ đổi trạng thái mở <-> thu
toggleTrigger.MouseButton1Click:Connect(function()
	if wasDragged then return end
	setExpandedState(not isExpanded)
end)

-- Gán avatar khi tải xong
task.spawn(function()
	while avatarUrl == "" and screenGui.Parent do
		task.wait(0.1)
	end
	if avatarUrl ~= "" then
		wAvatarImg.Image = avatarUrl
		bAvatarImg.Image = avatarUrl
		miniAvatarImg.Image = avatarUrl
	end
end)

-- =========================================================
-- 3. CHẠY HIỆU ỨNG MỞ CỬA -> HIỆN BẢNG TÊN
-- =========================================================
task.spawn(function()
	task.wait(0.35)

	local openLeft = TweenService:Create(
		leftDoor,
		TweenInfo.new(0.75, Enum.EasingStyle.Quart, Enum.EasingDirection.Out),
		{ Position = UDim2.new(-0.55, 0, 0, 0) }
	)
	local openRight = TweenService:Create(
		rightDoor,
		TweenInfo.new(0.75, Enum.EasingStyle.Quart, Enum.EasingDirection.Out),
		{ Position = UDim2.new(1.05, 0, 0, 0) }
	)
	openLeft:Play()
	openRight:Play()
	openLeft.Completed:Wait()

	task.wait(2.1)

	local closeLeft = TweenService:Create(
		leftDoor,
		TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
		{ Position = UDim2.new(0, 0, 0, 0) }
	)
	local closeRight = TweenService:Create(
		rightDoor,
		TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
		{ Position = UDim2.new(0.5, 0, 0, 0) }
	)
	closeLeft:Play()
	closeRight:Play()
	closeLeft.Completed:Wait()

	local shrinkBox = TweenService:Create(
		welcomeBox,
		TweenInfo.new(0.25, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
		{ Size = UDim2.new(0, 0, 0, 0) }
	)
	shrinkBox:Play()
	shrinkBox.Completed:Wait()
	welcomeBox:Destroy()

	isDragging = true
	bannerFrame.Position = UDim2.new(0, -320, 0, basePosition.Y.Offset)
	bannerFrame.Visible = true
	local slideIn = TweenService:Create(
		bannerFrame,
		TweenInfo.new(0.4, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
		{ Position = basePosition }
	)
	slideIn:Play()
	slideIn.Completed:Wait()
	isDragging = false
end)