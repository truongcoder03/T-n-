local Players = game:GetService("Players")
local TS = game:GetService("TweenService")
local RS = game:GetService("RunService")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local pg = player:WaitForChild("PlayerGui")
local rng = Random.new()

_G.SkyWar = false

local OWNER = "TRUONGCODER_03"

-- CLEAN OLD VERSION

for _, name in ipairs({
    "TruongTest",
    "TruongCoderBannerUI",
    "TruongCoderV3"
}) do
    local old = pg:FindFirstChild(name)
    if old then old:Destroy() end
end

for _, name in ipairs({
    "GalaxySkyHD",
    "TruongCoderGalaxyHD",
    "SkyTest",
    "TruongGalaxyV3"
}) do
    local old = workspace:FindFirstChild(name)
    if old then old:Destroy() end
end

-- MAIN GUI

local gui = Instance.new("ScreenGui")
gui.Name = "TruongCoderV3"
gui.ResetOnSpawn = false
gui.DisplayOrder = 999
gui.Parent = pg

local function corner(obj, radius)
    local c = Instance.new("UICorner", obj)
    c.CornerRadius = UDim.new(0, radius)
    return c
end

local function label(parent, text, size, pos, color)
    local l = Instance.new("TextLabel")
    l.BackgroundTransparency = 1
    l.Size = size
    l.Position = pos
    l.Text = text
    l.TextColor3 = color
    l.Font = Enum.Font.GothamBold
    l.TextSize = 14
    l.TextTruncate = Enum.TextTruncate.AtEnd
    l.Parent = parent
    return l
end

local avatar = "rbxthumb://type=AvatarHeadShot&id="
    ..player.UserId.."&w=150&h=150"

-- WELCOME DOORS

local welcome = Instance.new("Frame", gui)
welcome.Size = UDim2.fromOffset(350, 130)
welcome.Position = UDim2.fromScale(0.5, 0.5)
welcome.AnchorPoint = Vector2.new(0.5, 0.5)
welcome.BackgroundColor3 = Color3.fromRGB(16,18,28)
welcome.ClipsDescendants = true
corner(welcome, 18)

local ws = Instance.new("UIStroke", welcome)
ws.Color = Color3.fromRGB(80,220,255)
ws.Thickness = 2

local wa = Instance.new("ImageLabel", welcome)
wa.Size = UDim2.fromOffset(76,76)
wa.Position = UDim2.fromOffset(15,27)
wa.BackgroundTransparency = 1
wa.Image = avatar
corner(wa,38)

label(
    welcome,
    "CHÀO MỪNG "..player.DisplayName,
    UDim2.fromOffset(245,30),
    UDim2.fromOffset(98,18),
    Color3.fromRGB(255,215,100)
)

label(
    welcome,
    "GALAXY MAX HD V3",
    UDim2.fromOffset(245,30),
    UDim2.fromOffset(98,48),
    Color3.fromRGB(100,220,255)
)

label(
    welcome,
    "OWNER: "..OWNER,
    UDim2.fromOffset(245,30),
    UDim2.fromOffset(98,78),
    Color3.fromRGB(100,255,170)
)

local left = Instance.new("Frame", welcome)
left.Size = UDim2.fromScale(0.5,1)
left.BackgroundColor3 = Color3.fromRGB(25,30,45)
left.BorderSizePixel = 0
left.ZIndex = 5

local right = left:Clone()
right.Position = UDim2.fromScale(0.5,0)
right.Parent = welcome

-- MAIN BANNER

local banner = Instance.new("Frame", gui)
banner.Size = UDim2.fromOffset(285,110)
banner.Position = UDim2.fromOffset(16,115)
banner.BackgroundColor3 = Color3.fromRGB(18,20,30)
banner.ClipsDescendants = true
banner.Visible = false

local bc = corner(banner,16)

local stroke = Instance.new("UIStroke",banner)
stroke.Thickness = 2.5
stroke.Color = Color3.new(1,1,1)

local gradient = Instance.new("UIGradient",stroke)
gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(
        0,Color3.fromRGB(0,230,255)
    ),
    ColorSequenceKeypoint.new(
        0.33,Color3.fromRGB(200,70,255)
    ),
    ColorSequenceKeypoint.new(
        0.66,Color3.fromRGB(255,190,60)
    ),
    ColorSequenceKeypoint.new(
        1,Color3.fromRGB(0,230,255)
    )
})

local icon = Instance.new("ImageLabel",banner)
icon.Size = UDim2.fromOffset(54,54)
icon.Position = UDim2.fromOffset(8,8)
icon.BackgroundTransparency = 1
icon.Image = avatar
corner(icon,27)

local content = Instance.new("Frame",banner)
content.Size = UDim2.fromScale(1,1)
content.BackgroundTransparency = 1

label(
    content,
    player.DisplayName,
    UDim2.fromOffset(205,22),
    UDim2.fromOffset(72,8),
    Color3.fromRGB(255,215,100)
)

label(
    content,
    "@"..player.Name,
    UDim2.fromOffset(205,20),
    UDim2.fromOffset(72,30),
    Color3.fromRGB(180,190,210)
)

label(
    content,
    OWNER.." HUB",
    UDim2.fromOffset(205,20),
    UDim2.fromOffset(72,48),
    Color3.fromRGB(100,255,170)
)

local skyOn = true

local skyButton = Instance.new("TextButton",content)
skyButton.Size = UDim2.fromOffset(265,30)
skyButton.Position = UDim2.fromOffset(10,73)
skyButton.BackgroundColor3 = Color3.fromRGB(25,100,85)
skyButton.Text = "GALAXY SKY: ON"
skyButton.TextColor3 = Color3.new(1,1,1)
skyButton.Font = Enum.Font.GothamBold
skyButton.TextSize = 14
corner(skyButton,9)

-- DRAG AND MINIMIZE

local handle = Instance.new("TextButton",banner)
handle.Size = UDim2.new(1,0,0,70)
handle.BackgroundTransparency = 1
handle.Text = ""
handle.ZIndex = 10

local expanded = true
local dragging = false
local moved = false
local startInput
local startPosition
local activeInput

handle.InputBegan:Connect(function(input)
    local kind = input.UserInputType

    if kind == Enum.UserInputType.Touch
        or kind == Enum.UserInputType.MouseButton1 then

        dragging = true
        moved = false
        startInput = input.Position
        startPosition = banner.Position
        activeInput = input

        input.Changed:Connect(function()
            if input.UserInputState
                == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

UIS.InputChanged:Connect(function(input)
    if not dragging or not gui.Parent then
        return
    end

    if input == activeInput
        or input.UserInputType
        == Enum.UserInputType.MouseMovement then

        local delta = input.Position - startInput

        if delta.Magnitude > 6 then
            moved = true
        end

        banner.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

handle.Activated:Connect(function()
    if moved then return end

    expanded = not expanded
    content.Visible = expanded

    local size = expanded
        and UDim2.fromOffset(285,110)
        or UDim2.fromOffset(70,70)

    bc.CornerRadius = expanded
        and UDim.new(0,16)
        or UDim.new(1,0)

    TS:Create(
        banner,
        TweenInfo.new(0.25),
        {Size = size}
    ):Play()
end)

-- SHOW WELCOME

task.spawn(function()
    task.wait(0.3)

    TS:Create(
        left,
        TweenInfo.new(0.7),
        {Position = UDim2.fromScale(-0.5,0)}
    ):Play()

    TS:Create(
        right,
        TweenInfo.new(0.7),
        {Position = UDim2.fromScale(1,0)}
    ):Play()

    task.wait(2.5)

    if welcome.Parent then
        welcome:Destroy()
    end

    if banner.Parent then
        banner.Visible = true
    end
end)

-- GALAXY EFFECT SYSTEM

local skyFolder = Instance.new("Folder",workspace)
skyFolder.Name = "TruongGalaxyV3"

local METEOR_COUNT = 80
local STAR_COUNT = 200

local colors = {
    Color3.fromRGB(255,255,255),
    Color3.fromRGB(100,200,255),
    Color3.fromRGB(170,100,255),
    Color3.fromRGB(70,255,235),
    Color3.fromRGB(255,210,140)
}

local meteors = {}
local stars = {}

local function part(name,size,color)
    local p = Instance.new("Part")
    p.Name = name
    p.Size = size
    p.Color = color
    p.Material = Enum.Material.Neon
    p.Anchored = true
    p.CanCollide = false
    p.CanTouch = false
    p.CanQuery = false
    p.CastShadow = false
    p.Parent = skyFolder
    return p
end

local function resetMeteor(m)
    local angle = rng:NextNumber(0,math.pi*2)
    local radius = rng:NextNumber(100,420)

    m.offset = Vector3.new(
        math.cos(angle)*radius,
        rng:NextNumber(180,350),
        math.sin(angle)*radius
    )

    m.velocity = Vector3.new(
        rng:NextNumber(-140,-90),
        rng:NextNumber(-45,-25),
        rng:NextNumber(10,35)
    )

    m.age = 0
    m.life = rng:NextNumber(1.5,3.5)
end

local skyOK, skyError = pcall(function()

    -- STATIC TWINKLING STARS

    for i = 1, STAR_COUNT do
        local angle = rng:NextNumber(0,math.pi*2)
        local height = rng:NextNumber(120,420)
        local radius = rng:NextNumber(100,500)
        local size = rng:NextNumber(0.4,1.4)

        local p = part(
            "GalaxyStar",
            Vector3.new(size,size,size),
            colors[rng:NextInteger(1,#colors)]
        )

        p.Shape = Enum.PartType.Ball

        stars[i] = {
            p = p,
            offset = Vector3.new(
                math.cos(angle)*radius,
                height,
                math.sin(angle)*radius
            ),
            phase = rng:NextNumber(0,6.28)
        }
    end

    -- SHOOTING STARS

    for i = 1, METEOR_COUNT do
        local color =
            colors[rng:NextInteger(1,#colors)]

        local p = part(
            "ShootingStar",
            Vector3.new(0.9,0.9,0.9),
            color
        )

        p.Shape = Enum.PartType.Ball

        local a = Instance.new("Attachment",p)
        a.Position = Vector3.new(0,0.45,0)

        local b = Instance.new("Attachment",p)
        b.Position = Vector3.new(0,-0.45,0)

        local trail = Instance.new("Trail",p)
        trail.Attachment0 = a
        trail.Attachment1 = b
        trail.Lifetime = 0.65
        trail.FaceCamera = true
        trail.LightEmission = 1
        trail.LightInfluence = 0

        trail.Color = ColorSequence.new(
            Color3.new(1,1,1),
            color
        )

        trail.Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0,0),
            NumberSequenceKeypoint.new(0.4,0.25),
            NumberSequenceKeypoint.new(1,1)
        })

        trail.WidthScale = NumberSequence.new({
            NumberSequenceKeypoint.new(0,1),
            NumberSequenceKeypoint.new(1,0)
        })

        local m = {
            p = p,
            trail = trail
        }

        resetMeteor(m)
        m.age = rng:NextNumber(0,m.life)
        meteors[i] = m
    end
end)

if not skyOK then
    skyOn = false
    skyButton.Text = "SKY ERROR - CHECK LOG"
    warn("GALAXY ERROR: "..tostring(skyError))
end

-- SKY TOGGLE

skyButton.Activated:Connect(function()

    if not skyOK then return end

    skyOn = not skyOn

    skyButton.Text = skyOn
        and "GALAXY SKY: ON"
        or "GALAXY SKY: OFF"

    skyButton.BackgroundColor3 = skyOn
        and Color3.fromRGB(25,100,85)
        or Color3.fromRGB(110,40,50)

    for _, s in ipairs(stars) do
        s.p.Transparency = skyOn and 0 or 1
    end

    for _, m in ipairs(meteors) do
        m.p.Transparency = skyOn and 0 or 1
        m.trail.Enabled = skyOn
        m.trail:Clear()
    end
end)

-- RENDER ENGINE

local clock = 0
local connection

connection = RS.RenderStepped:Connect(function(dt)

    if not gui.Parent then
        connection:Disconnect()

        if skyFolder.Parent then
            skyFolder:Destroy()
        end

        return
    end

    clock = clock + dt
    gradient.Rotation = (clock*110)%360

    if not skyOn or not skyFolder.Parent then
        return
    end

    local camera = workspace.CurrentCamera
    if not camera then return end

    local cameraPos = camera.CFrame.Position

    for _, s in ipairs(stars) do
        s.p.Position = cameraPos + s.offset

        s.p.Transparency =
            0.35 + math.sin(
                clock*2+s.phase
            )*0.3
    end

    for _, m in ipairs(meteors) do
        m.age = m.age + dt
        m.offset = m.offset + m.velocity*dt

        if m.age >= m.life
            or m.offset.Y < 100 then

            resetMeteor(m)
            m.p.Position = cameraPos+m.offset
            m.trail:Clear()

        else
            m.p.Position = cameraPos+m.offset
        end
    end
end)

print("TRUONGCODER_03 HUB V3 LOADED")
print("GALAXY MAX HD READY")