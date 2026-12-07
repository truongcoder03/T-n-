-- GALAXY V4 - FIXED WORLD

local folder = Instance.new("Folder")
folder.Name = "TruongGalaxyV3"
folder.Parent = workspace

local METEORS = 100
local STARS = 300
local AURORAS = 12
local RINGS = 6

local random = Random.new()

-- Tọa độ cố định khi khởi tạo
local camera = workspace.CurrentCamera
local ORIGIN = camera.CFrame.Position

local palette = {
    Color3.fromRGB(100,190,255),
    Color3.fromRGB(170,90,255),
    Color3.fromRGB(60,255,210),
    Color3.fromRGB(255,255,255),
    Color3.fromRGB(255,120,220)
}

local meteors = {}
local stars = {}
local auroras = {}
local rings = {}

local function color()
    return palette[random:NextInteger(1,#palette)]
end

local function createPart(name,size,c)
    local p = Instance.new("Part")
    p.Name = name
    p.Size = size
    p.Color = c
    p.Material = Enum.Material.Neon
    p.Anchored = true
    p.CanCollide = false
    p.CanTouch = false
    p.CanQuery = false
    p.CastShadow = false
    p.Parent = folder
    return p
end

-- STARS

for i = 1,STARS do
    local size = random:NextNumber(1,3)

    local p = createPart(
        "GalaxyStar",
        Vector3.new(size,size,size),
        color()
    )

    p.Shape = Enum.PartType.Ball

    p.Position = ORIGIN + Vector3.new(
        random:NextNumber(-1800,1800),
        random:NextNumber(350,1100),
        random:NextNumber(-1800,1800)
    )

    stars[i] = {
        p = p,
        phase = random:NextNumber(0,6.28),
        speed = random:NextNumber(1,4)
    }
end

-- METEOR RESET

local function resetMeteor(m)
    m.position = ORIGIN + Vector3.new(
        random:NextNumber(-1500,1500),
        random:NextNumber(500,1100),
        random:NextNumber(-1500,1500)
    )

    m.velocity = Vector3.new(
        random:NextNumber(-350,-180),
        random:NextNumber(-100,-45),
        random:NextNumber(-100,100)
    )

    m.age = 0
    m.life = random:NextNumber(3,7)

    m.p.Position = m.position
    m.trail:Clear()
end

-- SHOOTING STARS

for i = 1,METEORS do
    local c = color()

    local p = createPart(
        "ShootingStar",
        Vector3.new(3,3,3),
        c
    )

    p.Shape = Enum.PartType.Ball

    local a = Instance.new("Attachment",p)
    a.Position = Vector3.new(0,1.5,0)

    local b = Instance.new("Attachment",p)
    b.Position = Vector3.new(0,-1.5,0)

    local trail = Instance.new("Trail",p)
    trail.Attachment0 = a
    trail.Attachment1 = b
    trail.Lifetime = 1.2
    trail.FaceCamera = true
    trail.LightEmission = 1
    trail.LightInfluence = 0

    trail.Color = ColorSequence.new(
        Color3.new(1,1,1),c
    )

    trail.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0,0),
        NumberSequenceKeypoint.new(0.5,0.25),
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
    meteors[i] = m
end

-- ANIMATED AURORA RIBBONS

for i = 1,AURORAS do
    local segments = {}

    for j = 1,35 do
        local p = createPart(
            "Aurora",
            Vector3.new(24,65,1),
            Color3.fromHSV(i/AURORAS,0.75,1)
        )

        p.Transparency = 0.8
        segments[j] = p
    end

    auroras[i] = {
        segments = segments,
        offset = Vector3.new(
            random:NextNumber(-900,900),
            random:NextNumber(550,850),
            random:NextNumber(-1000,1000)
        )
    }
end

-- COSMIC ENERGY RINGS

for i = 1,RINGS do
    local segments = {}

    for j = 1,48 do
        local p = createPart(
            "CosmicRing",
            Vector3.new(12,1.5,1.5),
            color()
        )

        segments[j] = p
    end

    rings[i] = {
        segments = segments,
        radius = 80+i*22,
        center = ORIGIN + Vector3.new(
            random:NextNumber(-1100,1100),
            random:NextNumber(450,850),
            random:NextNumber(-1100,1100)
        )
    }
end

-- TOGGLE

skyButton.Activated:Connect(function()
    skyOn = not skyOn

    skyButton.Text = skyOn
        and "GALAXY V4: ON"
        or "GALAXY V4: OFF"

    for _,p in ipairs(folder:GetChildren()) do
        if p:IsA("BasePart") then
            p.LocalTransparencyModifier =
                skyOn and 0 or 1
        end
    end

    for _,m in ipairs(meteors) do
        m.trail.Enabled = skyOn
        m.trail:Clear()
    end
end)

-- ANIMATION ENGINE

local clock = 0
local connection

connection = RS.RenderStepped:Connect(function(dt)

    if not gui.Parent or not folder.Parent then
        connection:Disconnect()

        if folder.Parent then
            folder:Destroy()
        end

        return
    end

    clock = clock + dt
    gradient.Rotation = (clock*110)%360

    if not skyOn then return end

    -- Twinkling stars

    for _,s in ipairs(stars) do
        s.p.Transparency =
            0.35 + math.sin(
                clock*s.speed+s.phase
            )*0.3
    end

    -- Fixed world meteors

    for _,m in ipairs(meteors) do
        m.age = m.age + dt

        m.position =
            m.position + m.velocity*dt

        m.p.Position = m.position

        if m.age >= m.life
            or m.position.Y < ORIGIN.Y+250 then

            resetMeteor(m)
        end
    end

    -- Aurora waves

    for i,a in ipairs(auroras) do
        for j,p in ipairs(a.segments) do

            local wave = math.sin(
                j*0.25+clock*0.8+i
            )*70

            p.Position = ORIGIN
                + a.offset
                + Vector3.new(
                    j*22-385,
                    wave,
                    math.cos(j*0.2+clock)*45
                )

            p.Color = Color3.fromHSV(
                (clock*0.025+i*0.08+j*0.003)%1,
                0.75,
                1
            )

            p.Transparency =
                0.78+math.sin(
                    clock+j*0.2
                )*0.1
        end
    end

    -- Rotating cosmic rings

    for i,r in ipairs(rings) do
        for j,p in ipairs(r.segments) do

            local angle =
                j/#r.segments*math.pi*2
                + clock*0.3

            local offset = Vector3.new(
                math.cos(angle)*r.radius,
                math.sin(angle)*r.radius,
                0
            )

            local rotation = CFrame.Angles(
                clock*0.08+i,
                clock*0.12+i,
                0
            )

            local position = r.center
                + rotation:VectorToWorldSpace(offset)

            p.CFrame = CFrame.new(position)
                * rotation
                * CFrame.Angles(
                    0,0,angle+math.pi/2
                )

            p.Color = Color3.fromHSV(
                (clock*0.06+j/48+i*0.1)%1,
                0.8,1
            )
        end
    end
end)

skyButton.Text = "GALAXY V4: ON"

print("TRUONGCODER_03 GALAXY V4 LOADED")