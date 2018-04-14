local h = Instance.new("Hint")
h.Parent = Workspace
h.Text = "Tip: press t for opening/closing gui quickly, made by bae, Ricochet."
wait(4)
h:Remove()
 
-- Objects
local JailThatGUI = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
 
-- Properties
 
JailThatGUI.Name = "JailThatGUI"
JailThatGUI.Parent = game.CoreGui
 
MainFrame.Name = "MainFrame"
MainFrame.Parent = JailThatGUI
MainFrame.Active = true
MainFrame.BackgroundColor3 = Color3.new(0, 0, 0)
MainFrame.BorderColor3 = Color3.new(0, 0, 0)
MainFrame.Draggable = true
MainFrame.Position = UDim2.new(0, 380, 0, 120)
MainFrame.Size = UDim2.new(0, 465, 0, 410)
MainFrame.BackgroundTransparency = 0.7
MainFrame.Visible = true
 
local AutoArrest = Instance.new('TextButton', Body)
AutoArrest.Name = 'AutoArrest'
AutoArrest.Parent = MainFrame
AutoArrest.Active = true
AutoArrest.BackgroundColor3 = Color3.new(255/0/0)
AutoArrest.BackgroundTransparency = 0
AutoArrest.BorderSizePixel = 5
AutoArrest.Position = UDim2.new(0,39,0,47)
AutoArrest.Size = UDim2.new(0,120,0,20)
AutoArrest.Font = 'ArialBold'
AutoArrest.FontSize = 'Size24'
AutoArrest.Text = 'AutoArrest'
AutoArrest.TextColor3 = Color3.new(255,255,255)
AutoArrest.TextWrapped = true
AutoArrest.BorderColor3 = Color3.new(0/0/0/0)
AutoArrest.TextStrokeTransparency = 1
AutoArrest.MouseButton1Click:connect(function()
while wait() do
while wait(0.1) do
localRootPart = game.Players.LocalPlayer.Character.HumanoidRootPart
event = game.ReplicatedStorage.Resource.Event
 
function getCFrameBehindPart(part)
   local partRotation = part.CFrame:toAxisAngle()
   local bottomOfPart = part.CFrame.p-Vector3.new(0,part.Size.Y/2,0)
   local behindPart = CFrame.new(bottomOfPart-part.CFrame.lookVector*1.2)+Vector3.new(0,1,0)
   return behindPart*CFrame.Angles(partRotation.X,partRotation.Y,partRotation.Z)
end
 
for _,plr in pairs(game.Teams.Criminal:GetPlayers()) do
   local char = plr.Character
   if char ~= nil and char:FindFirstChild("HumanoidRootPart") ~= nil then
       local rootPart = char.HumanoidRootPart
       repeat
           event:FireServer("VehicleExit")
           localRootPart.CFrame = getCFrameBehindPart(rootPart)
           wait()
           for _,veh in pairs(game.Workspace.Vehicles:GetChildren()) do
               event:FireServer("AttemptVehicleEject",veh)
           end
           event:FireServer("AttemptArrest", plr.Name)
       until plr.Team.Name ~= "Criminal" or rootPart == nil
   end
end
end
end
end)
 
local BankVault = Instance.new('TextButton', Body)
BankVault.Name = 'BankVault'
BankVault.Parent = MainFrame
BankVault.Active = true
BankVault.BackgroundColor3 = Color3.new(255/0/0)
BankVault.BackgroundTransparency = 0
BankVault.BorderSizePixel = 5
BankVault.Position = UDim2.new(0,39,0,80)
BankVault.Size = UDim2.new(0,120,0,20)
BankVault.Font = 'ArialBold'
BankVault.FontSize = 'Size24'
BankVault.Text = 'BankVault'
BankVault.TextColor3 = Color3.new(255,255,255)
BankVault.TextWrapped = true
BankVault.BorderColor3 = Color3.new(0/0/0/0)
BankVault.TextStrokeTransparency = 1
BankVault.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(33.3059082,-1.67172456,803.200806) + Vector3.new(1,0,0)
end)
 
local CriminalBase = Instance.new('TextButton', Body)
CriminalBase.Name = 'CriminalBase'
CriminalBase.Parent = MainFrame
CriminalBase.Active = true
CriminalBase.BackgroundColor3 = Color3.new(255/0/0)
CriminalBase.BackgroundTransparency = 0
CriminalBase.BorderSizePixel = 5
CriminalBase.Position = UDim2.new(0,39,0,113)
CriminalBase.Size = UDim2.new(0,120,0,20)
CriminalBase.Font = 'ArialBold'
CriminalBase.FontSize = 'Size24'
CriminalBase.Text = 'CrimBase'
CriminalBase.TextColor3 = Color3.new(255,255,255)
CriminalBase.TextWrapped = true
CriminalBase.BorderColor3 = Color3.new(0/0/0/0)
CriminalBase.TextStrokeTransparency = 1
CriminalBase.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-222.339157, 17.9125443, 1575.82336) + Vector3.new(1,0,0)
end)
 
local Batcave = Instance.new('TextButton', Body)
Batcave.Name = 'Batcave'
Batcave.Parent = MainFrame
Batcave.Active = true
Batcave.BackgroundColor3 = Color3.new(255/0/0)
Batcave.BackgroundTransparency = 0
Batcave.BorderSizePixel = 5
Batcave.Position = UDim2.new(0,39,0,146)
Batcave.Size = UDim2.new(0,120,0,20)
Batcave.Font = 'ArialBold'
Batcave.FontSize = 'Size24'
Batcave.Text = 'Batcave'
Batcave.TextColor3 = Color3.new(255,255,255)
Batcave.TextWrapped = true
Batcave.BorderColor3 = Color3.new(0/0/0/0)
Batcave.TextStrokeTransparency = 1
Batcave.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(1818, 49, -1657.4) + Vector3.new(1,0,0)
end)
 
local Garage = Instance.new('TextButton', Body)
Garage.Name = 'Garage'
Garage.Parent = MainFrame
Garage.Active = true
Garage.BackgroundColor3 = Color3.new(255/0/0)
Garage.BackgroundTransparency = 0
Garage.BorderSizePixel = 5
Garage.Position = UDim2.new(0,39,0,179)
Garage.Size = UDim2.new(0,120,0,20)
Garage.Font = 'ArialBold'
Garage.FontSize = 'Size24'
Garage.Text = 'Garage'
Garage.TextColor3 = Color3.new(255,255,255)
Garage.TextWrapped = true
Garage.BorderColor3 = Color3.new(0/0/0/0)
Garage.TextStrokeTransparency = 1
Garage.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-342.130798, 19.3135223, 1182.73669) + Vector3.new(1,0,0)
end)
 
local PoliceCars = Instance.new('TextButton', Body)
PoliceCars.Name = 'PoliceCars'
PoliceCars.Parent = MainFrame
PoliceCars.Active = true
PoliceCars.BackgroundColor3 = Color3.new(255/0/0)
PoliceCars.BackgroundTransparency = 0
PoliceCars.BorderSizePixel = 5
PoliceCars.Position = UDim2.new(0,39,0,212)
PoliceCars.Size = UDim2.new(0,120,0,20)
PoliceCars.Font = 'ArialBold'
PoliceCars.FontSize = 'Size24'
PoliceCars.Text = 'PoliceCars'
PoliceCars.TextColor3 = Color3.new(255,255,255)
PoliceCars.TextWrapped = true
PoliceCars.BorderColor3 = Color3.new(0/0/0/0)
PoliceCars.TextStrokeTransparency = 1
PoliceCars.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-1100.4469, 17.7500038, -1493.18286) + Vector3.new(1,0,0)
end)
 
local PoliceBase = Instance.new('TextButton', Body)
PoliceBase.Name = 'PoliceBase'
PoliceBase.Parent = MainFrame
PoliceBase.Active = true
PoliceBase.BackgroundColor3 = Color3.new(255/0/0)
PoliceBase.BackgroundTransparency = 0
PoliceBase.BorderSizePixel = 5
PoliceBase.Position = UDim2.new(0,39,0,245)
PoliceBase.Size = UDim2.new(0,120,0,20)
PoliceBase.Font = 'ArialBold'
PoliceBase.FontSize = 'Size24'
PoliceBase.Text = 'PoliceBase'
PoliceBase.TextColor3 = Color3.new(255,255,255)
PoliceBase.TextWrapped = true
PoliceBase.BorderColor3 = Color3.new(0/0/0/0)
PoliceBase.TextStrokeTransparency = 1
PoliceBase.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-1130.11426, 17.950058, -1593.09766) + Vector3.new(1,0,0)
end)
 
local Helicopter1 = Instance.new('TextButton', Body)
Helicopter1.Name = 'Helicopter1'
Helicopter1.Parent = MainFrame
Helicopter1.Active = true
Helicopter1.BackgroundColor3 = Color3.new(255/0/0)
Helicopter1.BackgroundTransparency = 0
Helicopter1.BorderSizePixel = 5
Helicopter1.Position = UDim2.new(0,39,0,278)
Helicopter1.Size = UDim2.new(0,120,0,20)
Helicopter1.Font = 'ArialBold'
Helicopter1.FontSize = 'Size24'
Helicopter1.Text = 'Helicopter1'
Helicopter1.TextColor3 = Color3.new(255,255,255)
Helicopter1.TextWrapped = true
Helicopter1.BorderColor3 = Color3.new(0/0/0/0)
Helicopter1.TextStrokeTransparency = 1
Helicopter1.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-1176.4231, 59.7911148, -1572.6908) + Vector3.new(1,0,0)
end)
 
local Helicopter2 = Instance.new('TextButton', Body)
Helicopter2.Name = 'Helicopter2'
Helicopter2.Parent = MainFrame
Helicopter2.Active = true
Helicopter2.BackgroundColor3 = Color3.new(255/0/0)
Helicopter2.BackgroundTransparency = 0
Helicopter2.BorderSizePixel = 5
Helicopter2.Position = UDim2.new(0,39,0,311)
Helicopter2.Size = UDim2.new(0,120,0,20)
Helicopter2.Font = 'ArialBold'
Helicopter2.FontSize = 'Size24'
Helicopter2.Text = 'Helicopter2'
Helicopter2.TextColor3 = Color3.new(255,255,255)
Helicopter2.TextWrapped = true
Helicopter2.BorderColor3 = Color3.new(0/0/0/0)
Helicopter2.TextStrokeTransparency = 1
Helicopter2.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(725.516174, 68.436058, 1143.79065) + Vector3.new(1,0,0)
end)
 
local Bank = Instance.new('TextButton', Body)
Bank.Name = 'Bank'
Bank.Parent = MainFrame
Bank.Active = true
Bank.BackgroundColor3 = Color3.new(255/0/0)
Bank.BackgroundTransparency = 0
Bank.BorderSizePixel = 5
Bank.Position = UDim2.new(0,39,0,344)
Bank.Size = UDim2.new(0,120,0,20)
Bank.Font = 'ArialBold'
Bank.FontSize = 'Size24'
Bank.Text = 'Bank'
Bank.TextColor3 = Color3.new(255,255,255)
Bank.TextWrapped = true
Bank.BorderColor3 = Color3.new(0/0/0/0)
Bank.TextStrokeTransparency = 1
Bank.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(9.92591476, 17.8639755, 786.788147) + Vector3.new(1,0,0)
end)
 
local JewleryTop = Instance.new('TextButton', Body)
JewleryTop.Name = 'JewleryTop'
JewleryTop.Parent = MainFrame
JewleryTop.Active = true
JewleryTop.BackgroundColor3 = Color3.new(255/0/0)
JewleryTop.BackgroundTransparency = 0
JewleryTop.BorderSizePixel = 5
JewleryTop.Position = UDim2.new(0,39,0,377)
JewleryTop.Size = UDim2.new(0,120,0,20)
JewleryTop.Font = 'ArialBold'
JewleryTop.FontSize = 'Size24'
JewleryTop.Text = 'JewleryTop'
JewleryTop.TextColor3 = Color3.new(255,255,255)
JewleryTop.TextWrapped = true
JewleryTop.BorderColor3 = Color3.new(0/0/0/0)
JewleryTop.TextStrokeTransparency = 1
JewleryTop.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(101.211128, 98.6576996, 1310.54175) + Vector3.new(1,0,0)
end)
 
local Buggy = Instance.new('TextButton', Body)
Buggy.Name = 'Buggy'
Buggy.Parent = MainFrame
Buggy.Active = true
Buggy.BackgroundColor3 = Color3.new(255/0/0)
Buggy.BackgroundTransparency = 0
Buggy.BorderSizePixel = 5
Buggy.Position = UDim2.new(0,177,0,47)
Buggy.Size = UDim2.new(0,120,0,20)
Buggy.Font = 'ArialBold'
Buggy.FontSize = 'Size24'
Buggy.Text = 'Buggy'
Buggy.TextColor3 = Color3.new(255,255,255)
Buggy.TextWrapped = true
Buggy.BorderColor3 = Color3.new(0/0/0/0)
Buggy.TextStrokeTransparency = 1
Buggy.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(571.526733, 16.66436, -470.50943) + Vector3.new(1,0,0)
end)
 
local Porsche = Instance.new('TextButton', Body)
Porsche.Name = 'Porsche'
Porsche.Parent = MainFrame
Porsche.Active = true
Porsche.BackgroundColor3 = Color3.new(255/0/0)
Porsche.BackgroundTransparency = 0
Porsche.BorderSizePixel = 5
Porsche.Position = UDim2.new(0,177,0,80)
Porsche.Size = UDim2.new(0,120,0,20)
Porsche.Font = 'ArialBold'
Porsche.FontSize = 'Size24'
Porsche.Text = 'Porsche'
Porsche.TextColor3 = Color3.new(255,255,255)
Porsche.TextWrapped = true
Porsche.BorderColor3 = Color3.new(0/0/0/0)
Porsche.TextStrokeTransparency = 1
Porsche.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(1112.11475, 101.16069, 1290.57654) + Vector3.new(1,0,0)
end)
 
local DirtBike = Instance.new('TextButton', Body)
DirtBike.Name = 'DirtBike'
DirtBike.Parent = MainFrame
DirtBike.Active = true
DirtBike.BackgroundColor3 = Color3.new(255/0/0)
DirtBike.BackgroundTransparency = 0
DirtBike.BorderSizePixel = 5
DirtBike.Position = UDim2.new(0,177,0,113)
DirtBike.Size = UDim2.new(0,120,0,20)
DirtBike.Font = 'ArialBold'
DirtBike.FontSize = 'Size24'
DirtBike.Text = 'DirtBike'
DirtBike.TextColor3 = Color3.new(255,255,255)
DirtBike.TextWrapped = true
DirtBike.BorderColor3 = Color3.new(0/0/0/0)
DirtBike.TextStrokeTransparency = 1
DirtBike.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(1313.71118, 17.3656254, 370.085327) + Vector3.new(1,0,0)
end)
 
local SwatCar = Instance.new('TextButton', Body)
SwatCar.Name = 'SwatCar'
SwatCar.Parent = MainFrame
SwatCar.Active = true
SwatCar.BackgroundColor3 = Color3.new(255/0/0)
SwatCar.BackgroundTransparency = 0
SwatCar.BorderSizePixel = 5
SwatCar.Position = UDim2.new(0,177,0,146)
SwatCar.Size = UDim2.new(0,120,0,20)
SwatCar.Font = 'ArialBold'
SwatCar.FontSize = 'Size24'
SwatCar.Text = 'SwatCar'
SwatCar.TextColor3 = Color3.new(255,255,255)
SwatCar.TextWrapped = true
SwatCar.BorderColor3 = Color3.new(0/0/0/0)
SwatCar.TextStrokeTransparency = 1
SwatCar.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-1355.2417, 18, -1531.86047) + Vector3.new(1,0,0)
end)
 
local Lambo = Instance.new('TextButton', Body)
Lambo.Name = 'Lambo'
Lambo.Parent = MainFrame
Lambo.Active = true
Lambo.BackgroundColor3 = Color3.new(255/0/0)
Lambo.BackgroundTransparency = 0
Lambo.BorderSizePixel = 5
Lambo.Position = UDim2.new(0,177,0,179)
Lambo.Size = UDim2.new(0,120,0,20)
Lambo.Font = 'ArialBold'
Lambo.FontSize = 'Size24'
Lambo.Text = 'Lambo'
Lambo.TextColor3 = Color3.new(255,255,255)
Lambo.TextWrapped = true
Lambo.BorderColor3 = Color3.new(0/0/0/0)
Lambo.TextStrokeTransparency = 1
Lambo.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(144.794067, 17.6189003, 768.572693) + Vector3.new(1,0,0)
end)
 
local Buggatti = Instance.new('TextButton', Body)
Buggatti.Name = 'Buggatti'
Buggatti.Parent = MainFrame
Buggatti.Active = true
Buggatti.BackgroundColor3 = Color3.new(255/0/0)
Buggatti.BackgroundTransparency = 0
Buggatti.BorderSizePixel = 5
Buggatti.Position = UDim2.new(0,177,0,212)
Buggatti.Size = UDim2.new(0,120,0,20)
Buggatti.Font = 'ArialBold'
Buggatti.FontSize = 'Size24'
Buggatti.Text = 'Bugatti'
Buggatti.TextColor3 = Color3.new(255,255,255)
Buggatti.TextWrapped = true
Buggatti.BorderColor3 = Color3.new(0/0/0/0)
Buggatti.TextStrokeTransparency = 1
Buggatti.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(245.938766, 17.6064777, 1372.15076) + Vector3.new(1,0,0)
end)
 
local MiniCooper = Instance.new('TextButton', Body)
MiniCooper.Name = 'MiniCooper'
MiniCooper.Parent = MainFrame
MiniCooper.Active = true
MiniCooper.BackgroundColor3 = Color3.new(255/0/0)
MiniCooper.BackgroundTransparency = 0
MiniCooper.BorderSizePixel = 5
MiniCooper.Position = UDim2.new(0,177,0,245)
MiniCooper.Size = UDim2.new(0,120,0,20)
MiniCooper.Font = 'ArialBold'
MiniCooper.FontSize = 'Size24'
MiniCooper.Text = 'MiniCooper'
MiniCooper.TextColor3 = Color3.new(255,255,255)
MiniCooper.TextWrapped = true
MiniCooper.BorderColor3 = Color3.new(0/0/0/0)
MiniCooper.TextStrokeTransparency = 1
MiniCooper.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(767.823242, 17.3656254, -1216.83643) + Vector3.new(1,0,0)
end)
 
local Tesla3 = Instance.new('TextButton', Body)
Tesla3.Name = 'Tesla3'
Tesla3.Parent = MainFrame
Tesla3.Active = true
Tesla3.BackgroundColor3 = Color3.new(255/0/0)
Tesla3.BackgroundTransparency = 0
Tesla3.BorderSizePixel = 5
Tesla3.Position = UDim2.new(0,177,0,278)
Tesla3.Size = UDim2.new(0,120,0,20)
Tesla3.Font = 'ArialBold'
Tesla3.FontSize = 'Size24'
Tesla3.Text = 'Tesla3'
Tesla3.TextColor3 = Color3.new(255,255,255)
Tesla3.TextWrapped = true
Tesla3.BorderColor3 = Color3.new(0/0/0/0)
Tesla3.TextStrokeTransparency = 1
Tesla3.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-111.571999, 17.6169529, 541.515747) + Vector3.new(1,0,0)
end)
 
local PickupTruck = Instance.new('TextButton', Body)
PickupTruck.Name = 'PickupTruck'
PickupTruck.Parent = MainFrame
PickupTruck.Active = true
PickupTruck.BackgroundColor3 = Color3.new(255/0/0)
PickupTruck.BackgroundTransparency = 0
PickupTruck.BorderSizePixel = 5
PickupTruck.Position = UDim2.new(0,177,0,311)
PickupTruck.Size = UDim2.new(0,120,0,20)
PickupTruck.Font = 'ArialBold'
PickupTruck.FontSize = 'Size24'
PickupTruck.Text = 'PickupTruk'
PickupTruck.TextColor3 = Color3.new(255,255,255)
PickupTruck.TextWrapped = true
PickupTruck.BorderColor3 = Color3.new(0/0/0/0)
PickupTruck.TextStrokeTransparency = 1
PickupTruck.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-1541.10388, 17.746624, 729) + Vector3.new(1,0,0)
end)
 
local DonutShop = Instance.new('TextButton', Body)
DonutShop.Name = 'DonutShop'
DonutShop.Parent = MainFrame
DonutShop.Active = true
DonutShop.BackgroundColor3 = Color3.new(255/0/0)
DonutShop.BackgroundTransparency = 0
DonutShop.BorderSizePixel = 5
DonutShop.Position = UDim2.new(0,177,0,344)
DonutShop.Size = UDim2.new(0,120,0,20)
DonutShop.Font = 'ArialBold'
DonutShop.FontSize = 'Size24'
DonutShop.Text = 'DonutShop'
DonutShop.TextColor3 = Color3.new(255,255,255)
DonutShop.TextWrapped = true
DonutShop.BorderColor3 = Color3.new(0/0/0/0)
DonutShop.TextStrokeTransparency = 1
DonutShop.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(273, 18, -1807) + Vector3.new(1,0,0)
end)
 
local DonutShop = Instance.new('TextButton', Body)
DonutShop.Name = 'DonutShop'
DonutShop.Parent = MainFrame
DonutShop.Active = true
DonutShop.BackgroundColor3 = Color3.new(255/0/0)
DonutShop.BackgroundTransparency = 0
DonutShop.BorderSizePixel = 5
DonutShop.Position = UDim2.new(0,177,0,344)
DonutShop.Size = UDim2.new(0,120,0,20)
DonutShop.Font = 'ArialBold'
DonutShop.FontSize = 'Size24'
DonutShop.Text = 'DonutShop'
DonutShop.TextColor3 = Color3.new(255,255,255)
DonutShop.TextWrapped = true
DonutShop.BorderColor3 = Color3.new(0/0/0/0)
DonutShop.TextStrokeTransparency = 1
DonutShop.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(273, 18, -1807) + Vector3.new(1,0,0)
end)
 
local JewleryStr = Instance.new('TextButton', Body)
JewleryStr.Name = 'JewleryStr'
JewleryStr.Parent = MainFrame
JewleryStr.Active = true
JewleryStr.BackgroundColor3 = Color3.new(255/0/0)
JewleryStr.BackgroundTransparency = 0
JewleryStr.BorderSizePixel = 5
JewleryStr.Position = UDim2.new(0,177,0,377)
JewleryStr.Size = UDim2.new(0,120,0,20)
JewleryStr.Font = 'ArialBold'
JewleryStr.FontSize = 'Size24'
JewleryStr.Text = 'JewleryStr'
JewleryStr.TextColor3 = Color3.new(255,255,255)
JewleryStr.TextWrapped = true
JewleryStr.BorderColor3 = Color3.new(0/0/0/0)
JewleryStr.TextStrokeTransparency = 1
JewleryStr.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(141.502686, 17.8576393, 1343.16345) + Vector3.new(1,0,0)
end)
 
local GunStore  = Instance.new('TextButton', Body)
GunStore.Name = 'GunStore'
GunStore.Parent = MainFrame
GunStore.Active = true
GunStore.BackgroundColor3 = Color3.new(255/0/0)
GunStore.BackgroundTransparency = 0
GunStore.BorderSizePixel = 5
GunStore.Position = UDim2.new(0,315,0,47)
GunStore.Size = UDim2.new(0,120,0,20)
GunStore.Font = 'ArialBold'
GunStore.FontSize = 'Size24'
GunStore.Text = 'GunStore'
GunStore.TextColor3 = Color3.new(255,255,255)
GunStore.TextWrapped = true
GunStore.BorderColor3 = Color3.new(0/0/0/0)
GunStore.TextStrokeTransparency = 1
GunStore.MouseButton1Click:connect(function()
game.Players.LocalPlayer.Character.HumanoidRootPart.CFrame = CFrame.new(-24.4, 18, -1763) + Vector3.new(1,0,0)
end)
 
local Noclipp = Instance.new('TextButton', Body)
Noclipp.Name = 'Noclipp'
Noclipp.Parent = MainFrame
Noclipp.Active = true
Noclipp.BackgroundColor3 = Color3.new(255/0/0)
Noclipp.BackgroundTransparency = 0
Noclipp.BorderSizePixel = 5
Noclipp.Position = UDim2.new(0,315,0,80)
Noclipp.Size = UDim2.new(0,120,0,20)
Noclipp.Font = 'ArialBold'
Noclipp.FontSize = 'Size24'
Noclipp.Text = 'Noclip(N)'
Noclipp.TextColor3 = Color3.new(255,255,255)
Noclipp.TextWrapped = true
Noclipp.BorderColor3 = Color3.new(0/0/0/0)
Noclipp.TextStrokeTransparency = 1
 
noclip = false
game:GetService('RunService').Stepped:connect(function()
if noclip then
game.Players.LocalPlayer.Character.Humanoid:ChangeState(11)
end
end)
 
Noclipp.MouseButton1Click:connect(function()
noclip = not noclip
if Noclipp.Text == "Noclip(N)" then
    Noclipp.Text = "Noclip(Y)"
else
    Noclipp.Text = "Noclip(N)"
end
end)
-- ---------------------------------------------------
local Exit = Instance.new('TextButton', Body)
Exit.Name = 'Exit'
Exit.Parent = JailThatGUI
Exit.Active = true
Exit.BackgroundColor3 = Color3.new(255/0/0)
Exit.BackgroundTransparency = 0
Exit.BorderSizePixel = 5
Exit.Position = UDim2.new(0,450,0,18)
Exit.Size = UDim2.new(0,80,0,18)
Exit.Font = 'ArialBold'
Exit.FontSize = 'Size24'
Exit.Text = 'Toggle'
Exit.TextColor3 = Color3.new(255,255,255)
Exit.TextWrapped = true
Exit.BorderColor3 = Color3.new(0/0/0/0)
Exit.TextStrokeTransparency = 1
 
Exit.MouseButton1Click:connect(function()
      if JailThatGUI.MainFrame.Visible == false then --If Frame isn't Visible then
        JailThatGUI.MainFrame.Visible = true --frame becomes visible
    elseif --elseif -->
        JailThatGUI.MainFrame.Visible == true then --frame is visibe then
        JailThatGUI.MainFrame.Visible = false --frame.Visible = false
    end
end)
 
local mouse = game.Players.LocalPlayer:GetMouse()
mouse.KeyDown:connect(function(key)
    if key == "t" then
      if JailThatGUI.MainFrame.Visible == false then --If Frame isn't Visible then
        JailThatGUI.MainFrame.Visible = true --frame becomes visible
    elseif --elseif -->
        JailThatGUI.MainFrame.Visible == true then --frame is visible then
        JailThatGUI.MainFrame.Visible = false --frame.Visible = false
        end
    end
end)
