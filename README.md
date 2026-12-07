-- =========================================================
-- 4. TRUONGCODER_03 GALAXY SKY - MAX HD
-- =========================================================

local SKY_ENABLED = true
local METEOR_COUNT = 60
local STAR_COUNT = 180

_G.SkyWar = false

local oldSky = workspace:FindFirstChild("TruongCoderGalaxyHD")
if oldSky then
    oldSky:Destroy()
end

local oldGalaxy = workspace:FindFirstChild("GalaxySkyHD")
if oldGalaxy then
    oldGalaxy:Destroy()
end

local skyFolder = Instance.new("Folder")
skyFolder.Name = "TruongCoderGalaxyHD"
skyFolder.Parent = workspace

local rng = Random.new()

local palette = {
    Color3.fromRGB(255, 255, 255),
    Color3.fromRGB(100, 200, 255),
    Color3.fromRGB(160, 110, 255),
    Color3.fromRGB(100, 255, 230),
    Color3.fromRGB(255, 215, 150),
    Color3.fromRGB(200, 150, 255)
}

local meteors = {}
local stars = {}

local function createLightPart(name, size, color)
    local part = Instance.new("Part")
    part.Name = name
    part.Size = Vector3.new(size, size, size)
    part.Shape = Enum.PartType.Ball
    part.Material = Enum.Material.Neon
    part.Color = color
    part.Anchored = true
    part.CanCollide = false
    part.CanTouch = false
    part.CanQuery = false
    part.CastShadow = false
    part.Parent = skyFolder

    return part
end

-- Tạo sao lấp lánh trên cao

for i = 1, STAR_COUNT do
    local angle = rng:NextNumber(0, math.pi * 2)
    local elevation = rng:NextNumber(0.2, 1.5)
    local distance = 2100

    local offset = Vector3.new(
        math.cos(angle) * math.cos(elevation) * distance,
        math.sin(elevation) * distance,
        math.sin(angle) * math.cos(elevation) * distance
    )

    local size = rng:NextNumber(2, 5)

    local star = createLightPart(
        "GalaxyStar",
        size,
        palette[rng:NextInteger(1, #palette)]
    )

    table.insert(stars, {
        part = star,
        offset = offset,
        phase = rng:NextNumber(0, 10),
        frequency = rng:NextNumber(0.8, 3)
    })
end

-- Tạo lại vị trí sao băng

local function resetMeteor(m)
    local angle = rng:NextNumber(0, math.pi * 2)
    local radius = rng:NextNumber(900, 1900)

    m.offset = Vector3.new(
        math.cos(angle) * radius,
        rng:NextNumber(850, 1600),
        math.sin(angle) * radius
    )

    m.velocity = Vector3.new(
        rng:NextNumber(-950, -450),
        rng:NextNumber(-240, -120),
        rng:NextNumber(100, 380)
    )

    m.life = rng:NextNumber(1.5, 3.8)
    m.age = 0
    m.trail:Clear()
end

-- Tạo 60 sao băng MAX HD

for i = 1, METEOR_COUNT do
    local color = palette[rng:NextInteger(1, #palette)]
    local size = rng:NextNumber(3, 7)

    local meteor = createLightPart(
        "GalaxyMeteor",
        size,
        color
    )

    local a0 = Instance.new("Attachment")
    a0.Position = Vector3.new(0, size / 2, 0)
    a0.Parent = meteor

    local a1 = Instance.new("Attachment")
    a1.Position = Vector3.new(0, -size / 2, 0)
    a1.Parent = meteor

    local trail = Instance.new("Trail")
    trail.Attachment0 = a0
    trail.Attachment1 = a1
    trail.FaceCamera = true
    trail.LightEmission = 1
    trail.LightInfluence = 0
    trail.Lifetime = rng:NextNumber(0.35, 0.85)
    trail.MinLength = 0.1

    trail.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(
            0, Color3.fromRGB(255, 255, 255)
        ),
        ColorSequenceKeypoint.new(0.3, color),
        ColorSequenceKeypoint.new(
            1, Color3.fromRGB(65, 90, 255)
        )
    })

    trail.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0),
        NumberSequenceKeypoint.new(0.3, 0.1),
        NumberSequenceKeypoint.new(1, 1)
    })

    trail.WidthScale = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 1),
        NumberSequenceKeypoint.new(0.4, 0.6),
        NumberSequenceKeypoint.new(1, 0)
    })

    trail.Parent = meteor

    local m = {
        part = meteor,
        trail = trail
    }

    resetMeteor(m)
    m.age = rng:NextNumber(0, m.life)

    table.insert(meteors, m)
end

-- =========================================================
-- 5. HỆ THỐNG CHUYỂN ĐỘNG BẦU TRỜI
-- =========================================================

local galaxyClock = 0
local skyConnection

skyConnection = RunService.RenderStepped:Connect(function(dt)

    if not skyFolder.Parent or not screenGui.Parent then
        skyConnection:Disconnect()

        if skyFolder.Parent then
            skyFolder:Destroy()
        end

        return
    end

    if not SKY_ENABLED then
        return
    end

    local camera = workspace.CurrentCamera
    if not camera then return end

    local cameraPos = camera.CFrame.Position

    galaxyClock += dt

    -- Sao lấp lánh

    for _, star in ipairs(stars) do
        star.part.Position = cameraPos + star.offset

        star.part.Transparency =
            0.15 + math.sin(
                galaxyClock * star.frequency + star.phase
            ) * 0.15 + 0.15
    end

    -- Mưa sao băng liên tục

    for _, m in ipairs(meteors) do
        m.age += dt

        m.offset += m.velocity * dt

        if m.age >= m.life or m.offset.Y < 650 then
            resetMeteor(m)
            m.part.Position = cameraPos + m.offset
            m.trail:Clear()
        else
            m.part.Position = cameraPos + m.offset
        end
    end
end)

print("================================")
print("TRUONGCODER_03 HUB")
print("GALAXY SKY MAX HD")
print("60 METEORS + 180 GALAXY STARS")
print("SKY EFFECT ACTIVATED")
print("================================")