local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local UIS = game:GetService("UserInputService")

local Player = Players.LocalPlayer

pcall(function()
    CoreGui.GuiLoggerLite:Destroy()
end)

--================ GUI ================
local gui = Instance.new("ScreenGui")
gui.Name = "GuiLoggerLite"
gui.ResetOnSpawn = false
gui.Parent = CoreGui

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0,330,0,220)
frame.Position = UDim2.new(0.5,-165,0.55,-110)
frame.BackgroundColor3 = Color3.fromRGB(20,20,20)
frame.BorderSizePixel = 0
frame.Parent = gui

Instance.new("UICorner",frame).CornerRadius = UDim.new(0,10)

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(140,70,255)
stroke.Thickness = 2
stroke.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1,0,0,28)
title.BackgroundTransparency = 1
title.Font = Enum.Font.GothamBold
title.TextSize = 15
title.Text = "GUI Logger Lite"
title.TextColor3 = Color3.new(1,1,1)
title.Parent = frame

local clear = Instance.new("TextButton")
clear.Size = UDim2.new(0,60,0,22)
clear.Position = UDim2.new(1,-65,0,3)
clear.Text = "Clear"
clear.Font = Enum.Font.GothamBold
clear.TextSize = 12
clear.Parent = frame

local scroll = Instance.new("ScrollingFrame")
scroll.Position = UDim2.new(0,5,0,30)
scroll.Size = UDim2.new(1,-10,1,-35)
scroll.BackgroundColor3 = Color3.fromRGB(15,15,15)
scroll.BorderSizePixel = 0
scroll.ScrollBarThickness = 5
scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y
scroll.CanvasSize = UDim2.new()
scroll.Parent = frame

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0,2)
layout.Parent = scroll

clear.MouseButton1Click:Connect(function()
    for _,v in ipairs(scroll:GetChildren()) do
        if v:IsA("TextLabel") then
            v:Destroy()
        end
    end
end)

--=============== Drag ===============
local dragging,startPos,startInput

title.InputBegan:Connect(function(input)
    if input.UserInputType==Enum.UserInputType.Touch
    or input.UserInputType==Enum.UserInputType.MouseButton1 then
        dragging=true
        startInput=input.Position
        startPos=frame.Position
        input.Changed:Connect(function()
            if input.UserInputState==Enum.UserInputState.End then
                dragging=false
            end
        end)
    end
end)

UIS.InputChanged:Connect(function(input)
    if dragging then
        local delta=input.Position-startInput
        frame.Position=UDim2.new(
            startPos.X.Scale,
            startPos.X.Offset+delta.X,
            startPos.Y.Scale,
            startPos.Y.Offset+delta.Y
        )
    end
end)

--=============== Logger ===============
local function color(kind)
    if kind=="BUTTON" then
        return Color3.fromRGB(255,80,80)
    elseif kind=="TEXT" then
        return Color3.fromRGB(0,255,120)
    elseif kind=="VISIBLE" then
        return Color3.fromRGB(0,170,255)
    elseif kind=="ENABLED" then
        return Color3.fromRGB(255,170,0)
    end
    return Color3.new(1,1,1)
end

local function add(kind,path,value)
    local t=Instance.new("TextLabel")
    t.BackgroundTransparency=1
    t.Size=UDim2.new(1,-5,0,0)
    t.AutomaticSize=Enum.AutomaticSize.Y
    t.Font=Enum.Font.Code
    t.TextSize=11
    t.TextWrapped=true
    t.TextXAlignment=Enum.TextXAlignment.Left
    t.RichText=true
    t.TextColor3=color(kind)

    local tm=os.date("%H:%M:%S")

    t.Text=string.format(
        "<font color='#ff5555'>[%s]</font> <font color='#00ff88'>%s</font>\n%s\n%s",
        tm,
        kind,
        path,
        tostring(value)
    )

    t.Parent=scroll

    while #scroll:GetChildren()>120 do
        for _,v in ipairs(scroll:GetChildren()) do
            if v:IsA("TextLabel") then
                v:Destroy()
                break
            end
        end
    end
end

local watched={}

local keywords={
    "Buy",
    "Open",
    "Chest",
    "Box",
    "Popup",
    "Shop",
    "Currency",
    "Price",
    "Processing",
    "Inventory"
}

local function allow(path)
    for _,k in ipairs(keywords) do
        if string.find(path,k) then
            return true
        end
    end
    return false
end

local function watch(obj)
    if watched[obj] then return end
    watched[obj]=true

    local path=obj:GetFullName()

    if not allow(path) then
        return
    end

    if obj:IsA("TextLabel") or obj:IsA("TextButton") then
        obj:GetPropertyChangedSignal("Text"):Connect(function()
            add("TEXT",path,obj.Text)
        end)
    end

    if obj:IsA("GuiObject") then
        obj:GetPropertyChangedSignal("Visible"):Connect(function()
            add("VISIBLE",path,obj.Visible)
        end)
    end

    if obj:IsA("ScreenGui") then
        obj:GetPropertyChangedSignal("Enabled"):Connect(function()
            add("ENABLED",path,obj.Enabled)
        end)
    end

    if obj:IsA("TextButton") or obj:IsA("ImageButton") then
        obj.MouseButton1Click:Connect(function()
            add("BUTTON",path,"Clicked")
        end)
    end
end

for _,v in ipairs(Player.PlayerGui:GetDescendants()) do
    watch(v)
end

Player.PlayerGui.DescendantAdded:Connect(watch)
