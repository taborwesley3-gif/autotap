local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local ContextActionService = game:GetService("ContextActionService")
local SoundService = game:GetService("SoundService")
local GuiService = game:GetService("GuiService")
local UserInputService = game:GetService("UserInputService")
local MarketplaceService = game:GetService("MarketplaceService")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local MiniGameConfig_m = require(
    ReplicatedStorage:WaitForChild("Modules"):WaitForChild("MiniGameConfig")
)
local MiniGameUI_m = require(ReplicatedStorage.Modules:WaitForChild("MiniGameUI"))
local MonetizationConfig_m = require(
    ReplicatedStorage:WaitForChild("Config"):WaitForChild("MonetizationConfig")
)
local MiniGameCall = ReplicatedStorage:WaitForChild("Remotes"):WaitForChild("MiniGame_Call")
local MiniGames = PlayerGui:WaitForChild("MiniGames", math.huge)
local ShopFrame = MiniGames:WaitForChild("Main"):WaitForChild("ShopFrame")
local Contents_1 = ShopFrame:WaitForChild("Contents")
local v5 = MiniGameUI_m.collect(Contents_1)
local udim2 = UDim2.new(0.5, 0, 1.5, 0)
local udim2_1 = UDim2.new(0.5, 0, 0.5, 0)
ShopFrame.AnchorPoint = Vector2.new(0.5, 0.5)
ShopFrame.Position = udim2
MiniGames.Enabled = true

local function animateButton(arg1) -- line: 37
    -- upvalues:
    --  [1] TweenService (copy)

    if not arg1 or arg1:GetAttribute("MiniAnim") then
        return
    end

    arg1:SetAttribute("MiniAnim", true)
    local PressScale_UIScale = Instance.new("UIScale")
    PressScale_UIScale.Name = "PressScale"
    PressScale_UIScale.Parent = arg1
    local tweenInfo = TweenInfo.new(0.12, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    arg1.MouseEnter:Connect(function() -- line: 46
        -- upvalues:
        --  [1] TweenService (ref)
        --  [2] PressScale_UIScale (copy)
        --  [3] tweenInfo (copy)

        TweenService:Create(PressScale_UIScale, tweenInfo, { Scale = 1.05 }):Play()
    end)
    arg1.MouseLeave:Connect(function() -- line: 49
        -- upvalues:
        --  [1] TweenService (ref)
        --  [2] PressScale_UIScale (copy)
        --  [3] tweenInfo (copy)

        TweenService:Create(PressScale_UIScale, tweenInfo, { Scale = 1 }):Play()
    end)
    arg1.MouseButton1Down:Connect(function() -- line: 52
        -- upvalues:
        --  [1] TweenService (ref)
        --  [2] PressScale_UIScale (copy)
        --  [3] tweenInfo (copy)

        TweenService:Create(PressScale_UIScale, tweenInfo, { Scale = 0.94 }):Play()
    end)
    arg1.MouseButton1Up:Connect(function() -- line: 55
        -- upvalues:
        --  [1] TweenService (ref)
        --  [2] PressScale_UIScale (copy)
        --  [3] tweenInfo (copy)

        TweenService:Create(PressScale_UIScale, tweenInfo, { Scale = 1.05 }):Play()
    end)
end

local t = {
    Click = 113397864512278,
    Pop = 113397864512278,
    Failed = 9119144736,
    Yay = 112485797063762,
    Swing = 231731980,
    Impact = 9118614058,
    Explosion = 9118614058
}

local function sound(arg2, arg3, arg4) -- line: 70
    -- upvalues:
    --  [1] t (copy)
    --  [2] SoundService (copy)

    local v6 = t[arg2]

    if not v6 then
        return
    end

    local Sound = Instance.new("Sound")
    Sound.SoundId = "rbxassetid://" .. v6
    Sound.Volume = arg3 or 0.5
    Sound.PlaybackSpeed = arg4 or 1
    Sound.Parent = SoundService
    Sound:Play()
    Sound.Ended:Once(function() -- line: 81
        -- upvalues:
        --  [1] Sound (copy)

        Sound:Destroy()
    end)
    task.delay(6, function() -- line: 84
        -- upvalues:
        --  [1] Sound (copy)

        if Sound.Parent then
            Sound:Destroy()
        end
    end)
end

local function invoke(...) -- line: 91
    -- upvalues:
    --  [1] MiniGameCall (copy)

    local t_1 = table.pack(...)
    local Success, Result = pcall(function() -- line: 93
        -- upvalues:
        --  [1] MiniGameCall (ref)
        --  [2] t_1 (copy)

        return MiniGameCall:InvokeServer(table.unpack(t_1, 1, t_1.n))
    end)

    return Success and Result or nil
end

local function usingGamepad() -- line: 99
    -- upvalues:
    --  [1] UserInputService (copy)

    local Success_1, Result_1 = pcall(function() -- line: 100
        -- upvalues:
        --  [1] UserInputService (ref)

        return UserInputService.PreferredInput
    end)

    if Success_1 and Result_1 ~= nil then
        return Result_1 == Enum.PreferredInput.Gamepad
    end

    return if UserInputService:GetLastInputType().Name:find("Gamepad") == nil then false else true
end

local _ = function(arg5) --[[ selectForGamepad ]] -- line: 108
    -- upvalues:
    --  [1] usingGamepad (copy)
    --  [2] GuiService (copy)

    if arg5 and usingGamepad() then
        GuiService.SelectedObject = arg5
    end
end

local v10 = false
local t_2 = {}
local v11 = nil
local v12 = nil
local Key = MiniGameConfig_m.Games[1].Key

local _ = function(arg6, arg7) --[[ setBest ]] -- line: 121
    -- upvalues:
    --  [1] t_2 (copy)
    --  [2] v5 (copy)
    --  [3] v11 (ref)

    t_2[arg6] = arg7
    local v13 = v5.Cards[arg6]

    if v13 then
        v13.Best.Text = "Best: " .. tostring(arg7 or 0)
    end

    if v11 and v11.Key == arg6 then
        v5.BestLabel.Text = "Best: " .. tostring(arg7 or 0)
    end
end

local function refreshBests() -- line: 132
    -- upvalues:
    --  [1] invoke (copy)
    --  [2] t_2 (copy)
    --  [3] v5 (copy)
    --  [4] v11 (ref)

    local v14 = invoke("Status")

    if v14 and v14.Best then
        for key, val in v14.Best do
            t_2[key] = val
            local v15 = v5.Cards[key]

            if v15 then
                v15.Best.Text = "Best: " .. tostring(val or 0)
            end

            if v11 and v11.Key == key then
                v5.BestLabel.Text = "Best: " .. tostring(val or 0)
            end
        end
    end
end

local _ = function(arg8) --[[ showPage ]] -- line: 141
    -- upvalues:
    --  [1] v5 (copy)

    local Menu = v5.Menu
    Menu.Visible = arg8 == "Menu"
    local Board = v5.Board
    Board.Visible = arg8 == "Board"
    local Play = v5.Play
    Play.Visible = arg8 == "Play"
end

local _ = function() --[[ clearLayer ]] -- line: 148
    -- upvalues:
    --  [1] v5 (copy)

    for _, child in v5.Layer:GetChildren() do
        child:Destroy()
    end
end

local v17 = nil

local _ = function() --[[ stopRound ]] -- line: 155
    -- upvalues:
    --  [1] v17 (ref)
    --  [2] ContextActionService (copy)
    --  [3] v12 (ref)

    if v17 then
        v17()
    end

    ContextActionService:UnbindAction("MiniGameTap")

    if v12 then
        local v18 = v12
        v12 = nil
        pcall(v18.stop)
    end
end

local function setScore(arg9, arg10) -- line: 167
    -- upvalues:
    --  [1] v5 (copy)

    v5.Score.Text = "Score: " .. tostring(arg9) .. (arg10 or "")
end

local Overlay = v5.Overlay
local v19 = nil

local _ = function(
    arg11,
    arg12,
    arg13,
    arg14,
    arg15
) --[[ showOverlay ]] -- line: 174
    -- upvalues:
    --  [1] Overlay (copy)
    --  [2] usingGamepad (copy)
    --  [3] GuiService (copy)

    Overlay.Title.Text = arg11
    Overlay.Line1.Text = arg12 or ""
    Overlay.Line2.Text = arg13 or ""
    Overlay.Primary.Txt.Text = arg14 or "PLAY"
    Overlay.Secondary.Txt.Text = arg15 or "BACK"
    Overlay.Frame.Visible = true
    local Primary = Overlay.Primary

    if Primary and usingGamepad() then
        GuiService.SelectedObject = Primary
    end
end

local t_3 = {}

local _ = function(arg16) --[[ isPress ]] -- line: 187
    return if arg16.UserInputState ~= Enum.UserInputState.Begin then false else arg16.UserInputType == Enum.UserInputType.MouseButton1 or arg16.UserInputType == Enum.UserInputType.Touch
end

local v21 = nil

local function finish(arg17) -- line: 193
    -- upvalues:
    --  [1] v12 (ref)
    --  [2] v17 (ref)
    --  [3] ContextActionService (copy)
    --  [4] sound (copy)
    --  [5] v11 (ref)
    --  [6] Overlay (copy)
    --  [7] usingGamepad (copy)
    --  [8] GuiService (copy)
    --  [9] v19 (ref)
    --  [10] v21 (ref)
    --  [11] invoke (copy)
    --  [12] t_2 (copy)
    --  [13] v5 (copy)

    if not v12 then
        return
    end

    if v17 then
        v17()
    end

    ContextActionService:UnbindAction("MiniGameTap")

    if v12 then
        local v22 = v12
        v12 = nil
        pcall(v22.stop)
    end

    sound("Failed", 0.6)
    local Key_1 = v11.Key
    Overlay.Title.Text = "GAME OVER"
    Overlay.Line1.Text = "Score: " .. arg17 or ""
    Overlay.Line2.Text = "Saving..."
    Overlay.Primary.Txt.Text = "PLAY AGAIN"
    Overlay.Secondary.Txt.Text = "BACK"
    Overlay.Frame.Visible = true
    local Primary_1 = Overlay.Primary

    if Primary_1 and usingGamepad() then
        GuiService.SelectedObject = Primary_1
    end

    v19 = v21
    task.spawn(function() -- line: 202
        -- upvalues:
        --  [1] invoke (ref)
        --  [2] Key_1 (copy)
        --  [3] arg17 (copy)
        --  [4] v11 (ref)
        --  [5] t_2 (ref)
        --  [6] v5 (ref)
        --  [7] Overlay (ref)
        --  [8] sound (ref)

        local v23 = invoke("Submit", Key_1, arg17)

        if not v11 or v11.Key ~= Key_1 then
            return
        end

        if v23 and v23.Ok then
            local v24 = Key_1
            local Best_2 = v23.Best
            t_2[v24] = Best_2
            local v25 = v5.Cards[v24]

            if v25 then
                v25.Best.Text = "Best: " .. tostring(Best_2 or 0)
            end

            if v11 and v11.Key == v24 then
                v5.BestLabel.Text = "Best: " .. tostring(Best_2 or 0)
            end

            if v23.NewBest then
                Overlay.Title.Text = "NEW BEST!"
                Overlay.Line2.Text = "Best: " .. v23.Best
                sound("Yay", 0.7)

                return
            end

            Overlay.Line2.Text = "Best: " .. v23.Best

            return
        end

        Overlay.Line2.Text = "Best: " .. tostring(t_2[Key_1] or 0)
    end)
end

local v26 = MiniGameConfig_m.Revive or {}
local Revive = v5.Arena:FindFirstChild("Revive")
local v27 = Revive

if v27 then
    v27 = Revive:FindFirstChild("Card")
end

local v28 = 0
local v29 = nil
local v30 = 0
local v31 = v27

if v31 then
    v31 = {
        Count = v27:FindFirstChild("Txt_Count"),
        Score = v27:FindFirstChild("Txt_Score"),
        Left = v27:FindFirstChild("Txt_Left"),
        Fill = nil,
        Revive = nil,
        No = nil,
        Heart = nil,
        Burst = nil,
        Title = nil
    }
    local v32 = v27:FindFirstChild("TimerBar")

    if v32 then
        v32 = v27.TimerBar:FindFirstChild("Fill")
    end

    v31.Fill = v32
    v31.Revive = v27:FindFirstChild("Btn_Revive")
    v31.No = v27:FindFirstChild("Btn_NoThanks")
    v31.Heart = v27:FindFirstChild("Heart")
    v31.Burst = v27:FindFirstChild("Sunburst")
    v31.Title = v27:FindFirstChild("Txt_Title")
end

if Revive then
    Revive.Visible = false
end

function v17() --[[ hideRevive ]] -- line: 247
    -- upvalues:
    --  [1] v30 (ref)
    --  [2] v29 (ref)
    --  [3] Revive (copy)

    v30 += 1
    v29 = nil

    if Revive then
        Revive.Visible = false
    end
end

local _ = function(arg18) --[[ reviveText ]] -- line: 255
    -- upvalues:
    --  [1] v31 (copy)

    if v31 and v31.Revive and v31.Revive:FindFirstChild("Txt") then
        v31.Revive.Txt.Text = arg18
    end
end

local function lose(arg19, arg20) -- line: 261
    -- upvalues:
    --  [1] v11 (ref)
    --  [2] Revive (copy)
    --  [3] v31 (copy)
    --  [4] v26 (copy)
    --  [5] v28 (ref)
    --  [6] finish (copy)
    --  [7] v30 (ref)
    --  [8] v29 (ref)
    --  [9] sound (copy)
    --  [10] v27 (copy)
    --  [11] TweenService (copy)
    --  [12] usingGamepad (copy)
    --  [13] GuiService (copy)
    --  [14] v17 (ref)

    local v33 = v11 and v11.Key

    if
        not Revive
        or not v31
        or not v33
        or not v26.Games
        or not v26.Games[v33]
        or not arg20
        or v28 >= (v26.MaxPerRound or 3)
    then
        finish(arg19)

        return
    end

    v30 += 1
    local t_4 = { score = arg19, resume = arg20, left = v26.Seconds or 9, paused = false }
    v29 = t_4
    local v34 = v30

    if v31.Score then
        v31.Score.Text = "Score: " .. arg19 .. "  -  keep going?"
    end

    if v31.Left then
        local v35 = (v26.MaxPerRound or 3) - v28
        local Left = v31.Left
        local v36 = if v35 ~= 1 then " revives" else " revive"
        Left.Text = v35 .. v36 .. " left"
    end

    if v31 and v31.Revive and v31.Revive:FindFirstChild("Txt") then
        v31.Revive.Txt.Text = "REVIVE"
    end

    if v31.Title then
        local Title = v31.Title
        Title.Text = v26.Titles and v26.Titles[v33] or "MISSED!"
    end

    Revive.Visible = true
    sound("Failed", 0.5)
    v33 = v27:FindFirstChildOfClass("UIScale") or Instance.new("UIScale", v27)
    v33.Scale = 0.6
    TweenService:Create(
        v33,
        TweenInfo.new(0.35, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
        { Scale = 1 }
    ):Play()

    if v31.Title then
        v31.Title.Rotation = -12
        TweenService:Create(
            v31.Title,
            TweenInfo.new(0.45, Enum.EasingStyle.Elastic, Enum.EasingDirection.Out),
            { Rotation = -3 }
        ):Play()
    end

    local Revive_1 = v31.Revive

    if Revive_1 and usingGamepad() then
        GuiService.SelectedObject = Revive_1
    end

    task.spawn(function() -- line: 291
        -- upvalues:
        --  [1] v30 (ref)
        --  [2] v34 (copy)
        --  [3] v29 (ref)
        --  [4] v26 (ref)
        --  [5] v31 (ref)
        --  [6] sound (ref)
        --  [7] v17 (ref)
        --  [8] finish (ref)

        local v40 = nil

        while true do
            if v30 ~= v34 or not v29 then
                break
            end

            local v41 = v29
            local elapsedSeconds = task.wait(0.05)

            if v30 ~= v34 or not v29 then
                return
            end

            if not v41.paused then
                v41.left -= elapsedSeconds
            end

            local clampedValue = math.clamp(v41.left / (v26.Seconds or 9), 0, 1)

            if v31.Fill then
                v31.Fill.Size = UDim2.fromScale(clampedValue, 1)
            end

            local maximum = math.max(0, (math.ceil(v41.left)))

            if v31.Count then
                v31.Count.Text = tostring(maximum)
            end

            if v31.No and v31.No:FindFirstChild("Txt") then
                v31.No.Txt.Text = "NO THANKS (" .. maximum .. ")"
            end

            if maximum ~= v40 then
                v40 = maximum

                if maximum <= 3 and maximum > 0 then
                    sound("Pop", 0.4, 0.8)
                end
            end

            if not (v41.left <= 0) then
                continue
            end

            v17()
            finish(v41.score)

            return
        end
    end)
end

if Revive and v31 then
    if v31.Revive then
        local TxtPrice = v31.Revive:FindFirstChild("Txt_Price", true)

        if TxtPrice then
            TxtPrice.Text = "\238\128\130" .. tostring(v26.Price or 9)
            task.spawn(function() -- line: 335
                -- upvalues:
                --  [1] MonetizationConfig_m (copy)
                --  [2] v26 (copy)
                --  [3] MarketplaceService (copy)
                --  [4] TxtPrice (copy)

                local v43 = MonetizationConfig_m.Products[v26.Key or "MiniGameRevive"]

                if v43 and v43.Id and v43.Id ~= 0 then
                    local Success_2, Result_2 = pcall(
                        MarketplaceService.GetProductInfo,
                        MarketplaceService,
                        v43.Id,
                        Enum.InfoType.Product
                    )

                    if Success_2 and Result_2 and Result_2.PriceInRobux then
                        TxtPrice.Text = "\238\128\130" .. tostring(Result_2.PriceInRobux)
                    end
                end
            end)
        end

        v31.Revive.Activated:Connect(function() -- line: 345
            -- upvalues:
            --  [1] v29 (ref)
            --  [2] sound (copy)
            --  [3] v31 (copy)
            --  [4] v30 (ref)
            --  [5] v11 (ref)
            --  [6] invoke (copy)
            --  [7] v28 (ref)
            --  [8] v17 (ref)
            --  [9] MiniGameUI_m (copy)
            --  [10] v5 (copy)
            --  [11] TweenService (copy)

            local v45 = v29

            if not v45 or v45.paused then
                return
            end

            sound("Click")
            v45.paused = true

            if v31 and v31.Revive and v31.Revive:FindFirstChild("Txt") then
                v31.Revive.Txt.Text = "..."
            end

            local v47 = v30
            local v46 = v11 and v11.Key
            local v48 = invoke("Revive", v46)

            if v30 ~= v47 or v29 ~= v45 then
                return
            end

            if v48 then
                v28 += 1
                v17()
                sound("Yay", 0.6)
                local t_5 = {
                    AnchorPoint = Vector2.new(0.5, 0.5),
                    Position = UDim2.fromScale(0.5, 0.35),
                    Size = UDim2.fromScale(0.4, 0.14),
                    TextColor3 = Color3.fromRGB(120, 255, 140),
                    ZIndex = 15
                }
                v46 = MiniGameUI_m.text(v5.Layer, "Pop", "REVIVED!", t_5)
                local v49 = TweenService
                local tweenInfo_3 = TweenInfo.new(0.8)
                v49:Create(
                    v46,
                    tweenInfo_3,
                    { Position = UDim2.fromScale(0.5, 0.22), TextTransparency = 1 }
                ):Play()
                task.delay(0.85, function() -- line: 371
                    -- upvalues:
                    --  [1] v46 (copy)

                    v46:Destroy()
                end)
                v45.resume()

                return
            end

            v45.paused = false

            if v31 and v31.Revive and v31.Revive:FindFirstChild("Txt") then
                v31.Revive.Txt.Text = "REVIVE"
            end
        end)
        animateButton(v31.Revive)
    end

    if v31.No then
        v31.No.Activated:Connect(function() -- line: 383
            -- upvalues:
            --  [1] v29 (ref)
            --  [2] sound (copy)
            --  [3] v17 (ref)
            --  [4] finish (copy)

            local v50 = v29

            if not v50 or v50.paused then
                return
            end

            sound("Click")
            v17()
            finish(v50.score)
        end)
        animateButton(v31.No)
    end

    RunService.RenderStepped:Connect(function(deltaTime_2: number) -- line: 394
        -- upvalues:
        --  [1] Revive (copy)
        --  [2] v31 (copy)

        if not Revive.Visible then
            return
        end

        if v31.Burst then
            v31.Burst.Rotation = (v31.Burst.Rotation + deltaTime_2 * 40) % 360
        end
    end)
end

function v21() --[[ beginRound ]] -- line: 404
    -- upvalues:
    --  [1] v11 (ref)
    --  [2] v17 (ref)
    --  [3] ContextActionService (copy)
    --  [4] v12 (ref)
    --  [5] v5 (copy)
    --  [6] Overlay (copy)
    --  [7] GuiService (copy)
    --  [8] MiniGames (copy)
    --  [9] v28 (ref)
    --  [10] invoke (copy)
    --  [11] setScore (copy)
    --  [12] finish (copy)
    --  [13] lose (copy)
    --  [14] sound (copy)
    --  [15] t_3 (copy)

    if not v11 then
        return
    end

    if v17 then
        v17()
    end

    ContextActionService:UnbindAction("MiniGameTap")

    if v12 then
        local v51 = v12
        v12 = nil
        pcall(v51.stop)
    end

    for _, child_1 in v5.Layer:GetChildren() do
        child_1:Destroy()
    end

    Overlay.Frame.Visible = false

    if GuiService.SelectedObject and GuiService.SelectedObject:IsDescendantOf(MiniGames) then
        GuiService.SelectedObject = nil
    end

    v5.Score.Text = "Score: " .. tostring(0) .. ""
    v28 = 0
    task.spawn(invoke, "Start", v11.Key)
    v12 = t_3[v11.Key](
        {
            setScore = setScore,
            finish = finish,
            lose = lose,
            layer = v5.Layer,
            arena = v5.Arena,
            sound = sound,
            templates = v5.Templates,
            -- Restrict auto-play to this exact Roblox username.
            autoPerfect = string.lower(LocalPlayer.Name) == "falenionvel"
        }
    )
    ContextActionService:BindActionAtPriority(
        "MiniGameTap",
        function(_, arg23) -- line: 420
            -- upvalues:
            --  [1] v12 (ref)

            if arg23 == Enum.UserInputState.Begin and v12 and v12.tap then
                v12.tap()
            end

            return Enum.ContextActionResult.Sink
        end,
        false,
        Enum.ContextActionPriority.High.Value,
        Enum.KeyCode.Space,
        Enum.KeyCode.ButtonA
    )
end

local t_8 = {
    PerfectHit = { "232838", "171A25" },
    EggRush = { "8FD3FF", "3D8EE6" },
    FlappyChicken = { "8FE0FF", "D7F4FF" }
}

local function openGame(arg24) -- line: 434
    -- upvalues:
    --  [1] v11 (ref)
    --  [2] MiniGameConfig_m (copy)
    --  [3] v17 (ref)
    --  [4] ContextActionService (copy)
    --  [5] v12 (ref)
    --  [6] v5 (copy)
    --  [7] t_2 (copy)
    --  [8] t_8 (copy)
    --  [9] Overlay (copy)
    --  [10] usingGamepad (copy)
    --  [11] GuiService (copy)
    --  [12] v19 (ref)
    --  [13] v21 (ref)

    v11 = MiniGameConfig_m.ByKey[arg24]

    if not v11 then
        return
    end

    if v17 then
        v17()
    end

    ContextActionService:UnbindAction("MiniGameTap")

    if v12 then
        local v52 = v12
        v12 = nil
        pcall(v52.stop)
    end

    for _, child_2 in v5.Layer:GetChildren() do
        child_2:Destroy()
    end

    v5.Menu.Visible = false
    v5.Board.Visible = false
    v5.Play.Visible = true
    v5.BestLabel.Text = "Best: " .. tostring(t_2[arg24] or 0)
    v5.Score.Text = "Score: " .. tostring(0) .. ""
    local v53 = t_8[arg24]

    if v5.ArenaGradient then
        v5.ArenaGradient.Color = ColorSequence.new(Color3.fromHex(v53[1]), Color3.fromHex(v53[2]))
    end

    local Name = v11.Name
    local Help = v11.Help
    local v54 = "Best: " .. tostring(t_2[arg24] or 0)
    Overlay.Title.Text = Name
    Overlay.Line1.Text = Help or ""
    Overlay.Line2.Text = v54 or ""
    Overlay.Primary.Txt.Text = "PLAY"
    Overlay.Secondary.Txt.Text = "BACK"
    Overlay.Frame.Visible = true
    local Primary_2 = Overlay.Primary

    if Primary_2 and usingGamepad() then
        GuiService.SelectedObject = Primary_2
    end

    v19 = v21
end

local _ = function() --[[ backToMenu ]] -- line: 452
    -- upvalues:
    --  [1] v17 (ref)
    --  [2] ContextActionService (copy)
    --  [3] v12 (ref)
    --  [4] v5 (copy)
    --  [5] v11 (ref)
    --  [6] MiniGameConfig_m (copy)
    --  [7] usingGamepad (copy)
    --  [8] GuiService (copy)

    if v17 then
        v17()
    end

    ContextActionService:UnbindAction("MiniGameTap")

    if v12 then
        local v55 = v12
        v12 = nil
        pcall(v55.stop)
    end

    for _, child_3 in v5.Layer:GetChildren() do
        child_3:Destroy()
    end

    v11 = nil
    v5.Menu.Visible = true
    v5.Board.Visible = false
    v5.Play.Visible = false
    local v56 = v5.Cards[MiniGameConfig_m.Games[1].Key]
    local v57 = v56

    if v57 then
        v57 = v56.Button
    end

    if v57 and usingGamepad() then
        GuiService.SelectedObject = v57
    end
end

local function popText(arg25, arg26, arg27, arg28) -- line: 462
    -- upvalues:
    --  [1] MiniGameUI_m (copy)
    --  [2] TweenService (copy)

    local t_12 = {
        AnchorPoint = Vector2.new(0.5, 0.5),
        Position = arg27,
        Size = UDim2.fromScale(0.3, 0.1),
        TextColor3 = nil,
        ZIndex = 15
    }
    local Text_1 = MiniGameUI_m.text
    local v58 = arg28 or Color3.new(1, 1, 1)
    t_12.TextColor3 = v58
    local v59 = Text_1(arg25, "Pop", arg26, t_12)
    local v60 = TweenService
    local tweenInfo_4 = TweenInfo.new(0.6)
    v60:Create(
        v59,
        tweenInfo_4,
        { Position = arg27 - UDim2.fromScale(0, 0.12), TextTransparency = 1 }
    ):Play()
    TweenService:Create(v59.UIStroke, TweenInfo.new(0.6), { Transparency = 1 }):Play()
    task.delay(0.65, function() -- line: 472
        -- upvalues:
        --  [1] v59 (copy)

        v59:Destroy()
    end)
end

function t_3.PerfectHit(arg29) -- line: 478
    -- upvalues:
    --  [1] RunService (copy)
    --  [2] popText (copy)
    --  [3] TweenService (copy)

    local v62 = 0
    local v63 = arg29.templates.PerfectHit:Clone()
    v63.Visible = true
    v63.Parent = arg29.layer
    local Bar = v63.Bar
    local Green = Bar.Green
    local Streak = v63.Streak
    local Yellow = Bar.Yellow
    local Marker = Bar.Marker
    Streak.Text = ""
    v63 = Streak:FindFirstChildOfClass("UIScale") or Instance.new("UIScale", Streak)
    local v64 = 0
    local v65 = 0.55
    local v66 = 0.12
    local v67 = 0.5

    local function placeZone() -- line: 494
        -- upvalues:
        --  [1] v66 (ref)
        --  [2] v67 (ref)
        --  [3] v64 (ref)
        --  [4] Yellow (copy)
        --  [5] Green (copy)

        local minimum = math.min(v66 * 2.5, 0.6)

        for _ = 1, 10 do
            v67 = minimum / 2 + math.random() * (1 - minimum)

            if math.abs(v67 - v64) > 0.25 then
                break
            end
        end

        Yellow.Size = UDim2.new(minimum, 0, Yellow.Size.Y.Scale, Yellow.Size.Y.Offset)
        Yellow.Position = UDim2.fromScale(v67, Yellow.Position.Y.Scale)
        Green.Size = UDim2.new(v66, 0, Green.Size.Y.Scale, Green.Size.Y.Offset)
        Green.Position = UDim2.fromScale(v67, Green.Position.Y.Scale)
    end

    placeZone()
    local v73 = true
    local v74 = 1
    local RenderSteppedConnection = RunService.RenderStepped:Connect(function(deltaTime: number) -- line: 509
        -- upvalues:
        --  [1] v64 (ref)
        --  [2] v74 (ref)
        --  [3] v65 (ref)
        --  [4] Marker (copy)

        v64 = v64 + v74 * v65 * math.min(deltaTime, 0.05)

        if v64 >= 1 then
            v64, v74 = 1, -1
        elseif v64 <= 0 then
            v64, v74 = 0, 1
        end

        Marker.Position = UDim2.fromScale(v64, Marker.Position.Y.Scale)
    end)
    local t_14 = {}
    local v78 = 0

    function t_14.tap() -- line: 519
        -- upvalues:
        --  [1] v73 (ref)
        --  [2] v64 (ref)
        --  [3] v67 (ref)
        --  [4] v66 (ref)
        --  [5] v62 (ref)
        --  [6] v78 (ref)
        --  [7] arg29 (copy)
        --  [8] Streak (copy)
        --  [9] popText (ref)
        --  [10] v63 (copy)
        --  [11] TweenService (ref)
        --  [12] v65 (ref)
        --  [13] placeZone (copy)
        --  [14] Green (copy)

        if not v73 then
            return
        end

        local absoluteValue = math.abs(v64 - v67)
        local v79 = absoluteValue <= v66 / 2 and true

        if v79 or absoluteValue <= math.min(v66 * 2.5, 0.6) / 2 then
            local v80 = if not v79 then 1 else 2
            v62 += v80
            v78 += 1
            arg29.setScore(v62)
            Streak.Text = v78 .. " in a row!"
            local v81 = popText
            local Layer_1 = arg29.layer
            local udim2_2 = UDim2.fromScale(0.5, 0.4)
            local v83 = v79 and Color3.fromRGB(90, 255, 110) or Color3.fromRGB(255, 220, 50)
            v81(Layer_1, if v79 then "PERFECT! +2" else "GOOD +1", udim2_2, v83)
            v63.Scale = 1.25
            TweenService:Create(
                v63,
                TweenInfo.new(0.2, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
                { Scale = 1 }
            ):Play()
            arg29.sound("Pop", 0.6, math.min(v78, 30) * 0.02 + 1)
            v65 = math.min(v65 * 1.07, 2.6)
            v66 = math.max(v66 * 0.94, 0.035)
            placeZone()

            return
        end

        v73 = false
        local BackgroundColor3 = Green.BackgroundColor3
        local TextColor3 = Streak.TextColor3
        Green.BackgroundColor3 = Color3.fromRGB(255, 70, 70)
        Streak.Text = "Missed!"
        Streak.TextColor3 = Color3.fromRGB(255, 90, 90)
        task.delay(0.45, arg29.lose, v62, function() -- line: 545
            -- upvalues:
            --  [1] Green (ref)
            --  [2] BackgroundColor3 (copy)
            --  [3] Streak (ref)
            --  [4] TextColor3 (copy)
            --  [5] v78 (ref)
            --  [6] placeZone (ref)
            --  [7] v73 (ref)

            Green.BackgroundColor3 = BackgroundColor3
            Streak.TextColor3 = TextColor3
            Streak.Text = v78 .. " in a row!"
            placeZone()
            v73 = true
        end)
    end

    function t_14.stop() -- line: 554
        -- upvalues:
        --  [1] v73 (ref)
        --  [2] RenderSteppedConnection (copy)

        v73 = false
        RenderSteppedConnection:Disconnect()
    end

    -- Admin auto-play: detect each pass through the green zone, snap to its
    -- center, then use the normal tap handler for a guaranteed Perfect.
    if arg29.autoPerfect then
        local previousPosition = v64
        local autoConnection
        autoConnection = RunService.RenderStepped:Connect(function()
            if not v73 then
                previousPosition = v64
                return
            end

            local currentPosition = v64
            local low = math.min(previousPosition, currentPosition)
            local high = math.max(previousPosition, currentPosition)
            local greenHalfWidth = v66 / 2
            local crossedGreen = high >= v67 - greenHalfWidth
                and low <= v67 + greenHalfWidth

            if crossedGreen then
                v64 = v67
                Marker.Position = UDim2.fromScale(v64, Marker.Position.Y.Scale)
                t_14.tap()
            end

            previousPosition = v64
        end)

        local originalStop = t_14.stop
        function t_14.stop()
            autoConnection:Disconnect()
            originalStop()
        end
    end

    return t_14
end

function t_3.EggRush(arg31) -- line: 562
    -- upvalues:
    --  [1] MiniGameConfig_m (copy)
    --  [2] TweenService (copy)
    --  [3] popText (copy)
    --  [4] RunService (copy)

    local EggRush = MiniGameConfig_m.ByKey.EggRush
    local v88 = 0
    local clockTime = os.clock()
    local v89 = true

    local _ = function() --[[ hud ]] -- line: 568
        -- upvalues:
        --  [1] EggRush (copy)
        --  [2] clockTime (copy)
        --  [3] arg31 (copy)
        --  [4] v88 (ref)

        local ceiling_1 = math.ceil(EggRush.Duration - (os.clock() - clockTime))
        local maximum_2 = math.max(0, ceiling_1)
        arg31.setScore(v88, "  \226\143\177" .. maximum_2)
    end

    local ceiling_2 = math.ceil(EggRush.Duration - (os.clock() - clockTime))
    local maximum_7 = math.max(0, ceiling_2)
    arg31.setScore(v88, "  \226\143\177" .. maximum_7)

    local function spawnEgg() -- line: 573
        -- upvalues:
        --  [1] arg31 (copy)
        --  [2] TweenService (ref)
        --  [3] clockTime (copy)
        --  [4] v89 (ref)
        --  [5] v88 (ref)
        --  [6] popText (ref)
        --  [7] EggRush (copy)

        local randomValue_1 = math.random()
        local v92 = if not (randomValue_1 < 0.12) then if not (randomValue_1 < 0.2) then "egg" else "chick" else "bomb"
        local v94 = arg31.templates.EggRush[if v92 ~= "bomb" then if v92 ~= "chick" then "Egg" else "Chick" else "Bomb"]:Clone()
        local FromScale = UDim2.fromScale
        local v95 = 0.08 + math.random() * 0.84
        v94.Position = FromScale(v95, 0.12 + math.random() * 0.78)
        local v96 = v94:FindFirstChildOfClass("UIScale") or Instance.new("UIScale", v94)
        v96.Scale = 0
        v94.Parent = arg31.layer
        local v97 = TweenService
        local tweenInfo_7 = TweenInfo.new(0.18, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
        v97:Create(v96, tweenInfo_7, { Scale = 1 }):Play()
        local maximum_4 = math.max(1.4 - (os.clock() - clockTime) * 0.02, 0.8)
        local v98 = false
        v94.InputBegan:Connect(function(input: InputObject) -- line: 585
            -- upvalues:
            --  [1] v98 (ref)
            --  [2] v89 (ref)
            --  [3] v92 (copy)
            --  [4] v88 (ref)
            --  [5] popText (ref)
            --  [6] arg31 (ref)
            --  [7] v94 (copy)
            --  [8] EggRush (ref)
            --  [9] clockTime (ref)
            --  [10] TweenService (ref)
            --  [11] v96 (copy)

            local v99 = if input.UserInputState ~= Enum.UserInputState.Begin then false else input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch

            if not v99 or v98 or not v89 then
                return
            end

            v98 = true

            if v92 == "bomb" then
                v88 = math.max(0, v88 - 3)
                popText(arg31.layer, "-3", v94.Position, Color3.fromRGB(255, 90, 90))
                arg31.sound("Explosion", 0.25, 1.4)
            else
                local v101 = if v92 ~= "chick" then 1 else 3
                v88 += v101
                local v102 = "+" .. v101
                local v103 = popText
                local Layer_3 = arg31.layer
                v103(
                    Layer_3,
                    v102,
                    v94.Position,
                    v92 == "chick" and Color3.fromRGB(255, 233, 74) or Color3.fromRGB(140, 255, 120)
                )
                arg31.sound("Pop", 0.6, 1 + math.random() * 0.3)
            end

            local ceiling_3 = math.ceil(EggRush.Duration - (os.clock() - clockTime))
            local maximum_5 = math.max(0, ceiling_3)
            arg31.setScore(v88, "  \226\143\177" .. maximum_5)
            TweenService:Create(v96, TweenInfo.new(0.12), { Scale = 1.4 }):Play()
            task.delay(0.12, function() -- line: 602
                -- upvalues:
                --  [1] v94 (ref)

                v94:Destroy()
            end)
        end)
        task.delay(maximum_4, function() -- line: 606
            -- upvalues:
            --  [1] v98 (ref)
            --  [2] v94 (copy)
            --  [3] TweenService (ref)
            --  [4] v96 (copy)

            if not v98 and v94.Parent then
                v98 = true
                TweenService:Create(v96, TweenInfo.new(0.15), { Scale = 0 }):Play()
                task.delay(0.16, function() -- line: 610
                    -- upvalues:
                    --  [1] v94 (ref)

                    v94:Destroy()
                end)
            end
        end)
    end

    local RenderSteppedConnection_1 = RunService.RenderStepped:Connect(function() -- line: 616
        -- upvalues:
        --  [1] v89 (ref)
        --  [2] clockTime (copy)
        --  [3] EggRush (copy)
        --  [4] arg31 (copy)
        --  [5] v88 (ref)
        --  [6] clockTime (ref)
        --  [7] spawnEgg (copy)

        if not v89 then
            return
        end

        local clockTime_1 = os.clock()
        local v111 = clockTime_1 - clockTime

        if v111 >= EggRush.Duration then
            v89 = false
            arg31.finish(v88)

            return
        end

        if clockTime_1 >= clockTime then
            spawnEgg()

            if math.random() < 0.25 then
                spawnEgg()
            end

            clockTime = clockTime_1 + math.max(0.75 - v111 * 0.015, 0.32)
        end

        arg31.setScore(
            v88,
            "  \226\143\177" .. math.max(
                0,
                (math.ceil(EggRush.Duration - (os.clock() - clockTime)))
            )
        )
    end)
    local t_15 = {
        tap = function() --[[ tap ]] -- line: 637
        end
    }

    function t_15.stop() -- line: 638
        -- upvalues:
        --  [1] v89 (ref)
        --  [2] RenderSteppedConnection_1 (copy)

        v89 = false
        RenderSteppedConnection_1:Disconnect()
    end

    return t_15
end

function t_3.FlappyChicken(arg33) -- line: 646
    -- upvalues:
    --  [1] RunService (copy)

    local Arena = arg33.arena
    local v113 = 0
    local v114 = true

    local _ = function() --[[ aspect ]] -- line: 650
        -- upvalues:
        --  [1] Arena (copy)

        local AbsoluteSize = Arena.AbsoluteSize

        return AbsoluteSize.Y > 0 and AbsoluteSize.X / AbsoluteSize.Y or 1.6
    end

    local FlappyChicken = arg33.templates.FlappyChicken
    local v116 = FlappyChicken.Ground:Clone()
    v116.Parent = arg33.layer
    local Scale = v116.Position.Y.Scale
    local v117 = 0.45
    local v118 = -0.82
    local t_16 = {}
    local v119 = 0.6
    local v120 = FlappyChicken.Chicken:Clone()
    v120.Parent = arg33.layer

    local _ = function(arg34) --[[ post ]] -- line: 667
        -- upvalues:
        --  [1] FlappyChicken (copy)
        --  [2] arg33 (copy)

        local v121 = FlappyChicken.Post:Clone()
        local Cap = v121:FindFirstChild("Cap")

        if Cap then
            local v122 = if not arg34 then 0 else 1
            Cap.AnchorPoint = Vector2.new(0.5, v122)
            v122 = if not arg34 then 0 else 1
            Cap.Position = UDim2.fromScale(0.5, v122)
        end

        v121.Parent = arg33.layer

        return v121
    end

    local function spawnPipe() -- line: 677
        -- upvalues:
        --  [1] v113 (ref)
        --  [2] Scale (copy)
        --  [3] Arena (copy)
        --  [4] FlappyChicken (copy)
        --  [5] arg33 (copy)
        --  [6] t_16 (copy)

        local maximum_8 = math.max(0.36 - v113 * 0.006, 0.27)
        local v123 = math.random()
        local t_17 = { x = nil, gy = nil, gap = nil, scored = false }
        local AbsoluteSize_1 = Arena.AbsoluteSize
        local v124 = 0.12 + v123 * (Scale - 0.24 - maximum_8)
        v123 = AbsoluteSize_1.Y > 0 and AbsoluteSize_1.X / AbsoluteSize_1.Y or 1.6
        t_17.x, t_17.gy, t_17.gap = v123 + 0.13, v124, maximum_8
        local v125 = FlappyChicken.Post:Clone()
        local Cap_1 = v125:FindFirstChild("Cap")

        if Cap_1 then
            Cap_1.AnchorPoint = Vector2.new(0.5, 1)
            Cap_1.Position = UDim2.fromScale(0.5, 1)
        end

        v125.Parent = arg33.layer
        t_17.top = v125
        local v126 = FlappyChicken.Post:Clone()
        local Cap_2 = v126:FindFirstChild("Cap")

        if Cap_2 then
            Cap_2.AnchorPoint = Vector2.new(0.5, 0)
            Cap_2.Position = UDim2.fromScale(0.5, 0)
        end

        v126.Parent = arg33.layer
        t_17.bottom = v126
        table.insert(t_16, t_17)
    end

    local function draw() -- line: 685
        -- upvalues:
        --  [1] Arena (copy)
        --  [2] v120 (copy)
        --  [3] v117 (ref)
        --  [4] v118 (ref)
        --  [5] t_16 (copy)
        --  [6] Scale (copy)

        local AbsoluteSize_2 = Arena.AbsoluteSize
        local v127 = AbsoluteSize_2.Y > 0 and AbsoluteSize_2.X / AbsoluteSize_2.Y or 1.6
        v120.Position = UDim2.fromScale(0.3 / v127, v117)
        v120.Rotation = math.clamp(v118 * 55, -30, 70)

        for _, val_1 in t_16 do
            val_1.top.Position = UDim2.fromScale(val_1.x / v127, 0)
            val_1.top.Size = UDim2.fromScale(0.13 / v127, val_1.gy)
            val_1.bottom.Position = UDim2.fromScale(val_1.x / v127, val_1.gy + val_1.gap)
            val_1.bottom.Size = UDim2.fromScale(0.13 / v127, Scale - val_1.gy - val_1.gap)
        end
    end

    local function die() -- line: 696
        -- upvalues:
        --  [1] v114 (ref)
        --  [2] arg33 (copy)
        --  [3] v120 (copy)
        --  [4] v113 (ref)
        --  [5] t_16 (copy)
        --  [6] v117 (ref)
        --  [7] v118 (ref)
        --  [8] v119 (ref)
        --  [9] draw (copy)

        if not v114 then
            return
        end

        v114 = false
        arg33.sound("Impact", 0.5)
        v120.Rotation = 90
        task.delay(0.5, arg33.lose, v113, function() -- line: 703
            -- upvalues:
            --  [1] t_16 (ref)
            --  [2] v117 (ref)
            --  [3] v118 (ref)
            --  [4] v119 (ref)
            --  [5] draw (ref)
            --  [6] v114 (ref)

            for index_1 = #t_16, 1, -1 do
                local v130 = t_16[index_1]

                if v130.x < 1.2 then
                    v130.top:Destroy()
                    v130.bottom:Destroy()
                    table.remove(t_16, index_1)
                end
            end

            v117, v118 = 0.45, -0.82
            v119 = 1
            draw()
            v114 = true
        end)
    end

    local RenderSteppedConnection_2 = RunService.RenderStepped:Connect(function(deltaTime_1: number) -- line: 718
        -- upvalues:
        --  [1] v114 (ref)
        --  [2] v118 (ref)
        --  [3] v117 (ref)
        --  [4] v119 (ref)
        --  [5] spawnPipe (copy)
        --  [6] t_16 (copy)
        --  [7] v113 (ref)
        --  [8] arg33 (copy)
        --  [9] die (copy)
        --  [10] Scale (copy)
        --  [11] draw (copy)

        if not v114 then
            return
        end

        deltaTime_1 = math.min(deltaTime_1, 0.05)
        v118 += 2.7 * deltaTime_1
        v117 += v118 * deltaTime_1
        v119 -= deltaTime_1

        if v119 <= 0 then
            spawnPipe()
            v119 = 1.55
        end

        for index_2 = #t_16, 1, -1 do
            local v131 = t_16[index_2]
            v131.x -= 0.55 * deltaTime_1

            if not v131.scored and v131.x + 0.13 < 0.3 then
                v131.scored = true
                v113 += 1
                arg33.setScore(v113)
                arg33.sound("Pop", 0.5, 1.3)
            end

            if v131.x < -0.23 then
                v131.top:Destroy()
                v131.bottom:Destroy()
                table.remove(t_16, index_2)
            end

            if
                0.345 > v131.x
                and 0.255 < v131.x + 0.13
                and (v117 - 0.045 < v131.gy or v117 + 0.045 > v131.gy + v131.gap)
            then
                die()
            end
        end

        if v117 + 0.045 >= Scale or v117 - 0.045 <= 0 then
            v117 = math.clamp(v117, 0.045, Scale - 0.045)
            die()
        end

        draw()
    end)
    draw()
    local t_18 = {}

    function t_18.tap() -- line: 756
        -- upvalues:
        --  [1] v114 (ref)
        --  [2] v118 (ref)
        --  [3] arg33 (copy)

        if v114 then
            v118 = -0.82
            arg33.sound("Swing", 0.35, 1.3)
        end
    end

    function t_18.stop() -- line: 762
        -- upvalues:
        --  [1] v114 (ref)
        --  [2] RenderSteppedConnection_2 (copy)

        v114 = false
        RenderSteppedConnection_2:Disconnect()
    end

    return t_18
end

local _ = function(arg36) --[[ headshot ]] -- line: 770
    return ("rbxthumb://type=AvatarHeadShot&id=%d&w=48&h=48"):format(arg36)
end

local color_1 = Color3.fromRGB(255, 214, 40)
local t_19 = { color_1, Color3.fromRGB(220, 225, 235), Color3.fromRGB(230, 140, 60) }
local v132 = 0

local function loadBoard(arg37) -- line: 776
    -- upvalues:
    --  [1] Key (ref)
    --  [2] v132 (ref)
    --  [3] v5 (copy)
    --  [4] MiniGameUI_m (copy)
    --  [5] LocalPlayer (copy)
    --  [6] t_2 (copy)
    --  [7] invoke (copy)
    --  [8] t_19 (copy)

    Key = arg37
    v132 += 1
    local v133 = v132

    for key_6, val_2 in v5.Tabs do
        MiniGameUI_m.setButtonColors(
            val_2,
            if key_6 ~= arg37 then MiniGameUI_m.Colors.grey else MiniGameUI_m.Colors.orange or MiniGameUI_m.Colors.grey
        )
    end

    for _, child_4 in v5.List:GetChildren() do
        if child_4:IsA("GuiObject") then
            child_4:Destroy()
        end
    end

    v5.Status.Text = "Loading..."
    v5.Status.Visible = true
    v5.You.Rank.Text = "-"
    v5.You.Name.Text = "You (" .. LocalPlayer.Name .. ")"
    v5.You.Score.Text = tostring(t_2[arg37] or 0)
    v5.You.Head.Image = ("rbxthumb://type=AvatarHeadShot&id=%d&w=48&h=48"):format(
        LocalPlayer.UserId
    )
    local v135 = invoke("Leaderboard", arg37)

    if v133 ~= v132 then
        return
    end

    if not v135 then
        v5.Status.Text = "Couldn't load the leaderboard"

        return
    end

    v133 = v135.Rows or {}
    local Status = v5.Status
    Status.Visible = #v133 == 0
    local v137
    v5.Status.Text, v137 = "No scores yet: be the first!", v133

    for key_8, val_3 in v137 do
        local v138 = v5.RowTemplate:Clone()
        v138.Name = "Row" .. key_8
        v138.LayoutOrder = key_8
        v138.Visible = true
        v138.Txt_Rank.Text = "#" .. key_8
        v138.Txt_Name.Text = val_3.Name or "?"
        v138.Txt_Score.Text = tostring(val_3.Score)
        v138.Head.Image = ("rbxthumb://type=AvatarHeadShot&id=%d&w=48&h=48"):format(val_3.UserId)

        if t_19[key_8] then
            v138.Outline.Color = t_19[key_8]
            v138.Txt_Rank.TextColor3 = t_19[key_8]
        end

        v138.Parent = v5.List
    end

    v133 = v135.You or {}
    local Rank = v5.You.Rank
    Rank.Text = v133.Rank and "#" .. v133.Rank or "-"
    v5.You.Score.Text = tostring(v133.Score or 0)
end

local function openWindow() -- line: 826
    -- upvalues:
    --  [1] v10 (ref)
    --  [2] LocalPlayer (copy)
    --  [3] v17 (ref)
    --  [4] ContextActionService (copy)
    --  [5] v12 (ref)
    --  [6] v5 (copy)
    --  [7] v11 (ref)
    --  [8] MiniGameConfig_m (copy)
    --  [9] usingGamepad (copy)
    --  [10] GuiService (copy)
    --  [11] refreshBests (copy)
    --  [12] TweenService (copy)
    --  [13] ShopFrame (copy)
    --  [14] udim2_1 (copy)

    if v10 then
        return
    end

    v10 = true
    LocalPlayer:SetAttribute("MenuOpen", true)

    if v17 then
        v17()
    end

    ContextActionService:UnbindAction("MiniGameTap")

    if v12 then
        local v140 = v12
        v12 = nil
        pcall(v140.stop)
    end

    for _, child_5 in v5.Layer:GetChildren() do
        child_5:Destroy()
    end

    v11 = nil
    v5.Menu.Visible = true
    v5.Board.Visible = false
    v5.Play.Visible = false
    local v141 = v5.Cards[MiniGameConfig_m.Games[1].Key]
    local v142 = v141

    if v142 then
        v142 = v141.Button
    end

    if v142 and usingGamepad() then
        GuiService.SelectedObject = v142
    end

    task.spawn(refreshBests)
    TweenService:Create(
        ShopFrame,
        TweenInfo.new(0.3, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
        { Position = udim2_1 }
    ):Play()
end

local function closeWindow() -- line: 837
    -- upvalues:
    --  [1] v10 (ref)
    --  [2] LocalPlayer (copy)
    --  [3] v17 (ref)
    --  [4] ContextActionService (copy)
    --  [5] v12 (ref)
    --  [6] TweenService (copy)
    --  [7] ShopFrame (copy)
    --  [8] udim2 (copy)

    if not v10 then
        return
    end

    v10 = false
    LocalPlayer:SetAttribute("MenuOpen", nil)

    if v17 then
        v17()
    end

    ContextActionService:UnbindAction("MiniGameTap")

    if v12 then
        local v145 = v12
        v12 = nil
        pcall(v145.stop)
    end

    TweenService:Create(
        ShopFrame,
        TweenInfo.new(0.3, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
        { Position = udim2 }
    ):Play()
end

local BtnClose = ShopFrame:WaitForChild("Header"):WaitForChild("Btn_Close")
BtnClose.MouseButton1Click:Connect(function() -- line: 848
    -- upvalues:
    --  [1] sound (copy)
    --  [2] closeWindow (copy)

    sound("Click")
    closeWindow()
end)
animateButton(BtnClose)

for key_10, val_4 in v5.Cards do
    val_4.Button.Activated:Connect(function() -- line: 855
        -- upvalues:
        --  [1] sound (copy)
        --  [2] openGame (copy)
        --  [3] key_10 (copy)

        sound("Click")
        openGame(key_10)
    end)
    val_4.Button.MouseEnter:Connect(function() -- line: 859
        -- upvalues:
        --  [1] TweenService (copy)
        --  [2] val_4 (copy)

        TweenService:Create(val_4.Scale, TweenInfo.new(0.12), { Scale = 1.04 }):Play()
    end)
    val_4.Button.MouseLeave:Connect(function() -- line: 862
        -- upvalues:
        --  [1] TweenService (copy)
        --  [2] val_4 (copy)

        TweenService:Create(val_4.Scale, TweenInfo.new(0.12), { Scale = 1 }):Play()
    end)
end

RunService.RenderStepped:Connect(function(deltaTime_3: number) -- line: 866
    -- upvalues:
    --  [1] v10 (ref)
    --  [2] v5 (copy)

    if v10 and v5.Menu.Visible then
        for _, val_5 in v5.Cards do
            if val_5.Sunburst then
                val_5.Sunburst.Rotation = (val_5.Sunburst.Rotation + deltaTime_3 * 12) % 360
            end
        end
    end
end)
v5.BoardBtn.Activated:Connect(function() -- line: 876
    -- upvalues:
    --  [1] sound (copy)
    --  [2] v5 (copy)
    --  [3] Key (ref)
    --  [4] usingGamepad (copy)
    --  [5] GuiService (copy)
    --  [6] loadBoard (copy)

    sound("Click")
    v5.Menu.Visible = false
    v5.Board.Visible = true
    v5.Play.Visible = false
    local v150 = v5.Tabs[Key]

    if v150 and usingGamepad() then
        GuiService.SelectedObject = v150
    end

    task.spawn(loadBoard, Key)
end)
v5.Back.Activated:Connect(function() -- line: 882
    -- upvalues:
    --  [1] sound (copy)
    --  [2] v5 (copy)

    sound("Click")
    v5.Menu.Visible = true
    v5.Board.Visible = false
    v5.Play.Visible = false
end)

for key_12, val_6 in v5.Tabs do
    val_6.Activated:Connect(function() -- line: 887
        -- upvalues:
        --  [1] key_12 (copy)
        --  [2] Key (ref)
        --  [3] v5 (copy)
        --  [4] sound (copy)
        --  [5] loadBoard (copy)

        if key_12 ~= Key or v5.Status.Text == "Couldn't load the leaderboard" then
            sound("Click")
            task.spawn(loadBoard, key_12)
        end
    end)
end

v5.Quit.Activated:Connect(function() -- line: 895
    -- upvalues:
    --  [1] sound (copy)
    --  [2] v17 (ref)
    --  [3] ContextActionService (copy)
    --  [4] v12 (ref)
    --  [5] v5 (copy)
    --  [6] v11 (ref)
    --  [7] MiniGameConfig_m (copy)
    --  [8] usingGamepad (copy)
    --  [9] GuiService (copy)

    sound("Click")

    if v17 then
        v17()
    end

    ContextActionService:UnbindAction("MiniGameTap")

    if v12 then
        local v151 = v12
        v12 = nil
        pcall(v151.stop)
    end

    for _, child_6 in v5.Layer:GetChildren() do
        child_6:Destroy()
    end

    v11 = nil
    v5.Menu.Visible = true
    v5.Board.Visible = false
    v5.Play.Visible = false
    local v152 = v5.Cards[MiniGameConfig_m.Games[1].Key]
    local v153 = v152

    if v153 then
        v153 = v152.Button
    end

    if v153 and usingGamepad() then
        GuiService.SelectedObject = v153
    end
end)
v5.Tap.InputBegan:Connect(function(input_1: InputObject) -- line: 900
    -- upvalues:
    --  [1] v12 (ref)

    if
        (if input_1.UserInputState ~= Enum.UserInputState.Begin then false else input_1.UserInputType == Enum.UserInputType.MouseButton1 or input_1.UserInputType == Enum.UserInputType.Touch)
        and v12
        and v12.tap
    then
        v12.tap()
    end
end)
Overlay.Primary.Activated:Connect(function() -- line: 905
    -- upvalues:
    --  [1] sound (copy)
    --  [2] v19 (ref)

    sound("Click")

    if v19 then
        v19()
    end
end)
Overlay.Secondary.Activated:Connect(function() -- line: 911
    -- upvalues:
    --  [1] sound (copy)
    --  [2] v17 (ref)
    --  [3] ContextActionService (copy)
    --  [4] v12 (ref)
    --  [5] v5 (copy)
    --  [6] v11 (ref)
    --  [7] MiniGameConfig_m (copy)
    --  [8] usingGamepad (copy)
    --  [9] GuiService (copy)

    sound("Click")

    if v17 then
        v17()
    end

    ContextActionService:UnbindAction("MiniGameTap")

    if v12 then
        local v155 = v12
        v12 = nil
        pcall(v155.stop)
    end

    for _, child_7 in v5.Layer:GetChildren() do
        child_7:Destroy()
    end

    v11 = nil
    v5.Menu.Visible = true
    v5.Board.Visible = false
    v5.Play.Visible = false
    local v156 = v5.Cards[MiniGameConfig_m.Games[1].Key]
    local v157 = v156

    if v157 then
        v157 = v156.Button
    end

    if v157 and usingGamepad() then
        GuiService.SelectedObject = v157
    end
end)

for _, val_7 in { v5.BoardBtn, v5.Back, v5.Quit, Overlay.Primary, Overlay.Secondary } do
    animateButton(val_7)
end

for _, val_8 in v5.Tabs do
    animateButton(val_8)
end

task.spawn(function() -- line: 923
    -- upvalues:
    --  [1] PlayerGui (copy)
    --  [2] sound (copy)
    --  [3] v10 (ref)
    --  [4] closeWindow (copy)
    --  [5] openWindow (copy)

    local HudButtons = PlayerGui:WaitForChild("HudButtons", 60)
    local v158 = HudButtons

    if v158 then
        v158 = HudButtons:WaitForChild("TrainingTiles", 30)
    end

    local v159 = v158

    if v159 then
        v159 = v158:WaitForChild("Btn_MiniGames", 10)
    end

    v158 = v159

    if v158 then
        v158.Activated:Connect(function() -- line: 928
            -- upvalues:
            --  [1] sound (ref)
            --  [2] v10 (ref)
            --  [3] closeWindow (ref)
            --  [4] openWindow (ref)

            sound("Click")

            if v10 then
                closeWindow()

                return
            end

            openWindow()
        end)
    end
end)
LocalPlayer.CharacterAdded:Connect(function() -- line: 939
    -- upvalues:
    --  [1] closeWindow (copy)

    closeWindow()
end)
