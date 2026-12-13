-- Forsaken Multi-Tool v5 (Mobile First-Slot AutoBlock + Aim + Soft Speed + Smart Bot)

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local PathfindingService = game:GetService("PathfindingService")
local Lighting = game:GetService("Lighting")
local Workspace = game:GetService("Workspace")
local VirtualInputManager = game:GetService("VirtualInputManager")

local LocalPlayer = Players.LocalPlayer

local Config = {
 EspEnabled = false,
 SmartBot = false,
 AutoBlock = false,
 AimEnabled = false,
 AutoInteract = false,
 SpeedBoost = false,
 Fullbright = false,
 SpeedStep = 0.28,
 DangerRadius = 30,
 BlockRadius = 16,
 BlockCooldown = 0.75,
 AimSmoothness = 0.22,
 InteractRadius = 12
}

local DefaultLighting = {
 Brightness = Lighting.Brightness,
 ClockTime = Lighting.ClockTime,
 FogEnd = Lighting.FogEnd,
 GlobalShadows = Lighting.GlobalShadows,
 Ambient = Lighting.Ambient
}

-- ===================== БЕЗОПАСНЫЙ КОНТЕЙНЕР UI =====================
local function getUiParent()
 local parent = nil
 pcall(function()
  if typeof(gethui) == "function" then
   parent = gethui()
  end
 end)
 if not parent then
  pcall(function()
   parent = game:GetService("CoreGui")
  end)
 end
 if not parent then
  parent = LocalPlayer:WaitForChild("PlayerGui")
 end
 return parent
end

local UiParent = getUiParent()

for _, container in ipairs({UiParent, LocalPlayer:FindFirstChild("PlayerGui")}) do
 if container then
  local old = container:FindFirstChild("ForsakenHubGui")
  if old then old:Destroy() end
 end
end

-- ===================== СВОРАЧИВАЕМОЕ UI МЕНЮ =====================
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ForsakenHubGui"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Parent = UiParent

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 252, 0, 374)
MainFrame.Position = UDim2.new(0.04, 0, 0.16, 0)
MainFrame.BackgroundColor3 = Color3.fromRGB(20, 21, 27)
MainFrame.BorderSizePixel = 0
MainFrame.Active = true
MainFrame.Draggable = true
MainFrame.ClipsDescendants = true
MainFrame.Parent = ScreenGui

Instance.new("UICorner", MainFrame).CornerRadius = UDim.new(0, 10)

local Header = Instance.new("Frame")
Header.Size = UDim2.new(1, 0, 0, 36)
Header.BackgroundColor3 = Color3.fromRGB(28, 30, 39)
Header.BorderSizePixel = 0
Header.Parent = MainFrame

Instance.new("UICorner", Header).CornerRadius = UDim.new(0, 10)

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -46, 1, 0)
Title.Position = UDim2.new(0, 10, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "FORSAKEN // HUB V5"
Title.TextColor3 = Color3.fromRGB(235, 240, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = Header

local MinimizeBtn = Instance.new("TextButton")
MinimizeBtn.Size = UDim2.new(0, 28, 0, 26)
MinimizeBtn.Position = UDim2.new(1, -34, 0, 5)
MinimizeBtn.BackgroundColor3 = Color3.fromRGB(45, 48, 62)
MinimizeBtn.Text = "-"
MinimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinimizeBtn.Font = Enum.Font.GothamBold
MinimizeBtn.TextSize = 16
MinimizeBtn.Parent = Header

Instance.new("UICorner", MinimizeBtn).CornerRadius = UDim.new(0, 6)

local ContentFrame = Instance.new("Frame")
ContentFrame.Size = UDim2.new(1, 0, 1, -36)
ContentFrame.Position = UDim2.new(0, 0, 0, 36)
ContentFrame.BackgroundTransparency = 1
ContentFrame.Parent = MainFrame

local isMinimized = false
MinimizeBtn.MouseButton1Click:Connect(function()
 isMinimized = not isMinimized
 MinimizeBtn.Text = isMinimized and "+" or "-"
 ContentFrame.Visible = not isMinimized
 MainFrame.Size = isMinimized and UDim2.new(0, 252, 0, 36) or UDim2.new(0, 252, 0, 374)
end)

local function createToggle(text, order, callback)

local btn = Instance.new("TextButton")
 btn.Size = UDim2.new(1, -16, 0, 32)
 btn.Position = UDim2.new(0, 8, 0, 6 + (order - 1) * 38)
 btn.BackgroundColor3 = Color3.fromRGB(35, 37, 47)
 btn.Text = text .. ": OFF"
 btn.TextColor3 = Color3.fromRGB(215, 220, 235)
 btn.Font = Enum.Font.GothamSemibold
 btn.TextSize = 12
 btn.Parent = ContentFrame

 Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)

 local state = false
 btn.MouseButton1Click:Connect(function()
  state = not state
  btn.Text = text .. (state and ": ON" or ": OFF")
  btn.BackgroundColor3 = state and Color3.fromRGB(42, 125, 88) or Color3.fromRGB(35, 37, 47)
  callback(state)
 end)
 return btn
end

local StatusLabel = Instance.new("TextLabel")
StatusLabel.Size = UDim2.new(1, -16, 0, 26)
StatusLabel.Position = UDim2.new(0, 8, 1, -30)
StatusLabel.BackgroundTransparency = 1
StatusLabel.Text = "Status: Ready"
StatusLabel.TextColor3 = Color3.fromRGB(150, 165, 195)
StatusLabel.Font = Enum.Font.Gotham
StatusLabel.TextSize = 11
StatusLabel.TextXAlignment = Enum.TextXAlignment.Left
StatusLabel.Parent = ContentFrame

-- ===================== ВСПОМОГАТЕЛЬНЫЕ ФУНКЦИИ =====================
local function getRoot(char)
 return char and char:FindFirstChild("HumanoidRootPart")
end

local function getHead(char)
 return char and (char:FindFirstChild("Head") or char:FindFirstChild("HumanoidRootPart"))
end

local function getHumanoid(char)
 return char and char:FindFirstChildOfClass("Humanoid")
end

local function isKillerPlayer(plr)
 if not plr or plr == LocalPlayer then return false end
 local teamName = plr.Team and string.lower(plr.Team.Name) or ""
 if string.find(teamName, "kill") or string.find(teamName, "monster") or string.find(teamName, "убийц") then
  return true
 end
 if plr.Character then
  if plr.Character:GetAttribute("IsKiller") == true then return true end
  local roleVal = plr.Character:FindFirstChild("Role") or plr:FindFirstChild("Role")
  if roleVal and string.find(string.lower(tostring(roleVal.Value)), "kill") then
   return true
  end
 end
 return false
end

local function tapKey(keyCode, holdTime)
 pcall(function()
  VirtualInputManager:SendKeyEvent(true, keyCode, false, game)
  task.delay(holdTime or 0.06, function()
   pcall(function()
    VirtualInputManager:SendKeyEvent(false, keyCode, false, game)
   end)
  end)
 end)
end

-- ===================== КЭШ ГЕНЕРАТОРОВ И ОБЪЕКТОВ =====================
local cachedGenerators = {}
local cachedPrompts = {}

local function getAnchorPosition(inst)
 if not inst or not inst.Parent then return nil end
 if inst:IsA("BasePart") then return inst.Position end
 if inst:IsA("Model") then
  if inst.PrimaryPart then return inst.PrimaryPart.Position end
  local part = inst:FindFirstChildWhichIsA("BasePart", true)
  return part and part.Position or nil
 end
 local part = inst:FindFirstChildWhichIsA("BasePart", true) or inst:FindFirstAncestorWhichIsA("BasePart")
 return part and part.Position or nil
end

local function isGeneratorComplete(genInst)
 if not genInst then return true end
 for _, attr in ipairs({"Completed", "Repaired", "Done", "IsRepaired", "Finished"}) do
  if genInst:GetAttribute(attr) == true then
   return true
  end
 end
 for _, prop in ipairs({"Progress", "RepairProgress", "Completion"}) do
  local val = genInst:GetAttribute(prop)
  if typeof(val) == "number" and val >= 100 then
   return true
  end
 end
 return false
end

task.spawn(function()
 while true do
  local gens = {}
  local prompts = {}
  pcall(function()
   for _, desc in ipairs(Workspace:GetDescendants()) do
    if desc:IsA("ProximityPrompt") then
     local part = desc.Parent:IsA("BasePart") and desc.Parent or desc:FindFirstAncestorWhichIsA("BasePart")
     local model = desc:FindFirstAncestorOfClass("Model")
     if part and (not model or not Players:GetPlayerFromCharacter(model)) then
      table.insert(prompts, {prompt = desc, part = part, model = model})
     end
    end

if desc:IsA("Model") or desc:IsA("BasePart") then
     local lname = string.lower(desc.Name)
     if (string.find(lname, "generator") or string.find(lname, "gen"))
      and not string.find(lname, "general")
      and not Players:GetPlayerFromCharacter(desc)
      and not isGeneratorComplete(desc)
      and getAnchorPosition(desc) then
      table.insert(gens, desc)
     end
    end
   end
  end)
  cachedGenerators = gens
  cachedPrompts = prompts
  task.wait(2.5)
 end
end)

-- ===================== ESP =====================
local function clearEsp()
 for _, plr in ipairs(Players:GetPlayers()) do
  if plr.Character and plr.Character:FindFirstChild("HubPlayerEsp") then
   plr.Character.HubPlayerEsp:Destroy()
  end
 end
 for _, gen in ipairs(cachedGenerators) do
  if gen and gen:FindFirstChild("HubGenEsp") then
   gen.HubGenEsp:Destroy()
  end
 end
 for _, item in ipairs(cachedPrompts) do
  if item.model and item.model:FindFirstChild("HubObjEsp") then
   item.model.HubObjEsp:Destroy()
  end
 end
end

local function updateEsp()
 for _, plr in ipairs(Players:GetPlayers()) do
  if plr ~= LocalPlayer and plr.Character then
   local hl = plr.Character:FindFirstChild("HubPlayerEsp")
   if not hl then
    hl = Instance.new("Highlight")
    hl.Name = "HubPlayerEsp"
    hl.FillTransparency = 0.65
    hl.OutlineTransparency = 0
    hl.Parent = plr.Character
   end
   if isKillerPlayer(plr) then
    hl.FillColor = Color3.fromRGB(255, 60, 60)
    hl.OutlineColor = Color3.fromRGB(255, 200, 200)
   else
    hl.FillColor = Color3.fromRGB(65, 195, 255)
    hl.OutlineColor = Color3.fromRGB(210, 245, 255)
   end
  end
 end

 for _, gen in ipairs(cachedGenerators) do
  if gen and gen.Parent and not gen:FindFirstChild("HubGenEsp") then
   local hl = Instance.new("Highlight")
   hl.Name = "HubGenEsp"
   hl.FillColor = Color3.fromRGB(80, 255, 140)
   hl.OutlineColor = Color3.fromRGB(210, 255, 225)
   hl.FillTransparency = 0.7
   hl.Parent = gen
  end
 end

 for _, item in ipairs(cachedPrompts) do
  if item.model and item.prompt.Enabled and not item.model:FindFirstChild("HubObjEsp") then
   local hl = Instance.new("Highlight")
   hl.Name = "HubObjEsp"
   hl.FillColor = Color3.fromRGB(255, 215, 70)
   hl.OutlineColor = Color3.fromRGB(255, 255, 180)
   hl.FillTransparency = 0.75
   hl.Parent = item.model
  end
 end
end

-- ===================== AIM (НАВОДКА) =====================
local function findAimTarget(myPos)
 local amKiller = isKillerPlayer(LocalPlayer)
 local bestPart, bestDist = nil, math.huge

 for _, plr in ipairs(Players:GetPlayers()) do
  if plr ~= LocalPlayer and plr.Character then
   local targetIsKiller = isKillerPlayer(plr)
   local validRole = amKiller and (not targetIsKiller) or targetIsKiller
   if validRole then
    local aimPart = getHead(plr.Character)
    local hum = getHumanoid(plr.Character)
    if aimPart and hum and hum.Health > 0 then
     local d = (aimPart.Position - myPos).Magnitude
     if d < bestDist then
      bestDist = d
      bestPart = aimPart
     end
    end
   end
  end
 end

 return bestPart, bestDist
end

local function applyAim()
 if not Config.AimEnabled then return end
 local char = LocalPlayer.Character
 local root = getRoot(char)
 local cam = Workspace.CurrentCamera
 if not (char and root and cam) then return end

 local targetPart = findAimTarget(root.Position)
 if not targetPart then return end

 local camPos = cam.CFrame.Position
 local desiredCFrame = CFrame.lookAt(camPos, targetPart.Position)
 cam.CFrame = cam.CFrame:Lerp(desiredCFrame, Config.AimSmoothness)

 local flatLook = CFrame.lookAt(root.Position, Vector3.new(targetPart.Position.X, root.Position.Y, targetPart.Position.Z))
 root.CFrame = root.CFrame:Lerp(flatLook, math.min(Config.AimSmoothness * 1.2, 1))
end

-- ===================== AUTO BLOCK (ПЕРВЫЙ СЛОТ НА МОБИЛЬНОМ UI) =====================
local lastBlockTime = 0

local function activateGuiElement(guiObj)
 pcall(function()
  if typeof(firesignal) == "function" then
   firesignal(guiObj.MouseButton1Down)
   firesignal(guiObj.MouseButton1Click)
   firesignal(guiObj.Activated)
  end
 end)
 pcall(function()
  local absPos = guiObj.AbsolutePosition
  local absSize = guiObj.AbsoluteSize
  if absSize.X > 6 and absSize.Y > 6 then
   local x = absPos.X + absSize.X * 0.5
   local y = absPos.Y + absSize.Y * 0.5
   VirtualInputManager:SendMouseButtonEvent(x, y, 0, true, game, 1)
   task.delay(0.06, function()
    pcall(function()
     VirtualInputManager:SendMouseButtonEvent(x, y, 0, false, game, 1)
    end)
   end)
  end
 end)
end

local function findFirstAbilityButton()
 local pgui = LocalPlayer:FindFirstChild("PlayerGui")
 if not pgui then return nil end

 local candidates = {}
 for _, desc in ipairs(pgui:GetDescendants()) do
  if (desc:IsA("TextButton") or desc:IsA("ImageButton")) and desc.Visible then
   if desc:IsDescendantOf(ScreenGui) then
    continue
   end
   local absSize = desc.AbsoluteSize
   local absPos = desc.AbsolutePosition
   -- Фильтруем совсем крошечные или полноэкранные элементы
   if absSize.X >= 24 and absSize.Y >= 24 and absSize.X < 300 and absSize.Y < 300 then
    local parentName = string.lower(desc.Parent and desc.Parent.Name or "")
    local selfName = string.lower(desc.Name)
    local txt = desc:IsA("TextButton") and string.lower(desc.Text or "") or ""
    local isSkillLike = string.find(parentName, "abil") or string.find(parentName, "skill")
     or string.find(parentName, "slot") or string.find(parentName, "action")
     or string.find(selfName, "abil") or string.find(selfName, "skill")
     or string.find(selfName, "slot") or string.find(selfName, "1")
     or string.find(txt, "block") or string.find(txt, "блок")
    if isSkillLike then
     table.insert(candidates, {btn = desc, x = absPos.X, y = absPos.Y})
    end
   end
  end
 end

 -- Сортируем так, чтобы первый слот (левее / выше) оказался первым
 table.sort(candidates, function(a, b)
  if math.abs(a.y - b.y) > 25 then
   return a.y < b.y
  end
  return a.x < b.x
 end)

 return candidates[1] and candidates[1].btn or nil
end

local function triggerBlockAction(threatPos)
 if os.clock() - lastBlockTime < Config.BlockCooldown then return end
 lastBlockTime = os.clock()

 local char = LocalPlayer.Character
 local root = getRoot(char)
 if root and threatPos then
  root.CFrame = CFrame.lookAt(root.Position, Vector3.new(threatPos.X, root.Position.Y, threatPos.Z))
 end

 -- 1. Жмём самый первый слот способности на экране
 local firstBtn = findFirstAbilityButton()
 if firstBtn then
  activateGuiElement(firstBtn)
 end

 -- 2. Запасной вызов клавиши первого слота / блока
 tapKey(Enum.KeyCode.One, 0.06)
 tapKey(Enum.KeyCode.F, 0.06)
end

local function isKillerAttacking(killerChar)
 local hum = getHumanoid(killerChar)
 if not hum then return false end
 local animator = hum:FindFirstChildOfClass("Animator")
 if animator then
  for _, track in ipairs(animator:GetPlayingAnimationTracks()) do
   local animName = string.lower(track.Name or "")
   if string.find(animName, "swing") or string.find(animName, "slash") or string.find(animName, "attack")
    or string.find(animName, "hit") or string.find(animName, "punch") or string.find(animName, "windup") then
    return true
   end
  end
 end
 if killerChar:GetAttribute("Attacking") == true or killerChar:GetAttribute("Swinging") == true then
  return true
 end
 return false
end

-- ===================== СПОСОБНОСТИ И ПРЕДМЕТЫ =====================
local lastAbilityTime = 0
local lastItemTime = 0

local function useAbilities()
 if os.clock() - lastAbilityTime < 2.5 then return end
 lastAbilityTime = os.clock()
 for _, key in ipairs({Enum.KeyCode.Q, Enum.KeyCode.E, Enum.KeyCode.R}) do
  tapKey(key, 0.05)
 end
end

local function useItems(urgent)
 if os.clock() - lastItemTime < (urgent and 2.0 or 5.0) then return end
 lastItemTime = os.clock()
 local char = LocalPlayer.Character
 if not char then return end
 local equippedTool = char:FindFirstChildOfClass("Tool")
 if equippedTool then
  pcall(function() equippedTool:Activate() end)
 end
end

-- ===================== ПОИСК УГРОЗ И ГЕНЕРАТОРОВ =====================
local function findNearestThreat(myPos)
 local nearestPos, nearestChar, nearestDist = nil, nil, math.huge
 for _, plr in ipairs(Players:GetPlayers()) do
  if isKillerPlayer(plr) and plr.Character then
   local root = getRoot(plr.Character)
   local hum = getHumanoid(plr.Character)
   if root and hum and hum.Health > 0 then
    local d = (root.Position - myPos).Magnitude
    if d < nearestDist then
     nearestDist = d
     nearestPos = root.Position
     nearestChar = plr.Character
    end
   end
  end
 end
 return nearestPos, nearestDist, nearestChar
end

local function findNearestGenerator(myPos)
 local bestPos, bestGen, bestDist = nil, nil, math.huge
 for _, gen in ipairs(cachedGenerators) do
  if gen and gen.Parent and not isGeneratorComplete(gen) then
   local pos = getAnchorPosition(gen)
   if pos then
    local d = (pos - myPos).Magnitude
    if d < bestDist then
     bestDist = d
     bestPos = pos
     bestGen = gen
    end
   end
  end
 end
 return bestPos, bestDist, bestGen
end

local lastRepairPulse = 0
local function repairGeneratorAction(genInst, genPos)
 local char = LocalPlayer.Character
 local root = getRoot(char)
 local hum = getHumanoid(char)
 if not (char and root and hum) then return end

 hum:MoveTo(root.Position)

 if os.clock() - lastRepairPulse < 0.7 then return end
 lastRepairPulse = os.clock()

 for _, item in ipairs(cachedPrompts) do
  if item.prompt and item.prompt.Enabled and item.part and item.part.Parent then
   if (item.part.Position - genPos).Magnitude <= 14 and (item.part.Position - root.Position).Magnitude <= Config.InteractRadius then
    pcall(function()
     if typeof(fireproximityprompt) == "function" then
      fireproximityprompt(item.prompt)
     else
      item.prompt:InputHoldBegin()
      task.delay(0.2, function()
       pcall(function() item.prompt:InputHoldEnd() end)
      end)
     end
    end)
   end
  end
 end

 if genInst then
  for _, desc in ipairs(genInst:GetDescendants()) do
   if desc:IsA("RemoteEvent") then
    local n = string.lower(desc.Name)
    if string.find(n, "repair") or string.find(n, "fix") or string.find(n, "gen") then
     pcall(function() desc:FireServer(genInst) end)
    end
   end
  end
 end
end

-- ===================== НАВИГАЦИЯ =====================
local currentTargetPos = nil
local lastPathCalc = 0
local currentWaypoints = {}
local waypointIdx = 2

local function chooseSafeEscapePoint(myPos, threatPos)
 local baseAway = (myPos - threatPos)
 if baseAway.Magnitude < 0.01 then
  baseAway = Vector3.new(1, 0, 0)
 else
  baseAway = Vector3.new(baseAway.X, 0, baseAway.Z).Unit
 end

 local rayParams = RaycastParams.new()
 rayParams.FilterType = Enum.RaycastFilterType.Exclude
 if LocalPlayer.Character then
  rayParams.FilterDescendantsInstances = {LocalPlayer.Character}
 end

 local angles = {0, 35, -35, 70, -70, 110, -110}
 local bestPoint = myPos + baseAway * 24
 local maxFreeDist = 0

 for _, deg in ipairs(angles) do
  local rad = math.rad(deg)
  local dir = Vector3.new(
   baseAway.X * math.cos(rad) - baseAway.Z * math.sin(rad),
   0,
   baseAway.X * math.sin(rad) + baseAway.Z * math.cos(rad)
  )
  local result = Workspace:Raycast(myPos + Vector3.new(0, 2, 0), dir * 35, rayParams)
  local freeDist = result and (result.Position - myPos).Magnitude or 35
  if freeDist > maxFreeDist then
   maxFreeDist = freeDist
   bestPoint = myPos + dir * math.max(freeDist - 4, 8)
  end
 end
 return bestPoint
end

local function moveSmoothlyToward(targetPos)
 local char = LocalPlayer.Character
 local root = getRoot(char)
 local hum = getHumanoid(char)
 if not (char and root and hum) or hum.Health <= 0 then return end

local needRecalc = (not currentTargetPos)
  or ((currentTargetPos - targetPos).Magnitude > 6)
  or (os.clock() - lastPathCalc > 0.75)

 if needRecalc then
  currentTargetPos = targetPos
  lastPathCalc = os.clock()
  waypointIdx = 2
  currentWaypoints = {}

  local path = PathfindingService:CreatePath({
   AgentRadius = 2.2,
   AgentHeight = 5,
   AgentCanJump = true,
   WaypointSpacing = 5
  })

  local ok = pcall(function()
   path:ComputeAsync(root.Position, targetPos)
  end)

  if ok and path.Status == Enum.PathStatus.Success then
   currentWaypoints = path:GetWaypoints()
  end
 end

 local goal = targetPos
 if #currentWaypoints >= 2 then
  local wp = currentWaypoints[waypointIdx]
  if wp then
   goal = wp.Position
   if wp.Action == Enum.PathWaypointAction.Jump then
    hum.Jump = true
   end
   if (Vector3.new(root.Position.X, 0, root.Position.Z) - Vector3.new(wp.Position.X, 0, wp.Position.Z)).Magnitude < 4.2 then
    if waypointIdx < #currentWaypoints then
     waypointIdx += 1
     wp = currentWaypoints[waypointIdx]
     goal = wp.Position
    end
   end
  end
 end

 hum:MoveTo(goal)
end

-- Anti-Stuck
task.spawn(function()
 local lastPos = nil
 while true do
  task.wait(0.95)
  if Config.SmartBot and LocalPlayer.Character then
   local root = getRoot(LocalPlayer.Character)
   local hum = getHumanoid(LocalPlayer.Character)
   if root and hum and hum.Health > 0 and hum.MoveDirection.Magnitude > 0.1 then
    if lastPos and (root.Position - lastPos).Magnitude < 1.1 then
     hum.Jump = true
     lastPathCalc = 0
     local side = root.CFrame.RightVector * (math.random(0, 1) == 0 and 9 or -9)
     hum:MoveTo(root.Position + side)
    end
    lastPos = root.Position
   else
    lastPos = root and root.Position or nil
   end
  end
 end
end)

-- Основной цикл бота и Auto Block
task.spawn(function()
 while true do
  task.wait(0.10)
  local char = LocalPlayer.Character
  local root = getRoot(char)
  local hum = getHumanoid(char)

  if not (char and root and hum) or hum.Health <= 0 then
   if Config.SmartBot then
    StatusLabel.Text = "Bot: Waiting spawn"
   end
   continue
  end

  local myPos = root.Position
  local threatPos, threatDist, threatChar = findNearestThreat(myPos)

  -- Auto Block по первому слоту при угрозе в радиусе
  if Config.AutoBlock and threatPos and threatDist <= Config.BlockRadius then
   if isKillerAttacking(threatChar) or threatDist <= 9.5 then
    triggerBlockAction(threatPos)
    StatusLabel.Text = string.format("AutoBlock Slot1 (%.1fm)", threatDist)
   end
  end

  if not Config.SmartBot then
   if not Config.AutoBlock then
    StatusLabel.Text = "Status: Ready"
   end
   continue
  end

  if threatPos and threatDist <= Config.DangerRadius then
   StatusLabel.Text = string.format("Bot: Evade (%.0fm)", threatDist)
   useAbilities()
   useItems(true)
   local escapePos = chooseSafeEscapePoint(myPos, threatPos)
   moveSmoothlyToward(escapePos)
   continue
  end

  local genPos, genDist, genInst = findNearestGenerator(myPos)
  if genPos then
   if genDist > 6.5 then
    StatusLabel.Text = string.format("Bot: To Gen (%.0fm)", genDist)
    moveSmoothlyToward(genPos)
   else
    StatusLabel.Text = "Bot: Repairing Gen"
    repairGeneratorAction(genInst, genPos)
   end
   continue
  end

  StatusLabel.Text = "Bot: Roaming"
  useItems(false)
  if not currentTargetPos or (myPos - currentTargetPos).Magnitude < 6 then
   local roam = myPos + Vector3.new(math.random(-28, 28), 0, math.random(-28, 28))
   moveSmoothlyToward(roam)
  else
   moveSmoothlyToward(currentTargetPos)
  end
 end
end)

-- Auto Interact
task.spawn(function()
 while true do
  task.wait(0.35)
  if Config.AutoInteract and LocalPlayer.Character then
   local root = getRoot(LocalPlayer.Character)
   if root then
    for _, item in ipairs(cachedPrompts) do

if item.prompt and item.prompt.Enabled and item.part and item.part.Parent then
      if (item.part.Position - root.Position).Magnitude <= Config.InteractRadius then
       pcall(function()
        if typeof(fireproximityprompt) == "function" then
         fireproximityprompt(item.prompt)
        else
         item.prompt:InputHoldBegin()
         task.delay(0.06, function()
          pcall(function() item.prompt:InputHoldEnd() end)
         end)
        end
       end)
      end
     end
    end
   end
  end
 end
end)

-- Мягкий Speed Boost + Aim + ESP + Fullbright
RunService.Heartbeat:Connect(function()
 pcall(function()
  if Config.SpeedBoost and LocalPlayer.Character then
   local root = getRoot(LocalPlayer.Character)
   local hum = getHumanoid(LocalPlayer.Character)
   if root and hum and hum.Health > 0 and hum.MoveDirection.Magnitude > 0.1 then
    local dir = Vector3.new(hum.MoveDirection.X, 0, hum.MoveDirection.Z)
    if dir.Magnitude > 0.01 then
     local rayParams = RaycastParams.new()
     rayParams.FilterType = Enum.RaycastFilterType.Exclude
     rayParams.FilterDescendantsInstances = {LocalPlayer.Character}
     local hit = Workspace:Raycast(root.Position + Vector3.new(0, 1, 0), dir.Unit * 2.2, rayParams)
     if not hit then
      root.CFrame = root.CFrame + dir.Unit * Config.SpeedStep
     end
    end
   end
  end

  if Config.AimEnabled then
   applyAim()
  end

  if Config.EspEnabled then
   updateEsp()
  end

  if Config.Fullbright then
   Lighting.Brightness = 2
   Lighting.ClockTime = 14
   Lighting.FogEnd = 100000
   Lighting.GlobalShadows = false
   Lighting.Ambient = Color3.fromRGB(160, 160, 160)
  end
 end)
end)

-- ===================== КНОПКИ МЕНЮ =====================
createToggle("ESP (Plr/Gen/Obj)", 1, function(state)
 Config.EspEnabled = state
 if not state then clearEsp() end
end)

createToggle("Smart Bot", 2, function(state)
 Config.SmartBot = state
 currentTargetPos = nil
end)

createToggle("Auto Block (Slot 1)", 3, function(state)
 Config.AutoBlock = state
end)

createToggle("Aim Assist", 4, function(state)
 Config.AimEnabled = state
end)

createToggle("Auto Interact", 5, function(state)
 Config.AutoInteract = state
end)

createToggle("Soft Speed Boost", 6, function(state)
 Config.SpeedBoost = state
end)

createToggle("Fullbright", 7, function(state)
 Config.Fullbright = state
 if not state then
  for k, v in pairs(DefaultLighting) do
   Lighting[k] = v
  end
 end
end)
