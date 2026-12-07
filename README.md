-- TRUONGCODER_03 V11
-- THUNDER LUXURY MAX FPS

local Players = game:GetService("Players")
local TS = game:GetService("TweenService")
local RS = game:GetService("RunService")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local pg = player:WaitForChild("PlayerGui")
local rng = Random.new()

local OWNER = "TRUONGCODER_03"
local MAX_METEORS = 350
local MIN_METEORS = 80
local TARGET_FPS = 60

local GOLD = Color3.fromRGB(240,200,110)
local WHITE = Color3.fromRGB(255,255,255)
local DARK = Color3.fromRGB(10,12,18)
local BLUE = Color3.fromRGB(60,180,255)
local CYAN = Color3.fromRGB(160,240,255)

_G.SkyWar = false

-- CLEAN OLD VERSIONS

if _G.TruongV11Cleanup then
    pcall(_G.TruongV11Cleanup)
end

if _G.TruongV10Cleanup then
    pcall(_G.TruongV10Cleanup)
end

for _,v in ipairs(pg:GetChildren()) do
    if string.find(v.Name,"TruongCoder")
    or v.Name == "TruongTest" then
        v:Destroy()
    end
end

for _,v in ipairs(workspace:GetChildren()) do
    if string.find(v.Name,"TruongGalaxy")
    or v.Name == "GalaxySkyHD"
    or v.Name == "TruongCoderGalaxyHD"
    or v.Name == "SkyTest" then
        v:Destroy()
    end
end

local gui = Instance.new("ScreenGui")
gui.Name = "TruongCoderV11"
gui.ResetOnSpawn = false
gui.DisplayOrder = 999
gui.Parent = pg

local folder = Instance.new("Folder")
folder.Name = "TruongGalaxyV11"
folder.Parent = workspace

local connections = {}
local characterEffects = {}
local running = true

local function connect(signal,callback)
    local c = signal:Connect(callback)
    table.insert(connections,c)
    return c
end

local function clearCharacter()
    for _,obj in ipairs(characterEffects) do
        obj:Destroy()
    end
    characterEffects = {}
end

_G.TruongV11Cleanup = function()
    running = false

    for _,c in ipairs(connections) do
        c:Disconnect()
    end

    clearCharacter()
    folder:Destroy()
    gui:Destroy()
end

local function corner(obj,radius)
    local c = Instance.new("UICorner",obj)
    c.CornerRadius = UDim.new(0,radius)
    return c
end

local function tween(obj,duration,properties)
    local t = TS:Create(
        obj,
        TweenInfo.new(
            duration,
            Enum.EasingStyle.Quart,
            Enum.EasingDirection.Out
        ),
        properties
    )
    t:Play()
    return t
end

local function text(parent,msg,x,y,w,h,color,size)
    local t = Instance.new("TextLabel")
    t.BackgroundTransparency = 1
    t.Position = UDim2.fromOffset(x,y)
    t.Size = UDim2.fromOffset(w,h)
    t.Text = msg
    t.TextColor3 = color
    t.TextSize = size
    t.Font = Enum.Font.GothamBold
    t.TextTruncate = Enum.TextTruncate.AtEnd
    t.Parent = parent
    return t
end

local avatar =
    "rbxthumb://type=AvatarHeadShot&id="
    ..player.UserId.."&w=150&h=150"

-- ======================================
-- LUXURY CINEMATIC INTRO
-- ======================================

local intro = Instance.new("Frame",gui)
intro.Size = UDim2.fromOffset(380,250)
intro.AnchorPoint = Vector2.new(0.5,0.5)
intro.Position = UDim2.fromScale(0.5,0.5)
intro.BackgroundColor3 = DARK
intro.ClipsDescendants = true
intro.BorderSizePixel = 0
corner(intro,22)

local introScale = Instance.new("UIScale",intro)
introScale.Scale = 0.5

local introStroke = Instance.new("UIStroke",intro)
introStroke.Color = WHITE
introStroke.Thickness = 2.5

local goldGradient = Instance.new(
    "UIGradient",introStroke
)

goldGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(
        0,Color3.fromRGB(100,60,20)
    ),
    ColorSequenceKeypoint.new(0.5,WHITE),
    ColorSequenceKeypoint.new(1,GOLD)
})

local emblem = text(
    intro,"◆",0,4,380,48,GOLD,36
)

local title = text(
    intro,OWNER,
    0,48,380,40,GOLD,26
)

text(
    intro,"T H U N D E R   L U X U R Y",
    0,87,380,25,WHITE,11
)

local shine = Instance.new("UIGradient",title)
shine.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0,GOLD),
    ColorSequenceKeypoint.new(0.5,WHITE),
    ColorSequenceKeypoint.new(1,GOLD)
})

local scanner = Instance.new("Frame",intro)
scanner.Size = UDim2.new(0,2,1,0)
scanner.BackgroundColor3 = GOLD
scanner.BackgroundTransparency = 0.55
scanner.BorderSizePixel = 0
scanner.ZIndex = 3

local av = Instance.new("ImageLabel",intro)
av.Size = UDim2.fromOffset(55,55)
av.Position = UDim2.fromOffset(20,121)
av.BackgroundTransparency = 1
av.Image = avatar
corner(av,28)

local avStroke = Instance.new("UIStroke",av)
avStroke.Color = GOLD
avStroke.Thickness = 2

text(
    intro,"WELCOME "..player.DisplayName,
    82,120,280,28,WHITE,15
)

local status = text(
    intro,"INITIALIZING ENGINE...",
    82,149,280,22,GOLD,11
)

local barBG = Instance.new("Frame",intro)
barBG.Position = UDim2.fromOffset(20,198)
barBG.Size = UDim2.fromOffset(340,6)
barBG.BackgroundColor3 = Color3.fromRGB(48,40,28)
barBG.BorderSizePixel = 0
corner(barBG,6)

local bar = Instance.new("Frame",barBG)
bar.Size = UDim2.fromScale(0,1)
bar.BackgroundColor3 = GOLD
bar.BorderSizePixel = 0
corner(bar,6)

local percent = text(
    intro,"0%",0,210,380,25,GOLD,13
)

-- DOUBLE DOOR ANIMATION

local left = Instance.new("Frame",intro)
left.Size = UDim2.fromScale(0.5,1)
left.BackgroundColor3 = Color3.fromRGB(18,20,27)
left.BorderSizePixel = 0
left.ZIndex = 20

local line = Instance.new("Frame",left)
line.Size = UDim2.new(0,3,1,0)
line.Position = UDim2.new(1,-3,0,0)
line.BackgroundColor3 = GOLD
line.BorderSizePixel = 0
line.ZIndex = 21

local right = left:Clone()
right.Position = UDim2.fromScale(0.5,0)
right.Parent = intro

-- ======================================
-- RGB PLAYER BANNER
-- ======================================

local banner = Instance.new("Frame",gui)
banner.Size = UDim2.fromOffset(285,84)
banner.Position = UDim2.fromOffset(16,115)
banner.BackgroundColor3 = DARK
banner.BorderSizePixel = 0
banner.ClipsDescendants = true
banner.Visible = false

local bc = corner(banner,16)

local stroke = Instance.new("UIStroke",banner)
stroke.Color = WHITE
stroke.Thickness = 2.5

local gradient = Instance.new("UIGradient",stroke)
gradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(
        0,Color3.fromRGB(255,50,100)
    ),
    ColorSequenceKeypoint.new(0.25,GOLD),
    ColorSequenceKeypoint.new(
        0.5,Color3.fromRGB(60,255,180)
    ),
    ColorSequenceKeypoint.new(0.75,BLUE),
    ColorSequenceKeypoint.new(
        1,Color3.fromRGB(255,50,100)
    )
})

local icon = Instance.new("ImageLabel",banner)
icon.Size = UDim2.fromOffset(60,60)
icon.Position = UDim2.fromOffset(10,12)
icon.BackgroundTransparency = 1
icon.Image = avatar
corner(icon,30)

local iconStroke = Instance.new("UIStroke",icon)
iconStroke.Color = GOLD
iconStroke.Thickness = 2

local content = Instance.new("Frame",banner)
content.Size = UDim2.fromScale(1,1)
content.BackgroundTransparency = 1

text(content,player.DisplayName,
    80,7,195,24,GOLD,16)

text(content,"@"..player.Name,
    80,30,195,20,
    Color3.fromRGB(180,190,210),13)

local fpsLabel = text(
    content,OWNER,
    80,53,195,20,WHITE,11
)

-- DRAG AND MINIMIZE

local handle = Instance.new("TextButton",banner)
handle.Size = UDim2.fromScale(1,1)
handle.BackgroundTransparency = 1
handle.Text = ""
handle.ZIndex = 10

local dragging = false
local moved = false
local expanded = true
local startPos
local startInput
local activeInput

connect(handle.InputBegan,function(input)
    if input.UserInputType == Enum.UserInputType.Touch
    or input.UserInputType == Enum.UserInputType.MouseButton1 then

        dragging = true
        moved = false
        startPos = banner.Position
        startInput = input.Position
        activeInput = input
    end
end)

connect(UIS.InputEnded,function(input)
    if input == activeInput then
        dragging = false
    end
end)

connect(UIS.InputChanged,function(input)
    if not dragging then return end

    if input == activeInput
    or input.UserInputType == Enum.UserInputType.MouseMovement then

        local delta = input.Position-startInput

        if delta.Magnitude > 6 then
            moved = true
        end

        banner.Position = UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset+delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset+delta.Y
        )
    end
end)

connect(handle.Activated,function()
    if moved then return end

    expanded = not expanded
    content.Visible = expanded

    bc.CornerRadius = expanded
        and UDim.new(0,16)
        or UDim.new(1,0)

    tween(banner,0.25,{
        Size = expanded
            and UDim2.fromOffset(285,84)
            or UDim2.fromOffset(80,84)
    })
end)

-- ======================================
-- OPTIMIZED RAINBOW SKY
-- ======================================

local meteors = {}
local activeCount = MAX_METEORS
local skyReady = false
local skyFailed = false
local ORIGIN

local DIRECTION = Vector3.new(-1,-0.08,0.2).Unit

local function resetMeteor(m)

    local hue = rng:NextNumber()

    m.trail.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0,WHITE),
        ColorSequenceKeypoint.new(
            0.2,Color3.fromHSV(hue,0.8,1)
        ),
        ColorSequenceKeypoint.new(
            0.6,Color3.fromHSV((hue+0.2)%1,0.9,1)
        ),
        ColorSequenceKeypoint.new(
            1,Color3.fromHSV((hue+0.4)%1,1,1)
        )
    })

    m.pos = ORIGIN+Vector3.new(
        rng:NextNumber(-2500,2500),
        rng:NextNumber(1400,2000),
        rng:NextNumber(-2500,2500)
    )

    m.velocity =
        DIRECTION*rng:NextNumber(250,450)

    m.age = 0
    m.life = rng:NextNumber(3,6)

    m.part.Position = m.pos
    m.trail:Clear()
end

task.spawn(function()

    local ok,err = pcall(function()

        local char = player.Character
            or player.CharacterAdded:Wait()

        local root = char:WaitForChild(
            "HumanoidRootPart",10
        )

        if not root then
            error("Missing character root")
        end

        -- Fixed origin, never follows player

        ORIGIN = root.Position

        for i = 1,MAX_METEORS do

            if not running then return end

            local p = Instance.new("Part")
            p.Name = "RainbowMeteor"
            p.Size = Vector3.new(4,4,4)
            p.Shape = Enum.PartType.Ball
            p.Material = Enum.Material.Neon
            p.Color = WHITE
            p.Anchored = true
            p.CanCollide = false
            p.CanTouch = false
            p.CanQuery = false
            p.CastShadow = false
            p.Parent = folder

            local a = Instance.new("Attachment",p)
            a.Position = Vector3.new(0,3,0)

            local b = Instance.new("Attachment",p)
            b.Position = Vector3.new(0,-3,0)

            -- Single optimized trail

            local trail = Instance.new("Trail",p)
            trail.Attachment0 = a
            trail.Attachment1 = b
            trail.FaceCamera = true
            trail.LightEmission = 1
            trail.LightInfluence = 0
            trail.Lifetime = 0.8
            trail.MinLength = 4

            trail.WidthScale = NumberSequence.new({
                NumberSequenceKeypoint.new(0,1),
                NumberSequenceKeypoint.new(1,0)
            })

            trail.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0,0),
                NumberSequenceKeypoint.new(0.5,0.3),
                NumberSequenceKeypoint.new(1,1)
            })

            local m = {
                part = p,
                trail = trail,
                visible = true
            }

            resetMeteor(m)
            m.age = rng:NextNumber(0,m.life)

            meteors[i] = m

            if i%20 == 0 then
                task.wait()
            end
        end

        skyReady = true
    end)

    if not ok then
        skyFailed = true
        warn("SKY ERROR: "..tostring(err))
    end
end)

-- ======================================
-- ULTRA THUNDER CHARACTER
-- NO FIRE
-- ======================================

local FX = {}

local function addEffect(obj)
    table.insert(characterEffects,obj)
    return obj
end

local function setupCharacter(char)

    local root = char:WaitForChild(
        "HumanoidRootPart",10
    )

    if not root or not running then return end
    if char ~= player.Character then return end

    clearCharacter()

    for _,obj in ipairs(root:GetChildren()) do
        if string.find(obj.Name,"Truong") then
            obj:Destroy()
        end
    end

    for _,obj in ipairs(char:GetChildren()) do
        if obj.Name == "TruongHDHighlight" then
            obj:Destroy()
        end
    end

    FX = {
        root = root,
        bolts = {}
    }

    -- ELECTRIC OUTLINE

    local highlight = addEffect(
        Instance.new("Highlight")
    )

    highlight.Name = "TruongHDHighlight"
    highlight.Adornee = char
    highlight.FillTransparency = 1
    highlight.OutlineTransparency = 0.15
    highlight.OutlineColor = CYAN
    highlight.DepthMode =
        Enum.HighlightDepthMode.Occluded

    highlight.Parent = char
    FX.highlight = highlight

    -- ELECTRIC ENERGY PARTICLES

    local aura = addEffect(
        Instance.new("Attachment")
    )

    aura.Name = "TruongV11Aura"
    aura.Position = Vector3.new(0,-1,0)
    aura.Parent = root

    local energy = Instance.new("ParticleEmitter",aura)

    energy.Texture =
        "rbxasset://textures/particles/sparkles_main.dds"

    energy.Color = ColorSequence.new(WHITE,BLUE)
    energy.Rate = 25
    energy.Lifetime = NumberRange.new(0.3,0.65)
    energy.Speed = NumberRange.new(3,7)
    energy.SpreadAngle = Vector2.new(180,180)
    energy.LightEmission = 1
    energy.LightInfluence = 0

    energy.Size = NumberSequence.new({
        NumberSequenceKeypoint.new(0,0.1),
        NumberSequenceKeypoint.new(0.3,0.4),
        NumberSequenceKeypoint.new(1,0)
    })

    energy.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0,0),
        NumberSequenceKeypoint.new(1,1)
    })

    FX.energy = energy

    -- MOVEMENT LIGHTNING TRAIL

    local a = addEffect(Instance.new("Attachment"))
    local b = addEffect(Instance.new("Attachment"))

    a.Name = "TruongV11TrailA"
    b.Name = "TruongV11TrailB"

    a.Position = Vector3.new(-1.4,-1.4,0)
    b.Position = Vector3.new(1.4,-1.4,0)

    a.Parent = root
    b.Parent = root

    local trail = addEffect(Instance.new("Trail"))
    trail.Name = "TruongV11Movement"
    trail.Attachment0 = a
    trail.Attachment1 = b
    trail.FaceCamera = true
    trail.LightEmission = 1
    trail.LightInfluence = 0
    trail.Lifetime = 0.35
    trail.Enabled = false
    trail.Color = ColorSequence.new(WHITE,BLUE)

    trail.WidthScale = NumberSequence.new({
        NumberSequenceKeypoint.new(0,1),
        NumberSequenceKeypoint.new(1,0)
    })

    trail.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0,0.1),
        NumberSequenceKeypoint.new(1,1)
    })

    trail.Parent = root
    FX.trail = trail

    -- LARGE ELECTRIC ARCS
    -- BLUE OUTER LAYER + WHITE CORE

    for i = 1,18 do

        local outer = addEffect(
            Instance.new("Part")
        )

        outer.Name = "ThunderOuter"
        outer.Size = Vector3.new(0.2,0.2,1)
        outer.Material = Enum.Material.Neon
        outer.Color = BLUE
        outer.Anchored = true
        outer.CanCollide = false
        outer.CanTouch = false
        outer.CanQuery = false
        outer.CastShadow = false
        outer.Transparency = 1
        outer.Parent = folder

        local core = addEffect(outer:Clone())
        core.Name = "ThunderCore"
        core.Color = WHITE
        core.Parent = folder

        FX.bolts[i] = {
            outer = outer,
            core = core
        }
    end
end

local function safeCharacter(char)
    local ok,err = pcall(setupCharacter,char)

    if not ok then
        warn("THUNDER ERROR: "..tostring(err))
    end
end

connect(player.CharacterAdded,function(char)
    task.spawn(safeCharacter,char)
end)

if player.Character then
    task.spawn(safeCharacter,player.Character)
end

-- ======================================
-- PROFESSIONAL OPENING
-- ======================================

task.spawn(function()

    tween(introScale,0.6,{Scale = 1})

    task.wait(0.4)

    if not running then return end

    tween(left,0.85,{
        Position = UDim2.fromScale(-0.55,0)
    })

    tween(right,0.85,{
        Position = UDim2.fromScale(1.05,0)
    })

    task.wait(0.55)

    for i = 0,90 do

        if not running then return end

        bar.Size = UDim2.fromScale(i/100,1)
        percent.Text = tostring(i).."%"

        if i < 30 then
            status.Text = "LOADING LUXURY INTERFACE"
        elseif i < 60 then
            status.Text = "OPTIMIZING SKY ENGINE"
        else
            status.Text = "INITIALIZING THUNDER FX"
        end

        task.wait(0.025)
    end

    local deadline = os.clock()+8

    while running and not skyReady
    and not skyFailed and os.clock()<deadline do
        task.wait(0.1)
    end

    if not running then return end

    if skyReady then
        status.Text = "WELCOME TO THUNDER LUXURY"
        percent.Text = "100%"
        tween(bar,0.3,{
            Size = UDim2.fromScale(1,1)
        })
    else
        status.Text = "INTERFACE READY - CHECK SKY"
        percent.Text = "UI READY"
    end

    task.wait(0.7)

    if not running then return end

    tween(left,0.4,{
        Position = UDim2.fromScale(0,0)
    })

    tween(right,0.4,{
        Position = UDim2.fromScale(0.5,0)
    })

    task.wait(0.4)

    tween(introScale,0.45,{Scale = 0})

    task.wait(0.45)

    if not running then return end

    intro:Destroy()

    banner.Position = UDim2.fromOffset(-300,115)
    banner.Visible = true

    tween(banner,0.6,{
        Position = UDim2.fromOffset(16,115)
    })
end)

-- ======================================
-- ADAPTIVE FPS ENGINE
-- ======================================

local clock = 0
local frames = 0
local fpsTime = 0
local currentFPS = 60

local skyTimer = 0
local fxTimer = 0

connect(RS.RenderStepped,function(dt)

    if not running or not gui.Parent then return end

    clock = clock+dt
    frames = frames+1
    fpsTime = fpsTime+dt

    gradient.Rotation = (clock*110)%360

    -- INTRO GOLD ANIMATION

    if intro.Parent then

        goldGradient.Rotation = (clock*80)%360

        shine.Offset = Vector2.new(
            math.sin(clock*1.8),0
        )

        scanner.Position = UDim2.fromScale(
            (clock*0.7)%1,0
        )

        emblem.Rotation =
            math.sin(clock*2)*12
    end

    -- REAL FPS COUNTER

    if fpsTime >= 1.5 then

        currentFPS = math.floor(frames/fpsTime)

        frames = 0
        fpsTime = 0

        fpsLabel.Text = OWNER.." | "..currentFPS.." FPS"

        if currentFPS < TARGET_FPS-10 then

            activeCount = math.max(
                MIN_METEORS,activeCount-30
            )

        elseif currentFPS >= TARGET_FPS-3 then

            activeCount = math.min(
                MAX_METEORS,activeCount+15
            )
        end
    end

    -- OPTIMIZED SKY UPDATES

    skyTimer = skyTimer+dt

    local skyInterval =
        currentFPS < 45 and 1/24 or 1/40

    if skyReady and skyTimer >= skyInterval then

        local step = skyTimer
        skyTimer = 0

        for i,m in ipairs(meteors) do

            if i <= activeCount then

                if not m.visible then
                    m.visible = true
                    resetMeteor(m)
                    m.part.Transparency = 0
                    m.trail.Enabled = true
                end

                m.age = m.age+step
                m.pos = m.pos+m.velocity*step

                if m.age >= m.life
                or m.pos.Y < ORIGIN.Y+1200 then

                    resetMeteor(m)

                else

                    m.part.Position = m.pos

                end

            elseif m.visible then

                m.visible = false
                m.part.Transparency = 1
                m.trail.Enabled = false
                m.trail:Clear()

            end
        end
    end

    -- THUNDER ANIMATION

    fxTimer = fxTimer+dt

    if fxTimer < 0.075 then return end
    fxTimer = 0

    if not FX.root or not FX.root.Parent then
        return
    end

    if not FX.highlight or not FX.energy
    or not FX.trail then
        return
    end

    local speed =
        FX.root.AssemblyLinearVelocity.Magnitude

    local moving = speed > 2

    FX.energy.Rate = moving and 55 or 25

    if currentFPS < 40 then
        FX.energy.Rate = moving and 25 or 12
    end

    FX.trail.Enabled = moving

    FX.highlight.OutlineColor = Color3.fromRGB(
        110,200,255
    )

    FX.highlight.OutlineTransparency =
        0.15+math.sin(clock*4)*0.08

    local center = FX.root.Position
    local index = 1

    for arc = 1,3 do

        local angle = clock*2+arc*2.094

        local radius = moving and 3.8 or 2.8

        local previous = center+Vector3.new(
            math.cos(angle)*radius,
            -2.8,
            math.sin(angle)*radius
        )

        local visible = rng:NextNumber()
            < (moving and 0.95 or 0.8)

        for segment = 1,6 do

            local nextPoint = center+Vector3.new(

                math.cos(angle+segment*0.15)
                    *radius
                    +rng:NextNumber(-0.65,0.65),

                -2.8+segment*0.95,

                math.sin(angle+segment*0.15)
                    *radius
                    +rng:NextNumber(-0.65,0.65)
            )

            local bolt = FX.bolts[index]

            if bolt then

                local distance =
                    (nextPoint-previous).Magnitude

                local width = moving and 0.26 or 0.18

                local cf = CFrame.lookAt(
                    (previous+nextPoint)/2,
                    nextPoint
                )

                bolt.outer.Size = Vector3.new(
                    width,width,
                    math.max(distance,0.01)
                )

                bolt.core.Size = Vector3.new(
                    width*0.35,
                    width*0.35,
                    math.max(distance,0.01)
                )

                bolt.outer.CFrame = cf
                bolt.core.CFrame = cf

                bolt.outer.Transparency =
                    visible and 0.3 or 1

                bolt.core.Transparency =
                    visible and 0 or 1
            end

            previous = nextPoint
            index = index+1
        end
    end
end)

print("================================")
print("TRUONGCODER_03 V11")
print("THUNDER LUXURY MAX FPS")
print("ADAPTIVE SKY ENGINE")
print("NO FIRE - ULTRA LIGHTNING")
print("================================")