local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- --- UI WINDOW SETUP ---
local Window = Rayfield:CreateWindow({
    Name = "Gabrieltod112's aimbot | v1",
    LoadingTitle = "Loading interface...",
    LoadingSubtitle = "by gabrieltod112",
    ConfigurationSaving = {
        Enabled = false
    },
    Discord = {
        Enabled = false
    },
    Theme = "Default" -- Adjust themes via library-supported configurations if custom styles are loaded
})

-- --- INITIAL NOTIFICATION ---
Rayfield:Notify({
    Title = "Script Loaded",
    Content = "this script was made by gabrieltod112",
    Duration = 3,
    Image = 4483362458,
    Actions = {}
})
 
local Players = game:GetService("Players"); local RunService = game:GetService("RunService")
local Camera = workspace.CurrentCamera; local LP = Players.LocalPlayer
 
-- --- CONFIG ---
_G.Aimbot = false; _G.TeamCheck = false; _G.VisCheck = false; _G.Smoothness = 0.1
_G.FOV = 100; _G.FOVColor = Color3.fromRGB(0, 255, 0)
_G.ESP = false; _G.ESPColor = Color3.fromRGB(255, 255, 255)
_G.BoxSize = 25; _G.TextSize = 13; _G.HitboxSize = 2; _G.HitboxColor = Color3.fromRGB(255, 0, 0)
_G.AntiFling = false; _G.TargetFling = ""
 
-- --- DRAWINGS ---
local FOVring = Drawing.new("Circle")
FOVring.Visible = true; FOVring.Thickness = 1.5; FOVring.Filled = false; FOVring.Radius = _G.FOV; FOVring.Color = _G.FOVColor
FOVring.Position = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
 
local espObjects = {}
local function createESP()
    local box = Drawing.new("Square"); box.Filled = false; box.Thickness = 1
    local name = Drawing.new("Text"); name.Center = true; name.Outline = true
    return {box = box, name = name}
end
 
Players.PlayerRemoving:Connect(function(p) if espObjects[p] then espObjects[p].box:Remove(); espObjects[p].name:Remove(); espObjects[p] = nil end end)
 
-- --- UI TABS ---
local CombatTab = Window:CreateTab("Combat", 4483362458)
CombatTab:CreateToggle({Name = "Aimbot", Callback = function(v) _G.Aimbot = v end})
CombatTab:CreateToggle({Name = "Team Check", Callback = function(v) _G.TeamCheck = v end})
CombatTab:CreateToggle({Name = "Visibility Check", Callback = function(v) _G.VisCheck = v end})
CombatTab:CreateSlider({Name = "FOV Size", Range = {1, 360}, Increment = 1, CurrentValue = 100, Callback = function(v) _G.FOV = v; FOVring.Radius = v end})
CombatTab:CreateSlider({Name = "Smoothing", Range = {0.01, 0.5}, Increment = 0.01, CurrentValue = 0.1, Callback = function(v) _G.Smoothness = v end})
CombatTab:CreateColorPicker({Name = "FOV Color", Color = _G.FOVColor, Callback = function(v) _G.FOVColor = v; FOVring.Color = v end})
 
local VisualTab = Window:CreateTab("Visuals", 4483362458)
VisualTab:CreateToggle({Name = "ESP Box & Name", Callback = function(v) _G.ESP = v end})
VisualTab:CreateColorPicker({Name = "ESP Color", Color = _G.ESPColor, Callback = function(v) _G.ESPColor = v end})
VisualTab:CreateSlider({Name = "Box Size", Range = {10, 100}, Increment = 5, CurrentValue = 25, Callback = function(v) _G.BoxSize = v end})
VisualTab:CreateSlider({Name = "Text Size", Range = {8, 25}, Increment = 1, CurrentValue = 13, Callback = function(v) _G.TextSize = v end})
VisualTab:CreateSlider({Name = "Hitbox Size", Range = {1, 20}, Increment = 1, CurrentValue = 2, Callback = function(v) _G.HitboxSize = v end})
VisualTab:CreateColorPicker({Name = "Hitbox Color", Color = _G.HitboxColor, Callback = function(v) _G.HitboxColor = v end})
 
local MiscTab = Window:CreateTab("Misc", 4483362458)
MiscTab:CreateToggle({Name = "Anti-Fling", Callback = function(v) _G.AntiFling = v end})
MiscTab:CreateInput({Name = "Fling Target", PlaceholderText = "Username", Callback = function(v) _G.TargetFling = v end})
MiscTab:CreateButton({Name = "Fling Target", Callback = function()
    local target = Players:FindFirstChild(_G.TargetFling)
    if target and target.Character and target.Character:FindFirstChild("HumanoidRootPart") then
        for i = 1, 60 do LP.Character.HumanoidRootPart.CFrame = target.Character.HumanoidRootPart.CFrame; task.wait() end
    end
end})
 
-- --- MAIN LOOP ---
RunService.RenderStepped:Connect(function()
    FOVring.Position = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
    local closest, shortestDist = nil, _G.FOV
    if _G.AntiFling and LP.Character and LP.Character:FindFirstChild("HumanoidRootPart") then LP.Character.HumanoidRootPart.Velocity = Vector3.new(0, 0, 0) end
 
    for _, p in pairs(Players:GetPlayers()) do
        if p ~= LP and p.Character and p.Character:FindFirstChild("Head") then
            local hrp = p.Character:FindFirstChild("HumanoidRootPart")
            if hrp then hrp.Size = Vector3.new(_G.HitboxSize, _G.HitboxSize, _G.HitboxSize); hrp.Transparency = 0.4; hrp.Color = _G.HitboxColor end
 
            local pos, on = Camera:WorldToViewportPoint(p.Character.Head.Position)
            if not espObjects[p] then espObjects[p] = createESP() end
 
            if on and _G.ESP then
                espObjects[p].box.Visible = true; espObjects[p].box.Size = Vector2.new(_G.BoxSize, _G.BoxSize * 2); espObjects[p].box.Position = Vector2.new(pos.X - (_G.BoxSize/2), pos.Y - _G.BoxSize); espObjects[p].box.Color = _G.ESPColor
                espObjects[p].name.Visible = true; espObjects[p].name.Position = Vector2.new(pos.X, pos.Y - (_G.BoxSize + 20)); espObjects[p].name.Text = p.Name; espObjects[p].name.Size = _G.TextSize; espObjects[p].name.Color = _G.ESPColor
            else espObjects[p].box.Visible = false; espObjects[p].name.Visible = false end
 
            if _G.Aimbot and on then
                if _G.TeamCheck and p.Team == LP.Team then continue end
                if _G.VisCheck then
                    local ray = Ray.new(Camera.CFrame.Position, (p.Character.Head.Position - Camera.CFrame.Position).Unit * 500)
                    local hit = workspace:FindPartOnRayWithIgnoreList(ray, {LP.Character, Camera})
                    if not (hit and hit:IsDescendantOf(p.Character)) then continue end
                end
                local dist = (Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2) - Vector2.new(pos.X, pos.Y)).Magnitude
                if dist < shortestDist then closest = p.Character.Head; shortestDist = dist end
            end
        elseif espObjects[p] then espObjects[p].box.Visible = false; espObjects[p].name.Visible = false end
    end
    if closest then Camera.CFrame = Camera.CFrame:Lerp(CFrame.new(Camera.CFrame.Position, closest.Position), _G.Smoothness) end
end)
