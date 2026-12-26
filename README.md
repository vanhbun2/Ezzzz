local cloneref = cloneref or function(o) return o end
local function GetService(name)
	return cloneref(game:GetService(name))
end

local Players = GetService("Players")
local RunService = GetService("RunService")
local UserInputService = GetService("UserInputService")
local TweenService = GetService("TweenService")
local Lighting = GetService("Lighting")
local LocalPlayer = Players.LocalPlayer

local GuiService
pcall(function() GuiService = GetService("GuiService") end)

local WindUI = {
	Version = "1.0.0",
	Name = "LiquidGlass",
	Themes = {},
	ThemeOrder = {},
	Theme = nil,
	CurrentThemeName = "Dark",
	Windows = {},
	Window = nil,
	Options = {},
	Transparency = 0.5,
	Acrylic = false,
	NotificationLower = false,
	Font = "BuilderSans",
	Connections = {},
	Unloaded = false,
}

local function Connect(signal, fn)
	local c = signal:Connect(fn)
	table.insert(WindUI.Connections, c)
	return c
end

local function SafeCall(fn, ...)
	if type(fn) ~= "function" then return end
	local ok, err = pcall(fn, ...)
	if not ok then
		warn("[LiquidGlass] callback error: " .. tostring(err))
	end
	return ok, err
end

local function Find(list, value)
	for i, v in ipairs(list) do
		if v == value then return i end
	end
	return nil
end

local function Clamp01(x)
	if x < 0 then return 0 elseif x > 1 then return 1 end
	return x
end

local function ToColor(c, fallback)
	if typeof(c) == "Color3" then return c end
	if type(c) == "string" then
		local ok, col = pcall(Color3.fromHex, c)
		if ok and col then return col end
	end
	return fallback
end

local function GetInset()
	if GuiService then
		local ok, a = pcall(function() return GuiService:GetGuiInset() end)
		if ok and typeof(a) == "Vector2" then return a end
	end
	return Vector2.new(0, 0)
end

local function MousePos()
	local ok, m = pcall(function() return UserInputService:GetMouseLocation() end)
	if not ok or typeof(m) ~= "Vector2" then return Vector2.new(0, 0) end
	return m - GetInset()
end

local function IsTouch()
	local ok, t = pcall(function()
		return UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled
	end)
	return ok and t or false
end

local function IsClick(input)
	return input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch
end

local FontCache = {}
local function GetFont(weight)
	weight = weight or "Medium"
	local key = WindUI.Font .. "/" .. weight
	if FontCache[key] ~= nil then return FontCache[key] or nil end
	local ok, f = pcall(function()
		local w = Enum.FontWeight[weight]
		if WindUI.Font:find("rbxasset") then
			return Font.new(WindUI.Font, w)
		end
		return Font.fromName(WindUI.Font, w)
	end)
	if not ok or not f then
		ok, f = pcall(function()
			return Font.new("rbxasset://fonts/families/GothamSSm.json", Enum.FontWeight[weight])
		end)
	end
	FontCache[key] = (ok and f) or false
	return FontCache[key] or nil
end

local Springs = {}
local SpringHooks = {}

local function Pack(v)
	local t = typeof(v)
	if t == "number" then return { v }, t
	elseif t == "UDim2" then return { v.X.Scale, v.X.Offset, v.Y.Scale, v.Y.Offset }, t
	elseif t == "Color3" then return { v.R, v.G, v.B }, t
	elseif t == "Vector2" then return { v.X, v.Y }, t
	elseif t == "UDim" then return { v.Scale, v.Offset }, t
	end
	return nil, t
end

local function Unpack(a, t)
	if t == "number" then return a[1]
	elseif t == "UDim2" then return UDim2.new(a[1], a[2], a[3], a[4])
	elseif t == "Color3" then return Color3.new(Clamp01(a[1]), Clamp01(a[2]), Clamp01(a[3]))
	elseif t == "Vector2" then return Vector2.new(a[1], a[2])
	elseif t == "UDim" then return UDim.new(a[1], a[2])
	end
end

local function Spring(obj, props, freq, damp)
	if obj == nil then return end
	freq = freq or 4
	damp = damp or 1
	local states = Springs[obj]
	for prop, goal in pairs(props) do
		local g, t = Pack(goal)
		if not g then
			if states then states[prop] = nil end
			obj[prop] = goal
		else
			if not states then
				states = {}
				Springs[obj] = states
			end
			local st = states[prop]
			if not st or st.t ~= t then
				local cur = Pack(obj[prop])
				st = { x = cur or g, v = {}, t = t }
				for i = 1, #g do st.v[i] = 0 end
				states[prop] = st
			end
			st.g = g
			st.f = freq
			st.d = damp
		end
	end
end

local function Set(obj, props)
	local states = Springs[obj]
	for prop, v in pairs(props) do
		if states then states[prop] = nil end
		obj[prop] = v
	end
end

local function StepSprings(dt)
	if dt > 0.05 then dt = 0.05 end
	for obj, states in pairs(Springs) do
		for prop, st in pairs(states) do
			local w = 6.283185 * st.f
			local k, c = w * w, 2 * st.d * w
			local n = math.max(1, math.ceil(dt * 240), math.ceil(dt * w * 2))
			local h = dt / n
			local x, v, g = st.x, st.v, st.g
			local done = true
			for i = 1, #g do
				local xi, vi, gi = x[i], v[i], g[i]
				for _ = 1, n do
					vi = vi + (-k * (xi - gi) - c * vi) * h
					xi = xi + vi * h
				end
				if math.abs(xi - gi) > 1e-3 or math.abs(vi) > 1e-2 then
					done = false
				end
				x[i], v[i] = xi, vi
			end
			local value
			if done then
				value = Unpack(g, st.t)
				states[prop] = nil
			else
				value = Unpack(x, st.t)
			end
			if not pcall(function() obj[prop] = value end) then
				states[prop] = nil
			end
		end
		local hook = SpringHooks[obj]
		if hook then hook(obj) end
		if next(states) == nil then
			Springs[obj] = nil
		end
	end
end

Connect(RunService.RenderStepped, function(dt) StepSprings(dt) end)

local function Tween(obj, info, props)
	local states = Springs[obj]
	if states then
		for p in pairs(props) do states[p] = nil end
	end
	if type(info) == "number" then
		info = TweenInfo.new(info, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
	end
	local tw = TweenService:Create(obj, info, props)
	tw:Play()
	return tw
end

local Bindings = {}
local ThemeListeners = {}

local function Resolve(key, theme)
	theme = theme or WindUI.Theme
	if type(key) == "function" then return key(theme) end
	return theme[key]
end

local function Bind(inst, map)
	local b = Bindings[inst]
	if not b then
		b = {}
		Bindings[inst] = b
	end
	for prop, key in pairs(map) do
		b[prop] = key
		local v = Resolve(key)
		if v ~= nil then
			if Springs[inst] then Springs[inst][prop] = nil end
			inst[prop] = v
		end
	end
end

local function Restyle(inst, freq, damp)
	local b = Bindings[inst]
	if not b then return end
	local goals = {}
	for prop, key in pairs(b) do
		local v = Resolve(key)
		if v ~= nil then
			if Pack(v) then
				goals[prop] = v
			else
				Set(inst, { [prop] = v })
			end
		end
	end
	Spring(inst, goals, freq or 5, damp or 1)
end

local function ApplyTheme(instant)
	for inst in pairs(Bindings) do
		local alive = true
		if typeof(inst) == "Instance" then
			alive = inst.Parent ~= nil
		end
		if not alive then
			Bindings[inst] = nil
		elseif instant then
			for prop, key in pairs(Bindings[inst]) do
				local v = Resolve(key)
				if v ~= nil then Set(inst, { [prop] = v }) end
			end
		else
			Restyle(inst, 1.8, 1)
		end
	end
	for _, fn in ipairs(ThemeListeners) do
		task.spawn(SafeCall, fn, WindUI.CurrentThemeName)
	end
end

local function Create(class, props, children)
	local inst = Instance.new(class)
	local parent, theme
	if props then
		for k, v in pairs(props) do
			if k == "Parent" then
				parent = v
			elseif k == "Theme" then
				theme = v
			elseif k == "Font" and type(v) == "string" then
				local f = GetFont(v)
				if f then inst.FontFace = f end
			else
				inst[k] = v
			end
		end
	end
	if theme then Bind(inst, theme) end
	if children then
		for _, c in ipairs(children) do c.Parent = inst end
	end
	if parent then inst.Parent = parent end
	return inst
end

local function Corner(r, parent)
	return Create("UICorner", { CornerRadius = typeof(r) == "UDim" and r or UDim.new(0, r or 10), Parent = parent })
end

local function Padding(t, b, l, r, parent)
	return Create("UIPadding", {
		PaddingTop = UDim.new(0, t or 0), PaddingBottom = UDim.new(0, b or 0),
		PaddingLeft = UDim.new(0, l or 0), PaddingRight = UDim.new(0, r or 0),
		Parent = parent,
	})
end

local function List(parent, pad, horizontal, props)
	local p = {
		SortOrder = Enum.SortOrder.LayoutOrder,
		Padding = UDim.new(0, pad or 0),
		FillDirection = horizontal and Enum.FillDirection.Horizontal or Enum.FillDirection.Vertical,
		Parent = parent,
	}
	if props then for k, v in pairs(props) do p[k] = v end end
	return Create("UIListLayout", p)
end

local function NS(points)
	local kps = {}
	for _, p in ipairs(points) do
		table.insert(kps, NumberSequenceKeypoint.new(p[1], p[2]))
	end
	return NumberSequence.new(kps)
end

local function CS(points)
	local kps = {}
	for _, p in ipairs(points) do
		table.insert(kps, ColorSequenceKeypoint.new(p[1], p[2]))
	end
	return ColorSequence.new(kps)
end

local function AccentSequence(theme)
	theme = theme or WindUI.Theme
	return CS({ { 0, theme.Accent }, { 1, theme.Accent2 } })
end

local IconMap = {
	["check"]=10709790644,["x"]=10747384394,["chevron-down"]=10709790948,
	["chevron-right"]=10709791437,["chevron-left"]=10709791281,["chevron-up"]=10709791523,
	["info"]=10723415903,["alert-triangle"]=10709753149,["alert-circle"]=10709752996,
	["check-circle"]=10709790387,["x-circle"]=10747383819,["lock"]=10723434711,
	["settings"]=10734950309,["home"]=10723407389,["user"]=10747373176,
	["users"]=10747373426,["sword"]=10734975486,["swords"]=10734975692,
	["shield"]=10734951847,["zap"]=nil,["target"]=10734977012,
	["eye"]=10723346959,["eye-off"]=10723346871,["search"]=10734943674,
	["copy"]=10709812159,["trash"]=10747362393,["save"]=10734941499,
	["download"]=10723344270,["upload"]=10747366434,["refresh-cw"]=10734933222,
	["play"]=10734923549,["pause"]=10734919336,["stop-circle"]=10734972621,
	["map"]=10734886202,["map-pin"]=10734886004,["compass"]=10709811445,
	["clock"]=10709805144,["timer"]=10734984606,["calendar"]=10709789505,
	["star"]=10734966248,["heart"]=10723406885,["flame"]=10723376114,
	["crown"]=10709818626,["trophy"]=10747363809,["medal"]=10734887072,
	["rocket"]=10734934585,["plane"]=10734922971,["car"]=10709789810,
	["gamepad"]=10723395457,["joystick"]=10723416527,["keyboard"]=10723416765,
	["mouse"]=10734898592,["wifi"]=10747382504,["wifi-off"]=10747382268,
	["signal"]=10734961133,["server"]=10734949856,["database"]=10709818996,
	["cpu"]=10709813383,["hard-drive"]=10723405749,["monitor"]=10734896881,
	["smartphone"]=10734963940,["tablet"]=10734976394,["laptop"]=10723423881,
	["box"]=10709782497,["package"]=10734909540,["gift"]=10723396402,
	["shopping-cart"]=10734952479,["wallet"]=10747376205,["coins"]=10709811110,
	["dollar-sign"]=10723343958,["banknote"]=10709770178,["credit-card"]=nil,
	["code"]=10709810463,["terminal"]=10734982144,["bug"]=10709782845,
	["wrench"]=10747383470,["hammer"]=10723405360,["cog"]=10709810948,
	["sliders"]=10734963400,["sliders-horizontal"]=10734963191,
	["toggle-left"]=10734984834,["toggle-right"]=10734985040,
	["power"]=10734930466,["power-off"]=10734930257,
	["log-in"]=10723434830,["log-out"]=10723434906,
	["volume"]=10747376008,["volume-x"]=10747375880,["music"]=10734905958,
	["camera"]=10709789686,["image"]=10723415040,["video"]=10747374938,
	["file"]=10723374641,["folder"]=10723387563,["folder-open"]=10723386277,
	["edit"]=10734883598,["trash-2"]=10747362241,["plus"]=10734924532,
	["minus"]=10734896206,["arrow-up"]=10709768939,["arrow-down"]=10709767827,
	["arrow-left"]=10709768114,["arrow-right"]=10709768347,
	["sun"]=10734974297,["moon"]=10734897102,["cloud"]=10709806740,
	["droplet"]=10723344432,["wind"]=10747382750,["snowflake"]=10734964600,
	["fire"]=nil,["skull"]=10734962068,["ghost"]=10723396107,
	["anchor"]=10709761530,["sailboat"]=10734941354,["ship"]=nil,
	["key"]=10723416652,["unlock"]=10747366027,["shield-check"]=10734951367,
	["shield-alert"]=10734951173,["badge-check"]=nil,["verified"]=10747374131,
	["sparkles"]=nil,["wand"]=10747376565,["flask-conical"]=10734883986,
	["dna"]=nil,["microscope"]=10734889106,["stethoscope"]=10734966384,
	["heart-pulse"]=10723406795,["activity"]=10709752035,["gauge"]=10723395708,
	["bar-chart"]=10709773755,["trending-up"]=10747363465,["trending-down"]=10747363205,
	["list"]=10723433811,["layout-grid"]=10723424838,["layout-list"]=10723424963,
	["grid"]=10723404936,["layers"]=10723424505,["component"]=10709811595,
	["link"]=10723426722,["unlink"]=10747365771,["share"]=10734950813,
	["send"]=10734943902,["mail"]=10734885430,["message-circle"]=10734888000,
	["message-square"]=10734888228,["bell"]=10709775704,["bell-ring"]=10709775560,
	["bookmark"]=10709782154,["tag"]=10734976528,["hash"]=10723405975,
	["at-sign"]=10709769286,["percent"]=10734919919,["sigma"]=10734954538,
	["infinity"]=10723415766,["help-circle"]=10723406988,["quote"]=10734931234,
	["eye"]=10723346959,["fingerprint"]=10723375250,["scan"]=10734942565,
	["qr-code"]=nil,["barcode"]=10747360675,["focus"]=10723377537,
	["crosshair"]=10709818534,["move"]=10734900011,["hand"]=10723405649,
	["pointer"]=10734929723,["grab"]=10723404472,
	["zoom-in"]=10747384552,["zoom-out"]=10747384679,["maximize"]=10734886735,
	["minimize"]=10734895698,["expand"]=10723346553,["shrink"]=10734953073,
	["rotate-cw"]=10734940654,["rotate-ccw"]=10734940376,["refresh-ccw"]=10734933056,
	["undo"]=10747365484,["redo"]=10734932822,["repeat"]=10734933966,
	["shuffle"]=10734953451,["skip-back"]=10734961526,["skip-forward"]=10734961809,
	["rewind"]=10734934347,["fast-forward"]=10723354521,
	["circle"]=10709798174,["square"]=10734965702,["triangle"]=10747363621,
	["hexagon"]=10723407092,["octagon"]=10734907361,["diamond"]=10709819149,
	["plus-circle"]=10734923868,["minus-circle"]=10734895856,
	["plus-square"]=10734924219,["minus-square"]=10734896029,
	["check-square"]=10709790537,["x-square"]=10747384217,
	["alert-octagon"]=10709753064,["alert-circle"]=10709752996,
	["ban"]=nil,["slash"]=10734962600,["cross"]=10709818399,
	["sparkle"]=nil,["star-half"]=10734965897,["star-off"]=10734966097,
	["award"]=10709769406,["gem"]=10723396000,["gift-card"]=10723396225,
	["ticket"]=10734983868,["coupon"]=nil,["receipt"]=nil,
	["calculator"]=10709783311,["ruler"]=10734941018,["scale"]=10734941912,
	["thermometer"]=10734983134,["battery"]=10709774640,["battery-full"]=10709774206,
	["battery-low"]=10709774370,["battery-charging"]=10709774068,
	["plug"]=nil,["plug-zap"]=nil,["usb"]=10747366606,["bluetooth"]=10709776655,
	["headphones"]=10723406165,["speaker"]=10734965419,["mic"]=10734888864,
	["mic-off"]=10734888646,["radio"]=10734931596,["podcast"]=10734929553,
	["tv"]=10747364593,["tv-2"]=10747364302,["cast"]=10709790097,
	["airplay"]=10709752254,["projector"]=nil,["clapperboard"]=10709798350,
	["film"]=10723374981,["theater"]=nil,["drama"]=nil,
	["palette"]=10734910430,["brush"]=10709782758,["paintbrush"]=10734910187,
	["pencil"]=10734919691,["pen-tool"]=10734919503,["highlighter"]=10723407192,
	["eraser"]=10723346158,["type"]=10747364761,["bold"]=10747813908,
	["italic"]=10723416195,["underline"]=10747365191,["strikethrough"]=10734973290,
	["align-left"]=10709759764,["align-center"]=10709753570,["align-right"]=10709759895,
	["align-justify"]=10709759610,["list-ordered"]=10723427199,["list-checks"]=10734884548,
	["indent"]=10723415494,["outdent"]=10734907933,["wrap-text"]=10747383065,
	["heading"]=nil,["text-cursor"]=10734982395,["text-cursor-input"]=10734982297,
	["case-sensitive"]=nil,["case-lower"]=nil,["case-upper"]=nil,
	["quote"]=10734931234,["superscript"]=10734974850,["subscript"]=10734973457,
	["code-2"]=10709807111,["curly-braces"]=10709818847,["binary"]=10709776050,
	["braces"]=nil,["brackets"]=nil,["parentheses"]=nil,
	["equals"]=nil,["not-equal"]=nil,["divide"]=10723343805,
	["divide-circle"]=10723343636,["divide-square"]=10723343737,
	["pi"]=nil,["radical"]=nil,["angle"]=nil,["triangle-right"]=nil,
	["dot"]=nil,["more-horizontal"]=10734897250,["more-vertical"]=10734897387,
	["grip-horizontal"]=10723405089,["grip-vertical"]=10723405236,
	["ellipsis"]=nil,["ellipsis-vertical"]=nil,
	["menu"]=10734887784,["sidebar"]=10734954301,["sidebar-open"]=10734954000,
	["sidebar-close"]=10734953715,["panel-left"]=nil,["panel-right"]=nil,
	["layout"]=10723425376,["layout-dashboard"]=10723424646,
	["layout-template"]=10723425187,["columns"]=10709811261,
	["rows"]=nil,["table"]=10734976230,["table-2"]=10734976097,
	["kanban"]=nil,["trello"]=nil,["notion"]=nil,
	["figma"]=10723354801,["framer"]=10723394565,["codepen"]=10709810534,
	["codesandbox"]=10709810676,["git-branch"]=10723396676,
	["git-branch-plus"]=10723396542,["git-commit"]=10723396812,
	["git-compare"]=10723396954,["git-fork"]=10723397049,
	["git-merge"]=10723397165,["git-pull-request"]=10723397431,
	["git-pull-request-closed"]=10723397268,["git-pull-request-draft"]=10734884302,
	["github"]=nil,["gitlab"]=nil,["bitbucket"]=nil,
	["slack"]=10734962339,["discord"]=nil,["twitter"]=nil,
	["facebook"]=nil,["instagram"]=nil,["linkedin"]=nil,
	["youtube"]=nil,["twitch"]=nil,["reddit"]=nil,
	["chrome"]=10709797725,["firefox"]=nil,["safari"]=nil,
	["edge"]=nil,["opera"]=nil,["brave"]=nil,
	["apple"]=10709761889,["android"]=nil,["windows"]=nil,
	["linux"]=nil,["terminal-square"]=10734981995,
	["command"]=10709811365,["option"]=10734907649,
	["shift"]=nil,["ctrl"]=nil,["alt"]=nil,["meta"]=nil,
	["printer"]=10734930632,["scanner"]=nil,["fax"]=nil,
	["phone"]=10734921524,["phone-call"]=10734920305,
	["phone-off"]=10734921077,["phone-incoming"]=10734920694,
	["phone-outgoing"]=10734921288,["phone-missed"]=10734920845,
	["phone-forwarded"]=10734920508,["voicemail"]=10747375281,
	["at-sign"]=10709769286,["hash"]=10723405975,
	["percent"]=10734919919,["ampersand"]=nil,["asterisk"]=10709769095,
	["copyright"]=10709812311,["copyleft"]=10709812251,["registered"]=nil,
	["trademark"]=nil,["creative-commons"]=nil,
	["badge"]=nil,["badge-alert"]=nil,["badge-check"]=nil,
	["badge-dollar-sign"]=nil,["badge-percent"]=nil,
	["user-check"]=10747371901,["user-cog"]=10747372167,
	["user-minus"]=10747372346,["user-plus"]=10747372702,
	["user-x"]=10747372992,["user-circle"]=nil,
	["users"]=10747373426,["contact"]=10709811834,
	["id-card"]=nil,["passport"]=nil,["badge"]=nil,
	["baby"]=10709769732,["person-standing"]=10734920149,
	["accessibility"]=10709751939,["wheelchair"]=nil,
	["footprints"]=nil,["hand-metal"]=10723405508,
	["thumbs-up"]=10734983629,["thumbs-down"]=10734983359,
	["smile"]=10734964441,["smile-plus"]=10734964188,
	["frown"]=10723394681,["meh"]=10734887603,
	["laugh"]=10723424372,["angry"]=10709761629,
	["annoyed"]=10709761722,["grin"]=nil,
	["heart"]=10723406885,["heart-crack"]=10723406299,
	["heart-handshake"]=10723406480,["heart-off"]=10723406662,
	["heart-pulse"]=10723406795,["broken-heart"]=nil,
	["kiss"]=nil,["hug"]=nil,["peace"]=nil,
	["sign-language"]=nil,["hand"]=10723405649,
	["pointer"]=10734929723,["grab"]=10723404472,
	["move-3d"]=10734898756,["move-diagonal"]=10734899164,
	["move-horizontal"]=10734899414,["move-vertical"]=10734899821,
	["resize"]=nil,["crop"]=10709818245,["rotate-3d"]=10734940107,
	["flip-horizontal"]=10723376884,["flip-vertical"]=10723377138,
	["flip-horizontal-2"]=10723376745,["flip-vertical-2"]=10723377026,
	["scale-3d"]=10734941739,["scaling"]=10734942072,
	["axis-3d"]=10709769598,["move-3d"]=10734898756,
	["perspective"]=nil,["cube"]=nil,["cone"]=nil,
	["cylinder"]=nil,["sphere"]=nil,["pyramid"]=nil,
	["prism"]=nil,["torus"]=nil,["helix"]=nil,
	["atom"]=nil,["molecule"]=nil,["orbit"]=nil,
	["planet"]=nil,["earth"]=nil,["moon"]=10734897102,
	["sun"]=10734974297,["sun-dim"]=10734973645,
	["sun-medium"]=10734973778,["sun-moon"]=10734973999,
	["sun-snow"]=10734974130,["sunrise"]=10734974522,
	["sunset"]=10734974689,["star"]=10734966248,
	["sparkles"]=nil,["comet"]=nil,["meteor"]=nil,
	["cloud"]=10709806740,["cloud-rain"]=10709806277,
	["cloud-snow"]=10709806374,["cloud-lightning"]=10709805727,
	["cloud-drizzle"]=10709805371,["cloud-fog"]=10709805477,
	["cloud-hail"]=10709805596,["cloud-moon"]=10709805942,
	["cloud-moon-rain"]=10709805838,["cloud-off"]=10709806060,
	["cloud-rain-wind"]=10709806166,["cloud-sun"]=10709806631,
	["cloud-sun-rain"]=10709806475,["cloudy"]=10709806859,
	["rainbow"]=nil,["tornado"]=10734985247,
	["hurricane"]=nil,["typhoon"]=nil,["cyclone"]=nil,
	["wind"]=10747382750,["waves"]=10747376931,
	["droplet"]=10723344432,["droplets"]=10734883356,
	["flame"]=10723376114,["flame-kindling"]=nil,
	["snowflake"]=10734964600,["ice"]=nil,["icicle"]=nil,
	["frost"]=nil,["glacier"]=nil,["avalanche"]=nil,
	["mountain"]=10734897956,["mountain-snow"]=10734897665,
	["volcano"]=nil,["crater"]=nil,["canyon"]=nil,
	["tree"]=nil,["tree-deciduous"]=10747362534,
	["tree-pine"]=10747362748,["trees"]=10747363016,
	["leaf"]=10723425539,["flower"]=10747830374,
	["flower-2"]=10723377305,["clover"]=10709806995,
	["sprout"]=10734965572,["cactus"]=nil,["mushroom"]=nil,
	["feather"]=10723354671,["shell"]=nil,["coral"]=nil,
	["fish"]=nil,["bird"]=nil,["cat"]=nil,["dog"]=nil,
	["rabbit"]=nil,["squirrel"]=nil,["mouse"]=nil,
	["bear"]=nil,["panda"]=nil,["tiger"]=nil,
	["lion"]=nil,["wolf"]=nil,["fox"]=nil,
	["deer"]=nil,["horse"]=nil,["cow"]=nil,
	["pig"]=nil,["sheep"]=nil,["goat"]=nil,
	["chicken"]=nil,["duck"]=nil,["owl"]=nil,
	["eagle"]=nil,["hawk"]=nil,["crow"]=nil,
	["penguin"]=nil,["whale"]=nil,["dolphin"]=nil,
	["shark"]=nil,["octopus"]=nil,["crab"]=nil,
	["lobster"]=nil,["shrimp"]=nil,["squid"]=nil,
	["jellyfish"]=nil,["starfish"]=nil,["seahorse"]=nil,
	["turtle"]=nil,["snail"]=nil,["butterfly"]=nil,
	["bee"]=nil,["ant"]=nil,["spider"]=nil,
	["scorpion"]=nil,["snake"]=nil,["lizard"]=nil,
	["dragon"]=nil,["dinosaur"]=nil,["unicorn"]=nil,
	["phoenix"]=nil,["griffin"]=nil,["pegasus"]=nil,
	["mermaid"]=nil,["fairy"]=nil,["angel"]=nil,
	["devil"]=nil,["demon"]=nil,["vampire"]=nil,
	["zombie"]=nil,["mummy"]=nil,["skeleton"]=nil,
	["skull"]=10734962068,["bones"]=nil,["ghost"]=10723396107,
	["witch"]=nil,["wizard"]=nil,["elf"]=nil,
	["gnome"]=nil,["goblin"]=nil,["orc"]=nil,
	["troll"]=nil,["ogre"]=nil,["giant"]=nil,
	["dwarf"]=nil,["knight"]=nil,["king"]=nil,
	["queen"]=nil,["prince"]=nil,["princess"]=nil,
	["crown"]=10709818626,["scepter"]=nil,["throne"]=nil,
	["castle"]=nil,["palace"]=nil,["tower"]=nil,
	["shield"]=10734951847,["shield-check"]=10734951367,
	["shield-alert"]=10734951173,["shield-close"]=10734951535,
	["shield-off"]=10734951684,["shield-half"]=nil,
	["sword"]=10734975486,["swords"]=10734975692,
	["axe"]=10709769508,["hammer"]=10723405360,
	["wrench"]=10747383470,["screwdriver"]=nil,
	["pliers"]=nil,["chisel"]=nil,["saw"]=nil,
	["drill"]=nil,["pickaxe"]=nil,["shovel"]=10734952773,
	["hoe"]=nil,["rake"]=nil,["pitchfork"]=nil,
	["bow"]=nil,["arrow"]=nil,["quiver"]=nil,
	["target"]=10734977012,["crosshair"]=10709818534,
	["focus"]=10723377537,["scan"]=10734942565,
	["fingerprint"]=10723375250,["key"]=10723416652,
	["key-round"]=nil,["key-square"]=nil,["lock"]=10723434711,
	["unlock"]=10747366027,["lock-open"]=nil,["lock-closed"]=nil,
	["door"]=nil,["door-open"]=nil,["door-closed"]=nil,
	["gate"]=nil,["fence"]=nil,["wall"]=nil,
	["bridge"]=nil,["road"]=nil,["path"]=nil,
	["signpost"]=nil,["traffic-cone"]=nil,["traffic-light"]=nil,
	["compass"]=10709811445,["map"]=10734886202,
	["map-pin"]=10734886004,["map-pin-off"]=10734885803,
	["navigation"]=10734906744,["navigation-2"]=10734906332,
	["navigation-2-off"]=10734906144,["navigation-off"]=10734906580,
	["locate"]=10723434557,["locate-fixed"]=10723434236,
	["locate-off"]=10723434379,["globe"]=10723404337,
	["globe-2"]=10723398002,["earth"]=nil,
	["flag"]=10723375890,["flag-off"]=10723375443,
	["flag-triangle-left"]=10723375608,["flag-triangle-right"]=10723375727,
	["milestone"]=10734895310,["signpost"]=nil,
	["route"]=nil,["waypoints"]=nil,["distance"]=nil,
	["direction"]=nil,["turn-left"]=nil,["turn-right"]=nil,
	["uturn"]=nil,["roundabout"]=nil,["merge"]=nil,
	["fork"]=nil,["detour"]=nil,["yield"]=nil,
	["stop"]=nil,["go"]=nil,["slow"]=nil,
	["speed"]=nil,["gauge"]=10723395708,["tachometer"]=nil,
	["odometer"]=nil,["fuel"]=10723394846,
	["gas-station"]=nil,["charging-station"]=nil,
	["parking"]=nil,["parking-circle"]=nil,["parking-square"]=nil,
	["garage"]=nil,["car"]=10709789810,["bus"]=10709783137,
	["truck"]=10747364031,["train"]=10747362105,
	["tram"]=nil,["subway"]=nil,["taxi"]=nil,
	["ambulance"]=nil,["fire-truck"]=nil,["police-car"]=nil,
	["bike"]=10709775894,["motorcycle"]=nil,["scooter"]=nil,
	["skateboard"]=nil,["roller-coaster"]=nil,
	["boat"]=nil,["ship"]=nil,["sailboat"]=10734941354,
	["anchor"]=10709761530,["helm"]=nil,["rudder"]=nil,
	["plane"]=10734922971,["helicopter"]=nil,
	["rocket"]=10734934585,["ufo"]=nil,
	["satellite"]=nil,["telescope"]=nil,
	["microscope"]=10734889106,["binoculars"]=nil,
	["glasses"]=10723397895,["sunglasses"]=nil,
	["monocle"]=nil,["eyeglasses"]=nil,
	["contrast"]=10709811939,["brightness"]=nil,
	["sun"]=10734974297,["moon"]=10734897102,
	["lamp"]=10723417513,["lamp-ceiling"]=10723416922,
	["lamp-desk"]=10723417016,["lamp-floor"]=10723417131,
	["lamp-wall-down"]=10723417240,["lamp-wall-up"]=10723417356,
	["lightbulb"]=10723425852,["lightbulb-off"]=10723425762,
	["flashlight"]=10723376471,["flashlight-off"]=10723376365,
	["candle"]=nil,["torch"]=nil,
	["fuse"]=nil,["circuit"]=nil,["chip"]=nil,
	["cpu"]=10709813383,["memory"]=nil,["storage"]=nil,
	["hard-drive"]=10723405749,["floppy-disk"]=nil,
	["disc"]=10723343537,["optical-disc"]=nil,
	["cd"]=nil,["dvd"]=nil,["blu-ray"]=nil,
	["cassette"]=nil,["vinyl"]=nil,["mp3"]=nil,
	["headphones"]=10723406165,["earbuds"]=nil,
	["speaker"]=10734965419,["amplifier"]=nil,
	["microphone"]=nil,["mic"]=10734888864,
	["mic-off"]=10734888646,["mic-vocal"]=nil,
	["studio"]=nil,["music"]=10734905958,
	["music-2"]=10734900215,["music-3"]=10734905665,
	["music-4"]=10734905823,["playlist"]=nil,
	["album"]=10709752906,["disc-2"]=nil,
	["radio"]=10734931596,["radio-receiver"]=10734931402,
	["podcast"]=10734929553,["rss"]=10734940825,
	["tv"]=10747364593,["tv-2"]=10747364302,
	["monitor"]=10734896881,["monitor-off"]=10734896360,
	["monitor-speaker"]=10734896512,["display"]=nil,
	["screen-share"]=10734943193,["screen-share-off"]=10734942967,
	["cast"]=10709790097,["airplay"]=10709752254,
	["projector"]=nil,["cinema"]=nil,
	["video"]=10747374938,["video-off"]=10747374721,
	["camera"]=10709789686,["camera-off"]=10747822677,
	["webcam"]=10747381992,["film"]=10723374981,
	["clapperboard"]=10709798350,["movie"]=nil,
	["popcorn"]=nil,["ticket"]=10734983868,
	["theater"]=nil,["drama"]=nil,
	["image"]=10723415040,["image-minus"]=10723414487,
	["image-off"]=10723414677,["image-plus"]=10723414827,
	["gallery"]=nil,["photo"]=nil,["picture"]=nil,
	["frame"]=10723394389,["album"]=10709752906,
	["book"]=10709781824,["book-open"]=10709781717,
	["bookmark"]=10709782154,["bookmark-minus"]=10709781919,
	["bookmark-plus"]=10709782044,["library"]=10723425615,
	["newspaper"]=10734907168,["magazine"]=nil,
	["journal"]=nil,["diary"]=nil,["notebook"]=nil,
	["pen"]=nil,["pencil"]=10734919691,
	["highlighter"]=10723407192,["marker"]=nil,
	["crayon"]=nil,["chalk"]=nil,["brush"]=10709782758,
	["paintbrush"]=10734910187,["paintbrush-2"]=10734910030,
	["palette"]=10734910430,["paint-bucket"]=10734909847,
	["pipette"]=10734922497,["eyedropper"]=nil,
	["droplet"]=10723344432,["droplets"]=10734883356,
	["spray-can"]=nil,["airbrush"]=nil,
	["scissors"]=10734942778,["knife"]=nil,
	["blade"]=nil,["dagger"]=nil,["spear"]=nil,
	["halberd"]=nil,["scythe"]=nil,["mace"]=nil,
	["club"]=nil,["flail"]=nil,["whip"]=nil,
	["slingshot"]=nil,["catapult"]=nil,
	["trebuchet"]=nil,["cannon"]=nil,
	["bomb"]=10709781460,["grenade"]=nil,
	["dynamite"]=nil,["firecracker"]=nil,
	["firework"]=nil,["sparkler"]=nil,
	["torch"]=nil,["lantern"]=nil,
	["candle"]=nil,["candelabra"]=nil,
	["sconce"]=nil,["chandelier"]=nil,
	["streetlight"]=nil,["headlight"]=nil,
	["taillight"]=nil,["beacon"]=nil,
	["siren"]=10734961284,["alarm"]=nil,
	["bell"]=10709775704,["bell-ring"]=10709775560,
	["bell-plus"]=10709775448,["bell-minus"]=10709775241,
	["bell-off"]=10709775320,["gong"]=nil,
	["chime"]=nil,["horn"]=nil,
	["megaphone"]=10734887454,["megaphone-off"]=10734887311,
	["bullhorn"]=nil,["loudspeaker"]=nil,
	["speaker"]=10734965419,["volume"]=10747376008,
	["volume-1"]=10747375450,["volume-2"]=10747375679,
	["volume-x"]=10747375880,["volume-off"]=nil,
	["mute"]=nil,["unmute"]=nil,
	["silence"]=nil,["quiet"]=nil,
	["loud"]=nil,["noise"]=nil,
	["echo"]=nil,["reverb"]=nil,
	["equalizer"]=nil,["mixer"]=nil,
	["fader"]=nil,["knob"]=nil,
	["dial"]=nil,["gauge"]=10723395708,
	["meter"]=nil,["reader"]=nil,
	["sensor"]=nil,["detector"]=nil,
	["scanner"]=nil,["probe"]=nil,
	["antenna"]=nil,["tower"]=nil,
	["satellite-dish"]=nil,["radar"]=nil,
	["sonar"]=nil,["lidar"]=nil,
	["x-ray"]=nil,["infrared"]=nil,
	["ultraviolet"]=nil,["laser"]=nil,
	["beam"]=nil,["ray"]=nil,
	["prism"]=nil,["lens"]=nil,
	["mirror"]=nil,["filter"]=10723375128,
	["tint"]=nil,["shade"]=nil,
	["blur"]=nil,["sharpen"]=nil,
	["noise"]=nil,["grain"]=nil,
	["pixelate"]=nil,["mosaic"]=nil,
	["vignette"]=nil,["halo"]=nil,
	["glow"]=nil,["flare"]=nil,
	["lens-flare"]=nil,["bokeh"]=nil,
	["exposure"]=nil,["contrast"]=10709811939,
	["saturation"]=nil,["vibrance"]=nil,
	["hue"]=nil,["temperature"]=nil,
	["white-balance"]=nil,["gamma"]=nil,
	["levels"]=nil,["curves"]=nil,
	["histogram"]=nil,["waves"]=10747376931,
	["spectrum"]=nil,["gradient"]=nil,
	["swatch"]=nil,["swatches"]=nil,
	["colors"]=nil,["color"]=nil,
	["palette"]=10734910430,["theme"]=nil,
	["appearance"]=nil,["style"]=nil,
	["design"]=nil,["layout"]=10723425376,
	["grid"]=10723404936,["layout-grid"]=10723424838,
	["layout-list"]=10723424963,["layout-dashboard"]=10723424646,
	["layout-template"]=10723425187,["columns"]=10709811261,
	["rows"]=nil,["table"]=10734976230,
	["table-2"]=10734976097,["kanban"]=nil,
	["list"]=10723433811,["list-checks"]=10734884548,
	["list-end"]=10723426886,["list-minus"]=10723426986,
	["list-music"]=10723427081,["list-ordered"]=10723427199,
	["list-plus"]=10723427334,["list-start"]=10723427494,
	["list-video"]=10723427619,["list-x"]=10723433655,
	["bullet-list"]=nil,["numbered-list"]=nil,
	["checklist"]=nil,["todo"]=nil,
	["task"]=nil,["project"]=nil,
	["milestone"]=10734895310,["goal"]=nil,
	["objective"]=nil,["mission"]=nil,
	["quest"]=nil,["achievement"]=nil,
	["trophy"]=10747363809,["medal"]=10734887072,
	["award"]=10709769406,["ribbon"]=nil,
	["badge"]=nil,["certificate"]=nil,
	["diploma"]=nil,["degree"]=nil,
	["graduation-cap"]=10723404691,["school"]=nil,
	["university"]=nil,["college"]=nil,
	["academy"]=nil,["institute"]=nil,
	["book"]=10709781824,["notebook"]=nil,
	["backpack"]=10709769841,["bag"]=nil,
	["briefcase"]=10709782662,["suitcase"]=nil,
	["luggage"]=10723434993,["baggage"]=nil,
	["baggage-claim"]=10709769935,["tote"]=nil,
	["handbag"]=nil,["purse"]=nil,
	["wallet"]=10747376205,["money-bag"]=nil,
	["piggy-bank"]=10734921935,["safe"]=nil,
	["vault"]=nil,["lockbox"]=nil,
	["keychain"]=nil,["keyring"]=nil,
	["key"]=10723416652,["key-round"]=nil,
	["key-square"]=nil,["keyhole"]=nil,
	["padlock"]=nil,["combination-lock"]=nil,
	["password"]=nil,["passcode"]=nil,
	["pin"]=10734922324,["code"]=10709810463,
	["qrcode"]=nil,["barcode"]=10747360675,
	["fingerprint"]=10723375250,["face-id"]=nil,
	["voice-id"]=nil,["retina-scan"]=nil,
	["iris-scan"]=nil,["dna"]=nil,
	["id"]=nil,["identification"]=nil,
	["passport"]=nil,["visa"]=nil,
	["license"]=nil,["permit"]=nil,
	["certificate"]=nil,["document"]=nil,
	["contract"]=nil,["agreement"]=nil,
	["signature"]=nil,["stamp"]=nil,
	["seal"]=nil,["wax-seal"]=nil,
	["scroll"]=10734943448,["parchment"]=nil,
	["manuscript"]=nil,["papyrus"]=nil,
	["tablet"]=10734976394,["clay-tablet"]=nil,
	["stone-tablet"]=nil,["engraving"]=nil,
	["hieroglyph"]=nil,["rune"]=nil,
	["glyph"]=nil,["symbol"]=nil,
	["sign"]=nil,["emblem"]=nil,
	["insignia"]=nil,["crest"]=nil,
	["coat-of-arms"]=nil,["heraldry"]=nil,
	["flag"]=10723375890,["banner"]=nil,
	["pennant"]=nil,["ensign"]=nil,
	["standard"]=nil,["guidon"]=nil,
	["streamer"]=nil,["ribbon"]=nil,
	["medallion"]=nil,["locket"]=nil,
	["amulet"]=nil,["talisman"]=nil,
	["charm"]=nil,["pendant"]=nil,
	["necklace"]=nil,["bracelet"]=nil,
	["ring"]=nil,["earring"]=nil,
	["brooch"]=nil,["tiara"]=nil,
	["diadem"]=nil,["circlet"]=nil,
	["crown"]=10709818626,["scepter"]=nil,
	["orb"]=nil,["staff"]=nil,
	["rod"]=nil,["wand"]=10747376565,
	["wand-2"]=10747376349,["broom"]=nil,
	["cauldron"]=nil,["potion"]=nil,
	["vial"]=nil,["flask"]=10734883986,
	["flask-conical"]=10734883986,["flask-round"]=10723376614,
	["beaker"]=10709774756,["test-tube"]=nil,
	["petri-dish"]=nil,["microscope"]=10734889106,
	["telescope"]=nil,["binoculars"]=nil,
	["magnifying-glass"]=nil,["search"]=10734943674,
	["zoom"]=nil,["lens"]=nil,
	["glasses"]=10723397895,["spectacles"]=nil,
	["monocle"]=nil,["goggles"]=nil,
	["eyepatch"]=nil,["blindfold"]=nil,
	["mask"]=nil,["disguise"]=nil,
	["costume"]=nil,["theater-mask"]=nil,
	["venetian-mask"]=10747374003,["carnival-mask"]=nil,
	["ball-mask"]=nil,["domino-mask"]=nil,
	["helmet"]=nil,["hat"]=nil,
	["cap"]=nil,["beanie"]=nil,
	["top-hat"]=nil,["bowler-hat"]=nil,
	["fedora"]=nil,["cowboy-hat"]=nil,
	["witch-hat"]=nil,["wizard-hat"]=nil,
	["party-hat"]=nil,["birthday-hat"]=nil,
	["graduation-cap"]=10723404691,["mortarboard"]=nil,
	["beret"]=nil,["fez"]=nil,
	["turban"]=nil,["headband"]=nil,
	["bandana"]=nil,["scarf"]=nil,
	["shawl"]=nil,["cloak"]=nil,
	["cape"]=nil,["mantle"]=nil,
	["robe"]=nil,["gown"]=nil,
	["dress"]=nil,["skirt"]=nil,
	["pants"]=nil,["trousers"]=nil,
	["jeans"]=nil,["shorts"]=nil,
	["shirt"]=10734952036,["t-shirt"]=nil,
	["blouse"]=nil,["sweater"]=nil,
	["hoodie"]=nil,["jacket"]=nil,
	["coat"]=nil,["vest"]=nil,
	["suit"]=nil,["tuxedo"]=nil,
	["uniform"]=nil,["apron"]=nil,
	["overalls"]=nil,["jumpsuit"]=nil,
	["socks"]=nil,["stockings"]=nil,
	["tights"]=nil,["leggings"]=nil,
	["shoes"]=nil,["boots"]=nil,
	["sneakers"]=nil,["sandals"]=nil,
	["slippers"]=nil,["heels"]=nil,
	["flats"]=nil,["loafers"]=nil,
	["gloves"]=nil,["mittens"]=nil,
	["belt"]=nil,["suspenders"]=nil,
	["tie"]=nil,["bowtie"]=nil,
	["necktie"]=nil,["cravat"]=nil,
	["ascot"]=nil,["collar"]=nil,
	["cufflinks"]=nil,["watch"]=10747376722,
	["bracelet"]=nil,["ring"]=nil,
	["jewelry"]=nil,["jewels"]=nil,
	["gem"]=10723396000,["diamond"]=10709819149,
	["ruby"]=nil,["emerald"]=nil,
	["sapphire"]=nil,["topaz"]=nil,
	["amethyst"]=nil,["opal"]=nil,
	["pearl"]=nil,["jade"]=nil,
	["crystal"]=nil,["quartz"]=nil,
	["obsidian"]=nil,["onyx"]=nil,
	["tanzanite"]=nil,["turquoise"]=nil,
	["garnet"]=nil,["peridot"]=nil,
	["aquamarine"]=nil,["citrine"]=nil,
	["moonstone"]=nil,["sunstone"]=nil,
	["bloodstone"]=nil,["jasper"]=nil,
	["agate"]=nil,["carnelian"]=nil,
	["malachite"]=nil,["lapis"]=nil,
	["azurite"]=nil,["pyrite"]=nil,
	["hematite"]=nil,["magnetite"]=nil,
	["meteorite"]=nil,["tektite"]=nil,
	["obsidian"]=nil,["pumice"]=nil,
	["granite"]=nil,["marble"]=nil,
	["limestone"]=nil,["sandstone"]=nil,
	["slate"]=nil,["shale"]=nil,
	["basalt"]=nil,["gabbro"]=nil,
	["diorite"]=nil,["andesite"]=nil,
	["rhyolite"]=nil,["tuff"]=nil,
	["breccia"]=nil,["conglomerate"]=nil,
	["quartzite"]=nil,["schist"]=nil,
	["gneiss"]=nil,["amphibolite"]=nil,
	["eclogite"]=nil,["kimberlite"]=nil,
	["carbonatite"]=nil,["pegmatite"]=nil,
	["aplite"]=nil,["syenite"]=nil,
	["monzonite"]=nil,["dunite"]=nil,
	["peridotite"]=nil,["pyroxenite"]=nil,
	["hornblendite"]=nil,["anorthosite"]=nil,
	["troctolite"]=nil,["norite"]=nil,
	["websterite"]=nil,["harzburgite"]=nil,
	["lherzolite"]=nil,["wehrlite"]=nil,
	["dunite"]=nil,["serpentinite"]=nil,
	["soapstone"]=nil,["talc"]=nil,
	["graphite"]=nil,["mica"]=nil,
	["feldspar"]=nil,["plagioclase"]=nil,
	["orthoclase"]=nil,["microcline"]=nil,
	["sanidine"]=nil,["anorthoclase"]=nil,
	["albite"]=nil,["oligoclase"]=nil,
	["andesine"]=nil,["labradorite"]=nil,
	["bytownite"]=nil,["anorthite"]=nil,
	["pyroxene"]=nil,["augite"]=nil,
	["diopside"]=nil,["hedenbergite"]=nil,
	["jadeite"]=nil,["aegirine"]=nil,
	["spodumene"]=nil,["amphibole"]=nil,
	["hornblende"]=nil,["actinolite"]=nil,
	["tremolite"]=nil,["glaucophane"]=nil,
	["riebeckite"]=nil,["arfvedsonite"]=nil,
	["olivine"]=nil,["fayalite"]=nil,
	["forsterite"]=nil,["garnet"]=nil,
	["almandine"]=nil,["pyrope"]=nil,
	["spessartine"]=nil,["grossular"]=nil,
	["andradite"]=nil,["uvarovite"]=nil,
	["zircon"]=nil,["sphene"]=nil,
	["epidote"]=nil,["zoisite"]=nil,
	["clinozoisite"]=nil,["allanite"]=nil,
	["vesuvianite"]=nil,["idocrase"]=nil,
	["topaz"]=nil,["beryl"]=nil,
	["aquamarine"]=nil,["morganite"]=nil,
	["heliodor"]=nil,["goshenite"]=nil,
	["red-beryl"]=nil,["chrysoberyl"]=nil,
	["alexandrite"]=nil,["cymophane"]=nil,
	["catseye"]=nil,["tiger-eye"]=nil,
	["hawks-eye"]=nil,["falcons-eye"]=nil,
	["bulls-eye"]=nil,["tiger-iron"]=nil,
	["pietersite"]=nil,["nuummite"]=nil,
	["labradorite"]=nil,["spectrolite"]=nil,
	["rainbow-moonstone"]=nil,["white-moonstone"]=nil,
	["peach-moonstone"]=nil,["blue-moonstone"]=nil,
	["black-moonstone"]=nil,["gray-moonstone"]=nil,
	["orange-moonstone"]=nil,["pink-moonstone"]=nil,
	["green-moonstone"]=nil,["yellow-moonstone"]=nil,
	["purple-moonstone"]=nil,["red-moonstone"]=nil,
	["chocolate-moonstone"]=nil,["rainbow-moonstone"]=nil,
}

local function GetIcon(icon)
	if icon == nil or icon == "" then return nil end
	if type(icon) == "number" then return "rbxassetid://" .. icon end
	if type(icon) ~= "string" then return nil end
	if icon:find("^rbxasset") or icon:find("^rbxthumb") or icon:find("^http") then return icon end
	if tonumber(icon) then return "rbxassetid://" .. icon end
	local name = icon:gsub("^lucide[%-:]", ""):gsub("^geist:", ""):lower()
	local id = IconMap[name]
	if id then return "rbxassetid://" .. id end
	return nil
end
WindUI.GetIcon = GetIcon

function WindUI:AddIcons(map)
	for k, v in pairs(map or {}) do
		IconMap[tostring(k):lower()] = tonumber(tostring(v):match("%d+"))
	end
end

local function RGB(r, g, b) return Color3.fromRGB(r, g, b) end
local WHITE, BLACK = RGB(255, 255, 255), RGB(0, 0, 0)

local function Mix(a, b, t)
	return Color3.new(a.R + (b.R - a.R) * t, a.G + (b.G - a.G) * t, a.B + (b.B - a.B) * t)
end

local DarkBase = {
	Dark = true,
	GlassT = 0.12, Panel = WHITE, PanelT = 0.95,
	Element = WHITE, ElementT = 0.94, HoverDelta = 0.04,
	Stroke = WHITE, StrokeT = 0.28, ElementStrokeT = 0.76,
	Text = RGB(240, 242, 248), SubText = RGB(162, 168, 186), Placeholder = RGB(122, 128, 146),
	Field = BLACK, FieldT = 0.72, Shadow = BLACK, ShadowT = 0.28,
	Track = WHITE, TrackT = 0.86, SheenT = 0.9, NoiseT = 0.96,
	Backdrop = BLACK, BackdropT = 0.42,
	Success = RGB(48, 209, 148), Warning = RGB(255, 196, 58), Error = RGB(242, 85, 96),
	InnerT = 0.55, IndicatorT = 0.9, ActiveT = 0.92, SelectT = 0.86,
	GlassShade = RGB(184, 188, 206),
	GlowT = 0.85, GlowT2 = 0.91,
	TintText = 0.04, TintSub = 0.12, TintStroke = 0.16, TintFill = 0.1,
}

local LightBase = {
	Dark = false,
	GlassT = 0.1, Panel = WHITE, PanelT = 0.42,
	Element = WHITE, ElementT = 0.22, HoverDelta = 0.1,
	Stroke = WHITE, StrokeT = 0.05, ElementStrokeT = 0.3,
	Text = RGB(24, 26, 36), SubText = RGB(84, 90, 108), Placeholder = RGB(128, 134, 152),
	Field = BLACK, FieldT = 0.94, Shadow = BLACK, ShadowT = 0.72,
	Track = BLACK, TrackT = 0.88, SheenT = 0.55, NoiseT = 0.97,
	Backdrop = BLACK, BackdropT = 0.65,
	Success = RGB(14, 164, 114), Warning = RGB(212, 122, 8), Error = RGB(220, 48, 62),
	InnerT = 0.88, IndicatorT = 0.1, ActiveT = 0.92, SelectT = 0.88,
	GlassShade = RGB(232, 235, 244),
	GlowT = 0.88, GlowT2 = 0.93,
	TintText = 0.06, TintSub = 0.08, TintStroke = 0, TintFill = 0,
}

local ON_DARK = RGB(20, 22, 28)
local function Luminance(c)
	local function lin(v)
		if v <= 0.03928 then return v / 12.92 end
		return ((v + 0.055) / 1.055) ^ 2.4
	end
	return 0.2126 * lin(c.R) + 0.7152 * lin(c.G) + 0.0722 * lin(c.B)
end
local function AutoOnAccent(c)
	local l = Luminance(c)
	local vsWhite = 1.05 / (l + 0.05)
	local vsDark = (l + 0.05) / (Luminance(ON_DARK) + 0.05)
	if vsWhite >= 3.4 or vsWhite >= vsDark then return WHITE end
	return ON_DARK
end

local function MakeTheme(name, base, over)
	local t = {}
	for k, v in pairs(base) do t[k] = v end
	for k, v in pairs(over) do t[k] = v end
	t.Name = name
	if t.OnAccent == nil then t.OnAccent = AutoOnAccent(t.Accent) end
	local function tint(key, amount)
		if over[key] == nil and amount and amount > 0 then
			t[key] = Mix(base[key], t.Accent, amount)
		end
	end
	tint("Text", t.TintText)
	tint("SubText", t.TintSub)
	tint("Placeholder", t.TintSub)
	tint("Stroke", t.TintStroke)
	tint("Element", t.TintFill)
	tint("Panel", t.TintFill)
	tint("Track", t.TintFill)
	return t
end

local function RegisterTheme(t)
	if not WindUI.Themes[t.Name] then
		table.insert(WindUI.ThemeOrder, t.Name)
	end
	WindUI.Themes[t.Name] = t
end

for _, def in ipairs({
	{ "Dark",     DarkBase,  { Accent = RGB(10, 132, 255),  Accent2 = RGB(116, 98, 250),  Glass = RGB(13, 16, 25) } },
	{ "Midnight", DarkBase,  { Accent = RGB(124, 134, 255), Accent2 = RGB(178, 132, 255), Glass = RGB(10, 11, 27) } },
	{ "Aurora",   DarkBase,  { Accent = RGB(52, 222, 182),  Accent2 = RGB(66, 178, 255),  Glass = RGB(8, 19, 24) } },
	{ "Sakura",   DarkBase,  { Accent = RGB(255, 140, 182), Accent2 = RGB(236, 122, 238), Glass = RGB(25, 15, 22) } },
	{ "Ocean",    DarkBase,  { Accent = RGB(56, 190, 250),  Accent2 = RGB(52, 122, 255),  Glass = RGB(8, 17, 30) } },
	{ "Sunset",   DarkBase,  { Accent = RGB(255, 150, 72),  Accent2 = RGB(255, 96, 122),  Glass = RGB(25, 15, 16) } },
	{ "Emerald",  DarkBase,  { Accent = RGB(46, 214, 142),  Accent2 = RGB(32, 202, 184),  Glass = RGB(9, 21, 17) } },
	{ "Amethyst", DarkBase,  { Accent = RGB(186, 128, 255), Accent2 = RGB(238, 118, 246), Glass = RGB(19, 13, 30) } },
	{ "Crimson",  DarkBase,  { Accent = RGB(242, 62, 92),   Accent2 = RGB(248, 98, 84),  Glass = RGB(25, 12, 16) } },
	{ "Gold",     DarkBase,  { Accent = RGB(250, 196, 58),  Accent2 = RGB(255, 152, 62),  Glass = RGB(22, 18, 10) } },
	{ "Cyber",    DarkBase,  { Accent = RGB(32, 220, 240),  Accent2 = RGB(188, 122, 255), Glass = RGB(10, 11, 25) } },
	{ "Mint",     DarkBase,  { Accent = RGB(120, 236, 190), Accent2 = RGB(102, 226, 226), Glass = RGB(10, 21, 20) } },
	{ "Graphite", DarkBase,  { Accent = RGB(232, 234, 240), Accent2 = RGB(160, 164, 176), Glass = RGB(18, 18, 21) } },
	{ "Light",    LightBase, { Accent = RGB(0, 122, 255),   Accent2 = RGB(98, 90, 232),   Glass = RGB(242, 244, 250) } },
	{ "Pearl",    LightBase, { Accent = RGB(212, 82, 118),  Accent2 = RGB(222, 108, 84),  Glass = RGB(250, 244, 243) } },
	{ "Arctic",   LightBase, { Accent = RGB(6, 146, 186),   Accent2 = RGB(40, 102, 236),  Glass = RGB(238, 246, 250) } },
	{ "Lavender", LightBase, { Accent = RGB(124, 58, 237),  Accent2 = RGB(170, 62, 226),  Glass = RGB(245, 242, 253) } },
}) do
	RegisterTheme(MakeTheme(def[1], def[2], def[3]))
end
WindUI.Theme = WindUI.Themes.Dark

local function GlassT(th)
	local t = th.GlassT + (WindUI.Transparency - 0.5) * 0.6 + (WindUI.Acrylic and 0.14 or 0)
	return math.clamp(t, 0, 0.93)
end

function WindUI:SetTheme(name)
	local th = self.Themes[name]
	if not th then return false end
	self.Theme = th
	self.CurrentThemeName = name
	ApplyTheme(false)
	return true
end

function WindUI:GetThemes() return self.Themes end
function WindUI:GetCurrentTheme() return self.CurrentThemeName end
function WindUI:OnThemeChange(fn) table.insert(ThemeListeners, fn) end

function WindUI:AddTheme(t)
	assert(type(t) == "table" and t.Name, "AddTheme: Name required")
	local glass = ToColor(t.Glass or t.Background, RGB(14, 16, 26))
	local isDark = t.Dark
	if isDark == nil then
		isDark = (glass.R * 0.299 + glass.G * 0.587 + glass.B * 0.114) < 0.55
	end
	local over = { Glass = glass }
	for k, v in pairs(t) do
		if k ~= "Name" and k ~= "Background" then
			over[k] = (typeof(v) == "Color3" or type(v) ~= "string") and v or ToColor(v, v)
		end
	end
	over.Accent = ToColor(t.Accent, RGB(96, 165, 250))
	over.Accent2 = ToColor(t.Accent2, over.Accent)
	if t.Outline then over.Stroke = ToColor(t.Outline, WHITE) end
	if t.Placeholder and not t.SubText then over.SubText = ToColor(t.Placeholder, nil) end
	if t.Text then over.Text = ToColor(t.Text, nil) end
	RegisterTheme(MakeTheme(t.Name, isDark and DarkBase or LightBase, over))
	return self.Themes[t.Name]
end

function WindUI:SetTransparency(alpha)
	self.Transparency = Clamp01(alpha)
	ApplyTheme(false)
end
function WindUI:GetTransparency() return self.Transparency end

function WindUI:SetFont(font)
	self.Font = font
	FontCache = {}
end

function WindUI:Gradient(stops, props)
	local cps, tps = {}, {}
	local keys = {}
	for k in pairs(stops) do table.insert(keys, tonumber(k)) end
	table.sort(keys)
	for _, k in ipairs(keys) do
		local s = stops[tostring(k)] or stops[k]
		table.insert(cps, { k / 100, ToColor(s.Color, WHITE) })
		table.insert(tps, { k / 100, s.Transparency or 0 })
	end
	local g = { Color = CS(cps), Transparency = NS(tps) }
	for k, v in pairs(props or {}) do g[k] = v end
	return g
end

function WindUI:Localization() return { Enabled = false } end
function WindUI:SetLanguage() end
function WindUI:SetNotificationLower(v) self.NotificationLower = v and true or false end

local function ProtectGui(gui)
	pcall(function()
		if syn and syn.protect_gui then syn.protect_gui(gui) end
		if protectgui then protectgui(gui) end
	end)
end

local function MountGui(gui)
	ProtectGui(gui)
	local ok = pcall(function()
		local h = gethui and gethui()
		if not h then error("no gethui") end
		gui.Parent = h
	end)
	if not ok then
		ok = pcall(function() gui.Parent = GetService("CoreGui") end)
	end
	if not ok or not gui.Parent then
		gui.Parent = LocalPlayer:WaitForChild("PlayerGui")
	end
end

local function NewScreenGui(name, order, ignoreInset)
	local gui = Create("ScreenGui", {
		Name = name,
		ResetOnSpawn = false,
		IgnoreGuiInset = ignoreInset and true or false,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
		DisplayOrder = order,
	})
	MountGui(gui)
	return gui
end

local Overlay
local function GetOverlay()
	if Overlay and Overlay.Parent then return Overlay end
	Overlay = NewScreenGui("LiquidGlass_Overlay", 10010)
	return Overlay
end

local ASSET_SHADOW = "rbxassetid://8992230677"
local ASSET_NOISE = "rbxassetid://9968344227"
local SPECULAR = NS({ { 0, 0.15 }, { 0.3, 0.6 }, { 0.5, 0.9 }, { 0.75, 0.85 }, { 1, 0.6 } })

local function Rim(parent, transparency, thickness, rotation)
	local stroke = Create("UIStroke", {
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
		Thickness = thickness or 1,
		Theme = { Color = "Stroke", Transparency = transparency or "StrokeT" },
		Parent = parent,
	})
	local grad = Create("UIGradient", {
		Rotation = rotation or 45,
		Transparency = SPECULAR,
		Parent = stroke,
	})
	return stroke, grad
end

local function Sheen(parent, radius, z)
	local f = Create("Frame", {
		Name = "Sheen",
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundColor3 = WHITE,
		BorderSizePixel = 0,
		ZIndex = z or 1,
		Theme = { BackgroundTransparency = "SheenT" },
		Parent = parent,
	}, {
		Create("UIGradient", {
			Rotation = 90,
			Transparency = NS({ { 0, 0 }, { 0.35, 0.75 }, { 0.6, 1 }, { 1, 1 } }),
		}),
	})
	Corner(radius, f)
	return f
end

local function Shadow(parent, spread, z)
	return Create("ImageLabel", {
		Name = "Shadow",
		Image = ASSET_SHADOW,
		ScaleType = Enum.ScaleType.Slice,
		SliceCenter = Rect.new(99, 99, 99, 99),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0.5, 0, 0.5, 4),
		Size = UDim2.new(1, spread or 90, 1, spread or 90),
		BackgroundTransparency = 1,
		ZIndex = z or 0,
		Theme = { ImageColor3 = "Shadow", ImageTransparency = "ShadowT" },
		Parent = parent,
	})
end

local function Noise(parent, radius, z)
	local n = Create("ImageLabel", {
		Name = "Noise",
		Image = ASSET_NOISE,
		ScaleType = Enum.ScaleType.Tile,
		TileSize = UDim2.new(0, 128, 0, 128),
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		ZIndex = z or 1,
		Theme = { ImageTransparency = "NoiseT" },
		Parent = parent,
	})
	Corner(radius, n)
	return n
end

local function TitleSequence(th)
	th = th or WindUI.Theme
	return CS({ { 0, th.Text }, { 1, Mix(th.Text, th.Accent, 0.45) } })
end

local function EffectiveScale(gui)
	local s = 1
	local node = gui
	while node and node.ClassName ~= "ScreenGui" do
		local sc = node:FindFirstChildWhichIsA("UIScale")
		if sc then s = s * sc.Scale end
		node = node.Parent
	end
	return math.max(s, 0.01)
end

local function FollowHeight(frame, source, extra)
	local function update()
		local cur = frame.Size
		local abs = source.AbsoluteSize.Y
		local s
		if cur.Y.Scale == 0 and cur.Y.Offset > 0 and frame.AbsoluteSize.Y > 0 then
			s = frame.AbsoluteSize.Y / cur.Y.Offset
		else
			s = EffectiveScale(source)
		end
		if s < 0.05 or abs <= 0 then return end
		local h = abs / s + (extra or 0)
		if math.abs(cur.Y.Offset - h) > 0.5 or cur.Y.Scale ~= 0 then
			frame.Size = UDim2.new(cur.X.Scale, cur.X.Offset, 0, h)
		end
	end
	source:GetPropertyChangedSignal("AbsoluteSize"):Connect(update)
	update()
end

local function Ripple(fx)
	local s = EffectiveScale(fx)
	local m = MousePos()
	local p, sz = fx.AbsolutePosition, fx.AbsoluteSize
	local lx, ly = (m.X - p.X) / s, (m.Y - p.Y) / s
	local w, h = sz.X / s, sz.Y / s
	if lx < 0 or ly < 0 or lx > w or ly > h then lx, ly = w / 2, h / 2 end
	local d = math.max(w, h) * 2.2
	local r = Create("Frame", {
		Name = "Ripple",
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0, lx, 0, ly),
		Size = UDim2.new(0, 0, 0, 0),
		BackgroundTransparency = 0.8,
		BorderSizePixel = 0,
		ZIndex = fx.ZIndex,
		Theme = { BackgroundColor3 = function(th) return th.Dark and WHITE or th.Accent end },
		Parent = fx,
	})
	Corner(UDim.new(1, 0), r)
	Tween(r, TweenInfo.new(0.6, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
		Size = UDim2.new(0, d, 0, d),
		BackgroundTransparency = 1,
	})
	task.delay(0.65, function() r:Destroy() end)
end

local function IconImage(icon, size, props)
	local p = {
		Name = "Icon",
		Image = GetIcon(icon) or "",
		Size = UDim2.new(0, size or 18, 0, size or 18),
		BackgroundTransparency = 1,
		Theme = { ImageColor3 = "Text" },
	}
	for k, v in pairs(props or {}) do p[k] = v end
	return Create("ImageLabel", p)
end

local function HasRichTag(s)
	return type(s) == "string" and s:find("<%/?%a") ~= nil
end

local function Text(props)
	local p = {
		BackgroundTransparency = 1,
		Font = "Medium",
		TextSize = 14,
		LineHeight = 1.1,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Center,
		Theme = { TextColor3 = "Text" },
	}
	for k, v in pairs(props) do p[k] = v end
	if p.RichText == nil then p.RichText = HasRichTag(p.Text) end
	local label = Create("TextLabel", p)
	label:GetPropertyChangedSignal("Text"):Connect(function()
		local rich = HasRichTag(label.Text)
		if label.RichText ~= rich then label.RichText = rich end
	end)
	return label
end

local function PressScale(button, target)
	local scale = Create("UIScale", { Scale = 1, Parent = target or button })
	button.MouseButton1Down:Connect(function()
		Spring(scale, { Scale = 0.96 }, 6, 1)
	end)
	local function release()
		Spring(scale, { Scale = 1 }, 4, 0.45)
	end
	button.MouseButton1Up:Connect(release)
	button.MouseLeave:Connect(release)
	return scale
end

local function OnDrag(handle, began, moved, ended)
	handle.InputBegan:Connect(function(input)
		if not IsClick(input) then return end
		if began and began(input) == false then return end
		local moveConn, endConn
		moveConn = UserInputService.InputChanged:Connect(function(i)
			if i.UserInputType == Enum.UserInputType.MouseMovement or i == input
				or (input.UserInputType == Enum.UserInputType.Touch and i.UserInputType == Enum.UserInputType.Touch) then
				if moved then moved(i) end
			end
		end)
		endConn = UserInputService.InputEnded:Connect(function(i)
			if i == input or i.UserInputType == Enum.UserInputType.MouseButton1
				or (input.UserInputType == Enum.UserInputType.Touch and i.UserInputType == Enum.UserInputType.Touch) then
				moveConn:Disconnect()
				endConn:Disconnect()
				if ended then ended(i) end
			end
		end)
	end)
end

local Tooltip = {}
function Tooltip.Get()
	if Tooltip.Frame and Tooltip.Frame.Parent then return Tooltip.Frame end
	local f = Create("Frame", {
		Name = "Tooltip",
		AutomaticSize = Enum.AutomaticSize.XY,
		Size = UDim2.new(0, 0, 0, 0),
		Visible = false,
		ZIndex = 50,
		Theme = { BackgroundColor3 = "Glass", BackgroundTransparency = function(th) return math.min(GlassT(th), 0.25) end },
		Parent = GetOverlay(),
	})
	Corner(8, f)
	Rim(f)
	Padding(6, 6, 10, 10, f)
	Tooltip.Label = Text({ Name = "Label", AutomaticSize = Enum.AutomaticSize.XY, TextSize = 12, ZIndex = 51, Parent = f })
	Tooltip.Frame = f
	return f
end

function Tooltip.Attach(gui, text)
	if not text or text == "" then return end
	local token = 0
	gui.MouseEnter:Connect(function()
		token = token + 1
		local my = token
		task.delay(0.45, function()
			if my ~= token then return end
			local f = Tooltip.Get()
			Tooltip.Label.Text = text
			local m = MousePos()
			f.Position = UDim2.new(0, m.X + 14, 0, m.Y + 16)
			f.Visible = true
			Tooltip.Owner = gui
		end)
	end)
	gui.MouseLeave:Connect(function()
		token = token + 1
		if Tooltip.Owner == gui and Tooltip.Frame then
			Tooltip.Frame.Visible = false
		end
	end)
	gui.MouseMoved:Connect(function()
		if Tooltip.Owner == gui and Tooltip.Frame and Tooltip.Frame.Visible then
			local m = MousePos()
			Tooltip.Frame.Position = UDim2.new(0, m.X + 14, 0, m.Y + 16)
		end
	end)
end

local NotifyHolder
local function GetNotifyHolder()
	if NotifyHolder and NotifyHolder.Parent then return NotifyHolder end
	NotifyHolder = Create("Frame", {
		Name = "Notifications",
		AnchorPoint = Vector2.new(1, 1),
		Position = UDim2.new(1, -16, 1, -16),
		Size = UDim2.new(0, 320, 1, -32),
		BackgroundTransparency = 1,
		Parent = GetOverlay(),
	})
	List(NotifyHolder, 10, false, { VerticalAlignment = Enum.VerticalAlignment.Bottom })
	return NotifyHolder
end

local NotifyTypes = {
	Success = { Icon = "check-circle", Color = "Success" },
	Warning = { Icon = "alert-triangle", Color = "Warning" },
	Error = { Icon = "x-circle", Color = "Error" },
	Info = { Icon = "info", Color = "Accent" },
}

function WindUI:Notify(cfg)
	cfg = cfg or {}
	local holder = GetNotifyHolder()
	holder.Position = UDim2.new(1, -16, 1, self.NotificationLower and -8 or -16)
	local kind = NotifyTypes[cfg.Type or ""] or NotifyTypes.Info
	local duration = cfg.Duration
	if duration == nil then duration = 5 end
	local N = { Closed = false }
	local wrap = Create("Frame", {
		Name = "Notification",
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1,
		LayoutOrder = math.floor(tick() * 10) % 1e8,
		Parent = holder,
	})
	local card = Create("Frame", {
		Name = "Card",
		Size = UDim2.new(1, 0, 0, 60),
		Position = UDim2.new(0, 360, 0, 0),
		Theme = {
			BackgroundColor3 = "Glass",
			BackgroundTransparency = function(th) return math.min(GlassT(th), 0.3) end,
		},
		Parent = wrap,
	})
	Corner(14, card)
	Rim(card)
	Sheen(card, 14, 1)
	local inner = Create("Frame", {
		Name = "Inner",
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1,
		ZIndex = 2,
		Parent = card,
	})
	Padding(12, 16, 14, 14, inner)
	FollowHeight(card, inner)
	local accentKey = kind.Color
	local icon = cfg.Icon or kind.Icon
	local iconBox = Create("Frame", {
		Name = "IconBox",
		Size = UDim2.new(0, 30, 0, 30),
		ZIndex = 2,
		Theme = { BackgroundColor3 = accentKey },
		BackgroundTransparency = 0.82,
		Parent = inner,
	})
	Corner(9, iconBox)
	IconImage(icon, 17, {
		AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0), ZIndex = 3,
		Theme = { ImageColor3 = accentKey }, Parent = iconBox,
	})
	local body = Create("Frame", {
		Name = "Body",
		Position = UDim2.new(0, 42, 0, 0),
		Size = UDim2.new(1, cfg.CanClose == false and -42 or -66, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1,
		ZIndex = 2,
		Parent = inner,
	})
	List(body, 3)
	Text({ Name = "Title", Text = cfg.Title or "Notification", Font = "SemiBold", TextSize = 15,
		Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true, ZIndex = 2, LayoutOrder = 1, Parent = body })
	if cfg.Content and cfg.Content ~= "" then
		Text({ Name = "Content", Text = tostring(cfg.Content), TextSize = 13, Font = "Regular",
			Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true, ZIndex = 2, LayoutOrder = 2,
			Theme = { TextColor3 = "SubText" }, Parent = body })
	end
	if cfg.SubContent and cfg.SubContent ~= "" then
		Text({ Name = "SubContent", Text = tostring(cfg.SubContent), TextSize = 12, Font = "Regular",
			Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true, ZIndex = 2, LayoutOrder = 3,
			Theme = { TextColor3 = "Placeholder" }, Parent = body })
	end
	local bar
	if duration and duration > 0 then
		local track = Create("Frame", {
			Name = "Timer",
			AnchorPoint = Vector2.new(0, 1),
			Position = UDim2.new(0, 14, 1, -7),
			Size = UDim2.new(1, -28, 0, 2),
			ZIndex = 2,
			Theme = { BackgroundColor3 = "Track", BackgroundTransparency = "TrackT" },
			Parent = card,
		})
		Corner(1, track)
		bar = Create("Frame", { Name = "Fill", Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = WHITE, ZIndex = 3, Parent = track })
		Corner(1, bar)
		local g = Create("UIGradient", { Parent = bar })
		Bind(g, { Color = AccentSequence })
	end
	function N:Close()
		if N.Closed then return end
		N.Closed = true
		Spring(card, { Position = UDim2.new(0, 360, 0, 0) }, 3.2, 1)
		task.delay(0.22, function()
			local h = wrap.AbsoluteSize.Y
			wrap.AutomaticSize = Enum.AutomaticSize.None
			wrap.Size = UDim2.new(1, 0, 0, h)
			wrap.ClipsDescendants = true
			Spring(wrap, { Size = UDim2.new(1, 0, 0, 0) }, 4, 1)
			task.delay(0.4, function() wrap:Destroy() end)
		end)
	end
	if cfg.CanClose ~= false then
		local close = Create("ImageButton", {
			Name = "Close",
			AnchorPoint = Vector2.new(1, 0),
			Position = UDim2.new(1, 4, 0, -2),
			Size = UDim2.new(0, 22, 0, 22),
			BackgroundTransparency = 1,
			Image = GetIcon("x") or "",
			ZIndex = 4,
			Theme = { ImageColor3 = "SubText" },
			Parent = inner,
		})
		close.MouseButton1Click:Connect(function() N:Close() end)
	end
	Spring(card, { Position = UDim2.new(0, 0, 0, 0) }, 2.6, 0.72)
	if bar then
		Tween(bar, TweenInfo.new(duration, Enum.EasingStyle.Linear), { Size = UDim2.new(0, 0, 1, 0) })
		task.delay(duration, function() N:Close() end)
	end
	return N
end

local NamedColors = {
	Red = RGB(239, 68, 68), Orange = RGB(249, 115, 22), Yellow = RGB(234, 179, 8),
	Green = RGB(34, 197, 94), Blue = RGB(59, 130, 246), Purple = RGB(168, 85, 247),
	Pink = RGB(236, 72, 153), Grey = RGB(120, 120, 130), Gray = RGB(120, 120, 130), White = WHITE,
}

local function ResolveColor(c)
	if c == nil then return nil end
	if NamedColors[c] then return NamedColors[c] end
	return ToColor(c, nil)
end

local function ColorToHex(c)
	return string.format("%02X%02X%02X",
		math.floor(c.R * 255 + 0.5), math.floor(c.G * 255 + 0.5), math.floor(c.B * 255 + 0.5))
end

local function ToHSV(c)
	local r, g, b = c.R, c.G, c.B
	local mx, mn = math.max(r, g, b), math.min(r, g, b)
	local d = mx - mn
	local h = 0
	if d > 0 then
		if mx == r then h = ((g - b) / d) % 6
		elseif mx == g then h = (b - r) / d + 2
		else h = (r - g) / d + 4 end
		h = h / 6
	end
	local s = mx > 0 and d / mx or 0
	return h, s, mx
end

local function IsLucide(icon)
	if type(icon) ~= "string" then return false end
	local name = icon:gsub("^lucide[%-:]", ""):lower()
	return IconMap[name] ~= nil
end

local HostMethods = {}
local HostMT = { __index = HostMethods }

local function NewHost(window, tab, container, obj)
	local h = setmetatable(obj or {}, HostMT)
	h.Window = window
	h.Tab = tab or h
	h.Container = container
	h._order = 0
	return h
end

function HostMethods:_Order()
	self._order = self._order + 1
	return self._order
end

function HostMethods:_Added() end

local function NormalizeArgs(a, b)
	local cfg
	if type(a) == "table" then
		cfg = a
	elseif type(b) == "table" then
		cfg = b
		if cfg.Flag == nil and a ~= nil then cfg.Flag = a end
	elseif a ~= nil then
		cfg = { Title = tostring(a) }
	else
		cfg = {}
	end
	if cfg.Title == nil then cfg.Title = cfg.Name end
	if cfg.Desc == nil then cfg.Desc = cfg.Description or cfg.Content end
	if cfg.Value == nil and cfg.Default ~= nil then cfg.Value = cfg.Default end
	return cfg
end

local function ElementBase(host, cfg, opt)
	opt = opt or {}
	local window, tab = host.Window, host.Tab
	local state = { Hover = false, Press = false }
	local tint = ResolveColor(cfg.Color)
	local E = {
		__type = opt.Type, Type = opt.Type,
		Title = cfg.Title, Desc = cfg.Desc,
		Locked = false, Visible = true,
		Window = window, Tab = tab, Parent = host,
		Callback = cfg.Callback,
		UIElements = {},
	}
	local root = Create("Frame", {
		Name = opt.Type or "Element",
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		LayoutOrder = host:_Order(),
		Theme = {
			BackgroundColor3 = function(th)
				if state.Active then return th.Accent end
				return tint or th.Element
			end,
			BackgroundTransparency = function(th)
				local base = state.Active and th.ActiveT or (tint and 0.78 or th.ElementT)
				if state.Press then return base - th.HoverDelta * 1.8 end
				if state.Hover then return base - th.HoverDelta end
				return base
			end,
		},
		Parent = host.Container,
	})
	Corner(12, root)
	local stroke = Rim(root, function(th)
		local t = th.ElementStrokeT
		if state.Active then t = t - 0.2 end
		if state.Hover then t = t - 0.24 end
		return math.max(t, 0)
	end)
	List(root, 0)
	local header = Create("Frame", {
		Name = "Header",
		Size = UDim2.new(1, 0, 0, 44),
		BackgroundTransparency = 1,
		LayoutOrder = 1,
		Parent = root,
	})
	local inner = Create("Frame", {
		Name = "Inner",
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1,
		ZIndex = 2,
		Parent = header,
	})
	Padding(13, 13, 14, 14, inner)
	Create("Frame", { Name = "MinHeight", Size = UDim2.new(0, 0, 0, opt.MinHeight or 18), BackgroundTransparency = 1, Parent = inner })
	FollowHeight(header, inner)
	local fx = Create("Frame", {
		Name = "FX",
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		ClipsDescendants = true,
		ZIndex = 1,
		Parent = header,
	})
	local iconOff = 0
	local iconSrc = cfg.Icon or (opt.Type == "Paragraph" and cfg.Image) or nil
	local iconImg
	if iconSrc and GetIcon(iconSrc) then
		if IsLucide(iconSrc) then
			local chipColor = ResolveColor(cfg.IconColor)
			local chip = Create("Frame", {
				Name = "IconChip",
				AnchorPoint = Vector2.new(0, 0.5),
				Position = UDim2.new(0, 14, 0.5, 0),
				Size = UDim2.new(0, 30, 0, 30),
				BackgroundColor3 = chipColor or WHITE,
				ZIndex = 2,
				Parent = header,
			})
			Corner(9, chip)
			if not chipColor then
				local g = Create("UIGradient", { Rotation = 45, Parent = chip })
				Bind(g, { Color = AccentSequence })
			end
			Create("Frame", {
				Name = "Gloss",
				Size = UDim2.new(1, 0, 0.5, 0),
				BackgroundColor3 = WHITE,
				BackgroundTransparency = 0.82,
				BorderSizePixel = 0,
				ZIndex = 2,
				Parent = chip,
			}, {
				Create("UIGradient", { Rotation = 90, Transparency = NS({ { 0, 0 }, { 1, 1 } }) }),
			})
			Corner(9, chip:FindFirstChild("Gloss"))
			iconImg = IconImage(iconSrc, 17, {
				AnchorPoint = Vector2.new(0.5, 0.5),
				Position = UDim2.new(0.5, 0, 0.5, 0),
				ZIndex = 3,
				Theme = { ImageColor3 = chipColor and function() return WHITE end or "OnAccent" },
				Parent = chip,
			})
			iconOff = 42
		else
			local size = cfg.ImageSize or cfg.IconSize or 20
			if type(size) ~= "number" then size = 20 end
			size = math.min(size, 48)
			iconImg = Create("ImageLabel", {
				Name = "Icon",
				Image = GetIcon(iconSrc) or "",
				AnchorPoint = Vector2.new(0, 0.5),
				Position = UDim2.new(0, 14, 0.5, 0),
				Size = UDim2.new(0, size, 0, size),
				BackgroundTransparency = 1,
				ZIndex = 2,
				Parent = header,
			})
			Corner(8, iconImg)
			iconOff = size + 12
		end
	end
	local right = opt.Right or 0
	local labels = Create("Frame", {
		Name = "Labels",
		Position = UDim2.new(0, iconOff, 0, 0),
		Size = UDim2.new(1, -(iconOff + right + (right > 0 and 14 or 0)), 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1,
		Parent = inner,
	})
	List(labels, 3)
	local title = Text({
		Name = "Title",
		Text = cfg.Title or "",
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		TextWrapped = true,
		Visible = cfg.Title ~= nil and cfg.Title ~= "",
		LayoutOrder = 1,
		Parent = labels,
	})
	local desc = Text({
		Name = "Desc",
		Text = cfg.Desc and tostring(cfg.Desc) or "",
		TextSize = 13,
		Font = "Regular",
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		TextWrapped = true,
		Visible = cfg.Desc ~= nil and cfg.Desc ~= "",
		LayoutOrder = 2,
		Theme = { TextColor3 = "SubText" },
		Parent = labels,
	})
	local control
	if right > 0 then
		control = Create("Frame", {
			Name = "Control",
			AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, -14, 0.5, 0),
			Size = UDim2.new(0, right, 0, opt.ControlHeight or 28),
			BackgroundTransparency = 1,
			ZIndex = 4,
			Parent = header,
		})
	end
	local click
	if opt.Clickable then
		click = Create("TextButton", {
			Name = "Click",
			Text = "",
			AutoButtonColor = false,
			BackgroundTransparency = 1,
			Size = UDim2.new(1, 0, 1, 0),
			ZIndex = 3,
			Parent = header,
		})
		click.MouseButton1Down:Connect(function()
			if E.Locked then return end
			state.Press = true
			Restyle(root, 7)
			Ripple(fx)
		end)
		local function up()
			if state.Press then
				state.Press = false
				Restyle(root, 4)
			end
		end
		click.MouseButton1Up:Connect(up)
		click.MouseLeave:Connect(up)
	end
	root.MouseEnter:Connect(function()
		state.Hover = true
		Restyle(root, 6)
		Restyle(stroke, 6)
	end)
	root.MouseLeave:Connect(function()
		state.Hover = false
		state.Press = false
		Restyle(root, 4)
		Restyle(stroke, 4)
	end)
	local lock = Create("TextButton", {
		Name = "Lock",
		Text = "",
		AutoButtonColor = false,
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		ZIndex = 20,
		Visible = false,
		Theme = { BackgroundColor3 = "Glass" },
		Parent = header,
	})
	Corner(12, lock)
	local lockRow = Create("Frame", {
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -14, 0.5, 0),
		Size = UDim2.new(0, 0, 0, 20),
		AutomaticSize = Enum.AutomaticSize.X,
		BackgroundTransparency = 1,
		ZIndex = 21,
		Parent = lock,
	})
	List(lockRow, 6, true, { VerticalAlignment = Enum.VerticalAlignment.Center })
	local lockIcon = IconImage("lock", 15, { ZIndex = 21, ImageTransparency = 1, LayoutOrder = 1, Theme = { ImageColor3 = "Text" }, Parent = lockRow })
	local lockText = Text({
		Name = "Reason", Text = "", TextSize = 12, ZIndex = 21, TextTransparency = 1, LayoutOrder = 2,
		AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.new(0, 0, 1, 0), Parent = lockRow,
	})
	E.ElementFrame = root
	E.UIElements.Main = root
	E.UIElements.Header = header
	E.UIElements.Title = title
	E.UIElements.Desc = desc
	function E:SetTitle(t)
		E.Title = t
		title.Text = t and tostring(t) or ""
		title.Visible = t ~= nil and t ~= ""
	end
	function E:SetDesc(d)
		E.Desc = d
		desc.Text = d and tostring(d) or ""
		desc.Visible = d ~= nil and d ~= ""
	end
	E.SetDescription = E.SetDesc
	E.SetContent = E.SetDesc
	function E:Lock(reason)
		E.Locked = true
		if E._OnLock then E._OnLock() end
		lockText.Text = reason or cfg.LockedTitle or ""
		lock.Visible = true
		Spring(lock, { BackgroundTransparency = 0.42 }, 4, 1)
		Spring(lockIcon, { ImageTransparency = 0.1 }, 4, 1)
		Spring(lockText, { TextTransparency = 0.1 }, 4, 1)
	end
	function E:Unlock()
		E.Locked = false
		Spring(lock, { BackgroundTransparency = 1 }, 4, 1)
		Spring(lockIcon, { ImageTransparency = 1 }, 4, 1)
		Spring(lockText, { TextTransparency = 1 }, 4, 1)
		task.delay(0.35, function()
			if not E.Locked then lock.Visible = false end
		end)
	end
	function E:SetVisible(v)
		E.Visible = v and true or false
		root.Visible = E.Visible
	end
	function E:Highlight()
		Set(stroke, { Color = WindUI.Theme.Accent, Transparency = 0 })
		task.delay(0.15, function() Restyle(stroke, 1.2) end)
	end
	function E:Destroy()
		root:Destroy()
		local i = Find(tab.Elements, E)
		if i then table.remove(tab.Elements, i) end
		i = Find(window.AllElements, E)
		if i then table.remove(window.AllElements, i) end
		if E.Flag then
			window.Flags[E.Flag] = nil
			if WindUI.Options[E.Flag] == E then WindUI.Options[E.Flag] = nil end
		end
	end
	function E:GetValue() return E.Value end
	E.Get = E.GetValue
	function E:OnChanged(fn)
		E.Changed = fn
		SafeCall(fn, E.Value)
	end
	function E._Fire(...)
		SafeCall(E.Callback, ...)
		SafeCall(E.Changed, ...)
	end
	function E._SetActive(on, instant)
		state.Active = on and true or false
		Restyle(root, instant and 60 or 3.5)
		Restyle(stroke, instant and 60 or 3.5)
	end
	table.insert(tab.Elements, E)
	table.insert(window.AllElements, E)
	return E, {
		Root = root, Header = header, Labels = labels, Title = title, Desc = desc,
		Control = control, Click = click, Stroke = stroke, State = state, Icon = iconImg,
	}
end

local function Finalize(E, cfg, host)
	local w = host.Window
	if cfg.Flag then
		E.Flag = cfg.Flag
		w.Flags[cfg.Flag] = E
		WindUI.Options[cfg.Flag] = E
	end
	if cfg.Locked then E:Lock(cfg.LockedTitle) end
	if cfg.Tooltip then Tooltip.Attach(E.ElementFrame, cfg.Tooltip) end
	if cfg.Visible == false then E:SetVisible(false) end
	host:_Added(E)
	return E
end

local function MakeBody(root, autoSize)
	return Create("Frame", {
		Name = "Body",
		Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = autoSize and Enum.AutomaticSize.Y or Enum.AutomaticSize.None,
		ClipsDescendants = not autoSize,
		BackgroundTransparency = 1,
		LayoutOrder = 2,
		Parent = root,
	})
end

local function Field(parent, props)
	local p = {
		Name = "Field",
		Theme = { BackgroundColor3 = "Field", BackgroundTransparency = "FieldT" },
		Parent = parent,
	}
	for k, v in pairs(props or {}) do p[k] = v end
	local f = Create("Frame", p)
	Corner(9, f)
	return f
end

local function AccentFill(parent, props)
	local p = { BackgroundColor3 = WHITE, BorderSizePixel = 0, Parent = parent }
	for k, v in pairs(props or {}) do p[k] = v end
	local f = Create("Frame", p)
	local g = Create("UIGradient", { Parent = f })
	Bind(g, { Color = AccentSequence })
	return f, g
end

local Elements = {}

function Elements.Toggle(host, cfg)
	local checkbox = cfg.Type == "Checkbox"
	local E, B = ElementBase(host, cfg, { Type = "Toggle", Right = checkbox and 26 or 48, Clickable = true })
	E.Value = cfg.Value and true or false
	local render
	if checkbox then
		local box = Create("Frame", {
			Name = "Checkbox",
			AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, 0, 0.5, 0),
			Size = UDim2.new(0, 24, 0, 24),
			Theme = {
				BackgroundColor3 = function(th) return E.Value and th.Accent or th.Track end,
				BackgroundTransparency = function(th) return E.Value and 0 or th.TrackT end,
			},
			Parent = B.Control,
		})
		Corner(7, box)
		Rim(box, "ElementStrokeT")
		local check = IconImage("check", 16, {
			AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0), ZIndex = 4,
			Theme = { ImageColor3 = "OnAccent" }, Parent = box,
		})
		local scale = Create("UIScale", { Scale = E.Value and 1 or 0, Parent = check })
		render = function(animate)
			if animate then
				Restyle(box, 5)
				Spring(scale, { Scale = E.Value and 1 or 0 }, 4.5, 0.5)
			else
				Restyle(box, 50)
				Set(scale, { Scale = E.Value and 1 or 0 })
			end
		end
	else
		local track = Create("Frame", {
			Name = "Track",
			AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, 0, 0.5, 0),
			Size = UDim2.new(0, 46, 0, 26),
			Theme = { BackgroundColor3 = "Track", BackgroundTransparency = "TrackT" },
			Parent = B.Control,
		})
		Corner(UDim.new(1, 0), track)
		Rim(track, "ElementStrokeT")
		local fill = AccentFill(track, { Name = "Fill", Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = E.Value and 0 or 1, ZIndex = 2 })
		Corner(UDim.new(1, 0), fill)
		local knob = Create("Frame", {
			Name = "Knob",
			AnchorPoint = Vector2.new(0.5, 0.5),
			Position = UDim2.new(0, E.Value and 33 or 13, 0.5, 0),
			Size = UDim2.new(0, 20, 0, 20),
			BackgroundColor3 = WHITE,
			ZIndex = 4,
			Parent = track,
		})
		Corner(UDim.new(1, 0), knob)
		Create("UIStroke", { Color = BLACK, Transparency = 0.86, Thickness = 1, Parent = knob })
		Create("UIGradient", {
			Rotation = 90,
			Color = CS({ { 0, WHITE }, { 1, RGB(222, 228, 240) } }),
			Parent = knob,
		})
		B.Click.MouseButton1Down:Connect(function()
			if E.Locked then return end
			Spring(knob, { Size = UDim2.new(0, 25, 0, 20) }, 6, 1)
		end)
		render = function(animate)
			local x = E.Value and 33 or 13
			if animate then
				Spring(fill, { BackgroundTransparency = E.Value and 0 or 1 }, 4, 1)
				Spring(knob, { Size = UDim2.new(0, 26, 0, 20) }, 8, 1)
				Spring(knob, { Position = UDim2.new(0, x, 0.5, 0) }, 3.2, 0.6)
				task.delay(0.12, function()
					Spring(knob, { Size = UDim2.new(0, 20, 0, 20) }, 3.6, 0.45)
				end)
			else
				Set(fill, { BackgroundTransparency = E.Value and 0 or 1 })
				Set(knob, { Position = UDim2.new(0, x, 0.5, 0), Size = UDim2.new(0, 20, 0, 20) })
			end
		end
	end
	function E:Set(v, isCallback)
		E.Value = v and true or false
		render(true)
		E._SetActive(E.Value)
		if isCallback ~= false then E._Fire(E.Value) end
	end
	E.SetValue = E.Set
	B.Click.MouseButton1Click:Connect(function()
		if E.Locked then return end
		E:Set(not E.Value)
	end)
	render(false)
	E._SetActive(E.Value, true)
	return Finalize(E, cfg, host)
end

function Elements.Slider(host, cfg)
	local v = cfg.Value
	local min, max, def
	if type(v) == "table" then
		min, max, def = v.Min, v.Max, v.Default
	else
		min, max, def = cfg.Min, cfg.Max, v
	end
	min = tonumber(min) or 0
	max = tonumber(max) or 100
	if max <= min then max = min + 1 end
	def = tonumber(def) or min
	local step = tonumber(cfg.Step)
	local decimals = 0
	if cfg.Rounding and not step then
		decimals = cfg.Rounding
		step = 10 ^ (-decimals)
	end
	step = step or 1
	if decimals == 0 then
		local s = tostring(step)
		local dot = s:find("%.")
		if dot then decimals = #s - dot end
	end
	local showBox = cfg.IsTextbox ~= false
	local width = cfg.Width or 200
	local E, B = ElementBase(host, cfg, { Type = "Slider", Right = width, ControlHeight = 28 })
	E.Value = { Min = min, Max = max, Default = def }
	E.Step = step
	local function fmt(x)
		return string.format("%." .. decimals .. "f", x)
	end
	local function quantize(x)
		x = math.clamp(x, min, max)
		x = min + math.floor((x - min) / step + 0.5) * step
		return tonumber(fmt(math.clamp(x, min, max)))
	end
	E.Value.Default = quantize(def)
	local boxW = showBox and 48 or 0
	local area = Create("TextButton", {
		Name = "Area",
		Text = "",
		AutoButtonColor = false,
		BackgroundTransparency = 1,
		Size = UDim2.new(1, -(boxW + (showBox and 12 or 0)), 1, 0),
		Position = UDim2.new(0, 6, 0, 0),
		Parent = B.Control,
	})
	local track = Create("Frame", {
		Name = "Track",
		AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, 0, 0.5, 0),
		Size = UDim2.new(1, 0, 0, 6),
		Theme = { BackgroundColor3 = "Track", BackgroundTransparency = "TrackT" },
		Parent = area,
	})
	Corner(UDim.new(1, 0), track)
	local fill = AccentFill(track, { Name = "Fill", Size = UDim2.new(0, 0, 1, 0), ZIndex = 2 })
	Corner(UDim.new(1, 0), fill)
	local knob = Create("Frame", {
		Name = "Knob",
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0, 0, 0.5, 0),
		Size = UDim2.new(0, 16, 0, 16),
		BackgroundColor3 = WHITE,
		ZIndex = 4,
		Parent = area,
	})
	Corner(UDim.new(1, 0), knob)
	local knobRing = Create("UIStroke", { Thickness = 2, Transparency = 0.4, Theme = { Color = "Accent" }, Parent = knob })
	local tip, tipLabel
	if cfg.IsTooltip then
		tip = Create("Frame", {
			Name = "Tooltip",
			AnchorPoint = Vector2.new(0.5, 1),
			Position = UDim2.new(0.5, 0, 0, -6),
			Size = UDim2.new(0, 0, 0, 22),
			AutomaticSize = Enum.AutomaticSize.X,
			Visible = false,
			ZIndex = 8,
			Theme = { BackgroundColor3 = "Accent" },
			Parent = knob,
		})
		Corner(7, tip)
		Padding(0, 0, 8, 8, tip)
		tipLabel = Text({ Size = UDim2.new(0, 0, 1, 0), AutomaticSize = Enum.AutomaticSize.X, TextSize = 12, Font = "SemiBold", ZIndex = 9, Theme = { TextColor3 = "OnAccent" }, Parent = tip })
	end
	local box, boxFocused = nil, false
	if showBox then
		local holder = Field(B.Control, {
			AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, 0, 0.5, 0),
			Size = UDim2.new(0, boxW, 0, 26),
		})
		box = Create("TextBox", {
			Name = "Value",
			Size = UDim2.new(1, 0, 1, 0),
			BackgroundTransparency = 1,
			Text = fmt(E.Value.Default),
			ClearTextOnFocus = false,
			Font = "SemiBold",
			TextSize = 13,
			TextXAlignment = Enum.TextXAlignment.Center,
			Theme = { TextColor3 = "Text" },
			Parent = holder,
		})
		box.Focused:Connect(function() boxFocused = true end)
	end
	local function render(instant)
		local p = (E.Value.Default - min) / (max - min)
		if instant then
			Set(fill, { Size = UDim2.new(p, 0, 1, 0) })
			Set(knob, { Position = UDim2.new(p, 0, 0.5, 0) })
		else
			Spring(fill, { Size = UDim2.new(p, 0, 1, 0) }, 6, 0.9)
			Spring(knob, { Position = UDim2.new(p, 0, 0.5, 0) }, 6, 0.9)
		end
		if box and not boxFocused then box.Text = fmt(E.Value.Default) end
		if tipLabel then tipLabel.Text = fmt(E.Value.Default) end
	end
	function E:Set(x)
		x = tonumber(x)
		if not x then return end
		E.Value.Default = quantize(x)
		render(false)
		E._Fire(E.Value.Default)
	end
	E.SetValue = E.Set
	function E:GetValue() return E.Value.Default end
	E.Get = E.GetValue
	function E:SetMin(m)
		min = tonumber(m) or min
		E.Value.Min = min
		E:Set(E.Value.Default)
	end
	function E:SetMax(m)
		max = tonumber(m) or max
		E.Value.Max = max
		E:Set(E.Value.Default)
	end
	function E:OnChanged(fn)
		E.Changed = fn
		SafeCall(fn, E.Value.Default)
	end
	if box then
		box.FocusLost:Connect(function()
			boxFocused = false
			local n = tonumber(box.Text)
			if n and not E.Locked then
				E:Set(n)
			else
				box.Text = fmt(E.Value.Default)
			end
		end)
	end
	local function fromX(px)
		local p = (px - track.AbsolutePosition.X) / math.max(track.AbsoluteSize.X, 1)
		local x = quantize(min + Clamp01(p) * (max - min))
		if x ~= E.Value.Default then
			E.Value.Default = x
			render(false)
			E._Fire(x)
		end
	end
	OnDrag(area, function(input)
		if E.Locked then return false end
		Spring(knob, { Size = UDim2.new(0, 22, 0, 22) }, 5, 0.55)
		Spring(track, { Size = UDim2.new(1, 0, 0, 8) }, 5, 1)
		Spring(knobRing, { Transparency = 0 }, 5, 1)
		if tip then tip.Visible = true end
		fromX(input.Position.X)
	end, function(input)
		fromX(input.Position.X)
	end, function()
		Spring(knob, { Size = UDim2.new(0, 16, 0, 16) }, 4, 0.5)
		Spring(track, { Size = UDim2.new(1, 0, 0, 6) }, 5, 1)
		Spring(knobRing, { Transparency = 0.4 }, 5, 1)
		if tip then tip.Visible = false end
	end)
	render(true)
	return Finalize(E, cfg, host)
end

local function ItemKey(item)
	if type(item) == "table" then return tostring(item.Title or item.Name or item.Value or "") end
	return tostring(item)
end

function Elements.Dropdown(host, cfg)
	local width = math.clamp(cfg.MenuWidth or 170, 120, 240)
	local E, B = ElementBase(host, cfg, { Type = "Dropdown", Right = width, Clickable = true })
	E.Values = cfg.Values or {}
	E.Multi = cfg.Multi and true or false
	E.AllowNone = cfg.AllowNone
	E.Opened = false
	local function normalize(val)
		if E.Multi then
			local out = {}
			if type(val) == "table" and val.Title == nil then
				if #val > 0 then
					for _, x in ipairs(val) do table.insert(out, x) end
				else
					for k, on in pairs(val) do
						if on == true then table.insert(out, k) end
					end
				end
			elseif val ~= nil then
				table.insert(out, val)
			end
			return out
		end
		if type(val) == "number" and E.Values[val] ~= nil then return E.Values[val] end
		return val
	end
	E.Value = normalize(cfg.Value)
	local function isSelected(item)
		local k = ItemKey(item)
		if E.Multi then
			for _, x in ipairs(E.Value) do
				if ItemKey(x) == k then return true end
			end
			return false
		end
		return E.Value ~= nil and ItemKey(E.Value) == k
	end
	local function displayText()
		if E.Multi then
			if #E.Value == 0 then return "--" end
			local t = {}
			for _, x in ipairs(E.Value) do table.insert(t, ItemKey(x)) end
			return table.concat(t, ", ")
		end
		if E.Value == nil then return "--" end
		return ItemKey(E.Value)
	end
	local field = Field(B.Control, { Size = UDim2.new(1, 0, 1, 0) })
	Rim(field, "ElementStrokeT")
	local display = Text({
		Name = "Display",
		Text = displayText(),
		TextSize = 13,
		Position = UDim2.new(0, 10, 0, 0),
		Size = UDim2.new(1, -36, 1, 0),
		TextTruncate = Enum.TextTruncate.AtEnd,
		Parent = field,
	})
	local chevron = IconImage("chevron-down", 16, {
		AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -8, 0.5, 0),
		Theme = { ImageColor3 = "SubText" }, Parent = field,
	})
	local body = MakeBody(B.Root, false)
	body.Size = UDim2.new(1, 0, 0, 0)
	body.ClipsDescendants = true
	local list = Create("Frame", {
		Name = "List",
		Size = UDim2.new(1, -28, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1,
		Position = UDim2.new(0, 14, 0, 0),
		Parent = body,
	})
	List(list, 4)
	Create("Frame", { Name = "Pad", Size = UDim2.new(1, 0, 0, 6), BackgroundTransparency = 1, Parent = list })
	local rows = {}
	local function makeRow(item)
		local row = Create("TextButton", {
			Name = ItemKey(item),
			Text = "",
			AutoButtonColor = false,
			Size = UDim2.new(1, 0, 0, 32),
			BackgroundTransparency = 1,
			Theme = { BackgroundColor3 = "Accent" },
			Parent = list,
		})
		Corner(8, row)
		local rowLabel = Text({
			Name = "Label", Text = ItemKey(item), TextSize = 13,
			Position = UDim2.new(0, 10, 0, 0), Size = UDim2.new(1, -36, 1, 0),
			Parent = row,
		})
		local check = IconImage("check", 14, {
			AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0),
			Visible = isSelected(item), Theme = { ImageColor3 = "Accent" }, Parent = row,
		})
		row.MouseEnter:Connect(function()
			row.BackgroundTransparency = 0.9
		end)
		row.MouseLeave:Connect(function()
			row.BackgroundTransparency = 1
		end)
		row.MouseButton1Click:Connect(function()
			if E.Locked then return end
			if E.Multi then
				local k = ItemKey(item)
				local found = false
				for i, x in ipairs(E.Value) do
					if ItemKey(x) == k then
						table.remove(E.Value, i)
						found = true
						break
					end
				end
				if not found then table.insert(E.Value, item) end
			else
				E.Value = item
			end
			display.Text = displayText()
			for _, r in ipairs(rows) do
				r.Check.Visible = isSelected(r.Item)
			end
			if not E.Multi then
				E:Close()
			end
			E._Fire(E.Value)
		end)
		row.Check = check
		row.Item = item
		return row
	end
	for _, item in ipairs(E.Values) do
		table.insert(rows, makeRow(item))
	end
	function E:Open()
		if E.Opened then return end
		E.Opened = true
		local h = list.AbsoluteSize.Y
		if h == 0 then h = #E.Values * 36 + 6 end
		body.Size = UDim2.new(1, 0, 0, 0)
		Spring(body, { Size = UDim2.new(1, 0, 0, h) }, 6, 0.9)
		Spring(chevron, { Rotation = 180 }, 6, 1)
	end
	function E:Close()
		if not E.Opened then return end
		E.Opened = false
		Spring(body, { Size = UDim2.new(1, 0, 0, 0) }, 6, 1)
		Spring(chevron, { Rotation = 0 }, 6, 1)
	end
	B.Click.MouseButton1Click:Connect(function()
		if E.Locked then return end
		if E.Opened then E:Close() else E:Open() end
	end)
	function E:Set(val, isCallback)
		E.Value = normalize(val)
		display.Text = displayText()
		for _, r in ipairs(rows) do
			r.Check.Visible = isSelected(r.Item)
		end
		if isCallback ~= false then E._Fire(E.Value) end
	end
	E.SetValue = E.Set
	function E:GetValue() return E.Value end
	E.Get = E.GetValue
	function E:OnChanged(fn)
		E.Changed = fn
		SafeCall(fn, E.Value)
	end
	return Finalize(E, cfg, host)
end

function Elements.Button(host, cfg)
	local E, B = ElementBase(host, cfg, { Type = "Button", Right = 0, Clickable = true })
	local btn = Create("TextButton", {
		Name = "Button",
		Text = "",
		AutoButtonColor = false,
		BackgroundTransparency = 1,
		Size = UDim2.new(1, 0, 1, 0),
		ZIndex = 5,
		Parent = B.Click,
	})
	btn.MouseButton1Click:Connect(function()
		if E.Locked then return end
		SafeCall(cfg.Callback)
	end)
	PressScale(B.Click)
	return Finalize(E, cfg, host)
end

function Elements.Section(host, cfg)
	local E = {
		__type = "Section", Type = "Section",
		Title = cfg.Title or cfg.Name, Desc = cfg.Desc,
		Window = host.Window, Tab = host.Tab, Parent = host,
		UIElements = {},
	}
	local root = Create("Frame", {
		Name = "Section",
		Size = UDim2.new(1, 0, 0, 32),
		BackgroundTransparency = 1,
		LayoutOrder = host:_Order(),
		Parent = host.Container,
	})
	local label = Text({
		Name = "Title",
		Text = cfg.Title or "",
		TextSize = 13,
		Font = "SemiBold",
		Position = UDim2.new(0, 4, 0, 0),
		Size = UDim2.new(1, -8, 1, 0),
		Theme = { TextColor3 = "SubText" },
		Parent = root,
	})
	E.ElementFrame = root
	function E:SetTitle(t)
		E.Title = t
		label.Text = t or ""
	end
	function E:Destroy() root:Destroy() end
	function E:SetVisible(v) root.Visible = v and true or false end
	return E
end

function Elements.Paragraph(host, cfg)
	local E, B = ElementBase(host, cfg, { Type = "Paragraph", Right = 0, MinHeight = 24 })
	E.Value = cfg.Text or cfg.Content or cfg.Desc or ""
	function E:Set(t)
		E.Value = t
		E:SetDesc(t)
	end
	return Finalize(E, cfg, host)
end

local function MakeTab(window, title, icon, parentContainer)
	local tab = NewHost(window, nil, nil, {})
	tab.Elements = {}
	tab.Title = title
	tab.Icon = icon
	tab.Window = window
	tab.Tab = tab
	tab.IsTab = true
	local btn = Create("TextButton", {
		Name = "Tab_" .. tostring(title),
		Text = "",
		AutoButtonColor = false,
		Size = UDim2.new(1, 0, 0, 36),
		BackgroundTransparency = 1,
		Parent = parentContainer,
	})
	Corner(9, btn)
	local active = Create("Frame", {
		Name = "Active",
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		ZIndex = 1,
		Theme = { BackgroundColor3 = "Accent" },
		Parent = btn,
	})
	Corner(9, active)
	local iconImg
	if icon and GetIcon(icon) then
		iconImg = IconImage(icon, 16, {
			AnchorPoint = Vector2.new(0, 0.5),
			Position = UDim2.new(0, 12, 0.5, 0),
			ZIndex = 3,
			Theme = { ImageColor3 = "SubText" },
			Parent = btn,
		})
	end
	local label = Text({
		Name = "Label",
		Text = title,
		TextSize = 13,
		Font = "SemiBold",
		Position = UDim2.new(0, iconImg and 36 or 12, 0, 0),
		Size = UDim2.new(1, -(iconImg and 44 or 20), 1, 0),
		ZIndex = 3,
		Theme = { TextColor3 = "SubText" },
		Parent = btn,
	})
	local content = Create("ScrollingFrame", {
		Name = "Content_" .. tostring(title),
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ScrollBarThickness = 0,
		CanvasSize = UDim2.new(0, 0, 0, 0),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		Visible = false,
		ZIndex = 1,
		Parent = window.Container,
	})
	List(content, 8)
	Padding(12, 12, 12, 12, content)
	tab.Button = btn
	tab.Active = active
	tab.Content = content
	tab.IconImg = iconImg
	tab.Label = label
	function tab:SetActive(on)
		if on then
			Spring(active, { BackgroundTransparency = 0.86 }, 4, 1)
			if iconImg then Spring(iconImg, { ImageColor3 = WindUI.Theme.Accent }, 4, 1) end
			Spring(label, { TextColor3 = WindUI.Theme.Text }, 4, 1)
		else
			Set(active, { BackgroundTransparency = 1 })
			if iconImg then Set(iconImg, { ImageColor3 = WindUI.Theme.SubText }) end
			Set(label, { TextColor3 = WindUI.Theme.SubText })
		end
		content.Visible = on
	end
	btn.MouseButton1Click:Connect(function()
		window:SelectTab(tab)
	end)
	btn.MouseEnter:Connect(function()
		if window.CurrentTab ~= tab then
			Spring(label, { TextColor3 = WindUI.Theme.Text }, 4, 1)
		end
	end)
	btn.MouseLeave:Connect(function()
		if window.CurrentTab ~= tab then
			Spring(label, { TextColor3 = WindUI.Theme.SubText }, 4, 1)
		end
	end)
	table.insert(window.Tabs, tab)
	if #window.Tabs == 1 then
		window:SelectTab(tab)
	end
	return tab
end

local TabMethods = {}
local TabMT = { __index = function(self, key)
	if key == "Toggle" then return function(_, cfg) return Elements.Toggle(self, NormalizeArgs(cfg)) end end
	if key == "Checkbox" then return function(_, cfg)
		cfg = NormalizeArgs(cfg)
		cfg.Type = "Checkbox"
		return Elements.Toggle(self, cfg)
	end end
	if key == "Slider" then return function(_, cfg) return Elements.Slider(self, NormalizeArgs(cfg)) end end
	if key == "Dropdown" then return function(_, cfg) return Elements.Dropdown(self, NormalizeArgs(cfg)) end end
	if key == "Button" then return function(_, cfg) return Elements.Button(self, NormalizeArgs(cfg)) end end
	if key == "Paragraph" then return function(_, cfg) return Elements.Paragraph(self, NormalizeArgs(cfg)) end end
	if key == "Section" then return function(_, cfg) return Elements.Section(self, NormalizeArgs(cfg)) end end
	return nil
end }

function WindUI:CreateWindow(cfg)
	cfg = cfg or {}
	local window = NewHost(self, nil, nil, {})
	window.Title = cfg.Title or "Window"
	window.Author = cfg.Author or ""
	window.Size = cfg.Size or UDim2.fromOffset(600, 500)
	window.Tabs = {}
	window.CurrentTab = nil
	window.Flags = {}
	window.AllElements = {}
	window.Theme = cfg.Theme
	window.Minimized = false
	if cfg.Theme and self.Themes[cfg.Theme] then
		self.Theme = self.Themes[cfg.Theme]
		self.CurrentThemeName = cfg.Theme
	end
	local gui = NewScreenGui("LiquidGlass_Window", 10005)
	window.Gui = gui
	local root = Create("Frame", {
		Name = "Root",
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0.5, 0, 0.5, 0),
		Size = window.Size,
		BackgroundTransparency = 1,
		Parent = gui,
	})
	Shadow(root, 100, 0)
	local glass = Create("Frame", {
		Name = "Glass",
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		ClipsDescendants = true,
		ZIndex = 1,
		Theme = {
			BackgroundColor3 = "Glass",
			BackgroundTransparency = function(th) return GlassT(th) end,
		},
		Parent = root,
	})
	Corner(16, glass)
	Rim(glass, "StrokeT")
	Sheen(glass, 16, 2)
	Noise(glass, 16, 1)
	local header = Create("Frame", {
		Name = "Header",
		Size = UDim2.new(1, 0, 0, 44),
		BackgroundTransparency = 1,
		ZIndex = 3,
		Parent = glass,
	})
	local title = Text({
		Name = "Title",
		Text = cfg.Title or "Window",
		TextSize = 15,
		Font = "SemiBold",
		Position = UDim2.new(0, 16, 0, 0),
		Size = UDim2.new(1, -110, 1, 0),
		ZIndex = 4,
		Parent = header,
	})
	local author = Text({
		Name = "Author",
		Text = cfg.Author or "",
		TextSize = 11,
		Position = UDim2.new(0, 16, 0, 24),
		Size = UDim2.new(1, -110, 0, 14),
		ZIndex = 4,
		Theme = { TextColor3 = "SubText" },
		Parent = header,
	})
	local close = Create("TextButton", {
		Name = "Close",
		Text = "",
		AutoButtonColor = false,
		AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -12, 0.5, 0),
		Size = UDim2.new(0, 28, 0, 28),
		BackgroundTransparency = 1,
		ZIndex = 4,
		Parent = header,
	})
	Corner(8, close)
	local closeIcon = IconImage("x", 16, {
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0.5, 0, 0.5, 0),
		ZIndex = 5,
		Theme = { ImageColor3 = "SubText" },
		Parent = close,
	})
	close.MouseEnter:Connect(function() Spring(closeIcon, { ImageColor3 = WindUI.Theme.Error }, 5, 1) end)
	close.MouseLeave:Connect(function() Spring(closeIcon, { ImageColor3 = WindUI.Theme.SubText }, 5, 1) end)
	close.MouseButton1Click:Connect(function()
		window:Destroy()
	end)
	local divider = Create("Frame", {
		Name = "Divider",
		Position = UDim2.new(0, 12, 0, 44),
		Size = UDim2.new(1, -24, 0, 1),
		BackgroundTransparency = 0.8,
		ZIndex = 3,
		Theme = { BackgroundColor3 = "Stroke" },
		Parent = glass,
	})
	local side = Create("Frame", {
		Name = "Sidebar",
		Position = UDim2.new(0, 0, 0, 45),
		Size = UDim2.new(0, 150, 1, -45),
		BackgroundTransparency = 1,
		ZIndex = 3,
		Parent = glass,
	})
	List(side, 4)
	Padding(12, 12, 8, 8, side)
	local sideDivider = Create("Frame", {
		Name = "SideDivider",
		Position = UDim2.new(0, 150, 0, 45),
		Size = UDim2.new(0, 1, 1, -45),
		BackgroundTransparency = 0.8,
		ZIndex = 3,
		Theme = { BackgroundColor3 = "Stroke" },
		Parent = glass,
	})
	local container = Create("Frame", {
		Name = "Container",
		Position = UDim2.new(0, 151, 0, 45),
		Size = UDim2.new(1, -151, 1, -45),
		BackgroundTransparency = 1,
		ZIndex = 3,
		Parent = glass,
	})
	window.Container = container
	window.Sidebar = side
	window.Root = root
	window.Glass = glass
	function window:SelectTab(tab)
		for _, t in ipairs(self.Tabs) do
			if t == tab then
				t:SetActive(true)
			else
				t:SetActive(false)
			end
		end
		self.CurrentTab = tab
	end
	local dragging, dragStart, startPos
	header.InputBegan:Connect(function(input)
		if IsClick(input) then
			dragging = true
			dragStart = MousePos()
			startPos = root.Position
			local moveConn, endConn
			moveConn = UserInputService.InputChanged:Connect(function(i)
				if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
					local delta = MousePos() - dragStart
					root.Position = UDim2.new(
						startPos.X.Scale, startPos.X.Offset + delta.X,
						startPos.Y.Scale, startPos.Y.Offset + delta.Y
					)
				end
			end)
			endConn = UserInputService.InputEnded:Connect(function(i)
				if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
					dragging = false
					moveConn:Disconnect()
					endConn:Disconnect()
				end
			end)
		end
	end)
	function window:Tab(tabCfg)
		tabCfg = tabCfg or {}
		local tab = MakeTab(self, tabCfg.Title or "Tab", tabCfg.Icon, self.Sidebar)
		return setmetatable(tab, TabMT)
	end
	function window:Destroy()
		if self._destroyed then return end
		self._destroyed = true
		self.Gui:Destroy()
	end
	window.CreateTab = window.Tab
	table.insert(self.Windows, window)
	self.Window = window
	return setmetatable(window, TabMT)
end

WindUI.Lang = "vi"

local LangMap = {
	["auto_bounty"] = { vi = "Tự Động Săn", en = "Auto Bounty" },
	["skills"] = { vi = "Kỹ Năng", en = "Skills" },
	["settings"] = { vi = "Cài Đặt", en = "Settings" },
	["server"] = { vi = "Máy Chủ", en = "Server" },
	["combat"] = { vi = "Chiến Đấu", en = "Combat" },
	["esp"] = { vi = "ESP", en = "ESP" },
	["discord"] = { vi = "Discord", en = "Discord" },
	["enable"] = { vi = "Bật", en = "Enable" },
	["disable"] = { vi = "Tắt", en = "Disable" },
	["toggle"] = { vi = "Công Tắc", en = "Toggle" },
	["slider"] = { vi = "Thanh Trượt", en = "Slider" },
	["dropdown"] = { vi = "Danh Sách", en = "Dropdown" },
	["button"] = { vi = "Nút", en = "Button" },
	["save"] = { vi = "Lưu", en = "Save" },
	["load"] = { vi = "Tải", en = "Load" },
	["delete"] = { vi = "Xóa", en = "Delete" },
	["cancel"] = { vi = "Hủy", en = "Cancel" },
	["confirm"] = { vi = "Xác Nhận", en = "Confirm" },
	["close"] = { vi = "Đóng", en = "Close" },
	["theme"] = { vi = "Chủ Đề", en = "Theme" },
	["language"] = { vi = "Ngôn Ngữ", en = "Language" },
	["region"] = { vi = "Khu Vực", en = "Region" },
	["player_range"] = { vi = "Khoảng Người Chơi", en = "Player Range" },
	["bounty_range"] = { vi = "Khoảng Bounty", en = "Bounty Range" },
	["lock_time"] = { vi = "Thời Gian Khóa", en = "Lock Time" },
	["auto_hop"] = { vi = "Tự Động Đổi Máy Chủ", en = "Auto Server Hop" },
	["manual_hop"] = { vi = "Đổi Máy Chủ Thủ Công", en = "Manual Server Hop" },
	["server_id"] = { vi = "ID Máy Chủ", en = "Server ID" },
	["current_bounty"] = { vi = "Bounty Hiện Tại", en = "Current Bounty" },
	["runtime"] = { vi = "Thời Gian Chạy", en = "Runtime" },
	["fps_boost"] = { vi = "Tăng FPS", en = "FPS Boost" },
	["water_walk"] = { vi = "Đi Trên Nước", en = "Water Walk" },
	["auto_haki"] = { vi = "Tự Động Haki", en = "Auto Haki" },
	["auto_ken"] = { vi = "Tự Động Ken", en = "Auto Ken" },
	["auto_v3"] = { vi = "Tự Động V3", en = "Auto V3" },
	["auto_soru"] = { vi = "Tự Động Soru", en = "Auto Soru" },
	["auto_flee"] = { vi = "Tự Động Chạy Trốn", en = "Auto Flee" },
	["auto_pvp"] = { vi = "Tự Động PvP", en = "Auto PvP" },
	["v4_only"] = { vi = "Chỉ V4", en = "V4 Only" },
	["melee"] = { vi = "Cận Chiến", en = "Melee" },
	["sword"] = { vi = "Kiếm", en = "Sword" },
	["fruit"] = { vi = "Trái Ác Quỷ", en = "Fruit" },
	["gun"] = { vi = "Súng", en = "Gun" },
	["fast_attack"] = { vi = "Đánh Nhanh", en = "Fast Attack" },
	["fruit_m1"] = { vi = "Fruit M1", en = "Fruit M1" },
	["dragonstorm"] = { vi = "Dragonstorm", en = "Dragonstorm" },
	["void_fruit_m1"] = { vi = "Void Fruit M1", en = "Void Fruit M1" },
	["target"] = { vi = "Mục Tiêu", en = "Target" },
	["random"] = { vi = "Ngẫu Nhiên", en = "Random" },
	["unknown"] = { vi = "Không Rõ", en = "Unknown" },
	["not_loaded"] = { vi = "Chưa Tải", en = "Not Loaded" },
	["dead"] = { vi = "Đã Chết", en = "Dead" },
	["safe_zone"] = { vi = "Vùng An Toàn", en = "Safe Zone" },
	["pvp_off"] = { vi = "PvP Tắt", en = "PvP Disabled" },
	["same_team"] = { vi = "Cùng Đội", en = "Same Team" },
	["level_gap"] = { vi = "Chênh Level", en = "Level Gap" },
	["too_far"] = { vi = "Quá Xa", en = "Too Far" },
	["copied"] = { vi = "Đã Sao Chép", en = "Copied" },
	["saved"] = { vi = "Đã Lưu", en = "Saved" },
	["error"] = { vi = "Lỗi", en = "Error" },
	["success"] = { vi = "Thành Công", en = "Success" },
	["warning"] = { vi = "Cảnh Báo", en = "Warning" },
	["info"] = { vi = "Thông Tin", en = "Info" },
	["meme_sea"] = { vi = "Meme Sea", en = "Meme Sea" },
	["blox_fruits"] = { vi = "Blox Fruits", en = "Blox Fruits" },
	["auto_skill"] = { vi = "Tự Động Kỹ Năng", en = "Auto Skill" },
	["skill_rotation"] = { vi = "Xoay Vòng Kỹ Năng", en = "Skill Rotation" },
	["weapon"] = { vi = "Vũ Khí", en = "Weapon" },
	["hold_weapon"] = { vi = "Giữ Vũ Khí", en = "Hold Weapon" },
	["select_team"] = { vi = "Chọn Đội", en = "Select Team" },
	["pirates"] = { vi = "Hải Tặc", en = "Pirates" },
	["marines"] = { vi = "Hải Quân", en = "Marines" },
	["esp_enable"] = { vi = "Bật ESP", en = "Enable ESP" },
	["esp_name"] = { vi = "Hiện Tên", en = "Show Name" },
	["esp_level"] = { vi = "Hiện Level", en = "Show Level" },
	["esp_health"] = { vi = "Hiện Máu", en = "Show Health" },
	["esp_distance"] = { vi = "Hiện Khoảng Cách", en = "Show Distance" },
	["esp_pvp"] = { vi = "Hiện PvP", en = "Show PvP State" },
	["font_size"] = { vi = "Cỡ Chữ", en = "Font Size" },
	["max_stay"] = { vi = "Thời Gian Ở Lại Tối Đa", en = "Max Stay Time" },
	["flee_hp"] = { vi = "Ngưỡng Máu Chạy Trốn", en = "Flee HP Threshold" },
	["config"] = { vi = "Cấu Hình", en = "Config" },
	["auto_save"] = { vi = "Tự Động Lưu", en = "Auto Save" },
	["auto_load"] = { vi = "Tự Động Tải", en = "Auto Load" },
	["export"] = { vi = "Xuất", en = "Export" },
	["import"] = { vi = "Nhập", en = "Import" },
	["reset"] = { vi = "Đặt Lại", en = "Reset" },
	["join_discord"] = { vi = "Tham Gia Discord", en = "Join Discord" },
	["copy_discord"] = { vi = "Sao Chép Link Discord", en = "Copy Discord Link" },
	["copy_success"] = { vi = "Đã Sao Chép", en = "Copied" },
	["discord_copied"] = { vi = "Đã Sao Chép Link Discord", en = "Discord Link Copied" },
	["language_vi"] = { vi = "Tiếng Việt", en = "Vietnamese" },
	["language_en"] = { vi = "Tiếng Anh", en = "English" },
	["ui_theme"] = { vi = "Giao Diện", en = "UI Theme" },
	["transparency"] = { vi = "Độ Trong Suốt", en = "Transparency" },
	["acrylic"] = { vi = "Kính Mờ", en = "Acrylic" },
	["acrylic_desc"] = { vi = "Làm mờ nền phía sau cửa sổ", en = "Blur background behind window" },
	["notification_lower"] = { vi = "Thông Báo Thấp", en = "Notification Lower" },
	["theme_dark"] = { vi = "Tối", en = "Dark" },
	["theme_midnight"] = { vi = "Nửa Đêm", en = "Midnight" },
	["theme_aurora"] = { vi = "Cực Quang", en = "Aurora" },
	["theme_sakura"] = { vi = "Anh Đào", en = "Sakura" },
	["theme_ocean"] = { vi = "Đại Dương", en = "Ocean" },
	["theme_sunset"] = { vi = "Hoàng Hôn", en = "Sunset" },
	["theme_emerald"] = { vi = "Ngọc Lục Bảo", en = "Emerald" },
	["theme_amethyst"] = { vi = "Thạch Anh Tím", en = "Amethyst" },
	["theme_crimson"] = { vi = "Đỏ Thẫm", en = "Crimson" },
	["theme_gold"] = { vi = "Vàng", en = "Gold" },
	["theme_cyber"] = { vi = "Cyber", en = "Cyber" },
	["theme_mint"] = { vi = "Bạc Hà", en = "Mint" },
	["theme_graphite"] = { vi = "Than Chì", en = "Graphite" },
	["theme_light"] = { vi = "Sáng", en = "Light" },
	["theme_pearl"] = { vi = "Ngọc Trai", en = "Pearl" },
	["theme_arctic"] = { vi = "Bắc Cực", en = "Arctic" },
	["theme_lavender"] = { vi = "Oải Hương", en = "Lavender" },
}

function WindUI:T(key)
	if not key then return "" end
	local entry = LangMap[key]
	if not entry then return key end
	return entry[self.Lang] or entry.en or key
end

function WindUI:SetLang(lang)
	if lang ~= "vi" and lang ~= "en" then return false end
	self.Lang = lang
	for _, window in ipairs(self.Windows) do
		if window._refreshLang then window._refreshLang() end
	end
	return true
end

function WindUI:GetLang() return self.Lang end

function WindUI:Unload()
	self.Unloaded = true
	for _, c in ipairs(self.Connections) do pcall(function() c:Disconnect() end) end
	self.Connections = {}
	for _, w in ipairs(self.Windows) do pcall(function() w:Destroy() end) end
	self.Windows = {}
	Springs = {}
	Bindings = {}
	if Overlay then pcall(function() Overlay:Destroy() end) end
	Overlay = nil
end

WindUI.Transparency = 0.5
WindUI.Acrylic = false

local Event = Instance.new("BindableEvent")
WindUI.SettingsChanged = Event.Event
WindUI._FireSettings = function() Event:Fire() end

return WindUI
