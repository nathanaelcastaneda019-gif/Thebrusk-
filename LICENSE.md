local ScreenGui = Instance.new("ScreenGui", game.CoreGui)
local MainFrame = Instance.new("Frame", ScreenGui)
MainFrame.Size = UDim2.new(0, 420, 0, 320)
MainFrame.Position = UDim2.new(0.5, -210, 0.5, -160)
MainFrame.BackgroundColor3 = Color3.fromRGB(35, 30, 25)
Instance.new("UICorner", MainFrame)

local function AddCmd(txt, pos)
    local b = Instance.new("TextButton", MainFrame)
    b.Size = UDim2.new(0, 180, 0, 45)
    b.Position = pos
    b.Text = txt
    b.BackgroundColor3 = Color3.fromRGB(85, 55, 45)
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.SourceSansBold
    b.TextSize = 20
    Instance.new("UICorner", b)
end

-- دانانی دوگمەکان بە ڕیزبەندی
AddCmd("مشاهدة", UDim2.new(0.55, 0, 0.2, 0))
AddCmd("فلنق", UDim2.new(0.05, 0, 0.2, 0))
AddCmd("بانق", UDim2.new(0.55, 0, 0.45, 0))
AddCmd("بانق عکسي", UDim2.new(0.05, 0, 0.45, 0))
AddCmd("یمص", UDim2.new(0.55, 0, 0.7, 0))
AddCmd("سووها علیه", UDim2.new(0.05, 0, 0.7, 0))
