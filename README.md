-- ============================================
-- EpixSar Hub v8 — Side TP + Front TP + Responsive UI
-- ============================================

if not game:IsLoaded() then game.Loaded:Wait() end

local Players           = game:GetService("Players")
local RunService        = game:GetService("RunService")
local UserInputService  = game:GetService("UserInputService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService      = game:GetService("TweenService")
local Workspace         = game:GetService("Workspace")
local HttpService       = game:GetService("HttpService")
local LocalPlayer       = Players.LocalPlayer

-- ══════════════════════════════════════════════════════════
-- CONFIG PADRÃO
-- ══════════════════════════════════════════════════════════
local DEFAULT_CONFIG = {
    Tool                 = "Flying Carpet",
    TpKey                = "T",
    CloneKey             = "V",
    UIToggleKey          = "RightShift",
    AutoTPPriority       = true,
    AutoTPEnabled        = false,

    -- Modo de TP: "side" ou "front"
    TpMode               = "side",

    -- Ragdoll
    RagdollEnabled       = true,
    UseConfirmation      = true,
    RagdollDelay         = 0.10,
    RagdollMaxAttempts   = 5,
    RagdollTimeout       = 0.45,
    RagdollBurstCount    = 2,
    RagdollHardDeadline  = 2.50,
    AfterRagdollClean    = true,

    -- Side TP
    TpDuration           = 0.85,
    TpJumpHeight         = 35,
    TpCarpetOffset       = 18,
    TpBehindOffset       = 7,

    -- Front TP
    FrontTpDuration      = 1.20,
    FrontTpBoostSpeed    = 280,
    FrontTpMinHeight     = 50,

    -- Clone
    CloneDuration        = 0.40,
    CloneDoubleEnabled   = true,

    -- UI posição salva (nil = centralizado)
    UIPosX               = nil,
    UIPosY               = nil,
    UIScale              = 1.0,

    DebugLogs            = false,
}

local TP_BASELINE_SECONDS       = 0.85
local FRONT_TP_BASELINE_SECONDS = 1.20
local CLONE_BASELINE_SECONDS    = 0.40

-- ══════════════════════════════════════════════════════════
-- POSIÇÕES DO FRONT TP
-- ══════════════════════════════════════════════════════════
local BASES_LOW = {
    [1]=Vector3.new(-460,-6,219),  [5]=Vector3.new(-355,-6,217),
    [2]=Vector3.new(-460,-6,111),  [6]=Vector3.new(-355,-6,113),
    [3]=Vector3.new(-460,-6,5),    [7]=Vector3.new(-355,-6,5),
    [4]=Vector3.new(-460,-6,-100), [8]=Vector3.new(-355,-6,-100),
}
local BASES_HIGH = {
    [1]=Vector3.new(-476.47,20.73,220.94), [5]=Vector3.new(-342.54,20.70,221.45),
    [2]=Vector3.new(-476.57,20.71,113.77), [6]=Vector3.new(-342.86,20.67,113.41),
    [3]=Vector3.new(-476.87,20.74,6.18),   [7]=Vector3.new(-342.42,20.69,6.25),
    [4]=Vector3.new(-476.63,20.74,-101.07),[8]=Vector3.new(-342.79,20.75,-99.73),
}
local CLONE_POSITIONS_FLOOR = {
    Vector3.new(-476,-4,221), Vector3.new(-476,-4,114),
    Vector3.new(-476,-4,7),   Vector3.new(-476,-4,-100),
    Vector3.new(-342,-4,-100),Vector3.new(-342,-4,6),
    Vector3.new(-342,-4,114), Vector3.new(-342,-4,220),
}
local FACE_TARGETS = {
    Vector3.new(-519,-3,221), Vector3.new(-519,-3,114),
    Vector3.new(-518,-3,7),   Vector3.new(-519,-3,-100),
    Vector3.new(-301,-3,-100),Vector3.new(-301,-3,7),
    Vector3.new(-302,-3,114), Vector3.new(-300,-3,220),
}

-- ══════════════════════════════════════════════════════════
-- PERSISTÊNCIA
-- ══════════════════════════════════════════════════════════
local CONFIG_FILE   = "EpixSarHub/config.json"
local CONFIG_FOLDER = "EpixSarHub"

local function fileSystemAvailable()
    return type(writefile) == "function" and type(readfile) == "function" and type(isfile) == "function"
end

local function ensureFolder()
    if not fileSystemAvailable() then return false end
    if type(makefolder) == "function" and type(isfolder) == "function" then
        if not isfolder(CONFIG_FOLDER) then
            pcall(function() makefolder(CONFIG_FOLDER) end)
        end
    end
    return true
end

local function saveConfig(cfg)
    if not fileSystemAvailable() then return false end
    ensureFolder()
    local ok, json = pcall(function() return HttpService:JSONEncode(cfg) end)
    if not ok then return false end
    return pcall(function() writefile(CONFIG_FILE, json) end)
end

local function loadConfig()
    if not fileSystemAvailable() then return nil end
    if not isfile(CONFIG_FILE) then return nil end
    local ok, content = pcall(function() return readfile(CONFIG_FILE) end)
    if not ok or not content then return nil end
    local ok2, decoded = pcall(function() return HttpService:JSONDecode(content) end)
    if not ok2 or type(decoded) ~= "table" then return nil end
    return decoded
end

local Config = {}
for k, v in pairs(DEFAULT_CONFIG) do Config[k] = v end

local savedConfig = loadConfig()
if savedConfig then
    for k, v in pairs(savedConfig) do
        local defT = type(DEFAULT_CONFIG[k])
        if DEFAULT_CONFIG[k] ~= nil and type(v) == defT then
            Config[k] = v
        elseif DEFAULT_CONFIG[k] == nil and (k == "UIPosX" or k == "UIPosY") and type(v) == "number" then
            Config[k] = v
        end
    end
    print("[EpixSar] Config carregado ✓")
end

local _saveScheduled = false
local function scheduleSave()
    if _saveScheduled then return end
    _saveScheduled = true
    task.delay(0.5, function()
        _saveScheduled = false
        saveConfig(Config)
    end)
end

local PRIORITY_LIST = {
    "Strawberry Elephant", "Meowl", "Skibidi Toilet", "Headless Horseman",
    "Dragon Gingerini", "Dragon Cannelloni", "Cerberus", "Celestial Pegasus",
}

-- ══════════════════════════════════════════════════════════
-- ESTADO
-- ══════════════════════════════════════════════════════════
local AllAnimalsCache = {}
local SelectedPetData = nil
local isTpMoving      = false
local _isCloning      = false

-- ══════════════════════════════════════════════════════════
-- HELPERS DE TEMPO
-- ══════════════════════════════════════════════════════════
local function sideTpWait(baseTime)
    return task.wait(baseTime * (Config.TpDuration / TP_BASELINE_SECONDS))
end

local function frontTpWait(baseTime)
    return task.wait(baseTime * (Config.FrontTpDuration / FRONT_TP_BASELINE_SECONDS))
end

local function cloneWait(baseTime)
    return task.wait(baseTime * (Config.CloneDuration / CLONE_BASELINE_SECONDS))
end

-- ══════════════════════════════════════════════════════════
-- DEBUG
-- ══════════════════════════════════════════════════════════
local DEBUG_T0 = os.clock()
local function dlog(tag, msg, ...)
    if not Config.DebugLogs then return end
    local elapsed = (os.clock() - DEBUG_T0) * 1000
    local body = (select("#", ...) > 0) and string.format(msg, ...) or tostring(msg)
    print(string.format("[EpixSar] [%7.1fms] [%s] %s", elapsed, tag, body))
end
local function dlogReset() DEBUG_T0 = os.clock() end

-- ══════════════════════════════════════════════════════════
-- RAGDOLL
-- ══════════════════════════════════════════════════════════
local _ragdollRemote = nil
local _ragdollFailCount = 0

local function resolveRagdollRemote(forceRefresh)
    if _ragdollRemote and not forceRefresh and _ragdollRemote.Parent then
        return _ragdollRemote
    end
    local pkgs = ReplicatedStorage:FindFirstChild("Packages")
    local net  = pkgs and pkgs:FindFirstChild("Net")
    if not net then return nil end
    local children = net:GetChildren()
    local byIdx, byName = {}, {}
    for i, obj in ipairs(children) do byIdx[i] = obj; byName[obj.Name] = i end
    local anchorIdx = byName["RF/a0e78691-cb9b-4efc-ac08-9c06fea70059"]
    if anchorIdx then
        for _, offset in ipairs({1, 2, -1, 3}) do
            local c = byIdx[anchorIdx + offset]
            if c and (c:IsA("RemoteFunction") or c:IsA("RemoteEvent")) then
                _ragdollRemote = c
                _ragdollFailCount = 0
                return c
            end
        end
    end
    return nil
end

local function fireRagdollOnce()
    local remote = resolveRagdollRemote(false) or resolveRagdollRemote(true)
    if not remote then return false end
    local ok = pcall(function()
        if remote:IsA("RemoteFunction") then
            remote:InvokeServer("f888ee6e-c86d-46e1-93d7-0639d6635d42", LocalPlayer, "ragdoll")
        else
            remote:FireServer("f888ee6e-c86d-46e1-93d7-0639d6635d42", LocalPlayer, "ragdoll")
        end
    end)
    if not ok then
        _ragdollFailCount = _ragdollFailCount + 1
        if _ragdollFailCount > 2 then _ragdollRemote = nil; _ragdollFailCount = 0 end
        return false
    end
    return true
end

local PHYSICS_STATES = {
    [Enum.HumanoidStateType.Physics]     = true,
    [Enum.HumanoidStateType.Ragdoll]     = true,
    [Enum.HumanoidStateType.FallingDown] = true,
    [Enum.HumanoidStateType.GettingUp]   = true,
}

local function isCurrentlyRagdolled(char)
    if not char then return false end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum then return false end
    if PHYSICS_STATES[hum:GetState()] then return true end
    for _, d in ipairs(char:GetDescendants()) do
        if d:IsA("BallSocketConstraint") then return true end
    end
    return false
end

local function waitForRagdoll(char, timeout)
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hum then return false end
    if isCurrentlyRagdolled(char) then return true end
    local confirmed = false
    local conns = {}
    table.insert(conns, hum.StateChanged:Connect(function(_, newState)
        if PHYSICS_STATES[newState] then confirmed = true end
    end))
    table.insert(conns, char.DescendantAdded:Connect(function(desc)
        if desc:IsA("BallSocketConstraint") then confirmed = true end
    end))
    local deadline = os.clock() + timeout
    while os.clock() < deadline and not confirmed do
        if isCurrentlyRagdolled(char) then confirmed = true; break end
        RunService.Heartbeat:Wait()
    end
    for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
    return confirmed
end

local function applyRagdoll()
    if not Config.RagdollEnabled then return true end
    dlogReset()
    local char = LocalPlayer.Character
    if not char then return false end

    if not Config.UseConfirmation then
        fireRagdollOnce()
        task.wait(Config.RagdollDelay)
        return true
    end

    local startTime = os.clock()
    local backoff = 0.06
    for attempt = 1, Config.RagdollMaxAttempts do
        if os.clock() - startTime > Config.RagdollHardDeadline then break end
        if attempt == 1 then
            for i = 1, Config.RagdollBurstCount do
                fireRagdollOnce()
                if i < Config.RagdollBurstCount then task.wait(0.025) end
            end
        else
            fireRagdollOnce()
        end
        local timeout = Config.RagdollTimeout
        if attempt == 1 then timeout = timeout * 1.3 end
        if waitForRagdoll(char, timeout) then
            task.wait(0.04)
            return true
        end
        if attempt < Config.RagdollMaxAttempts then
            task.wait(backoff)
            backoff = math.min(backoff * 1.4, 0.35)
        end
    end
    return false
end

-- ══════════════════════════════════════════════════════════
-- ANTI-RAGDOLL
-- ══════════════════════════════════════════════════════════
local antiRagdollConns = {}

local function cleanRagdoll(char)
    if not char or isTpMoving then return end
    local carpetEquipped = false
    pcall(function()
        local tool = char:FindFirstChild(Config.Tool)
        if tool then
            local hrp = char:FindFirstChild("HumanoidRootPart")
            if hrp then
                for _, obj in ipairs(hrp:GetChildren()) do
                    if obj:IsA("BodyVelocity") or obj:IsA("BodyPosition") or obj:IsA("BodyGyro") then
                        carpetEquipped = true; break
                    end
                end
            end
        end
    end)
    for _, d in ipairs(char:GetDescendants()) do
        if d:IsA("BallSocketConstraint") or d:IsA("NoCollisionConstraint")
        or d:IsA("HingeConstraint")
        or (d:IsA("Attachment") and (d.Name == "A" or d.Name == "B")) then
            pcall(function() d:Destroy() end)
        elseif (d:IsA("BodyVelocity") or d:IsA("BodyPosition") or d:IsA("BodyGyro")) and not carpetEquipped then
            pcall(function() d:Destroy() end)
        end
    end
    for _, d in ipairs(char:GetDescendants()) do
        if d:IsA("Motor6D") then d.Enabled = true end
    end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then
        if PHYSICS_STATES[hum:GetState()] then
            pcall(function() hum:ChangeState(Enum.HumanoidStateType.Running) end)
        end
        pcall(function() Workspace.CurrentCamera.CameraSubject = hum end)
    end
    task.defer(function()
        pcall(function()
            local pm = LocalPlayer:FindFirstChild("PlayerScripts")
            if pm then pm = pm:FindFirstChild("PlayerModule") end
            if pm then require(pm):GetControls():Enable() end
        end)
    end)
end

local function hookAntiRag(char)
    for _, c in ipairs(antiRagdollConns) do pcall(function() c:Disconnect() end) end
    antiRagdollConns = {}
    local hum = char:WaitForChild("Humanoid", 10)
    local hrp = char:WaitForChild("HumanoidRootPart", 10)
    if not hum or not hrp then return end
    table.insert(antiRagdollConns, hum.StateChanged:Connect(function()
        if isTpMoving then return end
        if PHYSICS_STATES[hum:GetState()] then cleanRagdoll(char) end
    end))
    table.insert(antiRagdollConns, char.DescendantAdded:Connect(function(d)
        if isTpMoving then return end
        if d:IsA("BallSocketConstraint") or d:IsA("NoCollisionConstraint") or d:IsA("HingeConstraint") then
            task.defer(function() cleanRagdoll(char) end)
        end
    end))
    table.insert(antiRagdollConns, RunService.Heartbeat:Connect(function()
        if isTpMoving then return end
        if PHYSICS_STATES[hum:GetState()] then cleanRagdoll(char) end
    end))
    if not isTpMoving then cleanRagdoll(char) end
end

local function startAntiRag()
    local char = LocalPlayer.Character
    if char then task.spawn(function() hookAntiRag(char) end) end
    LocalPlayer.CharacterAdded:Connect(function(c)
        task.spawn(function() hookAntiRag(c) end)
    end)
end
startAntiRag()

-- ══════════════════════════════════════════════════════════
-- HELPERS COMUNS
-- ══════════════════════════════════════════════════════════
local _carpetCache = nil
local function findFlyingCarpetMap()
    if _carpetCache and _carpetCache.Parent then return _carpetCache end
    local map = Workspace:FindFirstChild("Map")
    if not map then return nil end
    local carpet = map:FindFirstChild("Carpet")
    if not carpet then return nil end
    if carpet:IsA("Model") then
        if carpet.PrimaryPart then _carpetCache = carpet.PrimaryPart; return _carpetCache end
        for _, c in ipairs(carpet:GetChildren()) do
            if c:IsA("BasePart") then _carpetCache = c; return _carpetCache end
        end
    elseif carpet:IsA("BasePart") then
        _carpetCache = carpet; return _carpetCache
    end
    return nil
end

local function findClaimModel(podium)
    if not podium or not podium.Parent then return nil end
    local claim = podium:FindFirstChild("Claim")
    if claim and claim:IsA("Model") then
        if claim.PrimaryPart then return claim.PrimaryPart end
        for _, c in ipairs(claim:GetChildren()) do if c:IsA("BasePart") then return c end end
    end
    return nil
end

local function getTargetPodiumAndSafePosition(animalData, fallbackPos)
    if not animalData or not animalData.plot then return nil, fallbackPos end
    local plots = Workspace:FindFirstChild("Plots")
    local plot = plots and plots:FindFirstChild(animalData.plot)
    local podiums = plot and plot:FindFirstChild("AnimalPodiums")
    if not podiums then return nil, fallbackPos end
    local safeName = (fallbackPos and fallbackPos.Y > 8.8) and "13" or "3"
    local safePod = podiums:FindFirstChild(safeName)
    local safeBase = safePod and safePod:FindFirstChild("Base")
    local safeSpawn = safeBase and safeBase:FindFirstChild("Spawn")
    return safePod, (safeSpawn and safeSpawn:IsA("BasePart") and safeSpawn.Position) or fallbackPos
end

local function findAdorneeGlobal(animalData)
    if not animalData then return nil end
    local plot = Workspace:FindFirstChild("Plots") and Workspace.Plots:FindFirstChild(animalData.plot)
    if plot then
        local podiums = plot:FindFirstChild("AnimalPodiums")
        if podiums then
            local podium = podiums:FindFirstChild(animalData.slot)
            if podium then
                local base = podium:FindFirstChild("Base")
                if base then
                    local spawn = base:FindFirstChild("Spawn")
                    if spawn then return spawn end
                    return base:FindFirstChildWhichIsA("BasePart") or base
                end
            end
        end
    end
    return nil
end

local function getClosestBaseIdx(pos)
    local closest, dist = 1, math.huge
    for i, basePos in pairs(BASES_LOW) do
        local d = (Vector2.new(pos.X, pos.Z) - Vector2.new(basePos.X, basePos.Z)).Magnitude
        if d < dist then dist = d; closest = i end
    end
    return closest
end

local function isMyBaseAnimal(animalData)
    if not animalData or not animalData.plot then return false end
    local plots = Workspace:FindFirstChild("Plots")
    local plot = plots and plots:FindFirstChild(animalData.plot)
    if not plot then return false end
    local sign = plot:FindFirstChild("PlotSign")
    if sign then
        local sg = sign:FindFirstChildWhichIsA("SurfaceGui", true)
        if sg then
            local lbl = sg:FindFirstChildWhichIsA("TextLabel", true)
            if lbl then
                local t = lbl.Text:lower()
                if t:find(LocalPlayer.DisplayName:lower(), 1, true)
                or t:find(LocalPlayer.Name:lower(), 1, true) then
                    return true
                end
            end
        end
    end
    return false
end

local function walkForward(seconds)
    local char = LocalPlayer.Character
    local hum  = char and char:FindFirstChild("Humanoid")
    local hrp  = char and char:FindFirstChild("HumanoidRootPart")
    if not hum or not hrp then return end
    local look = hrp.CFrame.LookVector
    local ok, Controls = pcall(function()
        return require(LocalPlayer.PlayerScripts:WaitForChild("PlayerModule")):GetControls()
    end)
    if ok and Controls then Controls:Disable() end
    local t0 = os.clock()
    local conn
    conn = RunService.RenderStepped:Connect(function()
        if os.clock() - t0 >= seconds then
            conn:Disconnect()
            hum:Move(Vector3.zero, false)
            if ok and Controls then Controls:Enable() end
            return
        end
        hum:Move(look, false)
    end)
end

-- ══════════════════════════════════════════════════════════
-- INSTANT CLONE
-- ══════════════════════════════════════════════════════════
local function instantClone()
    if _isCloning then return end
    _isCloning = true
    pcall(function()
        local char = LocalPlayer.Character
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        if not (char and hum) then error("No character") end
        local backpack = LocalPlayer.Backpack
        local cloner = backpack:FindFirstChild("Quantum Cloner") or char:FindFirstChild("Quantum Cloner")
        if not cloner then error("No Quantum Cloner") end
        pcall(function() hum:EquipTool(cloner) end)
        cloner:Activate()
        cloneWait(0.05)
        local cloneName = tostring(LocalPlayer.UserId) .. "_Clone"
        for _ = 1, 100 do
            if Workspace:FindFirstChild(cloneName) then break end
            cloneWait(0.05)
        end
        if not Workspace:FindFirstChild(cloneName) then error("Clone not found") end
        local tpButton = nil
        for _ = 1, 20 do
            local toolsFrames = LocalPlayer.PlayerGui:FindFirstChild("ToolsFrames")
            local qcFrame = toolsFrames and toolsFrames:FindFirstChild("QuantumCloner")
            local btn = qcFrame and qcFrame:FindFirstChild("TeleportToClone")
            if btn then tpButton = btn; break end
            cloneWait(0.05)
        end
        if not tpButton then error("TP button missing") end
        tpButton.Visible = true
        if firesignal then
            firesignal(tpButton.MouseButton1Up)
        else
            local VIM = game:GetService("VirtualInputManager")
            local inset = game:GetService("GuiService"):GetGuiInset()
            local pos = tpButton.AbsolutePosition + (tpButton.AbsoluteSize / 2) + inset
            VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 1)
            cloneWait(0.05)
            VIM:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 1)
        end
    end)
    _isCloning = false
end

-- ══════════════════════════════════════════════════════════
-- SCAN
-- ══════════════════════════════════════════════════════════
task.spawn(function()
    local ok1, Sync = pcall(function()
        return require(ReplicatedStorage:WaitForChild("Packages"):WaitForChild("Synchronizer"))
    end)
    local ok2, AnimalsData = pcall(function()
        return require(ReplicatedStorage:WaitForChild("Datas"):WaitForChild("Animals"))
    end)
    local ok3, AnimalsShared = pcall(function()
        return require(ReplicatedStorage:WaitForChild("Shared"):WaitForChild("Animals"))
    end)
    local ok4, NumberUtils = pcall(function()
        return require(ReplicatedStorage:WaitForChild("Utils"):WaitForChild("NumberUtils"))
    end)
    if not (ok1 and ok2 and ok3 and ok4) then return end

    local function scanPlot(plot)
        local ok, ch = pcall(function() return Sync:Get(plot.Name) end)
        if not ok or not ch then return end
        local al = ch:Get("AnimalList")
        if not al then return end
        local owner = ch:Get("Owner")
        local ownerName = (typeof(owner)=="Instance" and owner:IsA("Player") and owner.Name) or (type(owner)=="table" and owner.Name) or "?"
        for i = #AllAnimalsCache, 1, -1 do
            if AllAnimalsCache[i].plot == plot.Name then table.remove(AllAnimalsCache, i) end
        end
        for slot, ad in pairs(al) do
            if type(ad) == "table" then
                local info = AnimalsData[ad.Index]
                if info then
                    local gv = AnimalsShared:GetGeneration(ad.Index, ad.Mutation, ad.Traits, nil)
                    table.insert(AllAnimalsCache, {
                        name = info.DisplayName or ad.Index, index = ad.Index, genValue = gv,
                        genText = "$" .. NumberUtils:ToString(gv) .. "/s",
                        mutation = ad.Mutation or "None", owner = ownerName, plot = plot.Name,
                        slot = tostring(slot), uid = plot.Name .. "_" .. tostring(slot),
                    })
                end
            end
        end
        table.sort(AllAnimalsCache, function(a, b) return a.genValue > b.genValue end)
    end

    local plots = Workspace:WaitForChild("Plots", 8)
    if not plots then return end
    for _, p in ipairs(plots:GetChildren()) do task.spawn(scanPlot, p) end
    plots.ChildAdded:Connect(function(p) task.wait(0.3); task.spawn(scanPlot, p) end)
    plots.ChildRemoved:Connect(function(p)
        for i = #AllAnimalsCache, 1, -1 do
            if AllAnimalsCache[i].plot == p.Name then table.remove(AllAnimalsCache, i) end
        end
    end)
    while true do
        task.wait(3)
        for _, p in ipairs(plots:GetChildren()) do task.spawn(scanPlot, p) end
    end
end)

-- ══════════════════════════════════════════════════════════
-- ███ SIDE TP (atrás do pet - antigo) ███
-- ══════════════════════════════════════════════════════════
local function runSideTp(targetPetData)
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChild("Humanoid")
    if not hrp or not hum then return end

    local targetPart = findAdorneeGlobal(targetPetData)
    if not targetPart then return end

    pcall(function()
        hrp.AssemblyLinearVelocity = Vector3.zero
        hrp.AssemblyAngularVelocity = Vector3.zero
    end)
    applyRagdoll()
    pcall(function() hrp.AssemblyLinearVelocity = Vector3.zero end)

    isTpMoving = true
    local function finishTp()
        isTpMoving = false
        if Config.AfterRagdollClean then
            task.spawn(function()
                task.wait(0.1)
                local c = LocalPlayer.Character
                if c then cleanRagdoll(c) end
            end)
        end
    end

    local exactPos = targetPart.Position
    local targetPodium, targetPosition = getTargetPodiumAndSafePosition(targetPetData, exactPos)
    local claimPart = findClaimModel(targetPodium)

    local directionToPet = targetPosition - hrp.Position
    if directionToPet.Magnitude > 0 then
        directionToPet = Vector3.new(directionToPet.X, 0, directionToPet.Z).Unit
    else
        directionToPet = Vector3.new(0, 0, -1)
    end

    local dirBehind
    if claimPart then
        local df = claimPart.Position - targetPosition
        if df.Magnitude > 0 then
            dirBehind = -Vector3.new(df.X, 0, df.Z).Unit
        else
            dirBehind = -directionToPet
        end
    else
        dirBehind = -directionToPet
    end

    local behindPos = targetPosition + (dirBehind * Config.TpBehindOffset)
    local rpPre = RaycastParams.new()
    rpPre.FilterDescendantsInstances = { char }
    rpPre.FilterType = Enum.RaycastFilterType.Exclude
    local resPre = Workspace:Raycast(
        Vector3.new(behindPos.X, targetPosition.Y + 10, behindPos.Z),
        Vector3.new(0, -1000, 0), rpPre
    )
    if not resPre then finishTp(); return end

    local finalHeight = resPre.Position.Y + 5.5
    local finalPos = Vector3.new(behindPos.X, finalHeight, behindPos.Z)
    local lookTarget = claimPart and Vector3.new(claimPart.Position.X, finalPos.Y, claimPart.Position.Z) or targetPosition
    local finalFacing = CFrame.lookAt(finalPos, lookTarget)
    local facingRot = finalFacing - finalFacing.Position

    hrp.CFrame = CFrame.new(hrp.Position) * facingRot

    if hrp.Position.Y > 25 and targetPosition.Y > 25 then
        hrp.AssemblyLinearVelocity = Vector3.zero
        hrp.AssemblyAngularVelocity = Vector3.zero
        hrp.CFrame = CFrame.new(finalPos) * facingRot
        hrp.AssemblyLinearVelocity = Vector3.zero
        hrp.AssemblyAngularVelocity = Vector3.zero
    else
        local backpack = LocalPlayer.Backpack
        local carpet = backpack:FindFirstChild(Config.Tool) or char:FindFirstChild(Config.Tool)
        if carpet and hum and hum.Parent then pcall(function() hum:EquipTool(carpet) end) end
        if not char.Parent or not hrp.Parent then finishTp(); return end
        hrp.CFrame = CFrame.new(hrp.Position) * facingRot
        if hum and hum.Parent then
            pcall(function() hum:ChangeState(Enum.HumanoidStateType.Jumping) end)
        end
        sideTpWait(0.01)
        if not char.Parent or not hrp.Parent then finishTp(); return end
        hrp.CFrame = CFrame.new(hrp.Position.X, Config.TpJumpHeight, hrp.Position.Z) * facingRot
        sideTpWait(0.1)
        if not char.Parent or not hrp.Parent then finishTp(); return end
        local positionBehindPet = targetPosition + (dirBehind * Config.TpCarpetOffset)
        local carpetPart = findFlyingCarpetMap()
        if not carpetPart then finishTp(); return end
        local carpetPos = carpetPart.Position
        local carpetPosAtHeight = Vector3.new(carpetPos.X, hrp.Position.Y, positionBehindPet.Z)
        hrp.CFrame = CFrame.new(carpetPosAtHeight) * facingRot
        sideTpWait(0.2)
        if not char.Parent or not hrp.Parent then finishTp(); return end
        hrp.AssemblyLinearVelocity = Vector3.zero
        hrp.AssemblyAngularVelocity = Vector3.zero
        hrp.CFrame = CFrame.new(finalPos) * facingRot
        hrp.AssemblyLinearVelocity = Vector3.zero
        hrp.AssemblyAngularVelocity = Vector3.zero
    end

    sideTpWait(0.3)
    instantClone()
    while _isCloning do task.wait() end
    if Config.CloneDoubleEnabled then
        instantClone()
        while _isCloning do task.wait() end
    end

    pcall(function()
        local c2 = LocalPlayer.Character
        local h2 = c2 and c2:FindFirstChildOfClass("Humanoid")
        if h2 then
            local broom = LocalPlayer.Backpack:FindFirstChild(Config.Tool) or c2:FindFirstChild(Config.Tool)
            if broom then h2:EquipTool(broom) end
        end
    end)

    sideTpWait(0.15)
    do
        local xiChar = LocalPlayer.Character
        local xiHrp = xiChar and xiChar:FindFirstChild("HumanoidRootPart")
        local xiTarget = findAdorneeGlobal(targetPetData)
        if xiHrp and xiTarget then
            local vDiff = xiTarget.Position.Y - xiHrp.Position.Y
            if vDiff > 2 then
                local airPos = Vector3.new(xiTarget.Position.X, xiTarget.Position.Y - 8, xiTarget.Position.Z)
                local plat = Instance.new("Part")
                plat.Name = "XiTempPlatform"
                plat.Size = Vector3.new(3, 1, 3)
                plat.Position = airPos - Vector3.new(0, 5, 0)
                plat.Anchored = true; plat.CanCollide = true
                plat.Transparency = 0.3; plat.Parent = Workspace
                RunService.Heartbeat:Wait()
                for _ = 1, 10 do
                    if not LocalPlayer:GetAttribute("Stealing") then
                        xiHrp.AssemblyLinearVelocity = Vector3.new(xiHrp.AssemblyLinearVelocity.X, 0, xiHrp.AssemblyLinearVelocity.Z)
                        xiHrp.CFrame = CFrame.new(airPos)
                        sideTpWait(0.05)
                    end
                end
                task.spawn(function()
                    local s = tick()
                    while tick() - s < 20 do
                        if LocalPlayer:GetAttribute("Stealing") then break end
                        task.wait(0.1)
                    end
                    pcall(function() plat:Destroy() end)
                end)
            else
                for _ = 1, 10 do
                    if LocalPlayer:GetAttribute("Stealing") then break end
                    xiHrp.AssemblyLinearVelocity = Vector3.new(xiHrp.AssemblyLinearVelocity.X, 0, xiHrp.AssemblyLinearVelocity.Z)
                    if (xiHrp.Position - xiTarget.Position).Magnitude > 3 then
                        xiHrp.CFrame = CFrame.new(xiTarget.Position)
                        sideTpWait(0.05)
                    end
                    sideTpWait(0.05)
                end
            end
        end
    end

    finishTp()
end

-- ══════════════════════════════════════════════════════════
-- ███ FRONT TP (frente do pet - novo, otimizado) ███
-- ══════════════════════════════════════════════════════════
local function runFrontTp(targetPetData)
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChild("Humanoid")
    if not hrp or not hum then return end

    local targetPart = findAdorneeGlobal(targetPetData)
    if not targetPart then return end

    pcall(function()
        hrp.AssemblyLinearVelocity = Vector3.zero
        hrp.AssemblyAngularVelocity = Vector3.zero
    end)
    applyRagdoll()
    pcall(function() hrp.AssemblyLinearVelocity = Vector3.zero end)

    isTpMoving = true
    local function finishTp()
        isTpMoving = false
        if Config.AfterRagdollClean then
            task.spawn(function()
                task.wait(0.1)
                local c = LocalPlayer.Character
                if c then cleanRagdoll(c) end
            end)
        end
    end

    local ok, err = pcall(function()
        local exactPos = targetPart.Position
        local backpack = LocalPlayer.Backpack
        local carpet = backpack:FindFirstChild(Config.Tool) or char:FindFirstChild(Config.Tool)
        if carpet then pcall(function() hum:EquipTool(carpet) end) end
        frontTpWait(0.01)

        local isSecondFloor = exactPos.Y > 10
        local plotIndex     = getClosestBaseIdx(exactPos)
        local targetBasePos = isSecondFloor and BASES_HIGH[plotIndex] or BASES_LOW[plotIndex]
        local targetHeight  = math.max(targetBasePos.Y, Config.FrontTpMinHeight)

        local t0 = tick()
        while hrp.Position.Y < targetHeight and (tick() - t0) < 2 do
            hrp.AssemblyLinearVelocity = Vector3.new(0, Config.FrontTpBoostSpeed, 0)
            RunService.Heartbeat:Wait()
        end

        for _ = 1, 8 do
            hrp.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
            if (hrp.Position - targetBasePos).Magnitude > 3 then
                hrp.CFrame = CFrame.new(targetBasePos)
                frontTpWait(0.03)
            end
        end

        if not isSecondFloor then
            local bestSpot = CLONE_POSITIONS_FLOOR[1]
            local minDst = math.huge
            for _, v in ipairs(CLONE_POSITIONS_FLOOR) do
                local d = (targetPart.Position - v).Magnitude
                if d < minDst then minDst = d; bestSpot = v end
            end
            for _ = 1, 4 do
                if (hrp.Position - bestSpot).Magnitude > 3 then
                    hrp.CFrame = CFrame.new(bestSpot)
                    frontTpWait(0.03)
                end
            end
        end

        local bestFace = FACE_TARGETS[1]
        local minFace = math.huge
        for _, v in ipairs(FACE_TARGETS) do
            local d = (hrp.Position - v).Magnitude
            if d < minFace then minFace = d; bestFace = v end
        end
        frontTpWait(0.01)
        hrp.CFrame = CFrame.lookAt(hrp.Position, Vector3.new(bestFace.X, hrp.Position.Y, bestFace.Z))

        local plotUnlocked = true
        pcall(function()
            local plots = Workspace:FindFirstChild("Plots")
            local tp2 = plots and plots:FindFirstChild(targetPetData.plot)
            if tp2 then
                local unlockFolder = tp2:FindFirstChild("Unlock")
                if unlockFolder then
                    for _, item in ipairs(unlockFolder:GetChildren()) do
                        for _, desc in ipairs(item:GetDescendants()) do
                            if desc:IsA("ProximityPrompt") and desc.Enabled then
                                plotUnlocked = false; break
                            end
                        end
                        if not plotUnlocked then break end
                    end
                end
            end
        end)

        if isSecondFloor or not plotUnlocked then
            walkForward(0.25)
            frontTpWait(0.35)
            instantClone()
            while _isCloning do task.wait() end
            frontTpWait(0.20)
        end

        frontTpWait(0.10)
        if carpet then pcall(function() hum:EquipTool(carpet) end) end

        local vertDiff = targetPart.Position.Y - hrp.Position.Y
        if vertDiff > 2 then
            local airPos = Vector3.new(targetPart.Position.X, targetPart.Position.Y - 8, targetPart.Position.Z)
            local plat = Instance.new("Part")
            plat.Name = "XiTempPlatform"
            plat.Size = Vector3.new(3, 1, 3)
            plat.Position = airPos - Vector3.new(0, 5, 0)
            plat.Color = Color3.new(1, 0, 0)
            plat.Material = Enum.Material.Neon
            plat.Anchored = true; plat.CanCollide = true
            plat.Transparency = 0.3; plat.Parent = Workspace
            RunService.Heartbeat:Wait()
            for _ = 1, 10 do
                if LocalPlayer:GetAttribute("Stealing") then break end
                hrp.AssemblyLinearVelocity = Vector3.new(hrp.AssemblyLinearVelocity.X, 0, hrp.AssemblyLinearVelocity.Z)
                hrp.CFrame = CFrame.new(airPos)
                frontTpWait(0.05)
            end
            task.delay(20, function() pcall(function() plat:Destroy() end) end)
        else
            for _ = 1, 10 do
                if LocalPlayer:GetAttribute("Stealing") then break end
                hrp.AssemblyLinearVelocity = Vector3.new(hrp.AssemblyLinearVelocity.X, 0, hrp.AssemblyLinearVelocity.Z)
                if (hrp.Position - targetPart.Position).Magnitude > 3 then
                    hrp.CFrame = CFrame.new(targetPart.Position)
                    frontTpWait(0.05)
                end
                frontTpWait(0.05)
            end
        end
    end)

    if not ok then dlog("FRONT-TP", "Erro: %s", tostring(err)) end
    finishTp()
end

-- ══════════════════════════════════════════════════════════
-- DISPATCHER
-- ══════════════════════════════════════════════════════════
local function runAutoSnipe(targetPetData)
    if isTpMoving then return end

    if not targetPetData then
        if Config.AutoTPPriority then
            for _, pName in ipairs(PRIORITY_LIST) do
                local sn = pName:lower()
                for _, a in ipairs(AllAnimalsCache) do
                    if a and a.name and a.name:lower() == sn and not isMyBaseAnimal(a) then
                        targetPetData = a; break
                    end
                end
                if targetPetData then break end
            end
        end
        if not targetPetData then
            for _, a in ipairs(AllAnimalsCache) do
                if not isMyBaseAnimal(a) then targetPetData = a; break end
            end
        end
    end
    if not targetPetData and SelectedPetData then
        targetPetData = SelectedPetData.animalData
    end
    if not targetPetData then return end

    local char = LocalPlayer.Character
    local hum = char and char:FindFirstChild("Humanoid")
    if not hum or hum.Health <= 0 then return end

    if Config.TpMode == "front" then
        dlog("DISPATCH", "→ Front TP")
        task.spawn(runFrontTp, targetPetData)
    else
        dlog("DISPATCH", "→ Side TP")
        task.spawn(runSideTp, targetPetData)
    end
end

local function tpToBestBrainrot()
    if isTpMoving then return end
    local best = nil
    if Config.AutoTPPriority then
        for _, pN in ipairs(PRIORITY_LIST) do
            local sn = pN:lower()
            for _, a in ipairs(AllAnimalsCache) do
                if a and a.name and a.name:lower() == sn and not isMyBaseAnimal(a) then
                    best = a; break
                end
            end
            if best then break end
        end
    end
    if not best then
        for _, a in ipairs(AllAnimalsCache) do
            if not isMyBaseAnimal(a) then best = a; break end
        end
    end
    if best then
        SelectedPetData = {
            petName = best.name, mpsText = best.genText, mpsValue = best.genValue,
            owner = best.owner, plot = best.plot, slot = best.slot,
            uid = best.uid, mutation = best.mutation, animalData = best,
        }
        runAutoSnipe(best)
    end
end

-- ══════════════════════════════════════════════════════════
-- UI - DARK + PIRÂMIDE + RESPONSIVA
-- ══════════════════════════════════════════════════════════
local COLORS = {
    BG_Main      = Color3.fromRGB(15, 15, 20),
    BG_Header    = Color3.fromRGB(20, 20, 28),
    BG_Card      = Color3.fromRGB(24, 24, 32),
    BG_CardHover = Color3.fromRGB(30, 30, 40),
    BG_Section   = Color3.fromRGB(18, 18, 25),
    BG_TabActive = Color3.fromRGB(32, 32, 44),
    Accent       = Color3.fromRGB(139, 92, 246),
    AccentLight  = Color3.fromRGB(167, 139, 250),
    AccentDark   = Color3.fromRGB(124, 58, 237),
    AccentSoft   = Color3.fromRGB(45, 30, 70),
    AccentGlow   = Color3.fromRGB(196, 181, 253),
    Text         = Color3.fromRGB(245, 245, 250),
    TextSecond   = Color3.fromRGB(180, 180, 195),
    TextMuted    = Color3.fromRGB(120, 120, 135),
    TextOnAccent = Color3.fromRGB(255, 255, 255),
    Border       = Color3.fromRGB(40, 40, 52),
    BorderStrong = Color3.fromRGB(55, 55, 70),
    Danger       = Color3.fromRGB(248, 113, 113),
}

local function tween(obj, time, props)
    local t = TweenService:Create(obj, TweenInfo.new(time, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), props)
    t:Play()
    return t
end

local function computeUIScale()
    local cam = Workspace.CurrentCamera
    local vp = cam.ViewportSize
    local scaleX = vp.X / 1920
    local scaleY = vp.Y / 1080
    local s = math.min(scaleX, scaleY)
    return math.clamp(s, 0.65, 1.2) * Config.UIScale
end

local existing = LocalPlayer:WaitForChild("PlayerGui"):FindFirstChild("EpixSarHub")
if existing then existing:Destroy() end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "EpixSarHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.IgnoreGuiInset = true
ScreenGui.Parent = LocalPlayer.PlayerGui

local UIScale = Instance.new("UIScale", ScreenGui)
UIScale.Scale = computeUIScale()

Workspace.CurrentCamera:GetPropertyChangedSignal("ViewportSize"):Connect(function()
    UIScale.Scale = computeUIScale()
end)

local function buildPyramidLogo(parent, size)
    local frame = Instance.new("Frame", parent)
    frame.Size = UDim2.new(0, size, 0, size)
    frame.BackgroundTransparency = 1

    local triHolder = Instance.new("Frame", frame)
    triHolder.Size = UDim2.new(1, 0, 1, 0)
    triHolder.BackgroundTransparency = 1
    triHolder.ClipsDescendants = true

    local leftLine = Instance.new("Frame", triHolder)
    leftLine.AnchorPoint = Vector2.new(0.5, 1)
    leftLine.Position = UDim2.new(0.30, 0, 0.95, 0)
    leftLine.Size = UDim2.new(0, math.max(2, size*0.04), 0, size * 0.95)
    leftLine.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    leftLine.BorderSizePixel = 0
    leftLine.Rotation = -28
    Instance.new("UICorner", leftLine).CornerRadius = UDim.new(0, 2)

    local rightLine = Instance.new("Frame", triHolder)
    rightLine.AnchorPoint = Vector2.new(0.5, 1)
    rightLine.Position = UDim2.new(0.70, 0, 0.95, 0)
    rightLine.Size = UDim2.new(0, math.max(2, size*0.04), 0, size * 0.95)
    rightLine.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    rightLine.BorderSizePixel = 0
    rightLine.Rotation = 28
    Instance.new("UICorner", rightLine).CornerRadius = UDim.new(0, 2)

    local baseLine = Instance.new("Frame", triHolder)
    baseLine.AnchorPoint = Vector2.new(0.5, 1)
    baseLine.Position = UDim2.new(0.5, 0, 0.95, 0)
    baseLine.Size = UDim2.new(0.65, 0, 0, math.max(2, size*0.04))
    baseLine.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    baseLine.BorderSizePixel = 0
    Instance.new("UICorner", baseLine).CornerRadius = UDim.new(0, 2)

    local eyeFrame = Instance.new("Frame", frame)
    eyeFrame.AnchorPoint = Vector2.new(0.5, 0.5)
    eyeFrame.Position = UDim2.new(0.5, 0, 0.62, 0)
    eyeFrame.Size = UDim2.new(0, size * 0.40, 0, size * 0.24)
    eyeFrame.BackgroundTransparency = 1

    local sclera = Instance.new("Frame", eyeFrame)
    sclera.Size = UDim2.new(1, 0, 1, 0)
    sclera.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    sclera.BorderSizePixel = 0
    Instance.new("UICorner", sclera).CornerRadius = UDim.new(1, 0)

    local pupil = Instance.new("Frame", sclera)
    pupil.AnchorPoint = Vector2.new(0.5, 0.5)
    pupil.Position = UDim2.new(0.5, 0, 0.5, 0)
    pupil.Size = UDim2.new(0, size * 0.13, 0, size * 0.13)
    pupil.BackgroundColor3 = COLORS.BG_Main
    pupil.BorderSizePixel = 0
    Instance.new("UICorner", pupil).CornerRadius = UDim.new(1, 0)

    local glint = Instance.new("Frame", pupil)
    glint.Position = UDim2.new(0.2, 0, 0.2, 0)
    glint.Size = UDim2.new(0, size * 0.04, 0, size * 0.04)
    glint.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    glint.BorderSizePixel = 0
    Instance.new("UICorner", glint).CornerRadius = UDim.new(1, 0)

    local tail = Instance.new("Frame", frame)
    tail.AnchorPoint = Vector2.new(0, 0.5)
    tail.Position = UDim2.new(0.50, 0, 0.78, 0)
    tail.Size = UDim2.new(0, size * 0.18, 0, math.max(2, size*0.03))
    tail.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    tail.BorderSizePixel = 0
    tail.Rotation = 18
    Instance.new("UICorner", tail).CornerRadius = UDim.new(0, 2)

    local tailDot = Instance.new("Frame", frame)
    tailDot.AnchorPoint = Vector2.new(0.5, 0.5)
    tailDot.Position = UDim2.new(0.72, 0, 0.85, 0)
    tailDot.Size = UDim2.new(0, size * 0.05, 0, size * 0.05)
    tailDot.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    tailDot.BorderSizePixel = 0
    Instance.new("UICorner", tailDot).CornerRadius = UDim.new(1, 0)

    return frame
end

local Main = Instance.new("Frame")
Main.Name = "Main"
Main.Size = UDim2.new(0, 460, 0, 620)

if Config.UIPosX and Config.UIPosY then
    Main.Position = UDim2.new(0, Config.UIPosX, 0, Config.UIPosY)
else
    Main.AnchorPoint = Vector2.new(0.5, 0.5)
    Main.Position = UDim2.new(0.5, 0, 0.5, 0)
end

Main.BackgroundColor3 = COLORS.BG_Main
Main.BorderSizePixel = 0
Main.Active = true
Main.Draggable = true
Main.Parent = ScreenGui

Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 16)
local mainStroke = Instance.new("UIStroke", Main)
mainStroke.Color = COLORS.Border
mainStroke.Thickness = 1
mainStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

local mainGradient = Instance.new("UIGradient", Main)
mainGradient.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, Color3.fromRGB(22, 22, 32)),
    ColorSequenceKeypoint.new(1, Color3.fromRGB(15, 15, 20)),
})
mainGradient.Rotation = 135

local Glow = Instance.new("ImageLabel", ScreenGui)
Glow.AnchorPoint = Vector2.new(0.5, 0.5)
Glow.BackgroundTransparency = 1
Glow.Image = "rbxasset://textures/ui/Controls/DropShadow.png"
Glow.ImageColor3 = COLORS.Accent
Glow.ImageTransparency = 0.85
Glow.ScaleType = Enum.ScaleType.Slice
Glow.SliceCenter = Rect.new(24, 24, 232, 232)
Glow.Size = UDim2.new(0, 510, 0, 670)
Glow.ZIndex = 0

local function updateGlow()
    Glow.Position = UDim2.new(
        Main.Position.X.Scale, Main.Position.X.Offset + Main.AbsoluteSize.X/2 - (Main.AnchorPoint.X * Main.AbsoluteSize.X),
        Main.Position.Y.Scale, Main.Position.Y.Offset + Main.AbsoluteSize.Y/2 - (Main.AnchorPoint.Y * Main.AbsoluteSize.Y)
    )
end
updateGlow()

Main:GetPropertyChangedSignal("Position"):Connect(function()
    updateGlow()
    local absPos = Main.AbsolutePosition
    Config.UIPosX = absPos.X
    Config.UIPosY = absPos.Y
    Main.AnchorPoint = Vector2.new(0, 0)
    scheduleSave()
end)

local Header = Instance.new("Frame", Main)
Header.Size = UDim2.new(1, 0, 0, 72)
Header.BackgroundTransparency = 1

local LogoBox = Instance.new("Frame", Header)
LogoBox.Size = UDim2.new(0, 48, 0, 48)
LogoBox.Position = UDim2.new(0, 16, 0.5, -24)
LogoBox.BackgroundColor3 = COLORS.Accent
LogoBox.BorderSizePixel = 0
Instance.new("UICorner", LogoBox).CornerRadius = UDim.new(0, 12)

local logoGrad = Instance.new("UIGradient", LogoBox)
logoGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, COLORS.AccentLight),
    ColorSequenceKeypoint.new(1, COLORS.AccentDark),
})
logoGrad.Rotation = 135

buildPyramidLogo(LogoBox, 30).Position = UDim2.new(0.5, -15, 0, 4)

local LogoText = Instance.new("TextLabel", LogoBox)
LogoText.Size = UDim2.new(1, 0, 0, 14)
LogoText.Position = UDim2.new(0, 0, 1, -16)
LogoText.BackgroundTransparency = 1
LogoText.Text = "E"
LogoText.Font = Enum.Font.GothamBold
LogoText.TextSize = 12
LogoText.TextColor3 = Color3.fromRGB(255, 255, 255)

local TitleBox = Instance.new("Frame", Header)
TitleBox.Size = UDim2.new(0, 220, 0, 44)
TitleBox.Position = UDim2.new(0, 74, 0.5, -22)
TitleBox.BackgroundTransparency = 1

local Title = Instance.new("TextLabel", TitleBox)
Title.Size = UDim2.new(1, 0, 0, 22)
Title.Position = UDim2.new(0, 0, 0, 2)
Title.BackgroundTransparency = 1
Title.Text = "EpixSar Hub"
Title.Font = Enum.Font.GothamBold
Title.TextSize = 18
Title.TextColor3 = COLORS.Text
Title.TextXAlignment = Enum.TextXAlignment.Left

local Subtitle = Instance.new("TextLabel", TitleBox)
Subtitle.Size = UDim2.new(1, 0, 0, 14)
Subtitle.Position = UDim2.new(0, 0, 0, 26)
Subtitle.BackgroundTransparency = 1
Subtitle.Text = "Steal a Brainrot • v8"
Subtitle.Font = Enum.Font.Gotham
Subtitle.TextSize = 11
Subtitle.TextColor3 = COLORS.TextMuted
Subtitle.TextXAlignment = Enum.TextXAlignment.Left

local HeaderLine = Instance.new("Frame", Main)
HeaderLine.Size = UDim2.new(1, -36, 0, 1)
HeaderLine.Position = UDim2.new(0, 18, 0, 72)
HeaderLine.BackgroundColor3 = COLORS.Border
HeaderLine.BorderSizePixel = 0

local MinBtnCard = Instance.new("TextButton", Header)
MinBtnCard.Size = UDim2.new(0, 30, 0, 30)
MinBtnCard.Position = UDim2.new(1, -78, 0.5, -15)
MinBtnCard.BackgroundColor3 = COLORS.BG_Card
MinBtnCard.Text = "—"
MinBtnCard.Font = Enum.Font.GothamBold
MinBtnCard.TextSize = 14
MinBtnCard.TextColor3 = COLORS.TextSecond
MinBtnCard.BorderSizePixel = 0
MinBtnCard.AutoButtonColor = false
Instance.new("UICorner", MinBtnCard).CornerRadius = UDim.new(0, 8)

local CloseBtn = Instance.new("TextButton", Header)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -42, 0.5, -15)
CloseBtn.BackgroundColor3 = COLORS.BG_Card
CloseBtn.Text = "×"
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.TextSize = 18
CloseBtn.TextColor3 = COLORS.TextSecond
CloseBtn.BorderSizePixel = 0
CloseBtn.AutoButtonColor = false
Instance.new("UICorner", CloseBtn).CornerRadius = UDim.new(0, 8)

CloseBtn.MouseEnter:Connect(function()
    tween(CloseBtn, 0.15, { BackgroundColor3 = COLORS.Danger, TextColor3 = COLORS.TextOnAccent })
end)
CloseBtn.MouseLeave:Connect(function()
    tween(CloseBtn, 0.15, { BackgroundColor3 = COLORS.BG_Card, TextColor3 = COLORS.TextSecond })
end)
MinBtnCard.MouseEnter:Connect(function()
    tween(MinBtnCard, 0.15, { BackgroundColor3 = COLORS.Accent, TextColor3 = COLORS.TextOnAccent })
end)
MinBtnCard.MouseLeave:Connect(function()
    tween(MinBtnCard, 0.15, { BackgroundColor3 = COLORS.BG_Card, TextColor3 = COLORS.TextSecond })
end)

local TabsBar = Instance.new("Frame", Main)
TabsBar.Size = UDim2.new(1, -36, 0, 40)
TabsBar.Position = UDim2.new(0, 18, 0, 86)
TabsBar.BackgroundColor3 = COLORS.BG_Section
TabsBar.BorderSizePixel = 0
Instance.new("UICorner", TabsBar).CornerRadius = UDim.new(0, 10)

local tabsLayout = Instance.new("UIListLayout", TabsBar)
tabsLayout.FillDirection = Enum.FillDirection.Horizontal
tabsLayout.SortOrder = Enum.SortOrder.LayoutOrder

local tabsPadding = Instance.new("UIPadding", TabsBar)
tabsPadding.PaddingTop = UDim.new(0, 4)
tabsPadding.PaddingBottom = UDim.new(0, 4)
tabsPadding.PaddingLeft = UDim.new(0, 4)
tabsPadding.PaddingRight = UDim.new(0, 4)

local tabPages = {}
local activeTab = nil

local function createTab(name, icon)
    local btn = Instance.new("TextButton", TabsBar)
    btn.Size = UDim2.new(0, 0, 1, 0)
    btn.BackgroundColor3 = COLORS.BG_TabActive
    btn.BackgroundTransparency = 1
    btn.Text = icon .. "  " .. name
    btn.Font = Enum.Font.GothamMedium
    btn.TextSize = 12
    btn.TextColor3 = COLORS.TextMuted
    btn.BorderSizePixel = 0
    btn.AutoButtonColor = false
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)
    local flex = Instance.new("UIFlexItem", btn)
    flex.FlexMode = Enum.UIFlexMode.Fill

    local page = Instance.new("ScrollingFrame", Main)
    page.Size = UDim2.new(1, -36, 1, -150)
    page.Position = UDim2.new(0, 18, 0, 138)
    page.BackgroundTransparency = 1
    page.BorderSizePixel = 0
    page.ScrollBarThickness = 3
    page.ScrollBarImageColor3 = COLORS.Border
    page.CanvasSize = UDim2.new(0, 0, 0, 0)
    page.AutomaticCanvasSize = Enum.AutomaticSize.Y
    page.Visible = false
    page:SetAttribute("nextOrder", 0)

    local pageLayout = Instance.new("UIListLayout", page)
    pageLayout.Padding = UDim.new(0, 8)
    pageLayout.SortOrder = Enum.SortOrder.LayoutOrder
    local pagePad = Instance.new("UIPadding", page)
    pagePad.PaddingTop = UDim.new(0, 4)
    pagePad.PaddingBottom = UDim.new(0, 12)
    pagePad.PaddingRight = UDim.new(0, 4)

    tabPages[name] = { btn = btn, page = page }

    btn.MouseButton1Click:Connect(function()
        if activeTab == name then return end
        for n, t in pairs(tabPages) do
            t.page.Visible = false
            tween(t.btn, 0.2, { BackgroundTransparency = 1, TextColor3 = COLORS.TextMuted })
        end
        page.Visible = true
        tween(btn, 0.2, { BackgroundTransparency = 0, BackgroundColor3 = COLORS.BG_TabActive, TextColor3 = COLORS.Text })
        activeTab = name
    end)
    return page
end

local function nextOrder(parent)
    local n = (parent:GetAttribute("nextOrder") or 0)
    parent:SetAttribute("nextOrder", n + 1)
    return n
end

local function createCard(parent, height)
    local card = Instance.new("Frame", parent)
    card.Size = UDim2.new(1, 0, 0, height or 70)
    card.BackgroundColor3 = COLORS.BG_Card
    card.BorderSizePixel = 0
    card.LayoutOrder = nextOrder(parent)
    Instance.new("UICorner", card).CornerRadius = UDim.new(0, 12)
    local stroke = Instance.new("UIStroke", card)
    stroke.Color = COLORS.Border
    stroke.Thickness = 1
    local pad = Instance.new("UIPadding", card)
    pad.PaddingTop = UDim.new(0, 12)
    pad.PaddingBottom = UDim.new(0, 12)
    pad.PaddingLeft = UDim.new(0, 16)
    pad.PaddingRight = UDim.new(0, 16)
    return card
end

local function createLabel(parent, text, size, color, bold)
    local lbl = Instance.new("TextLabel", parent)
    lbl.BackgroundTransparency = 1
    lbl.Text = text
    lbl.Font = bold and Enum.Font.GothamBold or Enum.Font.Gotham
    lbl.TextSize = size or 14
    lbl.TextColor3 = color or COLORS.Text
    lbl.TextXAlignment = Enum.TextXAlignment.Left
    lbl.Size = UDim2.new(1, 0, 0, size or 14)
    return lbl
end

local function createToggle(parent, configKey, label, sublabel)
    local initial = Config[configKey]
    local card = createCard(parent, sublabel and 64 or 52)
    local title = createLabel(card, label, 14, COLORS.Text, true)
    title.Position = UDim2.new(0, 0, 0, sublabel and 0 or 4)
    title.Size = UDim2.new(1, -60, 0, 18)
    if sublabel then
        local sub = createLabel(card, sublabel, 11, COLORS.TextMuted, false)
        sub.Position = UDim2.new(0, 0, 0, 20)
        sub.Size = UDim2.new(1, -60, 0, 14)
    end
    local toggleBg = Instance.new("Frame", card)
    toggleBg.Size = UDim2.new(0, 44, 0, 24)
    toggleBg.Position = UDim2.new(1, -44, 0.5, -12)
    toggleBg.BackgroundColor3 = initial and COLORS.Accent or COLORS.Border
    toggleBg.BorderSizePixel = 0
    Instance.new("UICorner", toggleBg).CornerRadius = UDim.new(1, 0)
    local knob = Instance.new("Frame", toggleBg)
    knob.Size = UDim2.new(0, 18, 0, 18)
    knob.Position = initial and UDim2.new(1, -21, 0.5, -9) or UDim2.new(0, 3, 0.5, -9)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)
    local btn = Instance.new("TextButton", toggleBg)
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = ""
    btn.MouseButton1Click:Connect(function()
        Config[configKey] = not Config[configKey]
        local state = Config[configKey]
        tween(toggleBg, 0.2, { BackgroundColor3 = state and COLORS.Accent or COLORS.Border })
        tween(knob, 0.2, { Position = state and UDim2.new(1, -21, 0.5, -9) or UDim2.new(0, 3, 0.5, -9) })
        scheduleSave()
    end)
    return card
end

local function createSlider(parent, configKey, label, sublabel, min, max, step, formatter)
    formatter = formatter or function(v) return string.format("%.2f", v) end
    local initial = Config[configKey]
    local card = createCard(parent, sublabel and 78 or 66)
    local title = createLabel(card, label, 14, COLORS.Text, true)
    title.Position = UDim2.new(0, 0, 0, 0)
    title.Size = UDim2.new(1, -80, 0, 18)
    if sublabel then
        local sub = createLabel(card, sublabel, 11, COLORS.TextMuted, false)
        sub.Position = UDim2.new(0, 0, 0, 20)
        sub.Size = UDim2.new(1, -80, 0, 14)
    end
    local badge = Instance.new("Frame", card)
    badge.Size = UDim2.new(0, 70, 0, 22)
    badge.Position = UDim2.new(1, -70, 0, 0)
    badge.BackgroundColor3 = COLORS.AccentSoft
    badge.BorderSizePixel = 0
    Instance.new("UICorner", badge).CornerRadius = UDim.new(0, 6)
    local valueLabel = Instance.new("TextLabel", badge)
    valueLabel.Size = UDim2.new(1, 0, 1, 0)
    valueLabel.BackgroundTransparency = 1
    valueLabel.Text = formatter(initial)
    valueLabel.Font = Enum.Font.GothamBold
    valueLabel.TextSize = 11
    valueLabel.TextColor3 = COLORS.AccentLight
    local track = Instance.new("Frame", card)
    track.Size = UDim2.new(1, 0, 0, 4)
    track.Position = UDim2.new(0, 0, 1, -10)
    track.BackgroundColor3 = COLORS.Border
    track.BorderSizePixel = 0
    Instance.new("UICorner", track).CornerRadius = UDim.new(1, 0)
    local fill = Instance.new("Frame", track)
    fill.BackgroundColor3 = COLORS.Accent
    fill.BorderSizePixel = 0
    Instance.new("UICorner", fill).CornerRadius = UDim.new(1, 0)
    local fillGrad = Instance.new("UIGradient", fill)
    fillGrad.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, COLORS.AccentDark),
        ColorSequenceKeypoint.new(1, COLORS.AccentLight),
    })
    local knob = Instance.new("Frame", track)
    knob.Size = UDim2.new(0, 16, 0, 16)
    knob.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
    knob.BorderSizePixel = 0
    knob.AnchorPoint = Vector2.new(0.5, 0.5)
    Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)
    local kStroke = Instance.new("UIStroke", knob)
    kStroke.Color = COLORS.Accent
    kStroke.Thickness = 2
    local function setValue(v, fireCallback)
        v = math.clamp(v, min, max)
        if step and step > 0 then
            v = math.floor((v - min) / step + 0.5) * step + min
            v = math.clamp(v, min, max)
        end
        local alpha = (v - min) / (max - min)
        fill.Size = UDim2.new(alpha, 0, 1, 0)
        knob.Position = UDim2.new(alpha, 0, 0.5, 0)
        valueLabel.Text = formatter(v)
        if fireCallback then
            Config[configKey] = v
            scheduleSave()
        end
        return v
    end
    setValue(initial, false)
    local dragging = false
    local hitbox = Instance.new("TextButton", track)
    hitbox.Size = UDim2.new(1, 20, 0, 26)
    hitbox.Position = UDim2.new(0, -10, 0.5, -13)
    hitbox.BackgroundTransparency = 1
    hitbox.Text = ""
    local function updateFromInput(input)
        local trackAbs = track.AbsolutePosition.X
        local trackSize = track.AbsoluteSize.X
        local mouseX = input.Position.X
        local alpha = math.clamp((mouseX - trackAbs) / trackSize, 0, 1)
        setValue(min + alpha * (max - min), true)
    end
    hitbox.MouseButton1Down:Connect(function()
        dragging = true
        local mouse = UserInputService:GetMouseLocation()
        updateFromInput({Position = mouse})
    end)
    UserInputService.InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
            dragging = false
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if not dragging then return end
        if input.UserInputType ~= Enum.UserInputType.MouseMovement
        and input.UserInputType ~= Enum.UserInputType.Touch then return end
        updateFromInput(input)
    end)
    return card
end

local function createButton(parent, label, primary, onClick)
    local card = Instance.new("Frame", parent)
    card.Size = UDim2.new(1, 0, 0, 44)
    card.BackgroundColor3 = primary and COLORS.Accent or COLORS.BG_Card
    card.BorderSizePixel = 0
    card.LayoutOrder = nextOrder(parent)
    Instance.new("UICorner", card).CornerRadius = UDim.new(0, 10)
    if primary then
        local grad = Instance.new("UIGradient", card)
        grad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, COLORS.AccentLight),
            ColorSequenceKeypoint.new(1, COLORS.AccentDark),
        })
        grad.Rotation = 90
    else
        local stroke = Instance.new("UIStroke", card)
        stroke.Color = COLORS.Border
        stroke.Thickness = 1
    end
    local btn = Instance.new("TextButton", card)
    btn.Size = UDim2.new(1, 0, 1, 0)
    btn.BackgroundTransparency = 1
    btn.Text = label
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 13
    btn.TextColor3 = primary and COLORS.TextOnAccent or COLORS.Text
    btn.AutoButtonColor = false
    btn.MouseEnter:Connect(function()
        tween(card, 0.15, { BackgroundColor3 = primary and COLORS.AccentDark or COLORS.BG_CardHover })
    end)
    btn.MouseLeave:Connect(function()
        tween(card, 0.15, { BackgroundColor3 = primary and COLORS.Accent or COLORS.BG_Card })
    end)
    btn.MouseButton1Click:Connect(function() if onClick then onClick() end end)
    return card
end

local function createKeybind(parent, configKey, label, sublabel)
    local currentKey = Config[configKey]
    local card = createCard(parent, sublabel and 64 or 52)
    local title = createLabel(card, label, 14, COLORS.Text, true)
    title.Position = UDim2.new(0, 0, 0, sublabel and 0 or 4)
    title.Size = UDim2.new(1, -90, 0, 18)
    if sublabel then
        local sub = createLabel(card, sublabel, 11, COLORS.TextMuted, false)
        sub.Position = UDim2.new(0, 0, 0, 20)
        sub.Size = UDim2.new(1, -90, 0, 14)
    end
    local btn = Instance.new("TextButton", card)
    btn.Size = UDim2.new(0, 80, 0, 30)
    btn.Position = UDim2.new(1, -80, 0.5, -15)
    btn.BackgroundColor3 = COLORS.AccentSoft
    btn.Text = currentKey
    btn.Font = Enum.Font.GothamBold
    btn.TextSize = 12
    btn.TextColor3 = COLORS.AccentLight
    btn.BorderSizePixel = 0
    btn.AutoButtonColor = false
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)
    local listening = false
    btn.MouseButton1Click:Connect(function()
        if listening then return end
        listening = true
        btn.Text = "..."
        tween(btn, 0.15, { BackgroundColor3 = COLORS.Accent, TextColor3 = COLORS.TextOnAccent })
        local conn
        conn = UserInputService.InputBegan:Connect(function(input, processed)
            if processed then return end
            if input.UserInputType == Enum.UserInputType.Keyboard then
                local keyName = input.KeyCode.Name
                btn.Text = keyName
                tween(btn, 0.15, { BackgroundColor3 = COLORS.AccentSoft, TextColor3 = COLORS.AccentLight })
                listening = false
                conn:Disconnect()
                Config[configKey] = keyName
                scheduleSave()
            end
        end)
    end)
    return card
end

local function createSegmented(parent, configKey, label, sublabel, options)
    local card = createCard(parent, sublabel and 80 or 68)
    local title = createLabel(card, label, 14, COLORS.Text, true)
    title.Position = UDim2.new(0, 0, 0, 0)
    title.Size = UDim2.new(1, 0, 0, 18)
    if sublabel then
        local sub = createLabel(card, sublabel, 11, COLORS.TextMuted, false)
        sub.Position = UDim2.new(0, 0, 0, 20)
        sub.Size = UDim2.new(1, 0, 0, 14)
    end
    local segBg = Instance.new("Frame", card)
    segBg.Size = UDim2.new(1, 0, 0, 32)
    segBg.Position = UDim2.new(0, 0, 1, -32)
    segBg.BackgroundColor3 = COLORS.BG_Section
    segBg.BorderSizePixel = 0
    Instance.new("UICorner", segBg).CornerRadius = UDim.new(0, 8)
    local segPad = Instance.new("UIPadding", segBg)
    segPad.PaddingLeft = UDim.new(0, 3); segPad.PaddingRight = UDim.new(0, 3)
    segPad.PaddingTop = UDim.new(0, 3); segPad.PaddingBottom = UDim.new(0, 3)
    local segLayout = Instance.new("UIListLayout", segBg)
    segLayout.FillDirection = Enum.FillDirection.Horizontal
    segLayout.Padding = UDim.new(0, 0)
    local buttons = {}
    local function updateButtons()
        for val, b in pairs(buttons) do
            if val == Config[configKey] then
                tween(b, 0.2, { BackgroundColor3 = COLORS.Accent, BackgroundTransparency = 0 })
                tween(b:FindFirstChildOfClass("TextLabel"), 0.2, { TextColor3 = COLORS.TextOnAccent })
            else
                tween(b, 0.2, { BackgroundTransparency = 1 })
                tween(b:FindFirstChildOfClass("TextLabel"), 0.2, { TextColor3 = COLORS.TextSecond })
            end
        end
    end
    for _, opt in ipairs(options) do
        local b = Instance.new("TextButton", segBg)
        b.Size = UDim2.new(0, 0, 1, 0)
        b.BackgroundColor3 = COLORS.Accent
        b.BackgroundTransparency = 1
        b.Text = ""
        b.BorderSizePixel = 0
        b.AutoButtonColor = false
        Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
        local flex = Instance.new("UIFlexItem", b)
        flex.FlexMode = Enum.UIFlexMode.Fill
        local lbl = Instance.new("TextLabel", b)
        lbl.Size = UDim2.new(1, 0, 1, 0)
        lbl.BackgroundTransparency = 1
        lbl.Text = opt.label
        lbl.Font = Enum.Font.GothamBold
        lbl.TextSize = 12
        lbl.TextColor3 = COLORS.TextSecond
        buttons[opt.value] = b
        b.MouseButton1Click:Connect(function()
            Config[configKey] = opt.value
            updateButtons()
            scheduleSave()
        end)
    end
    updateButtons()
    return card
end

local function createSection(parent, text)
    local frame = Instance.new("Frame", parent)
    frame.Size = UDim2.new(1, 0, 0, 24)
    frame.BackgroundTransparency = 1
    frame.LayoutOrder = nextOrder(parent)
    local lbl = createLabel(frame, text:upper(), 11, COLORS.TextMuted, true)
    lbl.Size = UDim2.new(1, 0, 1, 0)
    lbl.TextYAlignment = Enum.TextYAlignment.Bottom
    return frame
end

local PageMain    = createTab("Principal", "⚡")
local PageRagdoll = createTab("Ragdoll", "🎯")
local PageTP      = createTab("Teleporte", "✈")

createSection(PageMain, "Modo de Teleporte")
createSegmented(PageMain, "TpMode", "Modo TP", "Side: lateral atrás do pet | Front: frontal direto", {
    { label = "Side TP",  value = "side"  },
    { label = "Front TP", value = "front" },
})

createSection(PageMain, "Atalhos")
createKeybind(PageMain, "TpKey", "Tecla do TP", "Botão para executar Ragdoll + TP")
createKeybind(PageMain, "CloneKey", "Tecla do Clone", "Botão para clonar manualmente")

createSection(PageMain, "Automação")
createToggle(PageMain, "AutoTPEnabled", "Auto TP", "Executa TP automaticamente ao entrar")
createToggle(PageMain, "AutoTPPriority", "Prioridade de Pets", "Usa lista de pets prioritários")

createSection(PageMain, "Ações")
createButton(PageMain, "▶  Executar TP Agora", true, function()
    task.spawn(tpToBestBrainrot)
end)
createButton(PageMain, "⟳  Clone Manual", false, function()
    task.spawn(instantClone)
end)

createSection(PageMain, "Sistema")
createToggle(PageMain, "DebugLogs", "Logs no Console", "Mostra logs detalhados (F9)")
createButton(PageMain, "↻  Resetar Configurações", false, function()
    for k, v in pairs(DEFAULT_CONFIG) do Config[k] = v end
    Config.UIPosX = nil; Config.UIPosY = nil
    saveConfig(Config)
    print("[EpixSar] Reexecute o script pra aplicar.")
end)

createSection(PageRagdoll, "Sistema")
createToggle(PageRagdoll, "RagdollEnabled", "Ragdoll Ativo", "Aplica ragdoll antes de teleportar")
createToggle(PageRagdoll, "UseConfirmation", "Modo Confirmação", "ON: espera servidor confirmar | OFF: usa só o delay")
createToggle(PageRagdoll, "AfterRagdollClean", "Limpar Após TP", "Remove ragdoll quando TP terminar")

createSection(PageRagdoll, "Timing")
createSlider(PageRagdoll, "RagdollDelay", "Atraso do Ragdoll", "Delay fixo após disparar (modo OFF)", 0.01, 0.30, 0.01,
    function(v) return string.format("%.2fs", v) end)
createSlider(PageRagdoll, "RagdollTimeout", "Timeout por Tentativa", "Tempo aguardando confirmação", 0.20, 1.50, 0.05,
    function(v) return string.format("%.2fs", v) end)
createSlider(PageRagdoll, "RagdollHardDeadline", "Deadline Total", "Tempo máximo absoluto", 1.0, 5.0, 0.10,
    function(v) return string.format("%.2fs", v) end)

createSection(PageRagdoll, "Robustez")
createSlider(PageRagdoll, "RagdollMaxAttempts", "Tentativas Máximas", "Quantas vezes retentar", 1, 10, 1,
    function(v) return string.format("%d", v) end)
createSlider(PageRagdoll, "RagdollBurstCount", "Burst de Disparos", "Pacotes em paralelo na 1ª tentativa", 1, 5, 1,
    function(v) return string.format("%d", v) end)

createSection(PageTP, "Side TP")
createSlider(PageTP, "TpDuration", "Duração do Side TP", "Tempo total da rotina lateral", 0.30, 3.00, 0.05,
    function(v) return string.format("%.2fs", v) end)
createSlider(PageTP, "TpJumpHeight", "Altura do Pulo", "Y do ponto alto antes do carpet", 20, 60, 1,
    function(v) return string.format("%d studs", v) end)
createSlider(PageTP, "TpCarpetOffset", "Offset do Carpet", "Distância no slide", 10, 30, 1,
    function(v) return string.format("%d studs", v) end)
createSlider(PageTP, "TpBehindOffset", "Offset Final", "Distância atrás do pet", 3, 15, 1,
    function(v) return string.format("%d studs", v) end)

createSection(PageTP, "Front TP")
createSlider(PageTP, "FrontTpDuration", "Duração do Front TP", "Tempo total da rotina frontal", 0.50, 3.00, 0.05,
    function(v) return string.format("%.2fs", v) end)
createSlider(PageTP, "FrontTpBoostSpeed", "Velocidade do Boost", "Velocidade vertical (Y)", 100, 500, 10,
    function(v) return string.format("%d", v) end)
createSlider(PageTP, "FrontTpMinHeight", "Altura Mínima", "Altura mínima do boost", 30, 100, 5,
    function(v) return string.format("%d studs", v) end)

createSection(PageTP, "Clone")
createSlider(PageTP, "CloneDuration", "Duração do Clone", "Tempo da rotina de clonagem", 0.15, 1.50, 0.05,
    function(v) return string.format("%.2fs", v) end)
createToggle(PageTP, "CloneDoubleEnabled", "Clone Duplo (Side TP)", "Faz 2 clones no Side TP")

createSection(PageTP, "Aparência")
createSlider(PageTP, "UIScale", "Escala da UI", "Tamanho geral da interface", 0.5, 1.5, 0.05,
    function(v)
        UIScale.Scale = computeUIScale()
        return string.format("%.0f%%", v * 100)
    end)

task.defer(function()
    activeTab = nil
    for n, t in pairs(tabPages) do
        t.page.Visible = false
        t.btn.BackgroundTransparency = 1
        t.btn.TextColor3 = COLORS.TextMuted
    end
    tabPages["Principal"].page.Visible = true
    tabPages["Principal"].btn.BackgroundTransparency = 0
    tabPages["Principal"].btn.BackgroundColor3 = COLORS.BG_TabActive
    tabPages["Principal"].btn.TextColor3 = COLORS.Text
    activeTab = "Principal"
end)

local MinFloat = Instance.new("Frame", ScreenGui)
MinFloat.Size = UDim2.new(0, 56, 0, 56)
MinFloat.Position = UDim2.new(0, 24, 0.5, -28)
MinFloat.BackgroundColor3 = COLORS.Accent
MinFloat.BorderSizePixel = 0
MinFloat.Visible = false
MinFloat.Active = true
MinFloat.Draggable = true
Instance.new("UICorner", MinFloat).CornerRadius = UDim.new(1, 0)

local floatGrad = Instance.new("UIGradient", MinFloat)
floatGrad.Color = ColorSequence.new({
    ColorSequenceKeypoint.new(0, COLORS.AccentLight),
    ColorSequenceKeypoint.new(1, COLORS.AccentDark),
})
floatGrad.Rotation = 135

local floatStroke = Instance.new("UIStroke", MinFloat)
floatStroke.Color = COLORS.AccentGlow
floatStroke.Thickness = 2
floatStroke.Transparency = 0.5

buildPyramidLogo(MinFloat, 36).Position = UDim2.new(0.5, -18, 0.5, -20)

local floatBtn = Instance.new("TextButton", MinFloat)
floatBtn.Size = UDim2.new(1, 0, 1, 0)
floatBtn.BackgroundTransparency = 1
floatBtn.Text = ""

local function hideUI()
    Main.Visible = false
    Glow.Visible = false
    MinFloat.Visible = true
end
local function showUI()
    Main.Visible = true
    Glow.Visible = true
    MinFloat.Visible = false
end

CloseBtn.MouseButton1Click:Connect(hideUI)
MinBtnCard.MouseButton1Click:Connect(hideUI)
floatBtn.MouseButton1Click:Connect(showUI)

local function safeKey(name, fallback)
    if type(name) ~= "string" or name == "" then return fallback end
    local ok, kc = pcall(function() return Enum.KeyCode[name] end)
    return (ok and kc) or fallback
end

UserInputService.InputBegan:Connect(function(input, processed)
    if processed then return end
    if input.KeyCode == safeKey(Config.TpKey, Enum.KeyCode.T) then
        tpToBestBrainrot()
    end
    if input.KeyCode == safeKey(Config.CloneKey, Enum.KeyCode.V) then
        task.spawn(instantClone)
    end
    if input.KeyCode == safeKey(Config.UIToggleKey, Enum.KeyCode.RightShift) then
        if Main.Visible then hideUI() else showUI() end
    end
end)

task.spawn(function()
    while not Config.AutoTPEnabled do task.wait(0.5) end
    while #AllAnimalsCache == 0 do task.wait(0.1) end
    task.wait(0.3)
    if Config.AutoTPEnabled then tpToBestBrainrot() end
end)

LocalPlayer.CharacterRemoving:Connect(function() saveConfig(Config) end)
game:BindToClose(function() saveConfig(Config) end)

_G.runAutoSnipe     = runAutoSnipe
_G.runSideTp        = runSideTp
_G.runFrontTp       = runFrontTp
_G.tpToBestBrainrot = tpToBestBrainrot
_G.instantClone     = instantClone
_G.EpixSarConfig    = Config
_G.EpixSarSave      = function() saveConfig(Config) end
_G.EpixSarHideUI    = hideUI
_G.EpixSarShowUI    = showUI

if fileSystemAvailable() then
    print("[EpixSar Hub v8] ✓ | Side TP + Front TP | Config persistente")
else
    print("[EpixSar Hub v8] ✓ | Side TP + Front TP | ⚠ Sem persistência")
end
print("[EpixSar] Modo atual: " .. Config.TpMode:upper() .. " TP")
print("[EpixSar] RightShift = UI | " .. Config.TpKey .. " = TP | " .. Config.CloneKey .. " = Clone")

-- ============================================
-- ADMIN PANEL (Bullys Hub Style) - MESCLADO
-- ============================================

do  -- escopo para evitar conflitos com variáveis do hub
    local AdminPlayers = game:GetService("Players")
    local AdminRunService = game:GetService("RunService")
    local AdminUserInputService = game:GetService("UserInputService")
    local AdminReplicatedStorage = game:GetService("ReplicatedStorage")
    local AdminWorkspace = game:GetService("Workspace")
    local AdminTweenService = game:GetService("TweenService")
    local AdminVirtualInputManager = game:GetService("VirtualInputManager")
    local AdminGuiService = game:GetService("GuiService")
    local AdminLocalPlayer = AdminPlayers.LocalPlayer
    local AdminPlayerGui = AdminLocalPlayer:WaitForChild("PlayerGui")

    -- ══════════════════════════════════════════════════════════
    -- CONFIGURAÇÕES DO PAINEL (renomeado para evitar conflito)
    -- ══════════════════════════════════════════════════════════
    local AdminConfig = {
        HideAdminPanel = false,
        UILocked = false,
        ProximityAP = false,
        ProximityRange = 15,
        ClickToAP = false,
        ClickToAPSingleCommand = true,
        AutoDestroyTurrets = false,
        DisableClickToAPOnMoby = false,
        DisableProximitySpamOnMoby = false,
        DisableClickToAPOnKawaifu = false,
        DisableProximitySpamOnKawaifu = false,
        HideKawaifuFromPanel = false,
        StealSpeed = 20,
    }

    -- ══════════════════════════════════════════════════════════
    -- CORES (renomeado)
    -- ══════════════════════════════════════════════════════════
    local AdminTheme = {
        Background      = Color3.fromRGB(10, 10, 10),
        Surface         = Color3.fromRGB(22, 22, 22),
        SurfaceHighlight= Color3.fromRGB(38, 38, 38),
        Accent1         = Color3.fromRGB(210, 210, 210),
        Accent2         = Color3.fromRGB(150, 150, 150),
        TextPrimary     = Color3.fromRGB(245, 245, 245),
        TextSecondary   = Color3.fromRGB(175, 175, 175),
        Success         = Color3.fromRGB(210, 210, 210),
        Error           = Color3.fromRGB(210, 80, 80),
    }

    -- ══════════════════════════════════════════════════════════
    -- UTILITÁRIOS (com nomes únicos)
    -- ══════════════════════════════════════════════════════════
    local function AdminShowNotification(title, text)
        local existing = AdminPlayerGui:FindFirstChild("AdminNotif")
        if existing then existing:Destroy() end

        local sg = Instance.new("ScreenGui", AdminPlayerGui)
        sg.Name = "AdminNotif"; sg.ResetOnSpawn = false

        local f = Instance.new("Frame", sg)
        f.Size = UDim2.new(0, 290, 0, 54)
        f.Position = UDim2.new(0.5, -145, 0, 80)
        f.BackgroundColor3 = Color3.fromRGB(6, 6, 12)
        f.BackgroundTransparency = 1
        f.BorderSizePixel = 0
        Instance.new("UICorner", f).CornerRadius = UDim.new(0, 9)

        local stroke = Instance.new("UIStroke", f)
        stroke.Thickness = 1; stroke.Color = AdminTheme.Accent2; stroke.Transparency = 1

        local bar = Instance.new("Frame", f)
        bar.Size = UDim2.new(0, 3, 1, -12); bar.Position = UDim2.new(0, 5, 0, 6)
        bar.BackgroundColor3 = AdminTheme.Accent1; bar.BorderSizePixel = 0
        bar.BackgroundTransparency = 1
        Instance.new("UICorner", bar).CornerRadius = UDim.new(1, 0)

        local t1 = Instance.new("TextLabel", f)
        t1.Size = UDim2.new(1, -22, 0, 18); t1.Position = UDim2.new(0, 16, 0, 7)
        t1.BackgroundTransparency = 1; t1.Text = title:upper()
        t1.Font = Enum.Font.GothamBlack; t1.TextSize = 11
        t1.TextColor3 = AdminTheme.Accent1; t1.TextXAlignment = Enum.TextXAlignment.Left
        t1.TextTransparency = 1

        local t2 = Instance.new("TextLabel", f)
        t2.Size = UDim2.new(1, -22, 0, 15); t2.Position = UDim2.new(0, 16, 0, 27)
        t2.BackgroundTransparency = 1; t2.Text = text
        t2.Font = Enum.Font.GothamMedium; t2.TextSize = 10
        t2.TextColor3 = AdminTheme.TextSecondary; t2.TextXAlignment = Enum.TextXAlignment.Left
        t2.TextTransparency = 1

        local fadeIn = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        AdminTweenService:Create(f,      fadeIn, {BackgroundTransparency = 0.08}):Play()
        AdminTweenService:Create(stroke, fadeIn, {Transparency = 0.3}):Play()
        AdminTweenService:Create(bar,    fadeIn, {BackgroundTransparency = 0}):Play()
        AdminTweenService:Create(t1,     fadeIn, {TextTransparency = 0}):Play()
        AdminTweenService:Create(t2,     fadeIn, {TextTransparency = 0}):Play()

        task.delay(2, function()
            if not sg.Parent then return end
            local fadeOut = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
            AdminTweenService:Create(f,      fadeOut, {BackgroundTransparency = 1}):Play()
            AdminTweenService:Create(stroke, fadeOut, {Transparency = 1}):Play()
            AdminTweenService:Create(bar,    fadeOut, {BackgroundTransparency = 1}):Play()
            AdminTweenService:Create(t1,     fadeOut, {TextTransparency = 1}):Play()
            local last = AdminTweenService:Create(t2, fadeOut, {TextTransparency = 1})
            last:Play(); last.Completed:Wait()
            if sg.Parent then sg:Destroy() end
        end)
    end

    local function AdminMakeDraggable(handle, target)
        local dragging, dragStart, startPos
        local dragInput

        handle.InputBegan:Connect(function(input)
            if AdminConfig.UILocked then return end
            if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
                dragging = true
                dragStart = input.Position
                startPos = target.Position
                input.Changed:Connect(function()
                    if input.UserInputState == Enum.UserInputState.End then
                        dragging = false
                    end
                end)
            end
        end)

        handle.InputChanged:Connect(function(input)
            if input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch then
                dragInput = input
            end
        end)

        AdminUserInputService.InputChanged:Connect(function(input)
            if input == dragInput and dragging then
                local delta = input.Position - dragStart
                target.Position = UDim2.new(
                    startPos.X.Scale, startPos.X.Offset + delta.X,
                    startPos.Y.Scale, startPos.Y.Offset + delta.Y
                )
            end
        end)
    end

    local function AdminApplyViewportUIScale(targetFrame, designWidth, designHeight, minScale, maxScale)
        if not targetFrame then return end
        local isMobile = AdminUserInputService.TouchEnabled and not AdminUserInputService.KeyboardEnabled and not AdminUserInputService.MouseEnabled
        if not isMobile then return end
        local existing = targetFrame:FindFirstChildOfClass("UIScale")
        if existing then existing:Destroy() end
        local sc = Instance.new("UIScale")
        sc.Parent = targetFrame
        sc.Scale = math.clamp(0.65, minScale or 0.45, maxScale or 0.85)
    end

    local function AdminAddMobileMinimize(frame, labelText)
        local isMobile = AdminUserInputService.TouchEnabled and not AdminUserInputService.KeyboardEnabled and not AdminUserInputService.MouseEnabled
        if not isMobile then return end
        if not frame or not frame.Parent then return end
        local guiParent = frame.Parent
        local header = frame:FindFirstChildWhichIsA("Frame")
        if not header then return end

        local minimizeBtn = Instance.new("TextButton")
        minimizeBtn.Size = UDim2.new(0, 26, 0, 26)
        minimizeBtn.Position = UDim2.new(1, -30, 0, 6)
        minimizeBtn.BackgroundColor3 = AdminTheme.SurfaceHighlight
        minimizeBtn.Text = "-"
        minimizeBtn.Font = Enum.Font.GothamBlack
        minimizeBtn.TextSize = 18
        minimizeBtn.TextColor3 = AdminTheme.TextPrimary
        minimizeBtn.AutoButtonColor = false
        minimizeBtn.Parent = header
        Instance.new("UICorner", minimizeBtn).CornerRadius = UDim.new(0, 8)

        local restoreBtn = Instance.new("TextButton")
        restoreBtn.Size = UDim2.new(0, 110, 0, 34)
        restoreBtn.Position = UDim2.new(0, 10, 1, -44)
        restoreBtn.BackgroundColor3 = AdminTheme.SurfaceHighlight
        restoreBtn.Text = labelText or "OPEN"
        restoreBtn.Font = Enum.Font.GothamBold
        restoreBtn.TextSize = 12
        restoreBtn.TextColor3 = AdminTheme.TextPrimary
        restoreBtn.Visible = false
        restoreBtn.AutoButtonColor = false
        restoreBtn.Parent = guiParent
        Instance.new("UICorner", restoreBtn).CornerRadius = UDim.new(0, 10)

        AdminMakeDraggable(restoreBtn, restoreBtn)

        minimizeBtn.MouseButton1Click:Connect(function()
            frame.Visible = false
            restoreBtn.Visible = true
        end)

        restoreBtn.MouseButton1Click:Connect(function()
            frame.Visible = true
            restoreBtn.Visible = false
        end)
    end

    -- ══════════════════════════════════════════════════════════
    -- ADMIN PANEL GUI
    -- ══════════════════════════════════════════════════════════
    local adminGui = Instance.new("ScreenGui")
    adminGui.Name = "BullysAdminPanel"
    adminGui.ResetOnSpawn = false
    adminGui.Parent = AdminPlayerGui

    local frame = Instance.new("Frame")
    local mobileScale = (AdminUserInputService.TouchEnabled and not AdminUserInputService.KeyboardEnabled and not AdminUserInputService.MouseEnabled) and 0.65 or 1
    frame.Size = UDim2.new(0, 440 * mobileScale, 0, 484 * mobileScale)
    frame.Position = UDim2.new(0.02, 0, 0.25, 0)
    frame.BackgroundColor3 = AdminTheme.Background
    frame.BackgroundTransparency = 0.05
    frame.BorderSizePixel = 0
    frame.Parent = adminGui

    AdminApplyViewportUIScale(frame, 460, 510, 0.45, 0.85)
    AdminAddMobileMinimize(frame, "ADMIN")

    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 12)
    local stroke = Instance.new("UIStroke", frame)
    stroke.Color = AdminTheme.Accent2; stroke.Thickness = 1.5; stroke.Transparency = 0.4

    local header = Instance.new("Frame", frame)
    header.Size = UDim2.new(1, 0, 0, 40)
    header.BackgroundTransparency = 1
    AdminMakeDraggable(header, frame)

    local title = Instance.new("TextLabel", header)
    title.Size = UDim2.new(1, -100, 1, 0)
    title.Position = UDim2.new(0, 15, 0, 0)
    title.BackgroundTransparency = 1
    title.Text = "ADMIN PANEL"
    title.Font = Enum.Font.GothamBlack
    title.TextSize = 16
    title.TextColor3 = AdminTheme.TextPrimary
    title.TextXAlignment = Enum.TextXAlignment.Left

    local refreshBtn = Instance.new("TextButton", header)
    refreshBtn.Size = UDim2.new(0, 80, 0, 30)
    refreshBtn.Position = UDim2.new(1, -85, 0.5, -15)
    refreshBtn.BackgroundColor3 = AdminTheme.SurfaceHighlight
    refreshBtn.Text = "REFRESH"
    refreshBtn.Font = Enum.Font.GothamBold
    refreshBtn.TextSize = 12
    refreshBtn.TextColor3 = AdminTheme.TextPrimary
    Instance.new("UICorner", refreshBtn).CornerRadius = UDim.new(0, 6)

    -- Proximity & Spam Owner bar
    local proxCont = Instance.new("Frame", frame)
    proxCont.Size = UDim2.new(1, -20, 0, 82)
    proxCont.Position = UDim2.new(0, 10, 0, 58)
    proxCont.BackgroundColor3 = Color3.fromRGB(20, 22, 28)
    proxCont.BackgroundTransparency = 0.3
    Instance.new("UICorner", proxCont).CornerRadius = UDim.new(0, 10)
    local proxContStroke = Instance.new("UIStroke", proxCont)
    proxContStroke.Color = AdminTheme.Accent2
    proxContStroke.Thickness = 1
    proxContStroke.Transparency = 0.6

    local proxBtn = Instance.new("TextButton", proxCont)
    proxBtn.Name = "ProximityAPButton"
    proxBtn.Size = UDim2.new(0, 80, 0, 26)
    proxBtn.Position = UDim2.new(0, 6, 0, 8)
    proxBtn.BackgroundColor3 = AdminConfig.ProximityAP and AdminTheme.Accent1 or Color3.fromRGB(35, 37, 43)
    proxBtn.Text = "Prox"
    proxBtn.Font = Enum.Font.GothamBold; proxBtn.TextSize = 11
    proxBtn.TextColor3 = AdminConfig.ProximityAP and Color3.new(255,255,255) or AdminTheme.TextPrimary
    Instance.new("UICorner", proxBtn).CornerRadius = UDim.new(0, 6)

    local spamBaseBtn = Instance.new("TextButton", proxCont)
    spamBaseBtn.Size = UDim2.new(0, 80, 0, 26)
    spamBaseBtn.Position = UDim2.new(0, 90, 0, 8)
    spamBaseBtn.BackgroundColor3 = Color3.fromRGB(35, 37, 43)
    spamBaseBtn.Text = "Spam Owner"
    spamBaseBtn.Font = Enum.Font.GothamBold; spamBaseBtn.TextSize = 9
    spamBaseBtn.TextColor3 = AdminTheme.TextPrimary
    Instance.new("UICorner", spamBaseBtn).CornerRadius = UDim.new(0, 6)

    local proximitySliderBg = Instance.new("Frame", proxCont)
    proximitySliderBg.Size = UDim2.new(0, 140, 0, 5)
    proximitySliderBg.Position = UDim2.new(0, 178, 0, 16)
    proximitySliderBg.BackgroundColor3 = Color3.fromRGB(30, 32, 38)
    Instance.new("UICorner", proximitySliderBg).CornerRadius = UDim.new(1,0)
    local proximityFill = Instance.new("Frame", proximitySliderBg)
    proximityFill.BackgroundColor3 = AdminTheme.Accent1
    proximityFill.Size = UDim2.new(0,0,1,0)
    Instance.new("UICorner", proximityFill).CornerRadius = UDim.new(1,0)
    local proximityKnob = Instance.new("Frame", proximitySliderBg)
    proximityKnob.Size = UDim2.new(0,12,0,12)
    proximityKnob.BackgroundColor3 = AdminTheme.TextPrimary
    proximityKnob.AnchorPoint = Vector2.new(0.5, 0.5)
    proximityKnob.Position = UDim2.new(0,0,0.5,0)
    Instance.new("UICorner", proximityKnob).CornerRadius = UDim.new(1,0)

    local function updateProxSlider(val)
        local min, max = 5, 50
        val = math.clamp(val, min, max)
        AdminConfig.ProximityRange = val
        local pct = (val - min)/(max - min)
        proximityFill.Size = UDim2.new(pct, 0, 1, 0)
        proximityKnob.Position = UDim2.new(pct, 0, 0.5, 0)
        AdminShowNotification("PROXIMITY RANGE", string.format("%.1f", val) .. " studs")
    end
    updateProxSlider(AdminConfig.ProximityRange)

    -- Turret button
    local turretRow = Instance.new("Frame", proxCont)
    turretRow.Size = UDim2.new(1,-12,0,30)
    turretRow.Position = UDim2.new(0,6,0,46)
    turretRow.BackgroundTransparency = 1

    local turretBtn = Instance.new("TextButton", turretRow)
    turretBtn.Size = UDim2.new(0, 130, 0, 26)
    turretBtn.Position = UDim2.new(0, 0, 0.5, -13)
    turretBtn.AutoButtonColor = false
    turretBtn.Font = Enum.Font.GothamBold
    turretBtn.TextSize = 10
    turretBtn.TextColor3 = AdminTheme.TextPrimary
    turretBtn.Text = AdminConfig.AutoDestroyTurrets and "🔫 TURRET: ON" or "🔫 TURRET: OFF"
    turretBtn.BackgroundColor3 = AdminConfig.AutoDestroyTurrets and AdminTheme.Accent1 or Color3.fromRGB(35,37,43)
    Instance.new("UICorner", turretBtn).CornerRadius = UDim.new(0,6)
    turretBtn.MouseButton1Click:Connect(function()
        AdminConfig.AutoDestroyTurrets = not AdminConfig.AutoDestroyTurrets
        turretBtn.Text = AdminConfig.AutoDestroyTurrets and "🔫 TURRET: ON" or "🔫 TURRET: OFF"
        turretBtn.BackgroundColor3 = AdminConfig.AutoDestroyTurrets and AdminTheme.Accent1 or Color3.fromRGB(35,37,43)
        AdminShowNotification("TURRET", AdminConfig.AutoDestroyTurrets and "Auto-Destroy ON" or "Auto-Destroy OFF")
    end)

    local clickBtn = Instance.new("TextButton", turretRow)
    clickBtn.Size = UDim2.new(0, 100, 0, 26)
    clickBtn.Position = UDim2.new(0, 140, 0.5, -13)
    clickBtn.AutoButtonColor = false
    clickBtn.Font = Enum.Font.GothamBold
    clickBtn.TextSize = 10
    clickBtn.TextColor3 = AdminTheme.TextPrimary
    clickBtn.Text = AdminConfig.ClickToAP and "🖱️ CLICK: ON" or "🖱️ CLICK: OFF"
    clickBtn.BackgroundColor3 = AdminConfig.ClickToAP and AdminTheme.Accent2 or Color3.fromRGB(35,37,43)
    Instance.new("UICorner", clickBtn).CornerRadius = UDim.new(0,6)
    clickBtn.MouseButton1Click:Connect(function()
        AdminConfig.ClickToAP = not AdminConfig.ClickToAP
        AdminConfig.ClickToAPSingleCommand = true
        clickBtn.Text = AdminConfig.ClickToAP and "🖱️ CLICK: ON" or "🖱️ CLICK: OFF"
        clickBtn.BackgroundColor3 = AdminConfig.ClickToAP and AdminTheme.Accent2 or Color3.fromRGB(35,37,43)
        AdminShowNotification("CLICK PANEL", AdminConfig.ClickToAP and "Click: ON (Single)" or "Click: OFF")
    end)

    -- Player list
    local listFrame = Instance.new("ScrollingFrame", frame)
    listFrame.Size = UDim2.new(1, -20, 1, -150)
    listFrame.Position = UDim2.new(0, 10, 0, 146)
    listFrame.BackgroundTransparency = 1
    listFrame.BorderSizePixel = 0
    listFrame.ScrollBarThickness = 5
    listFrame.ScrollBarImageColor3 = AdminTheme.Accent1
    local layout = Instance.new("UIListLayout", listFrame)
    layout.Padding = UDim.new(0, 10)
    layout.SortOrder = Enum.SortOrder.LayoutOrder

    -- ══════════════════════════════════════════════════════════
    -- ADMIN COMMANDS (via game's admin panel)
    -- ══════════════════════════════════════════════════════════
    local function fireClick(button)
        if button then
            if firesignal then
                firesignal(button.MouseButton1Click); firesignal(button.MouseButton1Down); firesignal(button.Activated)
            else
                local x = button.AbsolutePosition.X + (button.AbsoluteSize.X / 2)
                local y = button.AbsolutePosition.Y + (button.AbsoluteSize.Y / 2) + 58
                AdminVirtualInputManager:SendMouseButtonEvent(x, y, 0, true, game, 0)
                AdminVirtualInputManager:SendMouseButtonEvent(x, y, 0, false, game, 0)
            end
        end
    end

    local function runAdminCommand(targetPlayer, commandName)
        local realAdminGui = AdminPlayerGui:FindFirstChild("AdminPanel", 5)
        if not realAdminGui then return false end
        local contentScroll = realAdminGui.AdminPanel:WaitForChild("Content"):WaitForChild("ScrollingFrame")
        local cmdBtn = contentScroll:FindFirstChild(commandName)
        if not cmdBtn then return false end
        fireClick(cmdBtn)
        task.wait(0.05)
        local profilesScroll = realAdminGui:WaitForChild("AdminPanel"):WaitForChild("Profiles"):WaitForChild("ScrollingFrame")
        local playerBtn = profilesScroll:FindFirstChild(targetPlayer.Name)
        if not playerBtn then return false end
        fireClick(playerBtn)
        return true
    end

    local ALL_COMMANDS = {
        "balloon", "inverse", "jail", "jumpscare", "morph", 
        "nightvision", "ragdoll", "rocket", "tiny"
    }

    local COOLDOWNS = {
        rocket = 120, ragdoll = 30, balloon = 30, inverse = 60,
        nightvision = 60, jail = 60, tiny = 60, jumpscare = 60, morph = 60
    }
    local activeCooldowns = {}
    local function isOnCooldown(cmd)
        local adminGui = AdminPlayerGui:FindFirstChild("AdminPanel")
        if adminGui then
            local content = adminGui:FindFirstChild("AdminPanel")
            if content then
                local scrollFrame = content:FindFirstChild("Content")
                if scrollFrame then
                    local scrollingFrame = scrollFrame:FindFirstChild("ScrollingFrame")
                    if scrollingFrame then
                        local cmdButton = scrollingFrame:FindFirstChild(cmd)
                        if cmdButton then
                            local timerLabel = cmdButton:FindFirstChild("Timer")
                            if timerLabel then
                                return timerLabel.Visible
                            end
                        end
                    end
                end
            end
        end
        if not activeCooldowns[cmd] then return false end
        return (tick() - activeCooldowns[cmd]) < (COOLDOWNS[cmd] or 0)
    end

    local function triggerAll(plr)
        local count = 0
        for _, cmd in ipairs(ALL_COMMANDS) do
            if not isOnCooldown(cmd) then
                task.delay(count * 0.1, function()
                    if runAdminCommand(plr, cmd) then
                        activeCooldowns[cmd] = tick()
                    end
                end)
                count = count + 1
            end
        end
    end

    local function isMobyUser(player)
        if not player or not player.Character then return false end
        return player.Character:FindFirstChild("_moby_highlight") ~= nil
    end

    local function isKawaifuUser(player)
        if not player or not player.Character then return false end
        return player.Character:FindFirstChild("KaWaifu_NeonHighlight") ~= nil
    end

    -- ══════════════════════════════════════════════════════════
    -- CLICK TO AP (raycast highlight)
    -- ══════════════════════════════════════════════════════════
    local highlight = Instance.new("Highlight", game:GetService("CoreGui"))
    highlight.FillColor = AdminTheme.Accent1
    highlight.FillTransparency = 0.3
    highlight.OutlineColor = AdminTheme.Accent1
    highlight.OutlineTransparency = 0
    highlight.Adornee = nil
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop

    local function rayToCubeIntersect(rayOrigin, rayDirection, cubeCenter, cubeSize)
        local halfSize = cubeSize / 2
        local minBounds = cubeCenter - Vector3.new(halfSize, halfSize, halfSize)
        local maxBounds = cubeCenter + Vector3.new(halfSize, halfSize, halfSize)
        
        if rayDirection.X == 0 then rayDirection = Vector3.new(0.0001, rayDirection.Y, rayDirection.Z) end
        if rayDirection.Y == 0 then rayDirection = Vector3.new(rayDirection.X, 0.0001, rayDirection.Z) end
        if rayDirection.Z == 0 then rayDirection = Vector3.new(rayDirection.X, rayDirection.Y, 0.0001) end
        
        local tmin = (minBounds.X - rayOrigin.X) / rayDirection.X
        local tmax = (maxBounds.X - rayOrigin.X) / rayDirection.X
        if tmin > tmax then tmin, tmax = tmax, tmin end
        
        local tymin = (minBounds.Y - rayOrigin.Y) / rayDirection.Y
        local tymax = (maxBounds.Y - rayOrigin.Y) / rayDirection.Y
        if tymin > tymax then tymin, tymax = tymax, tymin end
        
        if tmin > tymax or tymin > tmax then return false end
        if tymin > tmin then tmin = tymin end
        if tymax < tmax then tmax = tymax end
        
        local tzmin = (minBounds.Z - rayOrigin.Z) / rayDirection.Z
        local tzmax = (maxBounds.Z - rayOrigin.Z) / rayDirection.Z
        if tzmin > tzmax then tzmin, tzmax = tzmax, tzmin end
        
        if tmin > tzmax or tzmin > tmax then return false end
        return true
    end

    AdminRunService.RenderStepped:Connect(function()
        if AdminConfig.ClickToAP then
            local camera = AdminWorkspace.CurrentCamera
            local mousePos = AdminUserInputService:GetMouseLocation()
            local ray = camera:ViewportPointToRay(mousePos.X, mousePos.Y)
            
            local hitboxSize = 8
            local bestPlayer = nil
            local bestDistance = math.huge
            
            for _, p in ipairs(AdminPlayers:GetPlayers()) do
                if p ~= AdminLocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Parent then
                    local hrp = p.Character.HumanoidRootPart
                    local cubeCenter = hrp.Position
                    if rayToCubeIntersect(ray.Origin, ray.Direction, cubeCenter, hitboxSize) then
                        local distance = (ray.Origin - cubeCenter).Magnitude
                        if distance < bestDistance then
                            bestDistance = distance
                            bestPlayer = p
                        end
                    end
                end
            end
            highlight.Adornee = bestPlayer and bestPlayer.Character or nil
        else
            highlight.Adornee = nil
        end
    end)

    AdminUserInputService.InputBegan:Connect(function(inp, g)
        if not g and inp.UserInputType == Enum.UserInputType.MouseButton1 and AdminConfig.ClickToAP then
            local camera = AdminWorkspace.CurrentCamera
            local mousePos = AdminUserInputService:GetMouseLocation()
            local ray = camera:ViewportPointToRay(mousePos.X, mousePos.Y)
            
            local hitboxSize = 8
            local bestPlayer = nil
            local bestDistance = math.huge
            
            for _, p in ipairs(AdminPlayers:GetPlayers()) do
                if p ~= AdminLocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") and p.Parent then
                    local hrp = p.Character.HumanoidRootPart
                    local cubeCenter = hrp.Position
                    if rayToCubeIntersect(ray.Origin, ray.Direction, cubeCenter, hitboxSize) then
                        local distance = (ray.Origin - cubeCenter).Magnitude
                        if distance < bestDistance then
                            bestDistance = distance
                            bestPlayer = p
                        end
                    end
                end
            end
            
            if bestPlayer then
                if AdminConfig.DisableClickToAPOnMoby and isMobyUser(bestPlayer) then
                    AdminShowNotification("CLICK TO AP", "Disabled on Moby users")
                    return
                end
                if AdminConfig.DisableClickToAPOnKawaifu and isKawaifuUser(bestPlayer) then
                    AdminShowNotification("CLICK TO AP", "Disabled on Kawaifu users")
                    return
                end
                
                local hasAnyAvailable = false
                for _, cmd in ipairs(ALL_COMMANDS) do
                    if not isOnCooldown(cmd) then
                        hasAnyAvailable = true
                        break
                    end
                end
                if hasAnyAvailable then
                    if AdminConfig.ClickToAPSingleCommand then
                        local priorityCommands = {"ragdoll", "balloon", "rocket", "jail"}
                        local nextCmd = nil
                        for _, cmd in ipairs(priorityCommands) do
                            if not isOnCooldown(cmd) then
                                nextCmd = cmd
                                break
                            end
                        end
                        if not nextCmd then
                            for _, cmd in ipairs(ALL_COMMANDS) do
                                if not isOnCooldown(cmd) then
                                    nextCmd = cmd
                                    break
                                end
                            end
                        end
                        if nextCmd then
                            if runAdminCommand(bestPlayer, nextCmd) then
                                activeCooldowns[nextCmd] = tick()
                                AdminShowNotification("CLICK AP", "Sent " .. nextCmd .. " to " .. bestPlayer.Name)
                            else
                                AdminShowNotification("CLICK AP", "Failed to send " .. nextCmd .. " to " .. bestPlayer.Name)
                            end
                        else
                            AdminShowNotification("CLICK AP", "All commands on cooldown")
                        end
                    else
                        triggerAll(bestPlayer)
                        AdminShowNotification("CLICK AP", "Triggered on " .. bestPlayer.Name)
                    end
                else
                    local realAdminGui = AdminPlayerGui:WaitForChild("AdminPanel", 5)
                    if realAdminGui then
                        local profilesScroll = realAdminGui:WaitForChild("AdminPanel"):WaitForChild("Profiles"):WaitForChild("ScrollingFrame")
                        local playerBtn = profilesScroll:FindFirstChild(bestPlayer.Name)
                        if playerBtn then
                            fireClick(playerBtn)
                            AdminShowNotification("CLICK AP", "Selected " .. bestPlayer.Name)
                        end
                    end
                end
            end
        end
    end)

    -- ══════════════════════════════════════════════════════════
    -- PROXIMITY AP (automatic spam when near)
    -- ══════════════════════════════════════════════════════════
    task.spawn(function()
        while true do
            task.wait(0.2)
            if AdminConfig.ProximityAP then
                local myChar = AdminLocalPlayer.Character
                if myChar and myChar:FindFirstChild("HumanoidRootPart") then
                    for _, p in ipairs(AdminPlayers:GetPlayers()) do
                        if p ~= AdminLocalPlayer and p.Character and p.Character:FindFirstChild("HumanoidRootPart") then
                            local dist = (p.Character.HumanoidRootPart.Position - myChar.HumanoidRootPart.Position).Magnitude
                            if dist <= AdminConfig.ProximityRange then
                                if (AdminConfig.DisableProximitySpamOnMoby and isMobyUser(p)) or (AdminConfig.DisableProximitySpamOnKawaifu and isKawaifuUser(p)) then
                                    -- skip
                                else
                                    local hasAnyAvailable = false
                                    for _, cmd in ipairs(ALL_COMMANDS) do
                                        if not isOnCooldown(cmd) then
                                            hasAnyAvailable = true
                                            break
                                        end
                                    end
                                    if hasAnyAvailable then
                                        triggerAll(p)
                                    end
                                end
                            end
                        end
                    end
                end
            end
        end
    end)

    -- ══════════════════════════════════════════════════════════
    -- PLAYER ROW CREATION
    -- ══════════════════════════════════════════════════════════
    local playerRows = {}
    local playerRowsByUserId = {}

    local function createPlayerRow(plr)
        if AdminConfig.HideKawaifuFromPanel and isKawaifuUser(plr) then return nil end
        
        local row = Instance.new("TextButton")
        row.Name = plr.Name
        row.LayoutOrder = 0
        row.Size = UDim2.new(1, -4, 0, 60)
        row.BackgroundColor3 = Color3.fromRGB(20, 22, 28)
        row.BackgroundTransparency = 0.2
        row.BorderSizePixel = 0
        row.AutoButtonColor = false
        row.Text = ""
        row.Parent = listFrame
        Instance.new("UICorner", row).CornerRadius = UDim.new(0, 10)
        local rowStroke = Instance.new("UIStroke", row)
        rowStroke.Color = AdminTheme.Accent2
        rowStroke.Thickness = 1.5
        rowStroke.Transparency = 0.7
        
        row.MouseEnter:Connect(function()
            row.BackgroundTransparency = 0.05
            rowStroke.Transparency = 0.4
            rowStroke.Color = AdminTheme.Accent1
        end)
        row.MouseLeave:Connect(function()
            row.BackgroundTransparency = 0.2
            rowStroke.Transparency = 0.7
            rowStroke.Color = AdminTheme.Accent2
        end)

        local headshot = Instance.new("ImageLabel", row)
        headshot.Size = UDim2.new(0, 52, 0, 52)
        headshot.Position = UDim2.new(0, 12, 0.5, -26)
        headshot.BackgroundColor3 = Color3.fromRGB(15, 17, 22)
        pcall(function()
            headshot.Image = AdminPlayers:GetUserThumbnailAsync(plr.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size48x48)
        end)
        Instance.new("UICorner", headshot).CornerRadius = UDim.new(1, 0)
        local headshotStroke = Instance.new("UIStroke", headshot)
        headshotStroke.Color = AdminTheme.Accent1
        headshotStroke.Thickness = 2.5
        headshotStroke.Transparency = 0.2
        
        local dName = Instance.new("TextLabel", row)
        dName.Size = UDim2.new(0, 220, 0, 22)
        dName.Position = UDim2.new(0, 72, 0, 8)
        dName.BackgroundTransparency = 1
        dName.Text = plr.DisplayName
        dName.Font = Enum.Font.GothamBold
        dName.TextSize = 16
        dName.TextColor3 = AdminTheme.TextPrimary
        dName.TextXAlignment = Enum.TextXAlignment.Left

        local uName = Instance.new("TextLabel", row)
        uName.Size = UDim2.new(0, 220, 0, 18)
        uName.Position = UDim2.new(0, 72, 0, 32)
        uName.BackgroundTransparency = 1
        uName.Text = "(@" .. plr.Name .. ")"
        uName.Font = Enum.Font.GothamMedium
        uName.TextSize = 12
        uName.TextColor3 = AdminTheme.TextSecondary
        uName.TextXAlignment = Enum.TextXAlignment.Left

        task.spawn(function()
            while row.Parent do
                task.wait(0.5)
                if not plr or not plr.Parent or not AdminPlayers:FindFirstChild(plr.Name) then
                    if row.Parent then row:Destroy() end
                    break
                end
                local stealing = plr:GetAttribute("Stealing")
                local nearestBrainrotName = plr:GetAttribute("StealingIndex")
                if stealing then
                    if nearestBrainrotName then
                        uName.Text = nearestBrainrotName
                        uName.TextColor3 = Color3.fromRGB(255, 200, 0)
                        uName.Font = Enum.Font.GothamBold
                        uName.TextSize = 11
                    else
                        uName.Text = "⚠️ STEALING"
                        uName.TextColor3 = Color3.fromRGB(255, 150, 0)
                        uName.Font = Enum.Font.GothamBold
                        uName.TextSize = 11
                    end
                else
                    uName.Text = "(@" .. plr.Name .. ")"
                    uName.TextColor3 = AdminTheme.TextSecondary
                    uName.Font = Enum.Font.GothamMedium
                    uName.TextSize = 12
                end
            end
        end)

        local btnCont = Instance.new("Frame", row)
        btnCont.Size = UDim2.new(0, 140, 1, 0)
        btnCont.Position = UDim2.new(1, -145, 0, 0)
        btnCont.BackgroundTransparency = 1
        btnCont.ZIndex = 10

        local buttonsDef = {
            {icon = "🚀", cmd = "rocket"},
            {icon = "🏃", cmd = "ragdoll"},
            {icon = "🔒", cmd = "jail"},
            {icon = "🎈", cmd = "balloon"},
        }

        for i, def in ipairs(buttonsDef) do
            local b = Instance.new("TextButton", btnCont)
            b.Size = UDim2.new(0, 30, 0, 30)
            b.Position = UDim2.new(0, (i-1)*34, 0.5, -15)
            b.AutoButtonColor = false
            b.Text = def.icon
            b.TextSize = 18
            b.TextColor3 = AdminTheme.TextPrimary
            b.Font = Enum.Font.GothamBold
            b.ZIndex = 11
            b.Active = true
            b.BackgroundColor3 = Color3.fromRGB(35, 37, 43)
            Instance.new("UICorner", b).CornerRadius = UDim.new(0, 8)
            
            b.MouseButton1Click:Connect(function()
                if runAdminCommand(plr, def.cmd) then
                    activeCooldowns[def.cmd] = tick()
                    AdminShowNotification("ADMIN", "Sent " .. def.cmd .. " to " .. plr.Name)
                else
                    AdminShowNotification("ADMIN", "Failed to send " .. def.cmd .. " to " .. plr.Name)
                end
            end)
        end

        local rowHighlight = Instance.new("Frame", row)
        rowHighlight.Size = UDim2.new(1, 0, 1, 0)
        rowHighlight.BackgroundColor3 = AdminTheme.Accent1
        rowHighlight.BackgroundTransparency = 1
        rowHighlight.BorderSizePixel = 0
        rowHighlight.ZIndex = 1
        Instance.new("UICorner", rowHighlight).CornerRadius = UDim.new(0, 6)
        row.MouseEnter:Connect(function()
            rowHighlight.BackgroundTransparency = 0.7
        end)
        row.MouseLeave:Connect(function()
            rowHighlight.BackgroundTransparency = 1
        end)
        row.MouseButton1Click:Connect(function()
            triggerAll(plr)
            AdminShowNotification("ADMIN", "Triggered ALL on " .. plr.Name)
        end)
        
        return row
    end

    local function addPlayer(plr)
        if plr == AdminLocalPlayer or playerRowsByUserId[plr.UserId] then return end
        if not AdminPlayers:FindFirstChild(plr.Name) then return end
        if AdminConfig.HideKawaifuFromPanel and isKawaifuUser(plr) then return end
        if playerRows[plr] then return end
        
        local row = createPlayerRow(plr)
        if row then
            playerRows[plr] = row
            playerRowsByUserId[plr.UserId] = {player = plr, row = row}
            listFrame.CanvasSize = UDim2.new(0,0,0, layout.AbsoluteContentSize.Y)
            local rows = {}
            for _, child in ipairs(listFrame:GetChildren()) do
                if child:IsA("TextButton") and child.Name ~= "" then
                    local p = AdminPlayers:FindFirstChild(child.Name)
                    if p then
                        table.insert(rows, {row = child, plr = p})
                    end
                end
            end
            table.sort(rows, function(a, b)
                return a.plr.Name < b.plr.Name
            end)
            for i, entry in ipairs(rows) do
                entry.row.LayoutOrder = i
            end
        end
    end

    local function removePlayer(plr)
        local userId = plr and plr.UserId or nil
        local entry = userId and playerRowsByUserId[userId] or nil
        local row = entry and entry.row or playerRows[plr]
        if row then
            row:Destroy()
            if plr then playerRows[plr] = nil end
            if userId then playerRowsByUserId[userId] = nil end
            listFrame.CanvasSize = UDim2.new(0,0,0, layout.AbsoluteContentSize.Y)
        end
    end

    refreshBtn.MouseButton1Click:Connect(function()
        for _, row in pairs(playerRows) do
            if row and row.Parent then
                row:Destroy()
            end
        end
        playerRows = {}
        playerRowsByUserId = {}
        for _, p in ipairs(AdminPlayers:GetPlayers()) do
            if p ~= AdminLocalPlayer then
                addPlayer(p)
            end
        end
        AdminShowNotification("ADMIN PANEL", "Refreshed - " .. #AdminPlayers:GetPlayers() - 1 .. " players")
    end)

    AdminPlayers.PlayerAdded:Connect(function(plr)
        task.wait(0.1)
        if plr and plr.Parent then
            addPlayer(plr)
        end
    end)

    AdminPlayers.PlayerRemoving:Connect(function(plr)
        removePlayer(plr)
    end)

    for _, p in ipairs(AdminPlayers:GetPlayers()) do
        if p ~= AdminLocalPlayer then addPlayer(p) end
    end

    spamBaseBtn.MouseButton1Click:Connect(function()
        local char = AdminLocalPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if not hrp then
            AdminShowNotification("SPAM OWNER", "No character found")
            return
        end
        
        local nearestPlot = nil
        local nearestDist = math.huge
        local Plots = AdminWorkspace:FindFirstChild("Plots")
        if Plots then
            for _, plot in ipairs(Plots:GetChildren()) do
                local sign = plot:FindFirstChild("PlotSign")
                if sign then
                    local yourBase = sign:FindFirstChild("YourBase")
                    if not yourBase or not yourBase.Enabled then
                        local signPos = sign:IsA("BasePart") and sign.Position or (sign.PrimaryPart and sign.PrimaryPart.Position)
                        if not signPos then
                            local part = sign:FindFirstChildWhichIsA("BasePart", true)
                            signPos = part and part.Position
                        end
                        if signPos then
                            local dist = (hrp.Position - signPos).Magnitude
                            if dist < nearestDist then
                                nearestDist = dist
                                nearestPlot = plot
                            end
                        end
                    end
                end
            end
        end
        
        if not nearestPlot then
            AdminShowNotification("SPAM OWNER", "No nearby base found")
            return
        end
        
        local targetPlayer = nil
        local Synchronizer = require(AdminReplicatedStorage:WaitForChild("Packages"):WaitForChild("Synchronizer"))
        local ok, ch = pcall(function() return Synchronizer:Get(nearestPlot.Name) end)
        if ok and ch then
            local owner = ch:Get("Owner")
            if owner then
                if typeof(owner) == "Instance" and owner:IsA("Player") then
                    targetPlayer = owner
                elseif type(owner) == "table" and owner.Name then
                    targetPlayer = AdminPlayers:FindFirstChild(owner.Name)
                end
            end
        end
        
        if not targetPlayer then
            local sign = nearestPlot:FindFirstChild("PlotSign")
            local textLabel = sign and sign:FindFirstChild("SurfaceGui") and sign.SurfaceGui:FindFirstChild("Frame") and sign.SurfaceGui.Frame:FindFirstChild("TextLabel")
            if textLabel then
                local baseText = textLabel.Text
                local nickname = baseText and baseText:match("^(.-)'") or baseText
                if nickname then
                    for _, p in ipairs(AdminPlayers:GetPlayers()) do
                        if p.DisplayName == nickname or p.Name == nickname then
                            targetPlayer = p
                            break
                        end
                    end
                end
            end
        end
        
        if not targetPlayer or targetPlayer == AdminLocalPlayer then
            AdminShowNotification("SPAM OWNER", "Owner not found or is you")
            return
        end
        
        spamBaseBtn.BackgroundColor3 = AdminTheme.Accent1
        spamBaseBtn.TextColor3 = Color3.new(1,1,1)
        AdminShowNotification("SPAM OWNER", "Spamming " .. targetPlayer.DisplayName)
        
        task.spawn(function()
            local cmds = {"balloon", "inverse", "jail", "jumpscare", "morph", "nightvision", "ragdoll", "rocket", "tiny"}
            local cmdCount = 0
            local spamSpeed = AdminConfig.StealSpeed or 20
            for _, cmd in ipairs(cmds) do
                if runAdminCommand(targetPlayer, cmd) then
                    cmdCount = cmdCount + 1
                end
                task.wait(1 / math.max(spamSpeed, 1))
            end
            task.wait(0.2)
            spamBaseBtn.BackgroundColor3 = Color3.fromRGB(35, 37, 43)
            spamBaseBtn.TextColor3 = AdminTheme.TextPrimary
            AdminShowNotification("SPAM OWNER", "Sent " .. cmdCount .. " commands to " .. targetPlayer.DisplayName)
        end)
    end)

    proxBtn.MouseButton1Click:Connect(function()
        AdminConfig.ProximityAP = not AdminConfig.ProximityAP
        proxBtn.BackgroundColor3 = AdminConfig.ProximityAP and AdminTheme.Accent1 or Color3.fromRGB(35, 37, 43)
        proxBtn.TextColor3 = AdminConfig.ProximityAP and Color3.new(255,255,255) or AdminTheme.TextPrimary
        AdminShowNotification("PROXIMITY AP", AdminConfig.ProximityAP and "ENABLED" or "DISABLED")
    end)

    local sliderDragging = false
    proximitySliderBg.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            sliderDragging = true
            updateProxSlider(5 + ((i.Position.X - proximitySliderBg.AbsolutePosition.X) / proximitySliderBg.AbsoluteSize.X) * 45)
        end
    end)
    AdminUserInputService.InputEnded:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
            sliderDragging = false
        end
    end)
    AdminUserInputService.InputChanged:Connect(function(i)
        if sliderDragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
            updateProxSlider(5 + ((i.Position.X - proximitySliderBg.AbsolutePosition.X) / proximitySliderBg.AbsoluteSize.X) * 45)
        end
    end)

    print("[Admin Panel] Carregado. Use o painel admin do jogo para comandos.")
end
