local FindFruitEnv = (getgenv and getgenv()) or _G

do
    local pending = FindFruitEnv.AutoFindFruitPending
    if type(pending) == "number" and pending > 0 then
        FindFruitEnv.AutoFindFruitPending = nil
        FindFruitEnv.AutoFindFruitLoaded = nil
        FindFruitEnv.AutoFindFruitLoading = nil
    end
end

local function DuplicateRunNotice()
    local lang = tostring(FindFruitEnv.language or FindFruitEnv.Language or ""):lower()
    local zh = lang == "chinese" or lang == "cn" or lang == "zh" or lang == "中文"
    pcall(function()
        game:GetService("StarterGui"):SetCore("SendNotification", {
            Title = "RJR Hub",
            Text = zh and "脚本已在运行中，请勿重复执行！" or "Script is already running, do not execute it again!",
            Duration = 3
        })
    end)
end

if FindFruitEnv.AutoFindFruitLoaded then
    if type(FindFruitEnv.AutoFindFruitShowUI) == "function" then
        pcall(FindFruitEnv.AutoFindFruitShowUI)
    end
    DuplicateRunNotice()
    return
end

do
    local loading = FindFruitEnv.AutoFindFruitLoading
    if type(loading) == "thread" and coroutine.status(loading) ~= "dead" then
        DuplicateRunNotice()
        return
    end
end

FindFruitEnv.AutoFindFruitLoading = coroutine.running()

repeat
    task.wait()
until game:IsLoaded() and game:GetService("Players").LocalPlayer

local HttpService = game:GetService("HttpService")
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local TeleportService = game:GetService("TeleportService")
local VirtualUser = game:GetService("VirtualUser")

local LocalPlayer = Players.LocalPlayer
local PlaceId = game.PlaceId
local JobId = game.JobId

local SCRIPT_URL = "https://raw.githubusercontent.com/realkismile/RJRHub/refs/heads/main/FindFruit"
local DEFAULT_LANGUAGE = "English"
local DEFAULT_AUTO_EXECUTE = true

local function NormalizeLanguage(value)
    if type(value) ~= "string" or value == "" then return nil end
    local low = string.lower(value)
    if low == "english" or low == "en" or low == "eng" then return "English" end
    if low == "chinese" or low == "cn" or low == "zh" or value == "中文" then return "Chinese" end
    return nil
end

local function ReadEnvLanguage()
    local env = getgenv and getgenv()
    if type(env) ~= "table" then return nil end
    return NormalizeLanguage(env.language) or NormalizeLanguage(env.Language)
end

local EnvLanguage = ReadEnvLanguage()
local Language = EnvLanguage or DEFAULT_LANGUAGE
local LangEnglish = (Language == "English")

local LangMap = {
    ["脚本已在运行中，请勿重复执行！"] = "Script is already running, do not execute it again!",
    ["抽果结果"] = "Gacha Result",
    ["跳服搜索出错: "] = "Server hop search error: ",
    ["提示"] = "Notice",
    [" 秒之后自动换服..."] = " seconds until server hop...",
    ["10 分钟定时换服"] = "Timed hop (10 min)",
    ["15 分钟定时换服"] = "Timed hop (15 min)",
    ["20 分钟定时换服"] = "Timed hop (20 min)",
    ["30 分钟定时重连"] = "Timed rejoin (30 min)",
    ["[RJR Hub] 无法辨识果实稀有度，已跳过："] = "[RJR Hub] Cannot identify fruit rarity, skipped: ",
    ["[RJR Hub] 果实: %s | 稀有度: %s | 已发送"] = "[RJR Hub] Fruit: %s | Rarity: %s | sent",
    ["[RJR Hub] 果实: %s | 稀有度: %s | 未选择该稀有度，已跳过"] = "[RJR Hub] Fruit: %s | Rarity: %s | rarity not selected, skipped",
    ["未选择稀有度，将不发送任何通知"] = "No rarity selected, no notifications will be sent",
    ["🍎 目前拿到果实"] = "🍎 Fruit Obtained",
    ["果实"] = "Fruit",
    ["设置"] = "Settings",
    ["选择阵营"] = "Select Team",
    ["海贼"] = "Pirate",
    ["海军"] = "Marine",
    ["自动储存果实"] = "Auto Store Fruit",
    ["自动抽果"] = "Auto Gacha",
    ["开始捡果"] = "Start Fruit Pickup",
    ["Webhook 通知"] = "Webhook Notification",
    ["拿到果实通知"] = "Notify When Fruit Obtained",
    ["已开启果实通知"] = "Fruit notification on",
    ["已关闭果实通知"] = "Fruit notification off",
    ["选择稀有度"] = "Select Rarities",
    ["重置脚本"] = "Reset Script",
    ["将所有配置恢复初始"] = "Restore All Settings",
    ["标记为待重置 下次启动脚本时改为初始设置"] = "Marked for reset, defaults apply on next launch",
    ["配置等待重置"] = "Reset Pending",
    ["下次启动脚本后将完全生效 当前功能不受影响"] = "Applied after next launch, current features unaffected",
    ["重置失败"] = "Reset Failed",
    ["无法保存配置文件 请确认执行器是否支持文件写入"] = "Cannot save config file, make sure your executor supports file write",
    ["换服后自动执行"] = "Auto Execute After Hop",
    ["切换服务器时自动重新加载"] = "Reload automatically when switching servers",
    ["通知"] = "Notice",
    ["已开启自动执行"] = "Auto execute on",
    ["已关闭自动执行"] = "Auto execute off",
    ["未检测到队列API，跳服后无法自动执行"] = "Queue API not found, auto execute will not run after hop",
    ["不支持"] = "Unsupported",
    ["防止闲置被踢出"] = "Prevent AFK Kick",
    ["快捷键"] = "Hotkey",
    ["可更改"] = "Changeable",
    ["停用快捷键"] = "Disable Hotkey",
    ["开启后将禁用快捷键"] = "Hotkey will be disabled",
    ["语言"] = "Language",
    ["切换后跳服仍会保持，重新加载后生效"] = "Kept across server hops, applies after reload",
    ["已切换语言，跳服或重新执行后生效"] = "Language switched, applies after server hop or re-execute",
    ["阵营"] = "Team",
    ["捡果"] = "Fruit Pickup",
    ["自动飞向场上的果实并拾取，没有果实时自动换服"] = "Fly to spawned fruits and pick them up, hop when none left",
    ["神话 Mythical"] = "Mythical",
    ["传说 Legendary"] = "Legendary",
    ["稀有 Rare"] = "Rare",
    ["罕见 Uncommon"] = "Uncommon",
    ["普通 Common"] = "Common",
    ["未知 Unknown"] = "Unknown",
    ["只拾取指定品质"] = "Only Pick Up Selected Rarities",
    ["未选中的品质会被忽略，也不会阻止换服"] = "Unselected rarities are ignored and won't block server hop",
    ["未选择任何品质，将不会拾取果实"] = "No rarity selected, no fruit will be picked up",
    ["公告"] = "Announcement",
    ["请加入我们的服务器"] = "Please join our server",
    ["复制 Discord 邀请链接"] = "Copy Discord invite link",
    ["已复制 Discord 链接"] = "Discord link copied",
    ["语言 / Language"] = "Language / 语言",
    ["语言已切换并保存"] = "Language switched and saved",
    ["界面"] = "Interface",
    ["界面主题"] = "UI Theme",
    ["切换配色主题"] = "Switch color theme",
    ["主题已切换"] = "Theme switched",
    ["脚本已加载"] = "Script loaded",
}

local function T(text)
    if not LangEnglish then return text end
    return LangMap[text] or text
end

local function BuildScriptLoadstring()
    local failLabel = LangEnglish and "Auto execute failed: " or "自动执行失败: "
    local lines = {
        "getgenv().AutoFindFruitPending = (getgenv().AutoFindFruitPending or 0) + 1",
        "getgenv().AutoExecute = true",
        string.format("getgenv().language = %q", Language),
        "task.spawn(function()",
        "    repeat task.wait() until game:IsLoaded()",
        string.format("    local url = %q", SCRIPT_URL),
        "    local src, lastErr = nil, nil",
        "    for attempt = 1, 3 do",
        "        local ok, fetched = pcall(function() return game:HttpGet(url) end)",
        '        if ok and type(fetched) == "string" and #fetched > 0 then',
        "            src = fetched",
        "            break",
        "        end",
        "        lastErr = fetched",
        "        task.wait(2)",
        "    end",
        "    if src then",
        "        local fn, loadErr = loadstring(src)",
        "        if fn then",
        "            local runOk, runErr = pcall(fn)",
        "            if not runOk then lastErr = runErr end",
        "        else",
        "            lastErr = loadErr",
        "        end",
        "    end",
        "    if lastErr then",
        string.format('        pcall(function() game:GetService("StarterGui"):SetCore("SendNotification", { Title = "Auto Find Fruit", Text = %q .. tostring(lastErr), Duration = 12 }) end)', failLabel),
        "    end",
        "end)",
    }
    return table.concat(lines, "\n")
end


local WindUI = loadstring(game:HttpGet("https://raw.githubusercontent.com/realkismile/RJRHub/refs/heads/main/UI"))()

_G.SelectTeam = "Marines"

_G.FruitESP = true

_G.AutoStoreFruit = true

_G.AutoRollFruit = false

_G.Tweenfruit = false
_G.ServerHopping = false
_G.HopDelayTime = 10
_G.TELEPORT_COOLDOWN = 1
_G.FruitFlySpeed = 170

_G.LastTeleportTime = 0
_G.IsMovingToFruit = false
_G.LastFruitTime = tick()
_G.ForceHopTriggered = false
_G.HopTargetJobId = nil
_G.HopConfirmConn = nil
_G.ServerHopConn = nil

_G.Fruit_LinearVelocity = nil
_G.Fruit_AntiGravity = nil
_G.Fruit_Attachment = nil
_G.Fruit_TeleportPauseUntil = 0
_G.Fruit_BlockedEntrances = {}
_G.Fruit_LastTeleportTicks = {}
_G.Fruit_TeleportFails = {}

local ServerBrowserRemote = ReplicatedStorage:FindFirstChild("__ServerBrowser")
local VisitedServers = { [JobId] = true }

local Fruit_OrbitOffset = nil
local Fruit_NextOrbitTime = 0

local function ResolveQueueFunction()
    if type(queue_on_teleport) == "function" then
        return queue_on_teleport, "queue_on_teleport"
    end
    if type(queueonteleport) == "function" then
        return queueonteleport, "queueonteleport"
    end
    if type(syn) == "table" and type(syn.queue_on_teleport) == "function" then
        return syn.queue_on_teleport, "syn.queue_on_teleport"
    end
    return nil, "none"
end

local QueueFunction, QueueApiName = ResolveQueueFunction()

local function ReadAutoExecute()
    local env = getgenv and getgenv()
    if type(env) == "table" and type(env.AutoExecute) == "boolean" then
        return env.AutoExecute
    end
    if isfile and isfile("Hub.file") then
        local success, content = pcall(function() return readfile("Hub.file") end)
        if success and type(content) == "string" and content ~= "" then
            return content == "true"
        end
    end
    return DEFAULT_AUTO_EXECUTE
end

_G.AutoExecute = ReadAutoExecute()

local ScriptLoadstring = BuildScriptLoadstring()

local function SaveAutoExecute(value)
    _G.AutoExecute = value
    local env = getgenv and getgenv()
    if type(env) == "table" then
        env.AutoExecute = value
    end
    pcall(function() writefile("Hub.file", value and "true" or "false") end)
end

local LastQueuedSource = nil

local function QueueReExecute()
    if _G.AutoExecute == false then return false end
    if not QueueFunction then return false end
    if LastQueuedSource == ScriptLoadstring then return true end
    local ok = select(1, pcall(QueueFunction, ScriptLoadstring))
    if ok then LastQueuedSource = ScriptLoadstring end
    return ok
end

print(string.format("[Auto Find Fruit] queue api: %s | auto execute: %s", QueueApiName, tostring(_G.AutoExecute)))

_G.AntiAFK_ENABLED = true
_G.AntiAFK_Connection = nil

_G.CurrentKey = "G"
_G.KeyDisabled = false

_G.ReportFruitWebhook = false
_G.WebhookUrl = ""
_G.PingRarities = { "Mythical", "Legendary" }

_G.PickupRarities = { "Mythical", "Legendary", "rare", "uncommon", "common", "unknown" }

_G.UiTheme = "Dark"
_G.UiLanguage = Language

local function GetFruitList()
    local fruits = {}
    local seen = {}
    local backpack = LocalPlayer:FindFirstChild("Backpack")
    local character = LocalPlayer.Character

    local function scan(container)
        if not container then return end
        for _, v in pairs(container:GetChildren()) do
            if v:IsA("Tool") and string.find(v.Name, "Fruit") then
                local name = v:GetAttribute("OriginalName") or v.Name
                if not seen[name] then
                    seen[name] = true
                    table.insert(fruits, name)
                end
            end
        end
    end

    scan(backpack)
    scan(character)
    return fruits
end

local ConfigFolder = "AutoFindFruit_Config"
local ConfigFile = ConfigFolder .. "/settings_" .. tostring(LocalPlayer.UserId) .. ".json"
local ConfigReady = false
local ConfigSaving = false
local ConfigDirty = false

local ConfigKeys = {
    "SelectTeam",
    "FruitESP",
    "AutoStoreFruit",
    "AutoRollFruit",
    "Tweenfruit",
		"AntiAFK_ENABLED",
    "CurrentKey",
    "KeyDisabled",
    "ReportFruitWebhook",
    "WebhookUrl",
    "PingRarities",
    "PickupRarities",
    "UiTheme",
    "UiLanguage"
}

local function CopyConfigValue(value)
    if type(value) ~= "table" then
        return value
    end
    local copy = {}
    for key, item in pairs(value) do
        copy[key] = CopyConfigValue(item)
    end
    return copy
end

local function CollectConfig()
    local data = {}
    for _, key in ipairs(ConfigKeys) do
        if _G[key] ~= nil then
            data[key] = CopyConfigValue(_G[key])
        end
    end
    return data
end

local function ApplyConfig(data)
    if type(data) ~= "table" then return end
    for _, key in ipairs(ConfigKeys) do
        if data[key] ~= nil then
            _G[key] = CopyConfigValue(data[key])
        end
    end
end

local function SaveConfig(force)
    if ConfigSaving or (not force and not ConfigDirty) or typeof(writefile) ~= "function" then
        return false
    end
    ConfigSaving = true
    local ok = pcall(function()
        if typeof(isfolder) == "function" and typeof(makefolder) == "function" and not isfolder(ConfigFolder) then
            makefolder(ConfigFolder)
        end
        writefile(ConfigFile, HttpService:JSONEncode(CollectConfig()))
    end)
    ConfigSaving = false
    if ok then ConfigDirty = false end
    return ok
end

local function MarkConfigDirty()
    ConfigDirty = true
end

local function LoadConfig()
    if typeof(readfile) ~= "function" or typeof(isfile) ~= "function" or not isfile(ConfigFile) then
        return false
    end
    local ok, data = pcall(function()
        return HttpService:JSONDecode(readfile(ConfigFile))
    end)
    if ok and type(data) == "table" then
        ApplyConfig(data)
        return true
    end
    return false
end

local InitialConfig = CollectConfig()
InitialConfig.UiLanguage = DEFAULT_LANGUAGE
LoadConfig()

if not EnvLanguage then
    local saved = NormalizeLanguage(_G.UiLanguage)
    if saved and saved ~= Language then
        Language = saved
        LangEnglish = (Language == "English")
        ScriptLoadstring = BuildScriptLoadstring()
    end
end
_G.UiLanguage = Language

ConfigReady = true

task.spawn(function()
    local lastConfig = nil
    while task.wait(1) do
        if ConfigReady then
            local ok, currentConfig = pcall(function()
                return HttpService:JSONEncode(CollectConfig())
            end)
            if ok and currentConfig ~= lastConfig then
                lastConfig = currentConfig
                ConfigDirty = true
            end
            if ConfigDirty then SaveConfig(true) end
        end
    end
end)

local function SelectTeam()
    local lp = game:GetService("Players").LocalPlayer
    if not lp.Team or lp.Team.Name ~= _G.SelectTeam then
        local args = {
            "SetTeam2",
            _G.SelectTeam
        }
        game:GetService("ReplicatedStorage"):WaitForChild("Remotes"):WaitForChild("CommF_"):InvokeServer(unpack(args))
    end
end

SelectTeam()

local EspFruitsData = {
    ["rbxassetid://15124425041"] = { Name = "Rocket Fruit", Image = "rbxassetid://124904243114736", Rarity = "Common" },
    ["rbxassetid://15123685330"] = { Name = "Spin Fruit", Image = "rbxassetid://125987181378388", Rarity = "Common" },
    ["rbxassetid://15123613404"] = { Name = "Blade Fruit", Image = "rbxassetid://133974387882071", Rarity = "Common" },
    ["rbxassetid://15123689268"] = { Name = "Spring Fruit", Image = "rbxassetid://134013067789926", Rarity = "Common" },
    ["rbxassetid://15123595806"] = { Name = "Bomb Fruit", Image = "rbxassetid://139922914635788", Rarity = "Common" },
    ["rbxassetid://15123677932"] = { Name = "Smoke Fruit", Image = "rbxassetid://99523390558254", Rarity = "Common" },
    ["rbxassetid://15124220207"] = { Name = "Spike Fruit", Image = "rbxassetid://124890777809197", Rarity = "Common" },
    ["rbxassetid://121545956771325"] = { Name = "Flame Fruit", Image = "rbxassetid://97880651761965", Rarity = "Uncommon" },
    ["rbxassetid://15100433167"] = { Name = "Ice Fruit", Image = "rbxassetid://136877468840396", Rarity = "Uncommon" },
    ["rbxassetid://15123673019"] = { Name = "Sand Fruit", Image = "rbxassetid://93883477293511", Rarity = "Uncommon" },
    ["rbxassetid://15123618591"] = { Name = "Dark Fruit", Image = "rbxassetid://115322940089418", Rarity = "Uncommon" },
    ["rbxassetid://77885466312115"] = { Name = "Eagle Fruit", Image = "rbxassetid://74870738047722", Rarity = "Uncommon" },
    ["rbxassetid://15112600534"] = { Name = "Diamond Fruit", Image = "rbxassetid://119743790291961", Rarity = "Uncommon" },
    ["rbxassetid://15123640714"] = { Name = "Light Fruit", Image = "rbxassetid://71526210186918", Rarity = "Rare" },
    ["rbxassetid://15123668008"] = { Name = "Rubber Fruit", Image = "rbxassetid://122402408521248", Rarity = "Rare" },
    ["rbxassetid://15123662036"] = { Name = "Ghost Fruit", Image = "rbxassetid://115906333233054", Rarity = "Rare" },
    ["rbxassetid://15123645682"] = { Name = "Magma Fruit", Image = "rbxassetid://119356630077347", Rarity = "Rare" },
    ["rbxassetid://15123659214"] = { Name = "Quake Fruit", Image = "rbxassetid://136765989753584", Rarity = "Legendary" },
    ["rbxassetid://15123606541"] = { Name = "Buddha Fruit", Image = "rbxassetid://99168481648562", Rarity = "Legendary" },
    ["rbxassetid://15123643097"] = { Name = "Love Fruit", Image = "rbxassetid://93996455419183", Rarity = "Legendary" },
    ["rbxassetid://15123681598"] = { Name = "Spider Fruit", Image = "rbxassetid://131967190012072", Rarity = "Legendary" },
    ["rbxassetid://116828771482820"] = { Name = "Creation Fruit", Image = "rbxassetid://116575631037600", Rarity = "Legendary" },
    ["rbxassetid://15123679712"] = { Name = "Sound Fruit", Image = "rbxassetid://114098174367759", Rarity = "Legendary" },
    ["rbxassetid://15123654553"] = { Name = "Phoenix Fruit", Image = "rbxassetid://106988656246811", Rarity = "Legendary" },
    ["rbxassetid://15123656798"] = { Name = "Portal Fruit", Image = "rbxassetid://94632418000932", Rarity = "Legendary" },
    ["rbxassetid://15123670514"] = { Name = "Rumble Fruit", Image = "rbxassetid://112807922264832", Rarity = "Legendary" },
    ["rbxassetid://15123652069"] = { Name = "Pain Fruit", Image = "rbxassetid://72125923104449", Rarity = "Legendary" },
    ["rbxassetid://15123587371"] = { Name = "Blizzard Fruit", Image = "rbxassetid://136766547178278", Rarity = "Legendary" },
    ["rbxassetid://15123633312"] = { Name = "Gravity Fruit", Image = "rbxassetid://84292144182069", Rarity = "Mythical" },
    ["rbxassetid://15123648309"] = { Name = "Mammoth Fruit", Image = "rbxassetid://117344163367778", Rarity = "Mythical" },
    ["rbxassetid://15694681122"] = { Name = "T-Rex Fruit", Image = "rbxassetid://111080443643455", Rarity = "Mythical" },
    ["rbxassetid://15123624401"] = { Name = "Dough Fruit", Image = "rbxassetid://108984363494229", Rarity = "Mythical" },
    ["rbxassetid://15123675904"] = { Name = "Shadow Fruit", Image = "rbxassetid://117499868462830", Rarity = "Mythical" },
    ["rbxassetid://10773719142"] = { Name = "Venom Fruit", Image = "rbxassetid://97423516356340", Rarity = "Mythical" },
    ["rbxassetid://15123616275"] = { Name = "Control Fruit", Image = "rbxassetid://96155264810651", Rarity = "Mythical" },
    ["rbxassetid://118054805452821"] = { Name = "Gas Fruit", Image = "rbxassetid://99827714105845", Rarity = "Mythical" },
    ["rbxassetid://11911905519"] = { Name = "Spirit Fruit", Image = "rbxassetid://74999669338772", Rarity = "Mythical" },
    ["rbxassetid://703949232107"] = { Name = "Tiger Fruit", Image = "rbxassetid://135188150527869", Rarity = "Mythical" },
    ["rbxassetid://115276580506154"] = { Name = "Yeti Fruit", Image = "rbxassetid://79585045368547", Rarity = "Mythical" },
    ["rbxassetid://15487764876"] = { Name = "Kitsune Fruit", Image = "rbxassetid://110190562050491", Rarity = "Mythical" },
    ["rbxassetid://95749033139458"] = { Name = "Dragon Fruit", Image = "rbxassetid://122384981573934", Rarity = "Mythical" },
}

local EspFruitByName = {}
for _, data in pairs(EspFruitsData) do
    EspFruitByName[data.Name:gsub(" Fruit$", ""):lower()] = data
end

local EspRarityColor = {
    ["Common"] = "rgb(179, 179, 179)",
    ["Uncommon"] = "rgb(92, 140, 211)",
    ["Rare"] = "rgb(140, 82, 255)",
    ["Legendary"] = "rgb(213, 43, 228)",
    ["Mythical"] = "rgb(238, 47, 50)",
}

local function EspIdentifyFruit(tool)
    local original = tool:GetAttribute("OriginalName") or tool:GetAttribute("FruitName")
    if typeof(original) == "string" then
        local key = original:gsub(" Fruit$", ""):lower()
        if EspFruitByName[key] then return EspFruitByName[key] end
    end
    local toolName = tool.Name:gsub(" Fruit$", ""):lower()
    local firstHalf = toolName:match("^(.-)%-")
    if firstHalf and EspFruitByName[firstHalf] then return EspFruitByName[firstHalf] end
    if EspFruitByName[toolName] then return EspFruitByName[toolName] end
    for _, d in ipairs(tool:GetDescendants()) do
        local id = nil
        if d:IsA("Animation") then
            id = d.AnimationId
        elseif d:IsA("SpecialMesh") then
            id = d.MeshId
        elseif d:IsA("MeshPart") then
            id = d.MeshId
        end
        if id and EspFruitsData[id] then return EspFruitsData[id] end
    end
    return nil
end

local function EspRenderPart(obj)
    if obj:IsA("BasePart") then return obj end
    local handle = obj:FindFirstChild("Handle")
    if handle and handle:IsA("BasePart") then return handle end
    if obj:IsA("Model") and obj.PrimaryPart then return obj.PrimaryPart end
    return obj:FindFirstChildWhichIsA("BasePart")
end

local function EspDist(part)
    local char = LocalPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    if not hrp or not part then return 0 end
    return (part.Position - hrp.Position).Magnitude
end

local function EspCreateBillboard(parent, adornee, name, size)
    local bill = parent:FindFirstChild(name)
    if bill then return bill end
    bill = Instance.new("BillboardGui")
    bill.Name = name
    bill.Size = size or UDim2.new(0, 200, 0, 34)
    bill.StudsOffset = Vector3.new(0, 2, 0)
    bill.Adornee = adornee or parent
    bill.AlwaysOnTop = true
    bill.MaxDistance = math.huge
    bill.LightInfluence = 0
    bill.ResetOnSpawn = false
    bill.Parent = parent
    return bill
end

local function EspCreateLabel(bill, text)
    local lbl = bill:FindFirstChild("Label")
    if not lbl then
        lbl = Instance.new("TextLabel")
        lbl.Name = "Label"
        lbl.Font = Enum.Font.FredokaOne
        lbl.TextSize = 10
        lbl.RichText = true
        lbl.Size = UDim2.new(1, 0, 1, 0)
        lbl.BackgroundTransparency = 1
        lbl.TextStrokeTransparency = 0
        lbl.TextColor3 = Color3.fromRGB(255, 255, 255)
        lbl.Parent = bill
    end
    local localize = not LangEnglish
    if lbl.AutoLocalize ~= localize then lbl.AutoLocalize = localize end
    lbl.Text = text
    return lbl
end

local function EspCreateImage(bill, imgId)
    local img = bill:FindFirstChild("ItemImage")
    if not img then
        img = Instance.new("ImageLabel")
        img.Name = "ItemImage"
        img.BackgroundTransparency = 1
        img.BorderSizePixel = 0
        img.Position = UDim2.fromOffset(80, -28)
        img.Size = UDim2.fromOffset(40, 40)
        img.Parent = bill
    end
    img.Image = imgId
    return img
end

local function CollectWorldFruits()
    local fruits, seen = {}, {}
    local function scan(container)
        for _, obj in ipairs(container:GetChildren()) do
            if not seen[obj] and string.find(obj.Name, "Fruit") and obj:FindFirstChild("Handle") then
                seen[obj] = true
                fruits[#fruits + 1] = obj
            end
        end
    end
    scan(workspace)
    local folder = workspace:FindFirstChild("Fruits")
    if folder then scan(folder) end
    return fruits
end

local function clearAllEsp()
    for _, fruit in ipairs(CollectWorldFruits()) do
        local part = EspRenderPart(fruit)
        local b = part and part:FindFirstChild("Fruit ESP")
        if b then pcall(function() b:Destroy() end) end
    end
end

local function EspFruits()
    if not _G.FruitESP then return end
    for _, fruit in ipairs(CollectWorldFruits()) do
        local part = EspRenderPart(fruit)
        if part then
            local data = EspIdentifyFruit(fruit)
            local name, image, rarityColor
            if data then
                name = data.Name
                image = data.Image
                rarityColor = EspRarityColor[data.Rarity] or "rgb(255,255,255)"
            else
                name = fruit.Name
                image = nil
                rarityColor = "rgb(200,200,200)"
            end
            local text = string.format("<font color='%s'>%s</font> <font color='rgb(255,220,40)'>[%dm]</font>", rarityColor, name, math.floor(EspDist(part)))
            local bill = EspCreateBillboard(part, part, "Fruit ESP")
            EspCreateLabel(bill, text)
            if image then EspCreateImage(bill, image) end
        end
    end
end

task.spawn(function()
    local lastEspError = nil
    while task.wait(0.5) do
        if _G.FruitESP then
            local ok, err = pcall(EspFruits)
            if not ok and err ~= lastEspError then
                lastEspError = err
                warn("[Fruit ESP] " .. tostring(err))
            end
        end
    end
end)

_G.FruitStoreBlackList = _G.FruitStoreBlackList or {}
_G.FruitStoreFailCount = _G.FruitStoreFailCount or {}

task.spawn(function()
    while true do
        if _G.AutoStoreFruit then
            pcall(function()
                local containers = {}
                local backpack = LocalPlayer:FindFirstChild("Backpack")
                if backpack then table.insert(containers, backpack) end
                if LocalPlayer.Character then table.insert(containers, LocalPlayer.Character) end
                for _, container in ipairs(containers) do
                    if container then
                        for _, tool in ipairs(container:GetChildren()) do
                            if tool:IsA("Tool") and string.find(tool.Name, "Fruit", 1, true) then
                                local key = tool:GetAttribute("OriginalName") or tool.Name
                                if not _G.FruitStoreBlackList[key] then
                                    local home = tool.Parent
                                    pcall(function()
                                        game:GetService("ReplicatedStorage").Remotes.CommF_:InvokeServer("StoreFruit", key, tool)
                                    end)
                                    task.wait(0.2)
                                    if tool.Parent == home then
                                        local fails = (_G.FruitStoreFailCount[key] or 0) + 1
                                        _G.FruitStoreFailCount[key] = fails
                                        if fails >= 3 then
                                            _G.FruitStoreBlackList[key] = true
                                        end
                                    else
                                        _G.FruitStoreFailCount[key] = nil
                                    end
                                end
                            end
                        end
                    end
                end
            end)
        end
        task.wait(0.5)
    end
end)

task.spawn(function()
    if not LocalPlayer.Character or not LocalPlayer.Character:FindFirstChild("HumanoidRootPart") then
        LocalPlayer.CharacterAdded:Wait()
        task.wait(3)
    else
        task.wait(3)
    end

    while true do
        if _G.AutoRollFruit then
            local response
            pcall(function()
                local args = {
                    {
                        Context = "Purchase",
                        BoxName = "ZiolesGacha"
                    }
                }
                response = game:GetService("ReplicatedStorage")
                    :WaitForChild("Modules")
                    :WaitForChild("Net")
                    :WaitForChild("RF/GachaNetworkRF")
                    :InvokeServer(unpack(args))
            end)

            if response then
                WindUI:Notify({
                    Title = T("抽果结果"),
                    Content = tostring(response),
                    Duration = 5
                })
            end
            task.wait(600)
        else
            task.wait(1)
        end
    end
end)

local TRANSIT_WAIT_TIME = 2
local TRANSIT_ARRIVE_DIST = 0

local TransitPoints = {
    World1 = {
        { point = Vector3.new(61177, -5, 1954),    dest = Vector3.new(3865, 8, -1926) },
        { point = Vector3.new(4056, -4, -1814),    dest = Vector3.new(61164, 5, 1819) },
        { point = Vector3.new(-4197, 1092, -362),  dest = Vector3.new(-6024, 5469, 2203) },
        { point = Vector3.new(-6022, 5469, 2215),  dest = Vector3.new(-4167, 1092, -347) },
    },
    World2 = {
        { point = Vector3.new(2283, 16, 910),      dest = Vector3.new(-287, 306, 599) },
        { point = Vector3.new(-288, 306, 593),     dest = Vector3.new(2285, 15, 904) },
        { point = Vector3.new(922, 125, 32843),    dest = Vector3.new(-6509, 83, -133) },
        { point = Vector3.new(-6501, 83, -125),    dest = Vector3.new(923, 125, 32853) },
    },
    World3 = {
        { point = Vector3.new(-5060, 317, -3193),  dest = Vector3.new(-12464, 376, -7566) },
        { point = Vector3.new(-12464, 376, -7566), dest = Vector3.new(-5060, 317, -3193) },
        { point = Vector3.new(-5096, 317, -3178),  dest = Vector3.new(-16813, 58, 305) },
        { point = Vector3.new(-5027, 317, -3207),  dest = Vector3.new(5651, 1015, -350) },
    },
}

local function GetWorldTransitPoints()
    local pid = game.PlaceId
    if pid == 2753915549 or pid == 85211729168715 then
        return TransitPoints.World1
    elseif pid == 4442272183 or pid == 79091703265657 then
        return TransitPoints.World2
    elseif pid == 7449423635 or pid == 100117331123089 then
        return TransitPoints.World3
    end
    return {}
end

local function PlanTransitRoute(fromPos, targetPos)
    local portals = GetWorldTransitPoints()
    if #portals == 0 then return {} end

    local bestCost = (targetPos - fromPos).Magnitude
    local bestIndices = {}

    for i, p in ipairs(portals) do
        local cost = (p.point - fromPos).Magnitude + (p.dest - targetPos).Magnitude
        if cost < bestCost then
            bestCost = cost
            bestIndices = { i }
        end
    end

    for i, p in ipairs(portals) do
        for j, q in ipairs(portals) do
            if i ~= j then
                local cost = (p.point - fromPos).Magnitude
                           + (p.dest - q.point).Magnitude
                           + (q.dest - targetPos).Magnitude
                if cost < bestCost then
                    bestCost = cost
                    bestIndices = { i, j }
                end
            end
        end
    end

    local waypoints = {}
    for _, idx in ipairs(bestIndices) do
        table.insert(waypoints, portals[idx].point)
    end
    return waypoints
end

_G.FTP2_Transit = nil
_G.FTP2_TransitTarget = nil

local function ClearFruitFlightComponents()
    if _G.Fruit_LinearVelocity then _G.Fruit_LinearVelocity:Destroy(); _G.Fruit_LinearVelocity = nil end
    if _G.Fruit_AntiGravity then _G.Fruit_AntiGravity:Destroy(); _G.Fruit_AntiGravity = nil end
    if _G.Fruit_Attachment then _G.Fruit_Attachment:Destroy(); _G.Fruit_Attachment = nil end
end

local function SetupFruitFlightComponents(hrp)
    ClearFruitFlightComponents()

    local att = Instance.new("Attachment")
    att.Name = "XuHub_FruitFlightAtt"
    att.Parent = hrp
    _G.Fruit_Attachment = att

    local lv = Instance.new("LinearVelocity")
    lv.Name = "XuHub_FruitFlightVel"
    lv.MaxForce = math.huge
    lv.VelocityConstraintMode = Enum.VelocityConstraintMode.Vector
    lv.VectorVelocity = Vector3.new(0, 0, 0)
    lv.Attachment0 = att
    lv.Parent = hrp
    _G.Fruit_LinearVelocity = lv

    local totalMass = 0
    local char = hrp.Parent
    if char then
        for _, part in ipairs(char:GetDescendants()) do
            if part:IsA("BasePart") and not part.Massless then
                totalMass = totalMass + part:GetMass()
            end
        end
    end

    local vf = Instance.new("VectorForce")
    vf.Name = "XuHub_FruitAntiGrav"
    vf.ApplyAtCenterOfMass = true
    vf.Attachment0 = att
    vf.Force = Vector3.new(0, totalMass * workspace.Gravity, 0)
    vf.Parent = hrp
    _G.Fruit_AntiGravity = vf
end

local function SetNoCollide(char)
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            part.CanCollide = false
        end
    end
end

local function SetCollide(char)
    if not char then return end
    for _, part in ipairs(char:GetDescendants()) do
        if part:IsA("BasePart") then
            local n = part.Name
            if n == "HumanoidRootPart" or n == "UpperTorso" or n == "LowerTorso" or n == "Head" then
                part.CanCollide = true
            end
        end
    end
end

local function doJump()
    local char = LocalPlayer.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if hum then hum.Jump = true end
end

local function ForceStandUp()
    local char = LocalPlayer.Character
    if not char then return end
    local hum = char:FindFirstChildOfClass("Humanoid")
    local hrp = char:FindFirstChild("HumanoidRootPart")
    if not hum or hum.Health <= 0 then return end

    if hum.Sit then
        hum.Sit = false
        pcall(function() hum.Jump = true end)
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.GettingUp) end)
        pcall(function() hum:ChangeState(Enum.HumanoidStateType.Physics) end)
    end

    if hrp then
        for _, child in ipairs(hrp:GetChildren()) do
            if child:IsA("Weld") then
                pcall(function() child:Destroy() end)
            elseif child:IsA("Motor6D") then
                local n = string.lower(child.Name)
                if n:find("seat") or n:find("sit") or n:find("vehicle") then
                    pcall(function() child:Destroy() end)
                end
            end
        end
    end
end

local Fruit_OrbitOffset = nil
local Fruit_NextOrbitTime = 0

local function FlyToFruitLogic(targetPos)
    local char = LocalPlayer.Character
    local myHRP = char and char:FindFirstChild("HumanoidRootPart")
    if not myHRP then return end

    if not _G.FTP2_Transit or not _G.FTP2_TransitTarget or (_G.FTP2_TransitTarget - targetPos).Magnitude > 20 then
        _G.FTP2_TransitTarget = targetPos
        local waypoints = PlanTransitRoute(myHRP.Position, targetPos)
        _G.FTP2_Transit = {
            waypoints = waypoints,
            index = 1,
            waiting = false,
            waitUntil = 0
        }
    end

    local flyTarget = targetPos

    if _G.FTP2_Transit and _G.FTP2_Transit.index <= #_G.FTP2_Transit.waypoints then
        local currentWP = _G.FTP2_Transit.waypoints[_G.FTP2_Transit.index]

        local portals = GetWorldTransitPoints()
        local currentPortal = nil
        for _, p in ipairs(portals) do
            if p.point == currentWP then
                currentPortal = p
                break
            end
        end

        local hasTeleported = false
        if currentPortal then
            local distToDest = (myHRP.Position - currentPortal.dest).Magnitude
            local distToTargetFromHere = (myHRP.Position - targetPos).Magnitude
            local distToTargetFromWP = (currentWP - targetPos).Magnitude

            if distToDest <= 200 or (distToTargetFromWP - distToTargetFromHere) > 500 then
                hasTeleported = true
            end
        end

        if hasTeleported then
            _G.FTP2_Transit.waiting = false
            _G.FTP2_Transit.index = _G.FTP2_Transit.index + 1
            if _G.FTP2_Transit.index <= #_G.FTP2_Transit.waypoints then
                flyTarget = _G.FTP2_Transit.waypoints[_G.FTP2_Transit.index]
            else
                flyTarget = targetPos
            end
        elseif _G.FTP2_Transit.waiting then
            if os.clock() >= _G.FTP2_Transit.waitUntil then
                _G.FTP2_Transit.waiting = false
                _G.FTP2_Transit.index = _G.FTP2_Transit.index + 1
            else
                if _G.Fruit_LinearVelocity then
                    _G.Fruit_LinearVelocity.VectorVelocity = Vector3.new(0, 0, 0)
                end
                myHRP.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
                return
            end
        else
            local distToWP = (currentWP - myHRP.Position).Magnitude
            if distToWP <= TRANSIT_ARRIVE_DIST then
                _G.FTP2_Transit.waiting = true
                _G.FTP2_Transit.waitUntil = os.clock() + TRANSIT_WAIT_TIME
                if _G.Fruit_LinearVelocity then
                    _G.Fruit_LinearVelocity.VectorVelocity = Vector3.new(0, 0, 0)
                end
                myHRP.AssemblyLinearVelocity = Vector3.new(0, 0, 0)
                return
            else
                flyTarget = currentWP
            end
        end
    end

    local moveTarget = flyTarget
    if flyTarget == targetPos then
        local now = os.clock()
        if not Fruit_OrbitOffset or now >= Fruit_NextOrbitTime then
            local maxRadius = 20
            local dist = math.random(1, maxRadius)
            local d = Vector3.new(math.random() * 2 - 1, math.random() * 2 - 1, math.random() * 2 - 1)
            if d.Magnitude > 0 then d = d.Unit end
            Fruit_OrbitOffset = d * dist
            Fruit_NextOrbitTime = now + 0.05
        end
        moveTarget = targetPos + Fruit_OrbitOffset
    end

    local needSetup = not _G.Fruit_LinearVelocity or _G.Fruit_LinearVelocity.Parent ~= myHRP
    if needSetup then SetupFruitFlightComponents(myHRP) end

    local dir = moveTarget - myHRP.Position
    if dir.Magnitude > 0.1 then
        _G.Fruit_LinearVelocity.VectorVelocity = dir.Unit * (_G.FruitFlySpeed or 350)
    else
        _G.Fruit_LinearVelocity.VectorVelocity = Vector3.new(0, 0, 0)
    end

    local lookAt = Vector3.new(moveTarget.X, myHRP.Position.Y, moveTarget.Z)
    if (lookAt - myHRP.Position).Magnitude > 0.1 then
        myHRP.CFrame = CFrame.new(myHRP.Position, lookAt)
    end
end

local function StopFruitFlight()
    if _G.Fruit_LinearVelocity then
        _G.Fruit_LinearVelocity.VectorVelocity = Vector3.new(0, 0, 0)
    end
    ClearFruitFlightComponents()
    Fruit_OrbitOffset = nil
    Fruit_NextOrbitTime = 0
    _G.FTP2_Transit = nil
    _G.FTP2_TransitTarget = nil

    local char = LocalPlayer.Character
    if char then
        SetCollide(char)
        local hum = char:FindFirstChildOfClass("Humanoid")
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if hum then hum:ChangeState(Enum.HumanoidStateType.Running) end
        if hrp then
            hrp.AssemblyLinearVelocity = Vector3.zero
            hrp.AssemblyAngularVelocity = Vector3.zero
        end
    end
end

local GetFruitRarity, NormalizeRarityTag

local function GetWorldFruitRarity(v)
    local data = EspIdentifyFruit(v)
    if data and data.Rarity and NormalizeRarityTag then
        local norm = NormalizeRarityTag(data.Rarity)
        if norm then return norm end
    end
    if not GetFruitRarity then return nil end
    local candidates = { v:GetAttribute("OriginalName"), v.Name }
    for _, name in ipairs(candidates) do
        if type(name) == "string" and name ~= "" then
            local rarity = GetFruitRarity(name)
            if rarity then return rarity end
        end
    end
    return nil
end

local function IsFruitPickable(v)
    if not string.find(v.Name, "Fruit") then return false end
    local handle = v:FindFirstChild("Handle")
    if not handle then return false end
    if handle.Position.Y < 0 then return false end

    local set = {}
    for _, r in ipairs(_G.PickupRarities or {}) do
        local norm = NormalizeRarityTag and NormalizeRarityTag(r)
        if norm then set[norm] = true end
    end
    local rarity = GetWorldFruitRarity(v) or "unknown"
    return set[rarity] == true
end

local function GetActiveFruitCount()
    local count = 0
    for _, v in ipairs(workspace:GetChildren()) do
        if IsFruitPickable(v) then
            count = count + 1
        end
    end
    return count
end

local function WaitForAllFruitsPicked(timeout)
    local startTime = tick()
    while GetActiveFruitCount() > 0 do
        if not _G.Tweenfruit then return false end
        if tick() - startTime >= timeout then return false end
        task.wait(1)
    end
    return true
end

local ServerCore = {}

local ServerHopCache = { List = nil, Fetching = false }
local HOP_FETCH_TIMEOUT = 20
local HOP_LIST_WAIT = 25
local HOP_TELEPORT_WAIT = 3
local HOP_RETRY_WAIT = 1

local function GetServerBrowser()
    if ServerBrowserRemote and ServerBrowserRemote.Parent then
        return ServerBrowserRemote
    end
    ServerBrowserRemote = ReplicatedStorage:FindFirstChild("__ServerBrowser")
    return ServerBrowserRemote
end

local function FetchServerList(timeout)
    local browser = GetServerBrowser()
    if not browser then return nil end

    local servers, pending = {}, 0
    for page = 1, 100 do
        pending = pending + 1
        task.delay(page * 0.02, function()
            local ok, result = pcall(function() return browser:InvokeServer(page) end)
            if not ok then
                local tries = 0
                repeat
                    task.wait(0.5)
                    tries = tries + 1
                    ok, result = pcall(function() return browser:InvokeServer(page) end)
                until ok or tries >= 2
            end
            if ok and type(result) == "table" then
                for job, info in pairs(result) do
                    if type(info) == "table" then
                        servers[tostring(job)] = {
                            Region = tostring(info.Region or "Unknown"),
                            Count = tonumber(info.Count) or 0,
                            Bounty = tonumber(info.Bounty) or 0
                        }
                    end
                end
            end
            pending = pending - 1
        end)
    end

    local deadline = tick() + (timeout or HOP_FETCH_TIMEOUT)
    while pending > 0 and tick() < deadline do task.wait(0.1) end
    return servers
end

local function GetServerList(forceRefresh)
    if forceRefresh then ServerHopCache.List = nil end
    if ServerHopCache.List then return ServerHopCache.List end

    if ServerHopCache.Fetching then
        local deadline = tick() + HOP_LIST_WAIT
        while ServerHopCache.Fetching and tick() < deadline do task.wait(0.1) end
        return ServerHopCache.List
    end

    ServerHopCache.Fetching = true
    local ok, servers = pcall(FetchServerList, HOP_FETCH_TIMEOUT)
    ServerHopCache.Fetching = false
    if ok and type(servers) == "table" and next(servers) then
        ServerHopCache.List = servers
    end
    return ServerHopCache.List
end

local function PickServer(servers)
    if type(servers) ~= "table" then return nil end

    local matches = {}
    for job in pairs(servers) do
        if job ~= tostring(JobId) and not VisitedServers[job] then
            table.insert(matches, job)
        end
    end
    if #matches == 0 then return nil end
    return matches[math.random(1, #matches)]
end

local function DoTeleport(jobId)
    if not jobId or jobId == "" then return false end

    VisitedServers[jobId] = true
    _G.HopTargetJobId = jobId

    QueueReExecute()

    local browser = GetServerBrowser()
    if browser then
        local success = pcall(function()
            browser:InvokeServer("teleport", jobId)
        end)
        if success then return true end
    end

    local ok = pcall(function()
        local teleportOptions = Instance.new("TeleportOptions")
        teleportOptions.ServerInstanceId = jobId
        TeleportService:TeleportAsync(PlaceId, { LocalPlayer }, teleportOptions)
    end)
    if not ok then
        ok = pcall(function()
            TeleportService:TeleportToPlaceInstance(PlaceId, jobId, LocalPlayer)
        end)
    end
    return ok
end

function ServerCore:TeleportToServer(jobId)
    if not jobId or jobId == "" then
        _G.ServerHopping = false
        return
    end

    local now = tick()
    if (now - _G.LastTeleportTime) < _G.TELEPORT_COOLDOWN then
        task.wait(_G.TELEPORT_COOLDOWN - (now - _G.LastTeleportTime))
    end
    _G.LastTeleportTime = tick()

    task.spawn(function()
        if not DoTeleport(jobId) then
            task.wait(3)
            _G.ServerHopping = false
            _G.HopTargetJobId = nil
        end
    end)
end

function ServerCore:FindAndHop()
    _G.ServerHopping = true

    local startJobId = JobId

    _G.ServerHopConn = task.spawn(function()
        while _G.ServerHopping do
            if game.JobId ~= startJobId then
                _G.ServerHopping = false
                break
            end

            local success, err = pcall(function()
                local servers = GetServerList()
                local targetServerId = PickServer(servers)

                if not targetServerId then
                    servers = GetServerList(true)
                    targetServerId = PickServer(servers)
                end

                if not targetServerId then
                    VisitedServers = { [JobId] = true }
                    targetServerId = PickServer(servers)
                end

                if targetServerId then
                    DoTeleport(targetServerId)

                    local hopDeadline = os.clock() + HOP_TELEPORT_WAIT
                    while _G.ServerHopping and game.JobId == startJobId and os.clock() < hopDeadline do
                        task.wait(0.1)
                    end

                    if game.JobId ~= startJobId then
                        _G.ServerHopping = false
                        return
                    end
                end
            end)

            if not success then
                warn(T("跳服搜索出错: ") .. tostring(err))
            end

            if not _G.ServerHopping then
                break
            end

            task.wait(HOP_RETRY_WAIT)
        end
    end)
end

local function StartServerHopSequence()
    if _G.ServerHopping then return end
    _G.ServerHopping = true

    task.spawn(function()
        for i = _G.HopDelayTime, 1, -1 do
            if not _G.Tweenfruit then
                _G.ServerHopping = false
                return
            end
            if GetActiveFruitCount() > 0 then
                _G.ServerHopping = false
                return
            end
            if WindUI then
                WindUI:Notify({ Title = T("提示"), Content = tostring(i) .. T(" 秒之后自动换服..."), Duration = 1 })
            end
            task.wait(1)
        end

        if _G.Tweenfruit and GetActiveFruitCount() == 0 then
            ServerCore:FindAndHop()
        else
            _G.ServerHopping = false
        end
    end)
end

local function getClosestFruit()
    local char = LocalPlayer.Character
    local pHRP = char and char:FindFirstChild("HumanoidRootPart")
    if not pHRP then return nil end

    local closestFruit = nil
    local shortestDistance = math.huge

    for _, v in ipairs(workspace:GetChildren()) do
        if IsFruitPickable(v) then
            local dist = (v.Handle.Position - pHRP.Position).Magnitude
            if dist < shortestDistance then
                shortestDistance = dist
                closestFruit = v.Handle
            end
        end
    end
    return closestFruit
end

task.spawn(function()
    local jumpTimer = 0

    local function enterFlyMode(char)
        local hum = char and char:FindFirstChildOfClass("Humanoid")
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if hum then hum.PlatformStand = true; hum:ChangeState(Enum.HumanoidStateType.Physics) end
        if hrp then SetNoCollide(char) end
    end

    RunService.RenderStepped:Connect(function()
        if not _G.Tweenfruit then
            if _G.IsMovingToFruit then
                StopFruitFlight()
                _G.IsMovingToFruit = false
            end
            return
        end

        local char = LocalPlayer.Character
        if not char then return end

        ForceStandUp()

        local fruitHandle = getClosestFruit()

        if fruitHandle then
            _G.LastFruitTime = tick()
            _G.ForceHopTriggered = false
            _G.IsMovingToFruit = true

            enterFlyMode(char)

            local hrp = char:FindFirstChild("HumanoidRootPart")
            local dist = hrp and (hrp.Position - fruitHandle.Position).Magnitude or math.huge

            if dist <= 8 then
                if hrp then
                    hrp.CFrame = fruitHandle.CFrame + Vector3.new(0, 3, 0)
                end
                if _G.Fruit_LinearVelocity then
                    _G.Fruit_LinearVelocity.VectorVelocity = Vector3.new(0, 0, 0)
                end
                doJump()
            else
                FlyToFruitLogic(fruitHandle.Position)

                jumpTimer = jumpTimer + 1 / 60
                if jumpTimer >= 0.3 then
                    jumpTimer = 0
                    doJump()
                end
            end
        else
            if _G.IsMovingToFruit then
                StopFruitFlight()
                _G.IsMovingToFruit = false
                local hum = char:FindFirstChildOfClass("Humanoid")
                if hum then
                    hum.PlatformStand = false
                    hum:ChangeState(Enum.HumanoidStateType.Running)
                end
                SetCollide(char)
            end

            if not _G.ServerHopping then
                StartServerHopSequence()
            end
        end
    end)
end)

task.spawn(function()
    while true do
        task.wait(10)
        if _G.Tweenfruit and not _G.ServerHopping then
            local fruitHandle = getClosestFruit()
            if fruitHandle then
                _G.LastFruitTime = tick()
                _G.ForceHopTriggered = false
            else
                if not _G.ForceHopTriggered and (tick() - _G.LastFruitTime) > 300 then
                    _G.ForceHopTriggered = true
                    StartServerHopSequence()
                end
            end
        else
            _G.LastFruitTime = tick()
            _G.ForceHopTriggered = false
        end
    end
end)

task.spawn(function()
    local schedule = {
        { wait = 600, label = T("10 分钟定时换服"), mode = "hop" },
        { wait = 300, label = T("15 分钟定时换服"), mode = "hop" },
        { wait = 300, label = T("20 分钟定时换服"), mode = "hop" },
        { wait = 600, label = T("30 分钟定时重连"), mode = "rejoin" },
    }
    while true do
        for _, entry in ipairs(schedule) do
            task.wait(entry.wait)
            if entry.mode == "hop" then
                if GetActiveFruitCount() > 0 then
                    WaitForAllFruitsPicked(300)
                end
                _G.ServerHopping = false
                StopFruitFlight()
                ServerCore:FindAndHop()
            elseif entry.mode == "rejoin" then
                if GetActiveFruitCount() > 0 then
                    WaitForAllFruitsPicked(300)
                end
                task.wait(4)
                _G.ServerHopping = false
                StopFruitFlight()
                ServerCore:TeleportToServer(JobId)
            end
        end
    end
end)

local function EnableAntiAFK()
    if _G.AntiAFK_Connection then
        _G.AntiAFK_Connection:Disconnect()
        _G.AntiAFK_Connection = nil
    end

    if getconnections then
        for _, conn in pairs(getconnections(LocalPlayer.Idled)) do
            conn:Disable()
        end
    end

    _G.AntiAFK_Connection = LocalPlayer.Idled:Connect(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end

local function DisableAntiAFK()
    if _G.AntiAFK_Connection then
        _G.AntiAFK_Connection:Disconnect()
        _G.AntiAFK_Connection = nil
    end
end

if _G.AntiAFK_ENABLED then
    EnableAntiAFK()
end

local KnownFruits = {}
local WebhookSending = false

local RarityAliases = {
    ["mythical"] = "Mythical",
    ["mythic"] = "Mythical",
    ["神话"] = "Mythical",
    ["legendary"] = "Legendary",
    ["legend"] = "Legendary",
    ["传说"] = "Legendary",
    ["rare"] = "rare",
    ["稀有"] = "rare",
    ["uncommon"] = "uncommon",
    ["罕见"] = "uncommon",
    ["common"] = "common",
    ["普通"] = "common",
    ["unknown"] = "unknown",
    ["未知"] = "unknown",
}

NormalizeRarityTag = function(input)
    if type(input) ~= "string" then return nil end
    local key = string.lower((string.gsub(input, "%s+", "")))
    if RarityAliases[key] then return RarityAliases[key] end
    local lowerSet = { mythical = "Mythical", legendary = "Legendary", rare = "rare", uncommon = "uncommon", common = "common", unknown = "unknown" }
    return lowerSet[key]
end

local FruitList = {
    ["Dragon-West"]         = { name = "Dragon (West) Fruit", rarity = "Mythical" },
    ["Dragon-East"]         = { name = "Dragon (East) Fruit", rarity = "Mythical" },
    ["Kitsune-Kitsune"]     = { name = "Kitsune Fruit",       rarity = "Mythical" },
    ["Tiger-Tiger"]         = { name = "Tiger Fruit",         rarity = "Mythical" },
    ["Spirit-Spirit"]       = { name = "Spirit Fruit",        rarity = "Mythical" },
    ["Magnet-Magnet"]       = { name = "Magnet Fruit",        rarity = "Mythical" },
    ["Control-Control"]     = { name = "Control Fruit",       rarity = "Mythical" },
    ["Venom-Venom"]         = { name = "Venom Fruit",         rarity = "Mythical" },
    ["Shadow-Shadow"]       = { name = "Shadow Fruit",        rarity = "Mythical" },
    ["Dough-Dough"]         = { name = "Dough Fruit",         rarity = "Mythical" },
    ["T-Rex-T-Rex"]         = { name = "T-Rex Fruit",         rarity = "Mythical" },
    ["Mammoth-Mammoth"]     = { name = "Mammoth Fruit",       rarity = "Mythical" },
    ["Gravity-Gravity"]     = { name = "Gravity Fruit",       rarity = "Mythical" },
    ["Gas-Gas"]             = { name = "Gas Fruit",           rarity = "Mythical" },
    ["Yeti-Yeti"]           = { name = "Yeti Fruit",          rarity = "Mythical" },
    ["Leopard-Leopard"]     = { name = "Leopard Fruit",       rarity = "Mythical" },
    ["Blizzard-Blizzard"]   = { name = "Blizzard Fruit",      rarity = "Legendary" },
    ["Pain-Pain"]           = { name = "Pain Fruit",          rarity = "Legendary" },
    ["Lightning-Lightning"] = { name = "Lightning Fruit",     rarity = "Legendary" },
    ["Portal-Portal"]       = { name = "Portal Fruit",        rarity = "Legendary" },
    ["Phoenix-Phoenix"]     = { name = "Phoenix Fruit",       rarity = "Legendary" },
    ["Sound-Sound"]         = { name = "Sound Fruit",         rarity = "Legendary" },
    ["Spider-Spider"]       = { name = "Spider Fruit",        rarity = "Legendary" },
    ["Creation-Creation"]   = { name = "Creation Fruit",      rarity = "Legendary" },
    ["Love-Love"]           = { name = "Love Fruit",          rarity = "Legendary" },
    ["Buddha-Buddha"]       = { name = "Buddha Fruit",        rarity = "Legendary" },
    ["Quake-Quake"]         = { name = "Quake Fruit",         rarity = "Legendary" },
    ["Magma-Magma"]         = { name = "Magma Fruit",         rarity = "rare" },
    ["Ghost-Ghost"]         = { name = "Ghost Fruit",         rarity = "rare" },
    ["Rubber-Rubber"]       = { name = "Rubber Fruit",        rarity = "rare" },
    ["Light-Light"]         = { name = "Light Fruit",         rarity = "rare" },
    ["String-String"]       = { name = "String Fruit",        rarity = "rare" },
    ["Barrier-Barrier"]     = { name = "Barrier Fruit",       rarity = "rare" },
    ["Revival-Revival"]     = { name = "Revival Fruit",       rarity = "rare" },
    ["Diamond-Diamond"]     = { name = "Diamond Fruit",       rarity = "uncommon" },
    ["Dark-Dark"]           = { name = "Dark Fruit",          rarity = "uncommon" },
    ["Sand-Sand"]           = { name = "Sand Fruit",          rarity = "uncommon" },
    ["Ice-Ice"]             = { name = "Ice Fruit",           rarity = "uncommon" },
    ["Eagle-Eagle"]         = { name = "Eagle Fruit",         rarity = "uncommon" },
    ["Flame-Flame"]         = { name = "Flame Fruit",         rarity = "uncommon" },
    ["Spike-Spike"]         = { name = "Spike Fruit",         rarity = "common" },
    ["Smoke-Smoke"]         = { name = "Smoke Fruit",         rarity = "common" },
    ["Bomb-Bomb"]           = { name = "Bomb Fruit",          rarity = "common" },
    ["Spring-Spring"]       = { name = "Spring Fruit",        rarity = "common" },
    ["Blade-Blade"]         = { name = "Blade Fruit",         rarity = "common" },
    ["Spin-Spin"]           = { name = "Spin Fruit",          rarity = "common" },
    ["Rocket-Rocket"]       = { name = "Rocket Fruit",        rarity = "common" }
}

local FruitByName = {}
local function BuildLookupKey(raw)
    if type(raw) ~= "string" then return nil end
    local key = string.lower(raw)
    key = string.gsub(key, "fruit", "")
    key = string.gsub(key, "[%s_%-%(%)]", "")
    return key
end

for id, data in pairs(FruitList) do
    FruitByName[BuildLookupKey(id)] = data
    FruitByName[BuildLookupKey(data.name)] = data
end
FruitByName["dragon"] = { name = "Dragon Fruit", rarity = "Mythical" }

GetFruitRarity = function(fruitName)
    if type(fruitName) ~= "string" or fruitName == "" then return nil end

    for _, data in pairs(FruitList) do
        if data.name == fruitName then
            return data.rarity
        end
    end

    local key = BuildLookupKey(fruitName)
    if key and FruitByName[key] then
        return FruitByName[key].rarity
    end

    local prefix = string.match(fruitName, "^([^%-]+)")
    if prefix then
        local pkey = BuildLookupKey(prefix)
        if pkey and FruitByName[pkey] then
            return FruitByName[pkey].rarity
        end
    end

    return nil
end

local function GetRequestFunc()
    return (syn and syn.request)
        or (http and http.request)
        or (fluxus and fluxus.request)
        or http_request
        or request
end

local function GetSelectedRaritySet()
    local set = {}
    for _, r in ipairs(_G.PingRarities or {}) do
        local norm = NormalizeRarityTag(r)
        if norm then set[norm] = true end
    end
    return set
end

local function SendFruitEmbed(fruitName)
    if _G.WebhookUrl == "" or not _G.WebhookUrl then return end

    local requestFunc = GetRequestFunc()
    if not requestFunc then return end

    local rarity = GetFruitRarity(fruitName)
    if not rarity then
        warn(T("[RJR Hub] 无法辨识果实稀有度，已跳过："), tostring(fruitName))
        return
    end

    if not GetSelectedRaritySet()[rarity] then
        print(string.format(T("[RJR Hub] 果实: %s | 稀有度: %s | 未选择该稀有度，已跳过"),
            tostring(fruitName), tostring(rarity)))
        return
    end

    print(string.format(T("[RJR Hub] 果实: %s | 稀有度: %s | 已发送"),
        tostring(fruitName), tostring(rarity)))

    local displayName = fruitName
    local key = BuildLookupKey(fruitName)
    if key and FruitByName[key] then
        displayName = FruitByName[key].name
    elseif string.find(fruitName, "Fruit", 1, true) == nil then
        displayName = fruitName .. " Fruit"
    end

    local payloadData = {
        ["username"] = "RJR Hub",
        ["content"] = "@everyone",
        ["allowed_mentions"] = { ["parse"] = { "everyone" } },
        ["embeds"] = {{
            ["title"] = T("🍎 目前拿到果实"),
            ["description"] = "```\n" .. displayName .. "\n```",
            ["color"] = 0x7F00FF,
            ["footer"] = {
                ["text"] = "RJR Hub | " .. os.date("%Y-%m-%d %H:%M:%S")
            }
        }}
    }

    requestFunc({
        Url = _G.WebhookUrl,
        Method = "POST",
        Headers = { ["Content-Type"] = "application/json" },
        Body = HttpService:JSONEncode(payloadData)
    })
end

local function CheckAndSendFruits()
    if WebhookSending then return end
    if _G.WebhookUrl == "" or not _G.WebhookUrl then return end
    if not GetRequestFunc() then return end

    WebhookSending = true

    local newFruits = {}
    for _, name in ipairs(GetFruitList()) do
        if not KnownFruits[name] then
            KnownFruits[name] = true
            table.insert(newFruits, name)
        end
    end

    if #newFruits > 0 then
        for _, name in ipairs(newFruits) do
            SendFruitEmbed(name)
            task.wait(0.5)
        end
    end

    WebhookSending = false
end

task.spawn(function()
    for _, name in ipairs(GetFruitList()) do
        KnownFruits[name] = true
    end

    while true do
        task.wait(2)
        if _G.ReportFruitWebhook then
            CheckAndSendFruits()
        end
    end
end)

local NOTIFY_TYPE = { good = "Success", bad = "Error", warning = "Warning", info = "Info" }

local function Notify(cfg)
    if type(cfg) ~= "table" or not WindUI then return end
    WindUI:Notify({
        Title = cfg.Title or "RJR Hub",
        Content = cfg.Message or cfg.Content,
        Type = NOTIFY_TYPE[cfg.Type or "good"] or "Success",
        Duration = cfg.Duration or 3,
    })
end

local DISCORD_INVITE = "https://discord.gg/rjrhub"
local UiThemeOptions = { "Dark", "Midnight", "Aurora", "Sakura", "Ocean", "Sunset", "Emerald", "Amethyst", "Crimson", "Gold", "Cyber", "Mint", "Graphite", "Light", "Pearl", "Arctic", "Lavender" }
local RJRBanner = nil
local Window = nil
local Rebuilding = false
local WindowClosed = false
local RebuildUI

local function ApplyUiTheme(silent)
    pcall(function()
        if _G.UiTheme then WindUI:SetTheme(_G.UiTheme) end
    end)
    if not silent then
        Notify({ Type = "good", Title = "RJR Hub", Message = T("主题已切换") .. ": " .. tostring(_G.UiTheme), Duration = 3 })
    end
end

local function SetLanguage(lang)
    Language = lang
    LangEnglish = (lang == "English")
    _G.UiLanguage = lang
    local env = getgenv and getgenv()
    if type(env) == "table" then
        env.language = lang
    end
    ScriptLoadstring = BuildScriptLoadstring()
end

local function BuildUI()
    local win = WindUI:CreateWindow({
        Title = "RJR Hub",
        Author = ".gg/rjrhub",
        Folder = "RJRHub",
        Size = UDim2.fromOffset(640, 480),
        MinSize = Vector2.new(480, 340),
        Theme = _G.UiTheme or "Dark",
        Acrylic = false,
        SideBarWidth = 180,
        Font = "ComicNeueAngular",
        ToggleKey = Enum.KeyCode[_G.CurrentKey or "G"] or Enum.KeyCode.G,
        User = { Enabled = true },
        OpenButton = {
            Title = "RJR Hub",
            CornerRadius = UDim.new(1, 0),
            StrokeThickness = 2,
            Enabled = true,
            OnlyMobile = false,
            Draggable = true,
        },
    })

    win:OnDestroy(function()
        if not Rebuilding and Window == win then
            WindowClosed = true
        end
    end)

    if _G.KeyDisabled then
        pcall(function() win:SetToggleKey(nil) end)
    end

    local AnnounceTab = win:Tab({ Title = T("公告") })
    local FruitTab = win:Tab({ Title = T("果实") })
    local WebhookTab = win:Tab({ Title = "Webhook" })
    local SettingsTab = win:Tab({ Title = T("设置") })

    local DiscordCard = AnnounceTab:Paragraph({
        Title = "RJR Hub",
        Desc = T("请加入我们的服务器") .. "\n" .. DISCORD_INVITE,
        Thumbnail = "",
        ThumbnailSize = 120,
        Buttons = {
            {
                Title = T("复制 Discord 邀请链接"),
                Callback = function()
                    local copy = setclipboard or toclipboard
                    if copy then
                        pcall(copy, DISCORD_INVITE)
                        Notify({ Type = "good", Title = "RJR Hub", Message = T("已复制 Discord 链接"), Duration = 3 })
                    else
                        Notify({ Type = "warning", Title = "RJR Hub", Message = DISCORD_INVITE, Duration = 6 })
                    end
                end,
            },
        },
    })

    do
        local thumb = DiscordCard and DiscordCard.UIElements and DiscordCard.UIElements.Thumbnail
        if thumb then
            thumb.BackgroundColor3 = Color3.fromRGB(8, 9, 12)
            thumb.BackgroundTransparency = 0
        end

        local function MountBanner()
            if thumb and thumb.Parent and RJRBanner then pcall(RJRBanner.Mount, thumb) end
        end

        if RJRBanner then
            MountBanner()
        else
            task.spawn(function()
                local ok, mod = pcall(function()
                    return loadstring(game:HttpGet("https://raw.githubusercontent.com/realkismile/RJRHub/refs/heads/main/icon"))()
                end)
                if ok and type(mod) == "table" and type(mod.Mount) == "function" then
                    RJRBanner = mod
                    MountBanner()
                end
            end)
        end
    end

    AnnounceTab:Dropdown({
        Title = T("语言 / Language"),
        Values = { "English", "中文" },
        Value = Language == "English" and "English" or "中文",
        Callback = function(value)
            value = type(value) == "table" and value[1] or value
            local chosen = (value == "English") and "English" or "Chinese"
            if chosen == Language then return end
            SetLanguage(chosen)
            MarkConfigDirty()
            SaveConfig(true)
            Notify({ Type = "good", Title = "RJR Hub", Message = T("语言已切换并保存"), Duration = 3 })
            task.delay(0.2, RebuildUI)
        end,
    })

    FruitTab:Section({ Title = T("阵营") })

    FruitTab:Dropdown({
        Title = T("选择阵营"),
        Values = { T("海贼"), T("海军") },
        Value = _G.SelectTeam == "Pirates" and T("海贼") or T("海军"),
        Callback = function(v)
            v = type(v) == "table" and v[1] or v
            _G.SelectTeam = v == T("海贼") and "Pirates" or "Marines"
            pcall(SelectTeam)
            MarkConfigDirty()
        end,
    })

    FruitTab:Section({ Title = T("果实") })

    FruitTab:Toggle({
        Title = "ESP Fruit",
        Value = _G.FruitESP,
        Callback = function(v)
            _G.FruitESP = v
            if not _G.FruitESP then
                clearAllEsp()
            end
        end
    })

    FruitTab:Toggle({
        Title = T("自动储存果实"),
        Value = _G.AutoStoreFruit,
        Callback = function(v)
            _G.AutoStoreFruit = v
        end
    })

    FruitTab:Toggle({
        Title = T("自动抽果"),
        Value = _G.AutoRollFruit,
        Callback = function(v)
            _G.AutoRollFruit = v
        end
    })

    FruitTab:Section({ Title = T("捡果") })

    FruitTab:Toggle({
        Title = T("开始捡果"),
        Value = _G.Tweenfruit,
        Callback = function(v)
            _G.Tweenfruit = v
        end
    })

    local PickupRarityOrder = { "Mythical", "Legendary", "rare", "uncommon", "common", "unknown" }
    local PickupRarityLabels = {
        Mythical = T("神话 Mythical"),
        Legendary = T("传说 Legendary"),
        rare = T("稀有 Rare"),
        uncommon = T("罕见 Uncommon"),
        common = T("普通 Common"),
        unknown = T("未知 Unknown"),
    }
    local PickupLabelToRarity = {}
    local PickupRarityValues = {}
    for _, r in ipairs(PickupRarityOrder) do
        PickupLabelToRarity[PickupRarityLabels[r]] = r
        table.insert(PickupRarityValues, PickupRarityLabels[r])
    end

    local function PickupRaritiesToLabels(list)
        local labels = {}
        for _, r in ipairs(list or {}) do
            local norm = NormalizeRarityTag(r)
            if norm and PickupRarityLabels[norm] then
                table.insert(labels, PickupRarityLabels[norm])
            end
        end
        return labels
    end

    FruitTab:Dropdown({
        Title = T("只拾取指定品质"),
        Values = PickupRarityValues,
        Value = PickupRaritiesToLabels(_G.PickupRarities),
        Multi = true,
        AllowNone = true,
        Callback = function(selected)
            local normalized = {}
            for _, label in ipairs(selected or {}) do
                local r = PickupLabelToRarity[label] or NormalizeRarityTag(label)
                if r then table.insert(normalized, r) end
            end
            _G.PickupRarities = normalized
            MarkConfigDirty()
            if #normalized == 0 then
                Notify({ Type = "warning", Title = T("提示"), Message = T("未选择任何品质，将不会拾取果实"), Duration = 4 })
            end
        end
    })

    WebhookTab:Section({ Title = T("Webhook 通知") })

    WebhookTab:Input({
        Title = "Webhook URL",
        Value = _G.WebhookUrl,
        Placeholder = "https://discord.com/api/webhooks/...",
        Callback = function(text)
            _G.WebhookUrl = text
        end
    })

    WebhookTab:Toggle({
        Title = T("拿到果实通知"),
        Value = _G.ReportFruitWebhook,
        Callback = function(state)
            _G.ReportFruitWebhook = state
            Notify({
                Type = "info",
                Title = T("Webhook 通知"),
                Message = state and T("已开启果实通知") or T("已关闭果实通知"),
                Duration = 3
            })
        end
    })

    WebhookTab:Dropdown({
        Title = T("选择稀有度"),
        Values = { "Mythical", "Legendary", "rare", "uncommon", "common" },
        Value = _G.PingRarities,
        Multi = true,
        AllowNone = true,
        Callback = function(selected)
            local normalized = {}
            for _, r in ipairs(selected or {}) do
                local norm = NormalizeRarityTag(r)
                if norm then table.insert(normalized, norm) end
            end
            _G.PingRarities = normalized
            if #normalized == 0 then
                Notify({ Type = "warning", Title = T("Webhook 通知"), Message = T("未选择稀有度，将不发送任何通知"), Duration = 5 })
            end
        end
    })

    SettingsTab:Section({ Title = T("设置") })

    SettingsTab:Toggle({
        Title = T("换服后自动执行"),
        Value = _G.AutoExecute,
        Callback = function(v)
            SaveAutoExecute(v)
            if v then
                if QueueFunction then
                    Notify({ Type = "good", Title = T("通知"), Message = T("已开启自动执行"), Duration = 3 })
                else
                    Notify({ Type = "bad", Title = T("不支持"), Message = T("未检测到队列API，跳服后无法自动执行"), Duration = 5 })
                end
            else
                Notify({ Type = "info", Title = T("通知"), Message = T("已关闭自动执行"), Duration = 3 })
            end
        end
    })

    SettingsTab:Toggle({
        Title = "Anti AFK",
        Value = _G.AntiAFK_ENABLED,
        Callback = function(v)
            _G.AntiAFK_ENABLED = v
            if _G.AntiAFK_ENABLED then
                EnableAntiAFK()
            else
                DisableAntiAFK()
            end
        end
    })

    SettingsTab:Section({ Title = T("界面") })

    SettingsTab:Dropdown({
        Title = T("界面主题"),
        Values = UiThemeOptions,
        Value = _G.UiTheme or "Dark",
        SearchBarEnabled = true,
        Callback = function(value)
            _G.UiTheme = (type(value) == "table") and value[1] or value
            ApplyUiTheme()
            MarkConfigDirty()
        end,
    })

    SettingsTab:Keybind({
        Title = T("快捷键"),
        Value = _G.CurrentKey or "G",
        Callback = function(v)
            local name = tostring(v):gsub("Enum.KeyCode.", "")
            local key = Enum.KeyCode[name]
            if not key or key == Enum.KeyCode.Unknown then return end
            _G.CurrentKey = name
            if not _G.KeyDisabled then
                win:SetToggleKey(key)
            end
        end
    })

    SettingsTab:Toggle({
        Title = T("停用快捷键"),
        Value = _G.KeyDisabled,
        Callback = function(state)
            _G.KeyDisabled = state
            if state then
                win:SetToggleKey(nil)
            else
                win:SetToggleKey(Enum.KeyCode[_G.CurrentKey or "G"] or Enum.KeyCode.G)
            end
        end
    })

    SettingsTab:Section({ Title = T("重置脚本") })

    SettingsTab:Button({
        Title = T("将所有配置恢复初始"),
        Callback = function()
            local ok = pcall(function()
                if typeof(isfolder) == "function" and typeof(makefolder) == "function" and not isfolder(ConfigFolder) then
                    makefolder(ConfigFolder)
                end
                if typeof(writefile) == "function" then
                    writefile(ConfigFile, HttpService:JSONEncode(InitialConfig))
                end
            end)
            if ok then
                Notify({ Type = "good", Title = T("配置等待重置"), Message = T("下次启动脚本后将完全生效 当前功能不受影响"), Duration = 4 })
            else
                Notify({ Type = "bad", Title = T("重置失败"), Message = T("无法保存配置文件 请确认执行器是否支持文件写入"), Duration = 4 })
            end
        end
    })

    return win
end

RebuildUI = function()
    local old = Window
    Rebuilding = true
    if old then pcall(function() old:Destroy() end) end
    Rebuilding = false
    Window = BuildUI()
    ApplyUiTheme(true)
end

Window = BuildUI()
ApplyUiTheme(true)

FindFruitEnv.AutoFindFruitShowUI = function()
    if not WindowClosed then return end
    WindowClosed = false
    Window = BuildUI()
    ApplyUiTheme(true)
end

FindFruitEnv.AutoFindFruitLoaded = true
FindFruitEnv.AutoFindFruitLoading = nil
Notify({ Title = "RJR Hub", Message = T("脚本已加载"), Duration = 3 })

task.spawn(function()
    task.wait()

    if _G.AutoExecute then
        if not QueueFunction then
            if WindUI then
                WindUI:Notify({
                    Title = T("不支持"),
                    Content = T("未检测到队列API，跳服后无法自动执行"),
                    Duration = 6
                })
            end
            return
        end
        pcall(function() writefile("Hub.file", "true") end)
    else
        pcall(function() writefile("Hub.file", "false") end)
    end
end)
