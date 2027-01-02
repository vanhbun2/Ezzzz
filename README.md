-- Vanh - Script tổng hợp (không phiên bản)
local cloneref = cloneref or function(o) return o end
local function GS(n) return cloneref(game:GetService(n)) end

local Plr = GS("Players")
local RS = GS("RunService")
local UIS = GS("UserInputService")
local TS = GS("TweenService")
local LG = GS("Lighting")
local HttpS = GS("HttpService")
local TeleportS = GS("TeleportService")
local LP = Plr.LocalPlayer

local GUI
pcall(function() GUI = GS("GuiService") end)
local VU
pcall(function() VU = GS("VirtualUser") end)

local W = {
	Name = "Vanh",
	Themes = {},
	ThemeOrder = {},
	Theme = nil,
	CurrentThemeName = "Dark",
	Windows = {},
	Window = nil,
	Options = {},
	Guis = {},
	Transparency = 0.5,
	Acrylic = false,
	NotificationLower = false,
	Font = "Gotham",
	TextScale = 1.15,
	Connections = {},
	Unloaded = false,
}

local function TrackConn(c)
	if c then table.insert(W.Connections, c) end
	return c
end

local function Conn(s, f)
	if not s then return nil end
	return TrackConn(s:Connect(function(...) if not W.Unloaded then f(...) end end))
end

local function SC(f, ...)
	if type(f) ~= "function" then return end
	local ok, err = pcall(f, ...)
	if not ok then warn("[LG] " .. tostring(err)) end
	return ok, err
end

local function Find(t, v)
	for i, x in ipairs(t) do if x == v then return i end end
end

local function C01(x)
	if x < 0 then return 0 elseif x > 1 then return 1 end
	return x
end

local function ToC(c, fb)
	if typeof(c) == "Color3" then return c end
	if type(c) == "string" then
		local ok, col = pcall(Color3.fromHex, c)
		if ok and col then return col end
	end
	return fb
end

local function Inset()
	if GUI then
		local ok, a = pcall(function() return GUI:GetGuiInset() end)
		if ok and typeof(a) == "Vector2" then return a end
	end
	return Vector2.new(0, 0)
end

local function MPos()
	local ok, m = pcall(function() return UIS:GetMouseLocation() end)
	if not ok or typeof(m) ~= "Vector2" then return Vector2.new(0, 0) end
	return m - Inset()
end

local function ViewportSize()
	local cam = workspace.CurrentCamera
	if cam then return cam.ViewportSize end
	return Vector2.new(1280, 720)
end

local function IsClick(i)
	return i.UserInputType == Enum.UserInputType.MouseButton1
		or i.UserInputType == Enum.UserInputType.Touch
end

local FC = {}
local FontWeights = { __mode = "k" }
local FontFamilies = {
	Gotham = "GothamSSm",
	BuilderSans = "BuilderSans",
	SourceSans = "SourceSansPro",
	Arial = "Arial",
	FredokaOne = "Fredoka",
	Cartoon = "ComicNeue",
	Code = "RobotoMono",
	SciFi = "Orbitron",
}

local WeightBold = {
	Regular = Enum.FontWeight.Medium,
	Medium = Enum.FontWeight.SemiBold,
	SemiBold = Enum.FontWeight.Bold,
	Bold = Enum.FontWeight.Bold,
}
local LegacyBold = {
	Regular = Enum.Font.Gotham,
	Medium = Enum.Font.GothamSemibold,
	SemiBold = Enum.Font.GothamBold,
	Bold = Enum.Font.GothamBlack,
}
local FamilyProbe = {}

local function probeFamily(fam)
	if FamilyProbe[fam] then return FamilyProbe[fam] end
	local list = {}
	for _, w in ipairs({ Enum.FontWeight.Bold, Enum.FontWeight.SemiBold, Enum.FontWeight.Medium, Enum.FontWeight.Regular }) do
		local ok, f = pcall(Font.fromName, fam, w)
		if ok and f then table.insert(list, { w = w, f = f }) end
	end
	FamilyProbe[fam] = list
	return list
end

local function GF(w)
	w = w or "Medium"
	if not Enum.FontWeight[w] then w = "Medium" end
	local k = W.Font .. "/" .. w
	if FC[k] ~= nil then return FC[k] or nil end
	local want = WeightBold[w] or Enum.FontWeight[w]
	local legacy = LegacyBold[w] or Enum.Font.Gotham
	local ok, f = pcall(function()
		if W.Font:find("rbxasset") then return Font.new(W.Font, want) end
		local fam = FontFamilies[W.Font]
		if fam then
			local list = probeFamily(fam)
			for _, e in ipairs(list) do
				if e.w == want then return e.f end
			end
			if #list > 0 then
				if want == Enum.FontWeight.Medium then
					for _, e in ipairs(list) do if e.w == Enum.FontWeight.Medium then return e.f end end
				end
				return list[1].f
			end
			local o2, r2 = pcall(Font.fromName, fam, want)
			if o2 and r2 then return r2 end
		end
		local ef = Enum.Font[W.Font]
		if ef then return Font.fromEnum(ef) end
		return Font.fromEnum(legacy)
	end)
	if not ok or not f then
		ok, f = pcall(function() return Font.fromEnum(legacy) end)
	end
	if not ok or not f then
		ok, f = pcall(function() return Font.fromEnum(Enum.Font.Gotham) end)
	end
	FC[k] = (ok and f) or false
	return FC[k] or nil
end

local Sp = {}
local Pk, Unp

Pk = function(v)
	local t = typeof(v)
	if t == "number" then return { v }, t
	elseif t == "UDim2" then return { v.X.Scale, v.X.Offset, v.Y.Scale, v.Y.Offset }, t
	elseif t == "Color3" then return { v.R, v.G, v.B }, t
	elseif t == "Vector2" then return { v.X, v.Y }, t
	elseif t == "UDim" then return { v.Scale, v.Offset }, t
	end
	return nil, t
end

Unp = function(a, t)
	if t == "number" then return a[1]
	elseif t == "UDim2" then return UDim2.new(a[1], a[2], a[3], a[4])
	elseif t == "Color3" then return Color3.new(C01(a[1]), C01(a[2]), C01(a[3]))
	elseif t == "Vector2" then return Vector2.new(a[1], a[2])
	elseif t == "UDim" then return UDim.new(a[1], a[2])
	end
end

local function Spr(o, p, f, d)
	if not o then return end
	f = f or 4
	d = d or 1
	local st = Sp[o]
	for pr, g in pairs(p) do
		local gk, t = Pk(g)
		if not gk then
			if st then st[pr] = nil end
			pcall(function() o[pr] = g end)
		else
			if not st then st = {}; Sp[o] = st end
			local s = st[pr]
			local cur
			pcall(function() cur = Pk(o[pr]) end)
			if not cur or type(cur) ~= "table" or #cur ~= #gk then cur = gk end
			if not s or s.t ~= t then
				s = { x = {}, v = {}, t = t }
				for i = 1, #gk do s.x[i] = cur[i] or gk[i]; s.v[i] = 0 end
				st[pr] = s
			end
			s.g = gk
			s.f = f
			s.d = d
		end
	end
end

local function Set(o, p)
	local st = Sp[o]
	for pr, v in pairs(p) do
		if st then st[pr] = nil end
		pcall(function() o[pr] = v end)
	end
end

local function StepS(dt)
	if W.Unloaded then return end
	if dt > 0.05 then dt = 0.05 end
	for o, st in pairs(Sp) do
		if typeof(o) == "Instance" and o.Parent == nil then
			Sp[o] = nil
		else
			for pr, s in pairs(st) do
				local w = 6.283185 * s.f
				local k, c = w * w, 2 * s.d * w
				local n = math.max(1, math.ceil(dt * 240), math.ceil(dt * w * 2))
				local h = dt / n
				local x, v, g = s.x, s.v, s.g
				local done = true
				for i = 1, #g do
					local xi, vi, gi = x[i] or gi, v[i] or 0, g[i]
					for _ = 1, n do
						vi = vi + (-k * (xi - gi) - c * vi) * h
						xi = xi + vi * h
					end
					if math.abs(xi - gi) > 1e-3 or math.abs(vi) > 1e-2 then done = false end
					x[i], v[i] = xi, vi
				end
				local val
				if done then val = Unp(g, s.t); st[pr] = nil
				else val = Unp(x, s.t) end
				if not pcall(function() o[pr] = val end) then st[pr] = nil end
			end
			if next(st) == nil then Sp[o] = nil end
		end
	end
end

Conn(RS.RenderStepped, StepS)

local function Tw(o, i, p)
	local st = Sp[o]
	if st then for k in pairs(p) do st[k] = nil end end
	if type(i) == "number" then
		i = TweenInfo.new(i, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
	end
	local ok, t = pcall(function() return TS:Create(o, i, p) end)
	if ok and t then t:Play(); return t end
	return nil
end

local Bind = {}
local TL = {}

local function Res(k, th)
	th = th or W.Theme
	if type(k) == "function" then return k(th) end
	if type(k) ~= "string" then return k end
	return th and th[k]
end

local function Bd(inst, map)
	local b = Bind[inst]
	if not b then b = {}; Bind[inst] = b end
	for p, k in pairs(map) do
		b[p] = k
		local v = Res(k)
		if v ~= nil then
			if Sp[inst] then Sp[inst][p] = nil end
			pcall(function() inst[p] = v end)
		end
	end
end

local function RS2(inst, f, d)
	local b = Bind[inst]
	if not b then return end
	local gs = {}
	for p, k in pairs(b) do
		local v = Res(k)
		if v ~= nil then
			if Pk(v) then gs[p] = v else Set(inst, { [p] = v }) end
		end
	end
	Spr(inst, gs, f or 5, d or 1)
end

local function AT(inst)
	for i in pairs(Bind) do
		local al = true
		if typeof(i) == "Instance" then al = i.Parent ~= nil end
		if not al then Bind[i] = nil
		elseif inst then
			for p, k in pairs(Bind[i]) do
				local v = Res(k)
				if v ~= nil then Set(i, { [p] = v }) end
			end
		else RS2(i, 1.8, 1) end
	end
	for _, f in ipairs(TL) do task.spawn(SC, f, W.CurrentThemeName) end
end

local function Cr(cl, p, ch)
	local i = Instance.new(cl)
	local par, th
	if p then
		for k, v in pairs(p) do
			if k == "Parent" then par = v
			elseif k == "Theme" then th = v
			elseif k == "Font" and type(v) == "string" then
				FontWeights[i] = v
				local f = GF(v)
				if f then pcall(function() i.FontFace = f end) end
			else pcall(function() i[k] = v end) end
		end
	end
	if i:IsA("TextLabel") or i:IsA("TextButton") or i:IsA("TextBox") then
		local ts = tonumber(i.TextSize) or 14
		pcall(function() i.TextSize = math.floor(ts * (W.TextScale or 1)) end)
	end
	if th then Bd(i, th) end
	if ch then for _, c in ipairs(ch) do c.Parent = i end end
	if par then i.Parent = par end
	return i
end

local function Cor(r, p)
	return Cr("UICorner", { CornerRadius = typeof(r) == "UDim" and r or UDim.new(0, r or 10), Parent = p })
end

local function Pad(t, b, l, r, p)
	return Cr("UIPadding", {
		PaddingTop = UDim.new(0, t or 0), PaddingBottom = UDim.new(0, b or 0),
		PaddingLeft = UDim.new(0, l or 0), PaddingRight = UDim.new(0, r or 0), Parent = p,
	})
end

local function Lst(p, pd, h, pr)
	local o = {
		SortOrder = Enum.SortOrder.LayoutOrder, Padding = UDim.new(0, pd or 0),
		FillDirection = h and Enum.FillDirection.Horizontal or Enum.FillDirection.Vertical, Parent = p,
	}
	if pr then for k, v in pairs(pr) do o[k] = v end end
	return Cr("UIListLayout", o)
end

local function NS(pt)
	local k = {}
	for _, p in ipairs(pt) do table.insert(k, NumberSequenceKeypoint.new(p[1], p[2])) end
	return NumberSequence.new(k)
end

local function CS(pt)
	local k = {}
	for _, p in ipairs(pt) do table.insert(k, ColorSequenceKeypoint.new(p[1], p[2])) end
	return ColorSequence.new(k)
end

local function AS(th)
	th = th or W.Theme
	return CS({ { 0, th.Accent }, { 1, th.Accent2 } })
end

local IM = {
	["activity"]=10709752035, ["airplay"]=10709752254, ["album"]=10709752906, ["alert-circle"]=10709752996, ["alert-triangle"]=10709753149, ["anchor"]=10709761530,
	["arrow-down"]=10709767827, ["arrow-left"]=10709768114, ["arrow-right"]=10709768347, ["arrow-up"]=10709768939, ["at-sign"]=10709769286, ["award"]=10709769406,
	["backpack"]=10709769841, ["bar-chart"]=10709773755, ["battery"]=10709774640, ["bell"]=10709775704, ["bell-minus"]=10709775241, ["bell-off"]=10709775320,
	["bell-plus"]=10709775448, ["bell-ring"]=10709775560, ["bike"]=10709775894, ["bluetooth"]=10709776655, ["bold"]=10747813908, ["bomb"]=10709781460,
	["book"]=10709781824, ["book-open"]=10709781717, ["bookmark"]=10709782154, ["bookmark-minus"]=10709781919, ["bookmark-plus"]=10709782044, ["box"]=10709782497,
	["briefcase"]=10709782662, ["brush"]=10709782758, ["bug"]=10709782845, ["bus"]=10709783137, ["calendar"]=10709789505, ["camera"]=10709789686,
	["camera-off"]=10747822677, ["car"]=10709789810, ["cast"]=10709790097, ["check"]=10709790644, ["check-circle"]=10709790387, ["chevron-down"]=10709790948,
	["chevron-left"]=10709791281, ["chevron-right"]=10709791437, ["chevron-up"]=10709791523, ["circle"]=10709798174, ["clapperboard"]=10709798350, ["clock"]=10709805144,
	["cloud"]=10709806740, ["code"]=10709810463, ["cog"]=10709810948, ["coins"]=10709811110, ["compass"]=10709811445, ["contrast"]=10709811939,
	["copy"]=10709812159, ["cpu"]=10709813383, ["crosshair"]=10709818534, ["crown"]=10709818626, ["database"]=10709818996, ["diamond"]=10709819149,
	["disc"]=10723343537, ["download"]=10723344270, ["droplet"]=10723344432, ["edit"]=10734883598, ["eye"]=10723346959, ["eye-off"]=10723346871,
	["file"]=10723374641, ["film"]=10723374981, ["filter"]=10723375128, ["fingerprint"]=10723375250, ["flag"]=10723375890, ["flame"]=10723376114,
	["flashlight"]=10723376471, ["flashlight-off"]=10723376365, ["flask-conical"]=10734883986, ["focus"]=10723377537, ["folder"]=10723387563, ["frame"]=10723394389,
	["fuel"]=10723394846, ["gamepad"]=10723395457, ["gauge"]=10723395708, ["gem"]=10723396000, ["ghost"]=10723396107, ["gift"]=10723396402,
	["globe"]=10723404337, ["graduation-cap"]=10723404691, ["grid"]=10723404936, ["hammer"]=10723405360, ["hand"]=10723405649, ["hard-drive"]=10723405749,
	["hash"]=10723405975, ["headphones"]=10723406165, ["heart"]=10723406885, ["heart-pulse"]=10723406795, ["help-circle"]=10723406988, ["hexagon"]=10723407092,
	["highlighter"]=10723407192, ["home"]=10723407389, ["image"]=10723415040, ["image-minus"]=10723414487, ["image-off"]=10723414677, ["image-plus"]=10723414827,
	["infinity"]=10723415766, ["info"]=10723415903, ["italic"]=10723416195, ["key"]=10723416652, ["lamp"]=10723417513, ["lamp-ceiling"]=10723416922,
	["lamp-desk"]=10723417016, ["lamp-floor"]=10723417131, ["lamp-wall-down"]=10723417240, ["lamp-wall-up"]=10723417356, ["layers"]=10723424505, ["layout-grid"]=10723424838,
	["library"]=10723425615, ["lightbulb"]=10723425852, ["lightbulb-off"]=10723425762, ["link"]=10723426722, ["list"]=10723433811, ["locate"]=10723434557,
	["lock"]=10723434711, ["log-in"]=10723434830, ["log-out"]=10723434906, ["mail"]=10734885430, ["map"]=10734886202, ["map-pin"]=10734886004,
	["maximize"]=10734886735, ["medal"]=10734887072, ["megaphone"]=10734887454, ["message-circle"]=10734888000, ["mic"]=10734888864, ["mic-off"]=10734888646,
	["microscope"]=10734889106, ["milestone"]=10734895310, ["minimize"]=10734895698, ["minus"]=10734896206, ["monitor"]=10734896881, ["monitor-off"]=10734896360,
	["monitor-speaker"]=10734896512, ["moon"]=10734897102, ["move"]=10734900011, ["music"]=10734905958, ["music-2"]=10734900215, ["music-3"]=10734905665,
	["music-4"]=10734905823, ["navigation"]=10734906744, ["newspaper"]=10734907168, ["package"]=10734909540, ["paint-bucket"]=10734909847, ["paintbrush"]=10734910187,
	["paintbrush-2"]=10734910030, ["palette"]=10734910430, ["pause"]=10734919336, ["pencil"]=10734919691, ["percent"]=10734919919, ["pin"]=10734922324,
	["pipette"]=10734922497, ["plane"]=10734922971, ["play"]=10734923549, ["plus"]=10734924532, ["podcast"]=10734929553, ["pointer"]=10734929723,
	["power"]=10734930466, ["power-off"]=10734930257, ["radio"]=10734931596, ["radio-receiver"]=10734931402, ["redo"]=10734932822, ["refresh-ccw"]=10734933056,
	["refresh-cw"]=10734933222, ["repeat"]=10734933966, ["rocket"]=10734934585, ["rotate-cw"]=10734940654, ["rss"]=10734940825, ["ruler"]=10734941018,
	["sailboat"]=10734941354, ["save"]=10734941499, ["scan"]=10734942565, ["scissors"]=10734942778, ["screen-share"]=10734943193, ["screen-share-off"]=10734942967,
	["scroll"]=10734943448, ["search"]=10734943674, ["send"]=10734943902, ["server"]=10734949856, ["settings"]=10734950309, ["share"]=10734950813,
	["shield"]=10734951847, ["shield-alert"]=10734951173, ["shield-check"]=10734951367, ["shopping-cart"]=10734952479, ["shuffle"]=10734953451, ["signal"]=10734961133,
	["siren"]=10734961284, ["skull"]=10734962068, ["sliders"]=10734963400, ["snowflake"]=10734964600, ["speaker"]=10734965419, ["square"]=10734965702,
	["star"]=10734966248, ["stop-circle"]=10734972621, ["sun"]=10734974297, ["sword"]=10734975486, ["swords"]=10734975692, ["tablet"]=10734976394,
	["tag"]=10734976528, ["target"]=10734977012, ["terminal"]=10734982144, ["thermometer"]=10734983134, ["ticket"]=10734983868, ["timer"]=10734984606,
	["toggle-left"]=10734984834, ["toggle-right"]=10734985040, ["train"]=10747362105, ["trash"]=10747362393, ["trash-2"]=10747362241, ["trending-up"]=10747363465,
	["triangle"]=10747363621, ["trophy"]=10747363809, ["truck"]=10747364031, ["tv"]=10747364593, ["tv-2"]=10747364302, ["type"]=10747364761,
	["underline"]=10747365191, ["undo"]=10747365484, ["unlock"]=10747366027, ["upload"]=10747366434, ["usb"]=10747366606, ["user"]=10747373176,
	["users"]=10747373426, ["video"]=10747374938, ["video-off"]=10747374721, ["volume"]=10747376008, ["volume-1"]=10747375450, ["volume-2"]=10747375679,
	["volume-x"]=10747375880, ["wallet"]=10747376205, ["wand"]=10747376565, ["watch"]=10747376722, ["webcam"]=10747381992, ["wifi"]=10747382504,
	["wifi-off"]=10747382268, ["wind"]=10747382750, ["wrench"]=10747383470, ["x"]=10747384394, ["x-circle"]=10747383819, ["zoom-in"]=10747384552,
	["zoom-out"]=10747384679
}

local function GI(ic)
	if not ic or ic == "" then return nil end
	if type(ic) == "number" then return "rbxassetid://" .. ic end
	if type(ic) ~= "string" then return nil end
	if ic:find("^rbxasset") or ic:find("^rbxthumb") or ic:find("^http") then return ic end
	if tonumber(ic) then return "rbxassetid://" .. ic end
	local n = ic:gsub("^lucide[%-:]", ""):gsub("^geist:", ""):lower()
	local id = IM[n]
	if id then return "rbxassetid://" .. id end
	return nil
end
W.GetIcon = GI

function W:AddIcons(m)
	for k, v in pairs(m or {}) do IM[tostring(k):lower()] = tonumber(tostring(v):match("%d+")) end
end

local function RGB(r, g, b) return Color3.fromRGB(r, g, b) end
local WH, BK = RGB(255, 255, 255), RGB(0, 0, 0)

local function Mix(a, b, t)
	return Color3.new(a.R + (b.R - a.R) * t, a.G + (b.G - a.G) * t, a.B + (b.B - a.B) * t)
end

local DB = {
	Dark = true, GlassT = 0.12, Panel = WH, PanelT = 0.95,
	Element = WH, ElementT = 0.94, HoverDelta = 0.04,
	Stroke = WH, StrokeT = 0.28, ElementStrokeT = 0.76,
	Text = RGB(240, 242, 248), SubText = RGB(162, 168, 186), Placeholder = RGB(122, 128, 146),
	Field = BK, FieldT = 0.72, Shadow = BK, ShadowT = 0.28,
	Track = WH, TrackT = 0.86, SheenT = 0.9, NoiseT = 0.96,
	Backdrop = BK, BackdropT = 0.42,
	Success = RGB(48, 209, 148), Warning = RGB(255, 196, 58), Error = RGB(242, 85, 96),
	InnerT = 0.55, IndicatorT = 0.9, ActiveT = 0.92, SelectT = 0.86,
	GlassShade = RGB(184, 188, 206), GlowT = 0.85, GlowT2 = 0.91,
	TintText = 0.04, TintSub = 0.12, TintStroke = 0.16, TintFill = 0.1,
}

local LB = {
	Dark = false, GlassT = 0.1, Panel = WH, PanelT = 0.42,
	Element = WH, ElementT = 0.22, HoverDelta = 0.1,
	Stroke = WH, StrokeT = 0.05, ElementStrokeT = 0.3,
	Text = RGB(24, 26, 36), SubText = RGB(84, 90, 108), Placeholder = RGB(128, 134, 152),
	Field = BK, FieldT = 0.94, Shadow = BK, ShadowT = 0.72,
	Track = BK, TrackT = 0.88, SheenT = 0.55, NoiseT = 0.97,
	Backdrop = BK, BackdropT = 0.65,
	Success = RGB(14, 164, 114), Warning = RGB(212, 122, 8), Error = RGB(220, 48, 62),
	InnerT = 0.88, IndicatorT = 0.1, ActiveT = 0.92, SelectT = 0.88,
	GlassShade = RGB(232, 235, 244), GlowT = 0.88, GlowT2 = 0.93,
	TintText = 0.06, TintSub = 0.08, TintStroke = 0, TintFill = 0,
}

local OD = RGB(20, 22, 28)
local function Lum(c)
	local function l(v)
		if v <= 0.03928 then return v / 12.92 end
		return ((v + 0.055) / 1.055) ^ 2.4
	end
	return 0.2126 * l(c.R) + 0.7152 * l(c.G) + 0.0722 * l(c.B)
end

local function AOA(c)
	local l = Lum(c)
	local vw = 1.05 / (l + 0.05)
	local vd = (l + 0.05) / (Lum(OD) + 0.05)
	if vw >= 3.4 or vw >= vd then return WH end
	return OD
end

local function MT(n, b, o)
	local t = {}
	for k, v in pairs(b) do t[k] = v end
	for k, v in pairs(o) do t[k] = v end
	t.Name = n
	if t.OnAccent == nil then t.OnAccent = AOA(t.Accent) end
	local function ti(k, a)
		if o[k] == nil and a and a > 0 then t[k] = Mix(b[k], t.Accent, a) end
	end
	ti("Text", t.TintText); ti("SubText", t.TintSub); ti("Placeholder", t.TintSub)
	ti("Stroke", t.TintStroke); ti("Element", t.TintFill); ti("Panel", t.TintFill); ti("Track", t.TintFill)
	return t
end

local function RT(t)
	if not W.Themes[t.Name] then table.insert(W.ThemeOrder, t.Name) end
	W.Themes[t.Name] = t
end

for _, d in ipairs({
	{ "Dark", DB, { Accent = RGB(10, 132, 255), Accent2 = RGB(116, 98, 250), Glass = RGB(13, 16, 25) } },
	{ "Midnight", DB, { Accent = RGB(124, 134, 255), Accent2 = RGB(178, 132, 255), Glass = RGB(10, 11, 27) } },
	{ "Aurora", DB, { Accent = RGB(52, 222, 182), Accent2 = RGB(66, 178, 255), Glass = RGB(8, 19, 24) } },
	{ "Sakura", DB, { Accent = RGB(255, 140, 182), Accent2 = RGB(236, 122, 238), Glass = RGB(25, 15, 22) } },
	{ "Ocean", DB, { Accent = RGB(56, 190, 250), Accent2 = RGB(52, 122, 255), Glass = RGB(8, 17, 30) } },
	{ "Sunset", DB, { Accent = RGB(255, 150, 72), Accent2 = RGB(255, 96, 122), Glass = RGB(25, 15, 16) } },
	{ "Emerald", DB, { Accent = RGB(46, 214, 142), Accent2 = RGB(32, 202, 184), Glass = RGB(9, 21, 17) } },
	{ "Amethyst", DB, { Accent = RGB(186, 128, 255), Accent2 = RGB(238, 118, 246), Glass = RGB(19, 13, 30) } },
	{ "Crimson", DB, { Accent = RGB(242, 62, 92), Accent2 = RGB(248, 98, 84), Glass = RGB(25, 12, 16) } },
	{ "Gold", DB, { Accent = RGB(250, 196, 58), Accent2 = RGB(255, 152, 62), Glass = RGB(22, 18, 10) } },
	{ "Cyber", DB, { Accent = RGB(32, 220, 240), Accent2 = RGB(188, 122, 255), Glass = RGB(10, 11, 25) } },
	{ "Mint", DB, { Accent = RGB(120, 236, 190), Accent2 = RGB(102, 226, 226), Glass = RGB(10, 21, 20) } },
	{ "Graphite", DB, { Accent = RGB(232, 234, 240), Accent2 = RGB(160, 164, 176), Glass = RGB(18, 18, 21) } },
	{ "Light", LB, { Accent = RGB(0, 122, 255), Accent2 = RGB(98, 90, 232), Glass = RGB(242, 244, 250) } },
	{ "Pearl", LB, { Accent = RGB(212, 82, 118), Accent2 = RGB(222, 108, 84), Glass = RGB(250, 244, 243) } },
	{ "Arctic", LB, { Accent = RGB(6, 146, 186), Accent2 = RGB(40, 102, 236), Glass = RGB(238, 246, 250) } },
	{ "Lavender", LB, { Accent = RGB(124, 58, 237), Accent2 = RGB(170, 62, 226), Glass = RGB(245, 242, 253) } },
}) do RT(MT(d[1], d[2], d[3])) end
W.Theme = W.Themes.Dark

local function GT(th)
	local t = th.GlassT + (W.Transparency - 0.5) * 0.6 + (W.Acrylic and 0.14 or 0)
	return math.clamp(t, 0, 0.93)
end

function W:SetTheme(n)
	local th = self.Themes[n]
	if not th then return false end
	self.Theme = th
	self.CurrentThemeName = n
	AT(false)
	return true
end

function W:GetThemes() return self.Themes end
function W:GetCurrentTheme() return self.CurrentThemeName end
function W:OnThemeChange(f) table.insert(TL, f) end
function W:SetTransparency(a) self.Transparency = C01(tonumber(a) or 0.5); AT(false) end
function W:GetTransparency() return self.Transparency end

function W:SetFont(f)
	if not f or f == "" then return end
	self.Font = f
	FC = {}
	for inst, w in pairs(FontWeights) do
		if inst.Parent then
			local nf = GF(w)
			if nf then pcall(function() inst.FontFace = nf end) end
		else FontWeights[inst] = nil end
	end
end

local function PG(g)
	pcall(function()
		if syn and syn.protect_gui then syn.protect_gui(g) end
		if protectgui then protectgui(g) end
	end)
end

local function MG(g)
	PG(g)
	local ok = pcall(function()
		local h = gethui and gethui()
		if not h then error("no gethui") end
		g.Parent = h
	end)
	if not ok then ok = pcall(function() g.Parent = GS("CoreGui") end) end
	if not ok or not g.Parent then
		local pg = LP:FindFirstChildOfClass("PlayerGui") or LP:WaitForChild("PlayerGui", 5)
		if pg then g.Parent = pg end
	end
end

local function NSG(n, o, ii)
	local g = Cr("ScreenGui", {
		Name = n, ResetOnSpawn = false,
		IgnoreGuiInset = ii and true or false,
		ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = o,
	})
	MG(g)
	table.insert(W.Guis, g)
	return g
end

function W:Unload()
	if W.Unloaded then return end
	if type(self._cleanups) == "table" then
		for _, f in ipairs(self._cleanups) do pcall(f) end
		table.clear(self._cleanups)
	end
	W.Unloaded = true
	for _, c in ipairs(W.Connections) do pcall(function() c:Disconnect() end) end
	W.Connections = {}
	table.clear(Sp)
	for _, g in ipairs(W.Guis) do pcall(function() g:Destroy() end) end
	W.Guis = {}
	W.Windows = {}
end

local OV
local function GO()
	if W.Unloaded then return nil end
	if OV and OV.Parent then return OV end
	OV = NSG("Vanh_Overlay", 10010)
	return OV
end

local ASH = "rbxassetid://8992230677"
local ANO = "rbxassetid://9968344227"
local SPC = NS({ { 0, 0.15 }, { 0.3, 0.6 }, { 0.5, 0.9 }, { 0.75, 0.85 }, { 1, 0.6 } })

local function Rim(p, t, th, r)
	local s = Cr("UIStroke", {
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Thickness = th or 1,
		Theme = { Color = "Stroke", Transparency = t or "StrokeT" }, Parent = p,
	})
	local g = Cr("UIGradient", { Rotation = r or 45, Transparency = SPC, Parent = s })
	return s, g
end

local function Shn(p, r, z)
	local f = Cr("Frame", {
		Name = "Sheen", Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = WH, BorderSizePixel = 0,
		ZIndex = z or 1, Theme = { BackgroundTransparency = "SheenT" }, Parent = p,
	}, {
		Cr("UIGradient", { Rotation = 90, Transparency = NS({ { 0, 0 }, { 0.35, 0.75 }, { 0.6, 1 }, { 1, 1 } }) }),
	})
	Cor(r, f)
	return f
end

local function Shd(p, s, z)
	return Cr("ImageLabel", {
		Name = "Shadow", Image = ASH, ScaleType = Enum.ScaleType.Slice,
		SliceCenter = Rect.new(99, 99, 99, 99), AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0.5, 0, 0.5, 4), Size = UDim2.new(1, s or 90, 1, s or 90),
		BackgroundTransparency = 1, ZIndex = z or 0,
		Theme = { ImageColor3 = "Shadow", ImageTransparency = "ShadowT" }, Parent = p,
	})
end

local function Noi(p, r, z)
	local n = Cr("ImageLabel", {
		Name = "Noise", Image = ANO, ScaleType = Enum.ScaleType.Tile,
		TileSize = UDim2.new(0, 128, 0, 128), Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1, ZIndex = z or 1,
		Theme = { ImageTransparency = "NoiseT" }, Parent = p,
	})
	Cor(r, n)
	return n
end

local function ES(g)
	local s = 1
	local n = g
	while n and n.ClassName ~= "ScreenGui" do
		local sc = n:FindFirstChildWhichIsA("UIScale")
		if sc then s = s * sc.Scale end
		n = n.Parent
	end
	return math.max(s, 0.01)
end

local function AutoH(f, getH, padY, minH)
	local busy = false
	local function u()
		if busy or not f.Parent then return end
		busy = true
		local h = math.max((getH() or 0) + (padY or 0), minH or 0)
		local c = f.Size
		if math.abs(c.Y.Offset - h) > 0.5 or c.Y.Scale ~= 0 then
			f.Size = UDim2.new(c.X.Scale, c.X.Offset, 0, h)
		end
		busy = false
	end
	task.defer(u)
	return u
end

local function Rip(fx)
	if not fx or not fx.Parent then return end
	local s = ES(fx)
	local m = MPos()
	local p, sz = fx.AbsolutePosition, fx.AbsoluteSize
	local lx, ly = (m.X - p.X) / s, (m.Y - p.Y) / s
	local w, h = sz.X / s, sz.Y / s
	if lx < 0 or ly < 0 or lx > w or ly > h then lx, ly = w / 2, h / 2 end
	local d = math.max(w, h) * 2.2
	local r = Cr("Frame", {
		Name = "Ripple", AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0, lx, 0, ly), Size = UDim2.new(0, 0, 0, 0),
		BackgroundTransparency = 0.8, BorderSizePixel = 0, ZIndex = fx.ZIndex,
		Theme = { BackgroundColor3 = function(th) return th.Dark and WH or th.Accent end }, Parent = fx,
	})
	Cor(UDim.new(1, 0), r)
	Tw(r, TweenInfo.new(0.55, Enum.EasingStyle.Quart, Enum.EasingDirection.Out), {
		Size = UDim2.new(0, d, 0, d), BackgroundTransparency = 1,
	})
	task.delay(0.6, function() r:Destroy() end)
end

local function IImg(ic, s, p)
	local o = { Name = "Icon", Image = GI(ic) or "", Size = UDim2.new(0, s or 18, 0, s or 18),
		BackgroundTransparency = 1, Theme = { ImageColor3 = "Text" } }
	for k, v in pairs(p or {}) do o[k] = v end
	return Cr("ImageLabel", o)
end

local function HRT(s) return type(s) == "string" and s:find("<%/?%a") ~= nil end

local function Txt(p)
	local o = { BackgroundTransparency = 1, Font = "Medium", TextSize = 14, LineHeight = 1.15,
		TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Center,
		Theme = { TextColor3 = "Text" } }
	for k, v in pairs(p) do o[k] = v end
	if o.RichText == nil then o.RichText = HRT(o.Text) end
	local l = Cr("TextLabel", o)
	Conn(l:GetPropertyChangedSignal("Text"), function()
		local r = HRT(l.Text)
		if l.RichText ~= r then l.RichText = r end
	end)
	return l
end

local function OD2(h, b, m, e)
	h.InputBegan:Connect(function(i)
		if W.Unloaded or not IsClick(i) then return end
		if b and b(i) == false then return end
		local mc, ec, foc
		local function finish(x)
			if mc then mc:Disconnect(); mc = nil end
			if ec then ec:Disconnect(); ec = nil end
			if foc then foc:Disconnect(); foc = nil end
			if e then e(x) end
		end
		mc = UIS.InputChanged:Connect(function(x)
			if x.UserInputType == Enum.UserInputType.MouseMovement or x == i then
				if m then m(x) end
			end
		end)
		ec = UIS.InputEnded:Connect(function(x)
			if x == i or (i.UserInputType == Enum.UserInputType.MouseButton1 and x.UserInputType == Enum.UserInputType.MouseButton1)
				or (i.UserInputType == Enum.UserInputType.Touch and x == i) then
				finish(x)
			end
		end)
		pcall(function()
			foc = UIS.WindowFocusReleased:Connect(function() finish(nil) end)
		end)
	end)
end

local function ClampOverlayPos(f, x, y)
	local vp = ViewportSize()
	local sz = f.AbsoluteSize
	local sx = sz.X > 0 and sz.X or f.Size.X.Offset
	local sy = sz.Y > 0 and sz.Y or f.Size.Y.Offset
	local insetY = Inset().Y
	local maxX = math.max(4, vp.X - sx - 8)
	local maxY = math.max(4, vp.Y - insetY - sy - 8)
	return math.clamp(x, 4, maxX), math.clamp(y, 4, maxY)
end

local Tip = {}
function Tip.Get()
	if Tip.F and Tip.F.Parent then return Tip.F end
	local f = Cr("Frame", {
		Name = "Tip", AutomaticSize = Enum.AutomaticSize.XY, Size = UDim2.new(0, 0, 0, 0),
		Visible = false, ZIndex = 50,
		Theme = { BackgroundColor3 = "Glass", BackgroundTransparency = function(th) return math.min(GT(th), 0.25) end },
		Parent = GO(),
	})
	Lst(f, 0)
	Cor(8, f)
	Rim(f)
	Pad(6, 6, 10, 10, f)
	Tip.L = Txt({ Name = "L", AutomaticSize = Enum.AutomaticSize.XY, TextSize = 12, ZIndex = 51, Parent = f })
	Tip.F = f
	return f
end

function Tip.Attach(g, t)
	if not t or t == "" then return end
	local tk = 0
	g.MouseEnter:Connect(function()
		tk = tk + 1
		local my = tk
		task.delay(0.4, function()
			if W.Unloaded or my ~= tk or not g.Parent then return end
			local f = Tip.Get()
			if not f then return end
			Tip.L.Text = t
			local m = MPos()
			task.defer(function()
				if not f.Parent then return end
				local x, y = ClampOverlayPos(f, m.X + 14, m.Y + 16)
				f.Position = UDim2.new(0, x, 0, y)
				f.Visible = true
				Tip.O = g
			end)
		end)
	end)
	g.MouseLeave:Connect(function()
		tk = tk + 1
		if Tip.O == g and Tip.F then Tip.F.Visible = false; Tip.O = nil end
	end)
	g.MouseMoved:Connect(function()
		if Tip.O == g and Tip.F and Tip.F.Visible then
			local m = MPos()
			local x, y = ClampOverlayPos(Tip.F, m.X + 14, m.Y + 16)
			Tip.F.Position = UDim2.new(0, x, 0, y)
		end
	end)
end

local NH
local ActiveNotes = {}
local function GNH()
	if NH and NH.Parent then return NH end
	local ov = GO()
	if not ov then return nil end
	NH = Cr("Frame", {
		Name = "Notes", AnchorPoint = Vector2.new(1, 1),
		Position = UDim2.new(1, -16, 1, -16), Size = UDim2.new(0, 320, 1, -32),
		BackgroundTransparency = 1, Parent = ov,
	})
	Lst(NH, 10, false, { VerticalAlignment = Enum.VerticalAlignment.Bottom })
	return NH
end

local NT = {
	Success = { Icon = "check-circle", Color = "Success" },
	Warning = { Icon = "alert-triangle", Color = "Warning" },
	Error = { Icon = "x-circle", Color = "Error" },
	Info = { Icon = "info", Color = "Accent" },
}

function W:Notify(c)
	c = c or {}
	local h = GNH()
	if not h then return { Close = function() end } end
	h.Position = UDim2.new(1, -16, 1, self.NotificationLower and -8 or -16)
	local kd = NT[c.Type or ""] or NT.Info
	local du = c.Duration
	if du == nil then du = 5 end
	local N = { C = false }
	local wr = Cr("Frame", {
		Name = "N", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1, LayoutOrder = math.floor(os.clock() * 1000) % 1e8, Parent = h,
	})
	Lst(wr, 0)
	local cd = Cr("Frame", {
		Name = "C", Size = UDim2.new(1, 0, 0, 60), Position = UDim2.new(0, 360, 0, 0),
		Theme = { BackgroundColor3 = "Glass", BackgroundTransparency = function(th) return math.min(GT(th), 0.3) end },
		Parent = wr,
	})
	Cor(14, cd)
	Rim(cd)
	Shn(cd, 14, 1)
	local inn = Cr("Frame", { Name = "I", Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1, ZIndex = 2, Parent = cd })
	Pad(12, 16, 14, 14, inn)
	local ak = kd.Color
	local ic = c.Icon or kd.Icon
	local ib = Cr("Frame", { Name = "IB", Size = UDim2.new(0, 30, 0, 30), Position = UDim2.new(0, 0, 0, 2), ZIndex = 2,
		Theme = { BackgroundColor3 = ak }, BackgroundTransparency = 0.82, Parent = inn })
	Cor(9, ib)
	IImg(ic, 17, { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
		ZIndex = 3, Theme = { ImageColor3 = ak }, Parent = ib })
	local bd = Cr("Frame", { Name = "B", Position = UDim2.new(0, 42, 0, 0),
		Size = UDim2.new(1, c.CanClose == false and -42 or -62, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, ZIndex = 2, Parent = inn })
	Lst(bd, 3)
	Txt({ Name = "T", Text = tostring(c.Title or "Notify"), Font = "SemiBold", TextSize = 15,
		Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true,
		ZIndex = 2, LayoutOrder = 1, Parent = bd })
	if c.Content and c.Content ~= "" then
		Txt({ Name = "C", Text = tostring(c.Content), TextSize = 13, Font = "Regular",
			Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true,
			ZIndex = 2, LayoutOrder = 2, Theme = { TextColor3 = "SubText" }, Parent = bd })
	end
	if c.SubContent and c.SubContent ~= "" then
		Txt({ Name = "SC", Text = tostring(c.SubContent), TextSize = 12, Font = "Regular",
			Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true,
			ZIndex = 2, LayoutOrder = 3, Theme = { TextColor3 = "Placeholder" }, Parent = bd })
	end
	AutoH(cd, function() return math.max(30, bd.AbsoluteSize.Y) end, 30, 60)
	local br
	if du and du > 0 then
		local tr = Cr("Frame", { Name = "T", AnchorPoint = Vector2.new(0, 1),
			Position = UDim2.new(0, 14, 1, -7), Size = UDim2.new(1, -28, 0, 2), ZIndex = 2,
			Theme = { BackgroundColor3 = "Track", BackgroundTransparency = "TrackT" }, Parent = cd })
		Cor(1, tr)
		br = Cr("Frame", { Name = "F", Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = WH, ZIndex = 3, Parent = tr })
		Cor(1, br)
		local g = Cr("UIGradient", { Parent = br })
		Bd(g, { Color = AS })
	end
	table.insert(ActiveNotes, N)
	if #ActiveNotes > 6 then
		local old = table.remove(ActiveNotes, 1)
		if old and old ~= N then old:Close() end
	end
	function N:Close()
		if N.C then return end
		N.C = true
		local idx = Find(ActiveNotes, N)
		if idx then table.remove(ActiveNotes, idx) end
		Spr(cd, { Position = UDim2.new(0, 360, 0, 0) }, 3.2, 1)
		task.delay(0.2, function()
			if not wr.Parent then return end
			local hh = wr.AbsoluteSize.Y
			wr.AutomaticSize = Enum.AutomaticSize.None
			wr.Size = UDim2.new(1, 0, 0, hh)
			wr.ClipsDescendants = true
			Spr(wr, { Size = UDim2.new(1, 0, 0, 0) }, 4, 1)
			task.delay(0.4, function() wr:Destroy() end)
		end)
	end
	if c.CanClose ~= false then
		local cl = Cr("ImageButton", {
			Name = "X", AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, 0, 0, 0),
			Size = UDim2.new(0, 22, 0, 22), BackgroundTransparency = 1,
			Image = GI("x") or "", ZIndex = 4, Theme = { ImageColor3 = "SubText" }, Parent = inn,
		})
		cl.MouseButton1Click:Connect(function() N:Close() end)
	end
	Spr(cd, { Position = UDim2.new(0, 0, 0, 0) }, 2.6, 0.72)
	if br then
		Tw(br, TweenInfo.new(du, Enum.EasingStyle.Linear), { Size = UDim2.new(0, 0, 1, 0) })
		task.delay(du, function() N:Close() end)
	end
	return N
end

local HM = {}
local HMT = { __index = HM }

local function NH2(w, t, c, o)
	local h = setmetatable(o or {}, HMT)
	h.Window = w
	h.Tab = t or h
	h.Container = c
	h._order = 0
	return h
end

function HM:_Order()
	self._order = self._order + 1
	return self._order
end

function HM:_Added() end

local function NA(a, b)
	local c
	if type(a) == "table" then c = a
	elseif type(b) == "table" then
		c = b
		if c.Flag == nil and a ~= nil then c.Flag = a end
	elseif a ~= nil then c = { Title = tostring(a) }
	else c = {} end
	local copy = {}
	for k, v in pairs(c) do copy[k] = v end
	c = copy
	if c.Title == nil then c.Title = c.Name end
	if c.Desc == nil then c.Desc = c.Description or c.Content end
	if c.Value == nil and c.Default ~= nil then c.Value = c.Default end
	return c
end

local function EB(host, cfg, opt)
	opt = opt or {}
	local win, tab = host.Window, host.Tab
	local st = { H = false, P = false, A = false }
	local tint = nil
	local E = { __type = opt.Type, Type = opt.Type, Title = cfg.Title, Desc = cfg.Desc,
		Locked = false, Visible = true, Window = win, Tab = tab, Parent = host,
		Callback = cfg.Callback, UIElements = {}, _clean = {} }
	local root = Cr("Frame", {
		Name = opt.Type or "El", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
		LayoutOrder = host:_Order(),
		Theme = {
			BackgroundColor3 = function(th) if st.A then return th.Accent end; return tint or th.Element end,
			BackgroundTransparency = function(th)
				local b = st.A and th.ActiveT or (tint and 0.78 or th.ElementT)
				if st.P then return math.max(0, b - th.HoverDelta * 1.8) end
				if st.H then return math.max(0, b - th.HoverDelta) end
				return math.clamp(b, 0, 1)
			end,
		}, Parent = host.Container,
	})
	Cor(12, root)
	local strk = Rim(root, function(th)
		local t = th.ElementStrokeT
		if st.A then t = t - 0.2 end
		if st.H then t = t - 0.24 end
		return math.clamp(t, 0, 1)
	end)
	Lst(root, 0)
	local hd = Cr("Frame", { Name = "H", Size = UDim2.new(1, 0, 0, 44), BackgroundTransparency = 1,
		LayoutOrder = 1, Parent = root })
	local inn = Cr("Frame", { Name = "I", Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1, ZIndex = 2, Parent = hd })
	Pad(13, 13, 14, 14, inn)
	local fx = Cr("Frame", { Name = "FX", Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1,
		ClipsDescendants = true, ZIndex = 1, Parent = hd })
	Cor(12, fx)
	local io = 0
	local isrc = cfg.Icon or (opt.Type == "Paragraph" and cfg.Image) or nil
	local iimg
	if isrc and GI(isrc) then
		local nkey = type(isrc) == "string" and isrc:gsub("^lucide[%-:]", ""):lower() or nil
		if nkey and IM[nkey] then
			local chip = Cr("Frame", { Name = "IC", AnchorPoint = Vector2.new(0, 0.5),
				Position = UDim2.new(0, 14, 0.5, 0), Size = UDim2.new(0, 30, 0, 30),
				BackgroundColor3 = WH, ZIndex = 2, Parent = hd })
			Cor(9, chip)
			local g = Cr("UIGradient", { Rotation = 45, Parent = chip })
			Bd(g, { Color = AS })
			iimg = IImg(isrc, 17, { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
				ZIndex = 3, Theme = { ImageColor3 = "OnAccent" }, Parent = chip })
			io = 42
		else
			local sz = tonumber(cfg.ImageSize or cfg.IconSize) or 20
			sz = math.clamp(sz, 12, 48)
			iimg = Cr("ImageLabel", { Name = "I", Image = GI(isrc) or "",
				AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 14, 0.5, 0),
				Size = UDim2.new(0, sz, 0, sz), BackgroundTransparency = 1, ZIndex = 2, Parent = hd })
			Cor(8, iimg)
			io = sz + 12
		end
	end
	local rt = opt.Right or 0
	local lbs = Cr("Frame", { Name = "L", Position = UDim2.new(0, io, 0, 0),
		Size = UDim2.new(1, -(io + rt + (rt > 0 and 12 or 0)), 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = inn })
	Lst(lbs, 3)
	local ttl = Txt({ Name = "T", Text = tostring(cfg.Title or ""), Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y, TextWrapped = true,
		Visible = cfg.Title ~= nil and cfg.Title ~= "", LayoutOrder = 1, Parent = lbs })
	local dsc = Txt({ Name = "D", Text = cfg.Desc and tostring(cfg.Desc) or "", TextSize = 13,
		Font = "Regular", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
		TextWrapped = true, Visible = cfg.Desc ~= nil and cfg.Desc ~= "", LayoutOrder = 2,
		Theme = { TextColor3 = "SubText" }, Parent = lbs })
	local ctrl
	if rt > 0 then
		ctrl = Cr("Frame", { Name = "C", AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, -14, 0.5, 0), Size = UDim2.new(0, rt, 0, opt.ControlHeight or 28),
			BackgroundTransparency = 1, ZIndex = 4, Parent = hd })
	end
	local minH = math.max(18, opt.MinHeight or 18)
	local ctrlH = opt.ControlHeight or 28
	local function syncH()
		local ch = ctrl and ctrl.AbsoluteSize.Y or 0
		local h = math.max(44, minH + 26, lbs.AbsoluteSize.Y + 26, ch + 26)
		if hd.Size.Y.Scale ~= 0 or math.abs(hd.Size.Y.Offset - h) > 0.5 then
			hd.Size = UDim2.new(1, 0, 0, h)
		end
	end
	table.insert(E._clean, lbs:GetPropertyChangedSignal("AbsoluteSize"):Connect(syncH))
	task.defer(syncH)
	local clk
	if opt.Clickable then
		clk = Cr("TextButton", { Name = "C", Text = "", AutoButtonColor = false,
			BackgroundTransparency = 1, Size = UDim2.new(1, 0, 1, 0), ZIndex = 3, Parent = hd })
		clk.MouseButton1Down:Connect(function()
			if E.Locked then return end
			st.P = true
			RS2(root, 7)
			Rip(fx)
		end)
		local function up()
			if st.P then st.P = false; RS2(root, 4) end
		end
		clk.MouseButton1Up:Connect(up)
		clk.MouseLeave:Connect(up)
	end
	root.MouseEnter:Connect(function()
		if E.Locked then return end
		st.H = true
		RS2(root, 6)
		RS2(strk, 6)
	end)
	root.MouseLeave:Connect(function()
		st.H = false
		st.P = false
		RS2(root, 4)
		RS2(strk, 4)
	end)
	local lk = Cr("TextButton", { Name = "LK", Text = "", AutoButtonColor = false, Active = true,
		Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, ZIndex = 20,
		Visible = false, Theme = { BackgroundColor3 = "Glass" }, Parent = root })
	Cor(12, lk)
	local lkr = Cr("Frame", { AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -14, 0.5, 0),
		Size = UDim2.new(0, 0, 0, 20), AutomaticSize = Enum.AutomaticSize.X,
		BackgroundTransparency = 1, ZIndex = 21, Parent = lk })
	Lst(lkr, 6, true, { VerticalAlignment = Enum.VerticalAlignment.Center })
	local lki = IImg("lock", 15, { ZIndex = 21, ImageTransparency = 1, LayoutOrder = 1,
		Theme = { ImageColor3 = "Text" }, Parent = lkr })
	local lkt = Txt({ Name = "R", Text = "", TextSize = 12, ZIndex = 21, TextTransparency = 1,
		LayoutOrder = 2, AutomaticSize = Enum.AutomaticSize.X, Size = UDim2.new(0, 0, 1, 0), Parent = lkr })
	E.ElementFrame = root
	E.UIElements.Main = root
	E.UIElements.Header = hd
	E.UIElements.Title = ttl
	E.UIElements.Desc = dsc
	function E:SetTitle(t)
		E.Title = t
		ttl.Text = t and tostring(t) or ""
		ttl.Visible = t ~= nil and t ~= ""
		task.defer(syncH)
	end
	function E:SetDesc(d)
		E.Desc = d
		dsc.Text = d and tostring(d) or ""
		dsc.Visible = d ~= nil and d ~= ""
		task.defer(syncH)
	end
	E.SetDescription = E.SetDesc
	E.SetContent = E.SetDesc
	function E:Lock(r)
		E.Locked = true
		if E._OnLock then E._OnLock() end
		lkt.Text = r or cfg.LockedTitle or ""
		lk.Visible = true
		Spr(lk, { BackgroundTransparency = 0.42 }, 4, 1)
		Spr(lki, { ImageTransparency = 0.1 }, 4, 1)
		Spr(lkt, { TextTransparency = 0.1 }, 4, 1)
	end
	function E:Unlock()
		E.Locked = false
		Spr(lk, { BackgroundTransparency = 1 }, 4, 1)
		Spr(lki, { ImageTransparency = 1 }, 4, 1)
		Spr(lkt, { TextTransparency = 1 }, 4, 1)
		task.delay(0.35, function() if not E.Locked then lk.Visible = false end end)
	end
	function E:SetVisible(v)
		E.Visible = v and true or false
		root.Visible = E.Visible
	end
	function E:Highlight()
		Set(strk, { Color = W.Theme.Accent, Transparency = 0 })
		task.delay(0.2, function() if strk.Parent then RS2(strk, 1.2) end end)
	end
	function E:Destroy()
		for _, c in ipairs(E._clean) do pcall(function() c:Disconnect() end) end
		E._clean = {}
		root:Destroy()
		local i = Find(tab.Elements, E)
		if i then table.remove(tab.Elements, i) end
		i = Find(win.AllElements, E)
		if i then table.remove(win.AllElements, i) end
		if E.Flag then
			if win.Flags[E.Flag] == E then win.Flags[E.Flag] = nil end
			if W.Options[E.Flag] == E then W.Options[E.Flag] = nil end
		end
	end
	function E:GetValue() return E.Value end
	E.Get = E.GetValue
	function E:OnChanged(f)
		E.Changed = f
		SC(f, E:GetValue())
	end
	function E._Fire(...)
		SC(E.Callback, ...)
		SC(E.Changed, ...)
	end
	function E._SetActive(on, ins)
		st.A = on and true or false
		RS2(root, ins and 60 or 3.5)
		RS2(strk, ins and 60 or 3.5)
	end
	table.insert(tab.Elements, E)
	table.insert(win.AllElements, E)
	return E, { Root = root, Header = hd, Labels = lbs, Title = ttl, Desc = dsc,
		Control = ctrl, Click = clk, Stroke = strk, State = st, Icon = iimg, FX = fx }
end

local function Fin(E, cfg, host)
	local w = host.Window
	if cfg.Flag then
		E.Flag = cfg.Flag
		w.Flags[cfg.Flag] = E
		W.Options[cfg.Flag] = E
	end
	if cfg.Locked then E:Lock(cfg.LockedTitle) end
	if cfg.Tooltip then Tip.Attach(E.ElementFrame, cfg.Tooltip) end
	if cfg.Visible == false then E:SetVisible(false) end
	host:_Added(E)
	return E
end

local function Fld(p, pr)
	local o = { Name = "F", Theme = { BackgroundColor3 = "Field", BackgroundTransparency = "FieldT" }, Parent = p }
	for k, v in pairs(pr or {}) do o[k] = v end
	local f = Cr("Frame", o)
	Cor(9, f)
	return f
end

local function AF(p, pr)
	local o = { BackgroundColor3 = WH, BorderSizePixel = 0, Parent = p }
	for k, v in pairs(pr or {}) do o[k] = v end
	local f = Cr("Frame", o)
	local g = Cr("UIGradient", { Parent = f })
	Bd(g, { Color = AS })
	return f, g
end

local EL = {}

function EL.Toggle(host, cfg)
	local cb = cfg.Type == "Checkbox" or cfg.Checkbox == true
	local E, B = EB(host, cfg, { Type = "Toggle", Right = cb and 26 or 48, Clickable = true })
	E.Value = cfg.Value and true or false
	local rnd
	if cb then
		local box = Cr("Frame", { Name = "CB", AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, 0, 0.5, 0), Size = UDim2.new(0, 24, 0, 24),
			Theme = { BackgroundColor3 = function() return E.Value and W.Theme.Accent or nil end,
				BackgroundTransparency = 1 }, Parent = B.Control })
		Bd(box, { BackgroundColor3 = function(th) return E.Value and th.Accent or th.Track end,
			BackgroundTransparency = function(th) return E.Value and 0 or th.TrackT end })
		Cor(7, box)
		Rim(box, "ElementStrokeT")
		local ck = IImg("check", 16, { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
			ZIndex = 4, Theme = { ImageColor3 = "OnAccent" }, Parent = box })
		local sc = Cr("UIScale", { Scale = E.Value and 1 or 0, Parent = ck })
		rnd = function(a)
			if a then RS2(box, 5); Spr(sc, { Scale = E.Value and 1 or 0 }, 4.5, 0.55)
			else RS2(box, 50); Set(sc, { Scale = E.Value and 1 or 0 }) end
		end
	else
		local tr = Cr("Frame", { Name = "T", AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, 0, 0.5, 0), Size = UDim2.new(0, 46, 0, 26),
			Theme = { BackgroundColor3 = "Track", BackgroundTransparency = "TrackT" }, Parent = B.Control })
		Cor(UDim.new(1, 0), tr)
		Rim(tr, "ElementStrokeT")
		local fl = AF(tr, { Name = "F", Size = UDim2.new(1, 0, 1, 0),
			BackgroundTransparency = E.Value and 0 or 1, ZIndex = 2 })
		Cor(UDim.new(1, 0), fl)
		local kb = Cr("Frame", { Name = "K", AnchorPoint = Vector2.new(0.5, 0.5),
			Position = UDim2.new(0, E.Value and 33 or 13, 0.5, 0),
			Size = UDim2.new(0, 20, 0, 20), BackgroundColor3 = WH, ZIndex = 4, Parent = tr })
		Cor(UDim.new(1, 0), kb)
		Cr("UIStroke", { Color = BK, Transparency = 0.86, Thickness = 1, Parent = kb })
		Cr("UIGradient", { Rotation = 90, Color = CS({ { 0, WH }, { 1, RGB(222, 228, 240) } }), Parent = kb })
		local gen = 0
		B.Click.MouseButton1Down:Connect(function()
			if E.Locked then return end
			gen = gen + 1
			Spr(kb, { Size = UDim2.new(0, 25, 0, 20) }, 6, 1)
		end)
		local function up()
			if E.Locked then return end
			Spr(kb, { Size = UDim2.new(0, 20, 0, 20) }, 4, 0.5)
		end
		B.Click.MouseButton1Up:Connect(up)
		B.Click.MouseLeave:Connect(up)
		rnd = function(a)
			gen = gen + 1
			local my = gen
			local x = E.Value and 33 or 13
			if a then
				Spr(fl, { BackgroundTransparency = E.Value and 0 or 1 }, 4, 1)
				Spr(kb, { Size = UDim2.new(0, 26, 0, 20) }, 8, 1)
				Spr(kb, { Position = UDim2.new(0, x, 0.5, 0) }, 3.2, 0.6)
				task.delay(0.14, function()
					if my == gen and kb.Parent then Spr(kb, { Size = UDim2.new(0, 20, 0, 20) }, 3.6, 0.45) end
				end)
			else
				Set(fl, { BackgroundTransparency = E.Value and 0 or 1 })
				Set(kb, { Position = UDim2.new(0, x, 0.5, 0), Size = UDim2.new(0, 20, 0, 20) })
			end
		end
	end
	function E:Set(v, cb2)
		E.Value = v and true or false
		rnd(true)
		E._SetActive(E.Value)
		if cb2 ~= false then E._Fire(E.Value) end
	end
	E.SetValue = E.Set
	B.Click.MouseButton1Click:Connect(function()
		if E.Locked then return end
		E:Set(not E.Value)
	end)
	rnd(false)
	E._SetActive(E.Value, true)
	return Fin(E, cfg, host)
end

function EL.Slider(host, cfg)
	local v = cfg.Value
	local mn, mx, df
	if type(v) == "table" then mn, mx, df = v.Min, v.Max, v.Default
	else mn, mx, df = cfg.Min, cfg.Max, v end
	mn = tonumber(mn) or 0
	mx = tonumber(mx) or 100
	if mx <= mn then mx = mn + 1 end
	df = tonumber(df) or mn
	local stp = tonumber(cfg.Step)
	local dec = tonumber(cfg.Rounding)
	if dec then dec = math.floor(dec) end
	if not stp or stp <= 0 then stp = dec and (10 ^ (-dec)) or 1 end
	if dec == nil then
		local s = string.format("%.6f", stp):gsub("0+$", ""):gsub("%.$", "")
		local d = s:find(".", 1, true)
		dec = d and (#s - d) or 0
	end
	dec = math.clamp(dec, 0, 6)
	local showB = cfg.IsTextbox ~= false
	local wd = math.clamp(cfg.Width or 200, 120, 280)
	local E, B = EB(host, cfg, { Type = "Slider", Right = wd, ControlHeight = 28 })
	E.Min, E.Max, E.Step = mn, mx, stp
	local function fmt(x) return string.format("%." .. dec .. "f", x) end
	local function qnt(x)
		x = math.clamp(x, mn, mx)
		x = mn + math.floor((x - mn) / stp + 0.5) * stp
		return tonumber(fmt(math.clamp(x, mn, mx))) or mn
	end
	E.Value = qnt(df)
	local bw = showB and 48 or 0
	local ar = Cr("TextButton", { Name = "A", Text = "", AutoButtonColor = false,
		BackgroundTransparency = 1, Size = UDim2.new(1, -(bw + (showB and 10 or 0)), 1, 0),
		Position = UDim2.new(0, 0, 0, 0), Parent = B.Control })
	local tr = Cr("Frame", { Name = "T", AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, 0, 0.5, 0), Size = UDim2.new(1, 0, 0, 6),
		Theme = { BackgroundColor3 = "Track", BackgroundTransparency = "TrackT" }, Parent = ar })
	Cor(UDim.new(1, 0), tr)
	local fl = AF(tr, { Name = "F", Size = UDim2.new(0, 0, 1, 0), ZIndex = 2 })
	Cor(UDim.new(1, 0), fl)
	local kb = Cr("Frame", { Name = "K", AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.new(0, 0, 0.5, 0), Size = UDim2.new(0, 16, 0, 16),
		BackgroundColor3 = WH, ZIndex = 4, Parent = ar })
	Cor(UDim.new(1, 0), kb)
	local kr = Cr("UIStroke", { Thickness = 2, Transparency = 0.4, Theme = { Color = "Accent" }, Parent = kb })
	local box, foc = nil, false
	if showB then
		local hd = Fld(B.Control, { AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, 0, 0.5, 0), Size = UDim2.new(0, bw, 0, 26) })
		box = Cr("TextBox", { Name = "V", Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1,
			Text = fmt(E.Value), ClearTextOnFocus = false, Font = "SemiBold", TextSize = 13,
			TextXAlignment = Enum.TextXAlignment.Center, Theme = { TextColor3 = "Text" }, Parent = hd })
		box.Focused:Connect(function() foc = true end)
	end
	local function rnd(ins)
		local p = (E.Value - mn) / (mx - mn)
		if ins then
			Set(fl, { Size = UDim2.new(p, 0, 1, 0) })
			Set(kb, { Position = UDim2.new(p, 0, 0.5, 0) })
		else
			Spr(fl, { Size = UDim2.new(p, 0, 1, 0) }, 8, 0.95)
			Spr(kb, { Position = UDim2.new(p, 0, 0.5, 0) }, 8, 0.95)
		end
		if box and not foc then box.Text = fmt(E.Value) end
	end
	function E:Set(x, fire)
		x = tonumber(x)
		if not x then return end
		local nx = qnt(x)
		local changed = nx ~= E.Value
		E.Value = nx
		rnd(false)
		if fire ~= false and (changed or fire == true) then E._Fire(E.Value) end
	end
	E.SetValue = E.Set



	function E:GetValue() return E.Value end
	E.Get = E.GetValue
	function E:SetMin(m)
		mn = tonumber(m) or mn
		if mx <= mn then mx = mn + 1 end
		E.Min, E.Max = mn, mx
		E:Set(E.Value, false)
	end
	function E:SetMax(m)
		mx = tonumber(m) or mx
		if mx <= mn then mn = mx - 1 end
		E.Min, E.Max = mn, mx
		E:Set(E.Value, false)
	end
	if box then
		box.FocusLost:Connect(function()
			foc = false
			local n = tonumber((box.Text or ""):gsub(",", "."))
			if n and not E.Locked then E:Set(n, true) else box.Text = fmt(E.Value) end
		end)
	end
	local function fromX(px)
		local p = (px - tr.AbsolutePosition.X) / math.max(tr.AbsoluteSize.X, 1)
		local x = qnt(mn + C01(p) * (mx - mn))
		if x ~= E.Value then E.Value = x; rnd(false); E._Fire(x) end
	end
	OD2(ar, function(i)
		if E.Locked then return false end
		Spr(kb, { Size = UDim2.new(0, 22, 0, 22) }, 5, 0.55)
		Spr(tr, { Size = UDim2.new(1, 0, 0, 8) }, 5, 1)
		Spr(kr, { Transparency = 0 }, 5, 1)
		fromX(MPos().X)
	end, function() fromX(MPos().X) end, function()
		Spr(kb, { Size = UDim2.new(0, 16, 0, 16) }, 4, 0.5)
		Spr(tr, { Size = UDim2.new(1, 0, 0, 6) }, 5, 1)
		Spr(kr, { Transparency = 0.4 }, 5, 1)
	end)
	rnd(true)
	return Fin(E, cfg, host)
end

local function IK(it)
	if type(it) == "table" then return tostring(it.Title or it.Name or it.Value or "") end
	return tostring(it)
end

function EL.Dropdown(host, cfg)
	local wd = math.clamp(cfg.MenuWidth or 170, 120, 260)
	local E, B = EB(host, cfg, { Type = "Dropdown", Right = wd, Clickable = true })
	E.Values = {}
	E.Labels = {}
	for k, v in pairs(cfg.Labels or {}) do E.Labels[k] = v end
	for _, it in ipairs(cfg.Values or {}) do table.insert(E.Values, it) end

	E.Multi = cfg.Multi and true or false
	E.AllowNone = cfg.AllowNone
	E.Opened = false

	local function dn(it)
		local k = IK(it)
		return tostring(E.Labels[k] or E.Labels[it] or k)
	end
	local function nm(v)
		if E.Multi then
			local o = {}
			if type(v) == "table" and v.Title == nil then
				if #v > 0 then for _, x in ipairs(v) do table.insert(o, x) end
				else for k, on in pairs(v) do if on == true then table.insert(o, k) end end end
			elseif v ~= nil then table.insert(o, v) end
			return o
		end
		if type(v) == "number" and E.Values[v] ~= nil then return E.Values[v] end
		return v
	end
	E.Value = nm(cfg.Value)
	local function isSel(it)
		local k = IK(it)
		if E.Multi then
			for _, x in ipairs(E.Value) do if IK(x) == k then return true end end
			return false
		end
		return E.Value ~= nil and IK(E.Value) == k
	end
	local function dTxt()
		if E.Multi then
			if #E.Value == 0 then return "--" end
			local t = {}
			for _, x in ipairs(E.Value) do table.insert(t, dn(x)) end
			return table.concat(t, ", ")
		end
		if E.Value == nil then return "--" end
		return dn(E.Value)
	end
	local fld = Fld(B.Control, { Size = UDim2.new(1, 0, 1, 0) })
	Rim(fld, "ElementStrokeT")
	local disp = Txt({ Name = "D", Text = dTxt(), TextSize = 13, Position = UDim2.new(0, 10, 0, 0),
		Size = UDim2.new(1, -34, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd, Parent = fld })
	local chv = IImg("chevron-down", 16, { AnchorPoint = Vector2.new(1, 0.5),
		Position = UDim2.new(1, -8, 0.5, 0), Theme = { ImageColor3 = "SubText" }, Parent = fld })
	local bd = Cr("Frame", { Name = "B", Size = UDim2.new(1, 0, 0, 0), BackgroundTransparency = 1,
		ClipsDescendants = true, LayoutOrder = 2, Parent = B.Root })
	local lst = Cr("ScrollingFrame", { Name = "L", Size = UDim2.new(1, -20, 0, 0),
		Position = UDim2.new(0, 14, 0, 0), BackgroundTransparency = 1, BorderSizePixel = 0,
		ScrollBarThickness = 3, CanvasSize = UDim2.new(0, 0, 0, 0),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		Theme = { ScrollBarImageColor3 = "Stroke" }, Parent = bd })
	Lst(lst, 4)
	Pad(4, 4, 0, 4, lst)
	local rows = {}
	local function targetListH()
		return math.min(math.max(#E.Values, 1) * 36 + 12, 236)
	end
	local function mkR(it)
		local r = Cr("TextButton", { Name = "R", Text = "", AutoButtonColor = false,
			Size = UDim2.new(1, 0, 0, 32), BackgroundTransparency = 1,
			Theme = { BackgroundColor3 = "Accent" }, Parent = lst })
		Cor(8, r)
		local rl = Txt({ Name = "L", Text = dn(it), TextSize = 13, Position = UDim2.new(0, 10, 0, 0),
			Size = UDim2.new(1, -36, 1, 0), TextTruncate = Enum.TextTruncate.AtEnd, Parent = r })
		local ck = IImg("check", 14, { AnchorPoint = Vector2.new(1, 0.5),
			Position = UDim2.new(1, -10, 0.5, 0), Visible = isSel(it),
			Theme = { ImageColor3 = "Accent" }, Parent = r })
		r.MouseEnter:Connect(function() if not E.Locked then r.BackgroundTransparency = 0.9 end end)
		r.MouseLeave:Connect(function() r.BackgroundTransparency = 1 end)
		r.MouseButton1Click:Connect(function()
			if E.Locked then return end
			if E.Multi then
				local k = IK(it)
				local fd = false
				for i, x in ipairs(E.Value) do
					if IK(x) == k then table.remove(E.Value, i); fd = true; break end
				end
				if not fd then table.insert(E.Value, it) end
			else
				E.Value = it
			end
			disp.Text = dTxt()
			for _, rr in ipairs(rows) do rr.Ck.Visible = isSel(rr.It) end
			if not E.Multi then E:Close() end
			E._Fire(E.Value)
		end)
		local entry = { Ck = ck, It = it, Btn = r, Lbl = rl }
		table.insert(rows, entry)
		return entry
	end
	local function rebuild()
		for _, rr in ipairs(rows) do rr.Btn:Destroy() end
		rows = {}
		for _, it in ipairs(E.Values) do mkR(it) end
		disp.Text = dTxt()
		if E.Opened then
			bd.Size = UDim2.new(1, 0, 0, targetListH())
			lst.Size = UDim2.new(1, -20, 0, targetListH())
		end
	end
	rebuild()

	function E:Open()
		if E.Opened then return end
		E.Opened = true
		local hh = targetListH()
		bd.Size = UDim2.new(1, 0, 0, 0)
		lst.Size = UDim2.new(1, -20, 0, hh)
		Spr(bd, { Size = UDim2.new(1, 0, 0, hh) }, 6, 0.95)
		Spr(chv, { Rotation = 180 }, 6, 1)
	end
	function E:Close()
		if not E.Opened then return end
		E.Opened = false
		Spr(bd, { Size = UDim2.new(1, 0, 0, 0) }, 6, 1)
		Spr(chv, { Rotation = 0 }, 6, 1)
	end
	function E:RefreshLabels()
		for _, r in ipairs(rows) do r.Lbl.Text = dn(r.It) end
		disp.Text = dTxt()
	end
	function E:SetLabels(lbls)
		E.Labels = lbls or {}
		E:RefreshLabels()
	end
	function E:SetValues(vals, fire)
		E.Values = {}
		for _, it in ipairs(vals or {}) do table.insert(E.Values, it) end
		if E.Multi then
			local keep = {}
			for _, sel in ipairs(E.Value or {}) do
				for _, it in ipairs(E.Values) do if IK(it) == IK(sel) then table.insert(keep, it); break end end
			end
			E.Value = keep
		else
			local ok = false
			for _, it in ipairs(E.Values) do if IK(it) == IK(E.Value) then E.Value = it; ok = true; break end end
			if not ok then
				E.Value = (not E.AllowNone) and E.Values[1] or nil
			end
		end
		rebuild()
		if fire then E._Fire(E.Value) end
	end
	B.Click.MouseButton1Click:Connect(function()
		if E.Locked then return end
		if E.Opened then E:Close() else E:Open() end
	end)
	function E:Set(v, cb2)
		E.Value = nm(v)
		disp.Text = dTxt()
		for _, r in ipairs(rows) do r.Ck.Visible = isSel(r.It) end
		if cb2 ~= false then E._Fire(E.Value) end
	end
	E.SetValue = E.Set
	function E:GetValue() return E.Value end
	E.Get = E.GetValue
	function E:OnChanged(f)
		E.Changed = f
		SC(f, E.Value)
	end
	return Fin(E, cfg, host)
end

function EL.Button(host, cfg)
	local E, B = EB(host, cfg, { Type = "Button", Right = 0, Clickable = true })
	if B.Title then B.Title.TextXAlignment = Enum.TextXAlignment.Center end
	if B.Desc then B.Desc.TextXAlignment = Enum.TextXAlignment.Center end
	B.Click.MouseButton1Click:Connect(function()
		if E.Locked then return end
		SC(E.Callback or cfg.Callback)
	end)
	function E:Click()
		if E.Locked then return end
		SC(E.Callback or cfg.Callback)
	end
	return Fin(E, cfg, host)
end

function EL.Label(host, cfg)
	local E = EB(host, cfg, { Type = "Label", Right = 0 })
	return Fin(E, cfg, host)
end

function EL.Paragraph(host, cfg)
	local hc = {}
	for k, v in pairs(cfg) do hc[k] = v end
	if cfg.Content and cfg.Content ~= "" then hc.Desc = nil end
	local E, B = EB(host, hc, { Type = "Paragraph", Right = 0 })
	local bd = Cr("Frame", { Name = "B", Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1,
		LayoutOrder = 2, Parent = E.ElementFrame })
	Pad(0, 14, 14, 14, bd)
	local lbl = Txt({ Name = "P", Text = tostring(cfg.Content or cfg.Desc or ""), TextSize = 13,
		Font = "Regular", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
		TextWrapped = true, Theme = { TextColor3 = "SubText" }, Parent = bd })
	E.UIElements.Paragraph = lbl
	function E:SetDesc(d)
		E.Desc = d
		lbl.Text = d and tostring(d) or ""
	end
	E.SetDescription = E.SetDesc
	E.SetContent = E.SetDesc
	return Fin(E, cfg, host)
end

local function SimpleFrameEl(host, kind, cfg)
	local E = { __type = kind, Type = kind, Title = cfg.Title or "", Window = host.Window, Tab = host.Tab,
		Parent = host, UIElements = {}, Visible = cfg.Visible ~= false, Locked = false }
	return E
end

function EL.Divider(host, cfg)
	local E = SimpleFrameEl(host, "Divider", cfg)
	local root = Cr("Frame", { Name = "Div", Size = UDim2.new(1, 0, 0, cfg.Title and cfg.Title ~= "" and 26 or 12),
		BackgroundTransparency = 1, LayoutOrder = host:_Order(), Parent = host.Container })
	local line = Cr("Frame", { Name = "L", Size = UDim2.new(1, -20, 0, 1),
		Position = UDim2.new(0, 10, 0.5, cfg.Title and cfg.Title ~= "" and 0 or 0), BorderSizePixel = 0,
		Theme = { BackgroundColor3 = "Stroke", BackgroundTransparency = "ElementStrokeT" }, Parent = root })
	if cfg.Title and cfg.Title ~= "" then
		local bg = Cr("Frame", { Size = UDim2.new(0, 0, 1, 0), AutomaticSize = Enum.AutomaticSize.X,
			AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
			Theme = { BackgroundColor3 = "Glass" }, ZIndex = 2, Parent = root })
		Lst(bg, 0)
		Pad(0, 0, 8, 8, bg)
		Txt({ Text = cfg.Title, TextSize = 12, AutomaticSize = Enum.AutomaticSize.X,
			Size = UDim2.new(0, 0, 1, 0), Theme = { TextColor3 = "SubText" }, ZIndex = 3, Parent = bg })
	end
	root.Visible = E.Visible
	E.ElementFrame = root
	function E:SetTitle(t) E.Title = t; root.Visible = E.Visible end
	function E:SetVisible(v) E.Visible = v and true or false; root.Visible = E.Visible end
	function E:Destroy()
		root:Destroy()
		local i = Find(host.Tab.Elements, E)
		if i then table.remove(host.Tab.Elements, i) end
		i = Find(host.Window.AllElements, E)
		if i then table.remove(host.Window.AllElements, i) end
	end
	table.insert(host.Tab.Elements, E)
	table.insert(host.Window.AllElements, E)
	host:_Added(E)
	return E
end

function EL.Section(host, cfg)
	local E = SimpleFrameEl(host, "Section", cfg)
	local root = Cr("Frame", { Name = "Sec", Size = UDim2.new(1, 0, 0, 28),
		BackgroundTransparency = 1, LayoutOrder = host:_Order(), Parent = host.Container })
	local bar = Cr("Frame", { Size = UDim2.new(0, 3, 0, 14), Position = UDim2.new(0, 2, 0.5, 0),
		AnchorPoint = Vector2.new(0, 0.5), BorderSizePixel = 0, BackgroundColor3 = WH, Parent = root })
	Cor(2, bar)
	local g = Cr("UIGradient", { Rotation = 90, Parent = bar })
	Bd(g, { Color = AS })
	local lbl = Txt({ Name = "T", Text = cfg.Title or "", Font = "Bold", TextSize = 14,
		Size = UDim2.new(1, -14, 1, 0), Position = UDim2.new(0, 12, 0, 0),
		TextXAlignment = Enum.TextXAlignment.Left, Theme = { TextColor3 = "Accent" }, Parent = root })
	E.ElementFrame = root
	root.Visible = E.Visible
	function E:SetTitle(t) E.Title = t; lbl.Text = t and tostring(t) or "" end
	function E:SetVisible(v) E.Visible = v and true or false; root.Visible = E.Visible end
	function E:Destroy()
		root:Destroy()
		local i = Find(host.Tab.Elements, E)
		if i then table.remove(host.Tab.Elements, i) end
		i = Find(host.Window.AllElements, E)
		if i then table.remove(host.Window.AllElements, i) end
	end
	table.insert(host.Tab.Elements, E)
	table.insert(host.Window.AllElements, E)
	host:_Added(E)
	return E
end

function EL.Input(host, cfg)
	local wd = math.clamp(cfg.Width or 170, 100, 250)
	local E, B = EB(host, cfg, { Type = "Input", Right = wd, ControlHeight = 28 })
	E.Value = tostring(cfg.Value or "")
	local fld = Fld(B.Control, { Size = UDim2.new(1, 0, 1, 0) })
	local rim = Rim(fld, "ElementStrokeT")
	local box = Cr("TextBox", { Name = "I", Size = UDim2.new(1, -16, 1, 0),
		Position = UDim2.new(0, 8, 0, 0), BackgroundTransparency = 1,
		Text = E.Value, PlaceholderText = cfg.Placeholder or "",
		ClearTextOnFocus = cfg.ClearTextOnFocus == true, Font = "Medium", TextSize = 13,
		TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
		Theme = { TextColor3 = "Text", PlaceholderColor3 = "Placeholder" }, Parent = fld })
	box.Focused:Connect(function() RS2(rim, 5); Bd(rim, { Transparency = 0.2 }) end)
	box.FocusLost:Connect(function(enter)
		Bd(rim, { Transparency = "ElementStrokeT" })
		RS2(rim, 5)
		if E.Locked then box.Text = E.Value; return end
		E.Value = box.Text
		if cfg.Numeric then
			local n = tonumber(box.Text)
			if n then E.Value = n; box.Text = tostring(n) end
		end
		E._Fire(E.Value)
	end)
	function E:Set(v, fire)
		E.Value = tostring(v or "")
		box.Text = E.Value
		if fire ~= false then E._Fire(E.Value) end
	end
	E.SetValue = E.Set
	function E:GetValue() return E.Value end
	E.Get = E.GetValue
	return Fin(E, cfg, host)
end

function EL.Keybind(host, cfg)
	local E, B = EB(host, cfg, { Type = "Keybind", Right = 100, ControlHeight = 28 })
	local function norm(k)
		if typeof(k) == "EnumItem" then return k end
		if type(k) == "string" then return Enum.KeyCode[k] or Enum.KeyCode[k:upper()] end
		return nil
	end
	E.Value = norm(cfg.Value) or Enum.KeyCode.RightShift
	E.Listening = false
	local fld = Fld(B.Control, { Size = UDim2.new(1, 0, 1, 0) })
	local rim = Rim(fld, "ElementStrokeT")
	local lbl = Txt({ Name = "K", Text = E.Value.Name, TextSize = 12, Font = "SemiBold",
		Size = UDim2.new(1, 0, 1, 0), TextXAlignment = Enum.TextXAlignment.Center, Parent = fld })
	local function stopListen()
		E.Listening = false
		lbl.Text = E.Value and E.Value.Name or "None"
		Bd(rim, { Transparency = "ElementStrokeT" })
		RS2(rim, 4)
	end
	E._OnLock = stopListen
	local btn = Cr("TextButton", { Name = "B", Text = "", AutoButtonColor = false,
		BackgroundTransparency = 1, Size = UDim2.new(1, 0, 1, 0), ZIndex = 5, Parent = fld })
	btn.MouseButton1Click:Connect(function()
		if E.Locked then return end
		if E.Listening then stopListen(); return end
		E.Listening = true
		lbl.Text = "..."
		Bd(rim, { Transparency = 0.15 })
		RS2(rim, 6)
	end)
	local conn = UIS.InputBegan:Connect(function(input, gp)
		if not E.Listening or W.Unloaded then return end
		if input.UserInputType == Enum.UserInputType.Keyboard then
			if input.KeyCode == Enum.KeyCode.Escape then
				stopListen()
				return
			elseif input.KeyCode == Enum.KeyCode.Backspace then
				E.Value = Enum.KeyCode.Unknown
				lbl.Text = "None"
				E.Listening = false
				Bd(rim, { Transparency = "ElementStrokeT" })
				RS2(rim, 4)
				E._Fire(E.Value)
				return
			end
			E.Value = input.KeyCode
			E.Listening = false
			lbl.Text = E.Value.Name
			Bd(rim, { Transparency = "ElementStrokeT" })
			RS2(rim, 4)
			E._Fire(E.Value)
		elseif not gp and input.UserInputType == Enum.UserInputType.MouseButton2 then
			stopListen()
		end
	end)
	table.insert(E._clean, conn)
	table.insert(W.Connections, conn)
	function E:Set(k, fire)
		local nk = norm(k)
		if nk then
			E.Value = nk
			E.Listening = false
			lbl.Text = k == Enum.KeyCode.Unknown and "None" or nk.Name
			if fire ~= false then E._Fire(E.Value) end
		end
	end
	E.SetValue = E.Set
	function E:GetValue() return E.Value end
	E.Get = E.GetValue
	return Fin(E, cfg, host)
end

function EL.Color(host, cfg)
	local E, B = EB(host, cfg, { Type = "Color", Right = 36, ControlHeight = 28 })
	E.Value = ToC(cfg.Value, RGB(10, 132, 255))
	local swatch = Cr("Frame", { Name = "S", Size = UDim2.new(0, 28, 0, 28),
		AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, 0, 0.5, 0),
		BackgroundColor3 = E.Value, Parent = B.Control })
	Cor(7, swatch)
	Rim(swatch, "ElementStrokeT")
	local btn = Cr("TextButton", { Name = "B", Text = "", AutoButtonColor = false,
		BackgroundTransparency = 1, Size = UDim2.new(1, 0, 1, 0), ZIndex = 5, Parent = swatch })

	local picker, outConn = nil, nil
	local H, S, V = E.Value:ToHSV()
	local cur, svBg, hcur, hexBox

	local function applyHSV(nh, ns, nv, fire)
		H, S, V = C01(nh), C01(ns), C01(nv)
		E.Value = Color3.fromHSV(H, S, V)
		swatch.BackgroundColor3 = E.Value
		if picker and picker.Parent then
			if svBg then svBg.BackgroundColor3 = Color3.fromHSV(H, 1, 1) end
			if cur then cur.Position = UDim2.new(S, 0, 1 - V, 0) end
			if hcur then hcur.Position = UDim2.new(H, 0, 0, 0) end
			if hexBox and not hexBox:IsFocused() then
				hexBox.Text = string.format("#%02X%02X%02X",
					math.floor(E.Value.R * 255 + 0.5), math.floor(E.Value.G * 255 + 0.5), math.floor(E.Value.B * 255 + 0.5))
			end
		end
		if fire ~= false then E._Fire(E.Value) end
	end

	local function closePicker()
		if picker then picker:Destroy(); picker = nil end
		if outConn then outConn:Disconnect(); outConn = nil end
		cur, svBg, hcur, hexBox = nil, nil, nil, nil
	end

	local function openPicker()
		closePicker()
		H, S, V = E.Value:ToHSV()
		local ov = GO()
		if not ov then return end
		picker = Cr("Frame", { Name = "CP", Size = UDim2.new(0, 232, 0, 256),
			Theme = { BackgroundColor3 = "Glass", BackgroundTransparency = function(th) return math.min(GT(th), 0.15) end },
			ZIndex = 40, Parent = ov })
		local m = MPos()
		local px, py = ClampOverlayPos(picker, m.X - 100, m.Y + 18)
		picker.Position = UDim2.new(0, px, 0, py)
		Cor(12, picker)
		Rim(picker)
		Shd(picker, 30, 39)

		svBg = Cr("Frame", { Name = "SV", Size = UDim2.new(1, -20, 0, 152),
			Position = UDim2.new(0, 10, 0, 10), BackgroundColor3 = Color3.fromHSV(H, 1, 1), ZIndex = 41, Parent = picker })
		Cor(8, svBg)
		local whL = Cr("Frame", { Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = WH, BorderSizePixel = 0, ZIndex = 41, Parent = svBg })
		Cor(8, whL)
		Cr("UIGradient", { Rotation = 0, Transparency = NS({ { 0, 0 }, { 1, 1 } }), Parent = whL })
		local bkL = Cr("Frame", { Size = UDim2.new(1, 0, 1, 0), BackgroundColor3 = BK, BorderSizePixel = 0, ZIndex = 42, Parent = svBg })
		Cor(8, bkL)
		Cr("UIGradient", { Rotation = 90, Transparency = NS({ { 0, 1 }, { 1, 0 } }), Parent = bkL })
		cur = Cr("Frame", { Name = "Cur", Size = UDim2.new(0, 14, 0, 14),
			Position = UDim2.new(S, 0, 1 - V, 0), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundColor3 = Color3.fromHSV(H, S, V),
			ZIndex = 44, Parent = svBg })
		Cor(UDim.new(1, 0), cur)
		Cr("UIStroke", { Color = WH, Thickness = 2, Transparency = 0.1, Parent = cur })

		local hue = Cr("Frame", { Name = "H", Size = UDim2.new(1, -20, 0, 16),
			Position = UDim2.new(0, 10, 0, 172), ZIndex = 41, Parent = picker })
		Cor(8, hue)
		Cr("UIGradient", { Color = CS({
			{ 0, RGB(255, 0, 0) }, { 0.17, RGB(255, 255, 0) }, { 0.33, RGB(0, 255, 0) },
			{ 0.5, RGB(0, 255, 255) }, { 0.67, RGB(0, 0, 255) }, { 0.83, RGB(255, 0, 255) }, { 1, RGB(255, 0, 0) },
		}), Parent = hue })
		hcur = Cr("Frame", { Name = "HC", Size = UDim2.new(0, 5, 1, 2), Position = UDim2.new(H, 0, 0, -1),
			AnchorPoint = Vector2.new(0.5, 0), BackgroundColor3 = WH, ZIndex = 43, Parent = hue })
		Cor(2, hcur)

		hexBox = Cr("TextBox", { Name = "Hex", Size = UDim2.new(1, -50, 0, 28),
			Position = UDim2.new(0, 10, 1, -38), BackgroundColor3 = BK, BackgroundTransparency = 0.7,
			Text = string.format("#%02X%02X%02X",
				math.floor(E.Value.R * 255 + 0.5), math.floor(E.Value.G * 255 + 0.5), math.floor(E.Value.B * 255 + 0.5)),
			ClearTextOnFocus = false, Font = "SemiBold", TextSize = 12, ZIndex = 42,
			Theme = { TextColor3 = "Text" }, Parent = picker })
		Cor(8, hexBox)
		local closeBtn = Cr("ImageButton", { Name = "X", AnchorPoint = Vector2.new(1, 1),
			Position = UDim2.new(1, -10, 1, -38), Size = UDim2.new(0, 28, 0, 28), BackgroundTransparency = 1,
			Image = GI("x") or "", ZIndex = 42, Theme = { ImageColor3 = "SubText" }, Parent = picker })
		closeBtn.MouseButton1Click:Connect(closePicker)

		hexBox.FocusLost:Connect(function()
			local r, g, b = hexBox.Text:match("#?(%x%x)(%x%x)(%x%x)")
			if r then
				local nc = Color3.fromRGB(tonumber(r, 16), tonumber(g, 16), tonumber(b, 16))
				local h, s, v = nc:ToHSV()
				applyHSV(h, s, v, true)
			else
				hexBox.Text = string.format("#%02X%02X%02X",
					math.floor(E.Value.R * 255 + 0.5), math.floor(E.Value.G * 255 + 0.5), math.floor(E.Value.B * 255 + 0.5))
			end
		end)

		OD2(svBg, nil, function()
			local p, sz = svBg.AbsolutePosition, svBg.AbsoluteSize
			local m = MPos()
			local sx = C01((m.X - p.X) / math.max(sz.X, 1))
			local sy = C01((m.Y - p.Y) / math.max(sz.Y, 1))
			applyHSV(H, sx, 1 - sy, true)
		end)
		OD2(hue, nil, function()
			local p, sz = hue.AbsolutePosition, hue.AbsoluteSize
			local m = MPos()
			local hx = C01((m.X - p.X) / math.max(sz.X, 1))
			applyHSV(hx, S, V, true)
		end)

		task.defer(function()
			task.wait(0.05)
			if not picker or not picker.Parent then return end
			outConn = UIS.InputBegan:Connect(function(input)
				if not IsClick(input) or not picker or not picker.Parent then return end
				local pos = Vector2.new(input.Position.X, input.Position.Y)
				local pp, ps = picker.AbsolutePosition, picker.AbsoluteSize
				local sp, ss = swatch.AbsolutePosition, swatch.AbsoluteSize
				local inPicker = pos.X >= pp.X and pos.X <= pp.X + ps.X and pos.Y >= pp.Y and pos.Y <= pp.Y + ps.Y
				local inSwatch = pos.X >= sp.X and pos.X <= sp.X + ss.X and pos.Y >= sp.Y and pos.Y <= sp.Y + ss.Y
				if not inPicker and not inSwatch then closePicker() end
			end)
		end)
	end

	E._OnLock = closePicker
	local origDestroy = E.Destroy
	function E:Destroy() closePicker(); origDestroy(E) end
	table.insert(E._clean, { Disconnect = function() closePicker() end })

	btn.MouseButton1Click:Connect(function()
		if E.Locked then return end
		if picker and picker.Parent then closePicker() else openPicker() end
	end)
	function E:Set(c, fire)
		local nc = ToC(c, E.Value)
		local h, s, v = nc:ToHSV()
		applyHSV(h, s, v, fire ~= false)
	end
	E.SetValue = E.Set
	function E:GetValue() return E.Value end
	E.Get = E.GetValue
	return Fin(E, cfg, host)
end

local WM = {}
local WMT = { __index = WM }

local function NSGWindow(n, o)
	return NSG(n, o, false)
end

function W:CreateWindow(cfg)
	cfg = cfg or {}
	local size = cfg.Size
	if typeof(size) ~= "UDim2" then size = UDim2.fromOffset(600, 480) end
	if size.X.Offset < 420 or size.Y.Offset < 320 then size = UDim2.fromOffset(600, 480) end
	local pos = cfg.Position
	if typeof(pos) ~= "UDim2" then
		pos = UDim2.new(0.5, -size.X.Offset / 2, 0.5, -size.Y.Offset / 2)
	end
	local win = setmetatable({
		Title = tostring(cfg.Title or "Window"),
		Author = tostring(cfg.Author or ""),
		Size = size,
		Position = pos,
		Tabs = {}, AllElements = {}, Flags = {}, ActiveTab = nil,
		ToggleKey = cfg.ToggleKey == nil and Enum.KeyCode.RightShift or cfg.ToggleKey,
		Minimized = false,
		Visible = true,
	}, WMT)
	if cfg.Theme and W.Themes[cfg.Theme] then
		W.Theme = W.Themes[cfg.Theme]
		W.CurrentThemeName = cfg.Theme
	end
	local gui = NSGWindow("Vanh_" .. win.Title, 10001)
	win.Gui = gui

	win.Root = Cr("Frame", {
		Name = "Root", Size = win.Size, Position = win.Position, BackgroundColor3 = WH,
		Theme = { BackgroundColor3 = "Glass", BackgroundTransparency = function(th) return math.min(GT(th), 0.2) end },
		Parent = gui,
	})
	Cor(16, win.Root)
	Rim(win.Root, nil, 1.5)
	Shn(win.Root, 16, 1)
	Noi(win.Root, 16, 2)
	Shd(win.Root, 60, 0)

	win.Content = Cr("Frame", { Name = "Content", Size = UDim2.new(1, -16, 1, -56),
		Position = UDim2.new(0, 8, 0, 48), BackgroundTransparency = 1, Parent = win.Root })

	local top = Cr("Frame", { Name = "Top", Size = UDim2.new(1, 0, 0, 44),
		BackgroundTransparency = 1, ZIndex = 5, Parent = win.Root })
	local ttl = Txt({ Name = "T", Text = win.Title, Font = "Bold", TextSize = 15,
		Position = UDim2.new(0, 16, 0, 0), Size = UDim2.new(1, -240, 0, 44),
		TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 6, Parent = top })
	local auth = Txt({ Name = "A", Text = win.Author ~= "" and ("by " .. win.Author) or "", Font = "Regular", TextSize = 11,
		AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -88, 0, 0),
		Size = UDim2.new(0, 120, 0, 44), TextXAlignment = Enum.TextXAlignment.Right,
		TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 6,
		Theme = { TextColor3 = "SubText" }, Parent = top })

	win.Sidebar = Cr("ScrollingFrame", { Name = "SB", Size = UDim2.new(0, 142, 1, 0),
		BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2,
		CanvasSize = UDim2.new(0, 0, 0, 0), AutomaticCanvasSize = Enum.AutomaticSize.Y,
		Theme = { ScrollBarImageColor3 = "Stroke" }, Parent = win.Content })
	Lst(win.Sidebar, 4)
	win.TabHolder = Cr("Frame", { Name = "TH", Size = UDim2.new(1, -132, 1, 0),
		Position = UDim2.new(0, 132, 0, 0), BackgroundTransparency = 1, Parent = win.Content })
	local scroll = Cr("ScrollingFrame", { Name = "S", Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1, BorderSizePixel = 0,
		ScrollBarThickness = 4, CanvasSize = UDim2.new(0, 0, 0, 0),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		Theme = { ScrollBarImageColor3 = "Stroke" }, Parent = win.TabHolder })
	Lst(scroll, 0)
	Pad(0, 10, 4, 6, scroll)
	win.Scroll = scroll

	local minBtn = Cr("TextButton", { Name = "Min", Text = "", AutoButtonColor = false,
		AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -44, 0.5, 0),
		Size = UDim2.new(0, 28, 0, 28), BackgroundTransparency = 0.85, ZIndex = 7,
		Theme = { BackgroundColor3 = "Element" }, Parent = top })
	Cor(8, minBtn)
	local minIcon = IImg("minus", 16, { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
		ZIndex = 8, Theme = { ImageColor3 = "SubText" }, Parent = minBtn })

	function win:MinimizeToggle()
		if self.Destroyed then return end
		self.Minimized = not self.Minimized
		if self.Minimized then
			self.Content.Visible = false
			Spr(self.Root, { Size = UDim2.new(self.Size.X.Scale, self.Size.X.Offset, 0, 44) }, 6, 1)
		else
			Spr(self.Root, { Size = self.Size }, 6, 1)
			self.Content.Visible = true
		end
	end
	minBtn.MouseButton1Click:Connect(function() win:MinimizeToggle() end)

	local closeBtn = Cr("TextButton", { Name = "Cls", Text = "", AutoButtonColor = false,
		AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -12, 0.5, 0),
		Size = UDim2.new(0, 28, 0, 28), BackgroundTransparency = 0.85, ZIndex = 7,
		Theme = { BackgroundColor3 = "Element" }, Parent = top })
	Cor(8, closeBtn)
	IImg("x", 16, { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
		ZIndex = 8, Theme = { ImageColor3 = "SubText" }, Parent = closeBtn })

	function win:SetVisible(v)
		self.Visible = v and true or false
		gui.Enabled = self.Visible
		if not self.Visible then
			for _, el in ipairs(self.AllElements) do
				if el.Close then pcall(function() el:Close() end) end
			end
		end
	end
	function win:Toggle() self:SetVisible(not self.Visible) end
	closeBtn.MouseButton1Click:Connect(function() win:SetVisible(false) end)

	local grip = Cr("TextButton", { Name = "Resize", Text = "", AutoButtonColor = false,
		AnchorPoint = Vector2.new(1, 1), Position = UDim2.new(1, -2, 1, -2),
		Size = UDim2.new(0, 22, 0, 22), BackgroundTransparency = 1, ZIndex = 10, Parent = win.Root })
	local gLine = Cr("Frame", { AnchorPoint = Vector2.new(1, 1), Position = UDim2.new(1, -3, 1, -3),
		Size = UDim2.new(0, 12, 0, 2), Rotation = -45, BackgroundColor3 = WH, BorderSizePixel = 0,
		ZIndex = 10, Theme = { BackgroundColor3 = "SubText", BackgroundTransparency = "ElementStrokeT" }, Parent = grip })
	Cor(1, gLine)

	local rStartPos, rStartSize = nil, nil
	local rmc, rec
	grip.InputBegan:Connect(function(i)
		if not IsClick(i) or win.Minimized then return end
		if rmc then rmc:Disconnect() end
		if rec then rec:Disconnect() end
		rmc = UIS.InputChanged:Connect(function(x)
			if x.UserInputType ~= Enum.UserInputType.MouseMovement and x ~= i then return end
			if not rStartSize or not rStartPos then return end
			local d = MPos() - rStartPos
			local vp = ViewportSize()
			local nw = math.clamp(rStartSize.X.Offset + d.X, 440, math.max(440, vp.X - 20))
			local nh = math.clamp(rStartSize.Y.Offset + d.Y, 320, math.max(320, vp.Y - Inset().Y - 20))
			win.Size = UDim2.fromOffset(nw, nh)
			Set(win.Root, { Size = win.Size })
		end)
		rec = UIS.InputEnded:Connect(function(x)
			if x.UserInputType == Enum.UserInputType.MouseButton1 or x == i then
				rmc:Disconnect(); rec:Disconnect()
				rmc, rec = nil, nil
				rStartSize = nil
			end
		end)
	end)
	grip.Destroying:Connect(function()
		if rmc then rmc:Disconnect() end
		if rec then rec:Disconnect() end
	end)

	local startPos, startMouse = nil, nil
	OD2(top, function()
		startPos = win.Root.Position
		startMouse = MPos()
	end, function()
		if not startPos then return end
		local m = MPos()
		local nx = startPos.X.Offset + (m.X - startMouse.X)
		local ny = startPos.Y.Offset + (m.Y - startMouse.Y)
		if startPos.X.Scale == 0 and startPos.Y.Scale == 0 then
			local vp = ViewportSize()
			nx = math.clamp(nx, -win.Root.AbsoluteSize.X + 100, vp.X - 100)
			ny = math.clamp(ny, 0, math.max(0, vp.Y - Inset().Y - 44))
		end
		win.Position = UDim2.new(startPos.X.Scale, nx, startPos.Y.Scale, ny)
		win.Root.Position = win.Position
	end, function() startPos = nil end)

	function win:ResetPosition()
		local vp = ViewportSize()
		win.Position = UDim2.fromOffset(math.max(0, (vp.X - win.Size.X.Offset) / 2), math.max(0, (vp.Y - win.Size.Y.Offset) / 2 - Inset().Y))
		win.Root.Position = win.Position
	end

	if win.ToggleKey and typeof(win.ToggleKey) == "EnumItem" then
		Conn(UIS.InputBegan, function(i, gp)
			if gp or UIS:GetFocusedTextBox() then return end
			if i.KeyCode == win.ToggleKey and i.UserInputType == Enum.UserInputType.Keyboard then
				win:Toggle()
			end
		end)
	end

	function win:Destroy()
		if self.Destroyed then return end
		self.Destroyed = true
		local idx = Find(W.Windows, self)
		if idx then table.remove(W.Windows, idx) end
		for i, el in ipairs(self.AllElements) do pcall(function() el:Destroy() end) end
		gui:Destroy()
		if W.Window == self then W.Window = W.Windows[#W.Windows] end
	end

	table.insert(W.Windows, win)
	W.Window = win

	local floatingToggle = nil
	if UIS.TouchEnabled then
		local mg = NSG("Vanh_MobileToggle", 10005)
		floatingToggle = Cr("ImageButton", {
			Name = "FloatBtn", Size = UDim2.new(0, 44, 0, 44), Position = UDim2.new(0, 14, 0, 100),
			Theme = { BackgroundColor3 = "Glass", BackgroundTransparency = function(th) return math.min(GT(th), 0.25) end },
			ZIndex = 30, Parent = mg,
		})
		Cor(22, floatingToggle)
		Rim(floatingToggle)
		IImg("swords", 20, { AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0.5, 0, 0.5, 0),
			ZIndex = 31, Theme = { ImageColor3 = "Accent" }, Parent = floatingToggle })
		local fbStart, fbMoved = nil, false
		floatingToggle.InputBegan:Connect(function(i)
			if IsClick(i) then fbStart = MPos(); fbMoved = false end
		end)
		Conn(UIS.InputChanged, function(x)
			if fbStart and (x.UserInputType == Enum.UserInputType.MouseMovement or x.UserInputType == Enum.UserInputType.Touch) then
				local m = MPos()
				if (m - fbStart).Magnitude > 2 then
					local p = floatingToggle.Position
					floatingToggle.Position = UDim2.new(0, p.X.Offset + m.X - fbStart.X, 0, p.Y.Offset + m.Y - fbStart.Y)
					fbStart = m
					fbMoved = true
				end
			end
		end)
		Conn(UIS.InputEnded, function() fbStart = nil end)
		floatingToggle.MouseButton1Click:Connect(function()
			if not fbMoved then win:Toggle() end
			fbMoved = false
		end)
	end
	win.MobileButton = floatingToggle

	return win
end

function WM:Tab(cfg)
	cfg = cfg or {}
	local win = self
	local tab = { Title = tostring(cfg.Title or "Tab"), Icon = cfg.Icon, Elements = {},
		Window = win, Container = nil }
	local btn = Cr("TextButton", { Name = "T", Text = "", AutoButtonColor = false,
		Size = UDim2.new(1, -4, 0, 34), BackgroundTransparency = 1,
		Theme = { BackgroundColor3 = "Element", BackgroundTransparency = 1 }, Parent = self.Sidebar })
	Cor(8, btn)
	local ic = IImg(cfg.Icon or "circle", 16, { AnchorPoint = Vector2.new(0, 0.5),
		Position = UDim2.new(0, 8, 0.5, 0), Theme = { ImageColor3 = "SubText" }, Parent = btn })
	local lbl = Txt({ Name = "L", Text = tab.Title, TextSize = 13, Font = "Medium",
		Position = UDim2.new(0, 30, 0, 0), Size = UDim2.new(1, -34, 1, 0),
		TextTruncate = Enum.TextTruncate.AtEnd, Theme = { TextColor3 = "SubText" }, Parent = btn })
	local content = Cr("Frame", { Name = "C", Size = UDim2.new(1, 0, 0, 0),
		AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Visible = false, Parent = self.Scroll })
	Lst(content, 6)
	tab.Container = content
	tab._btn = btn
	tab._lbl = lbl
	tab._ic = ic

	local function selectThis()
		for _, t in ipairs(win.Tabs) do
			local active = t == tab
			t.Container.Visible = active
			Bd(t._btn, { BackgroundColor3 = active and "Accent" or "Element",
				BackgroundTransparency = active and 0.82 or 1 })
			Bd(t._lbl, { TextColor3 = active and "Accent" or "SubText" })
			Bd(t._ic, { ImageColor3 = active and "Accent" or "SubText" })
		end
		win.ActiveTab = tab
	end
	tab.Select = selectThis
	btn.MouseButton1Click:Connect(function()
		if not win.Destroyed then selectThis() end
	end)
	table.insert(win.Tabs, tab)
	if #win.Tabs == 1 then selectThis() end

	function tab:SetTitle(t)
		tab.Title = tostring(t or "")
		lbl.Text = tab.Title
	end
	function tab:Destroy()
		btn:Destroy()
		content:Destroy()
		local i = Find(win.Tabs, tab)
		if i then table.remove(win.Tabs, i) end
		if win.ActiveTab == tab then
			win.ActiveTab = nil
			if win.Tabs[1] then win.Tabs[1].Select() end
		end
	end

	local host = NH2(win, tab, content)
	for _, n in ipairs({ "Toggle", "Slider", "Dropdown", "Button", "Label", "Paragraph",
		"Divider", "Section", "Input", "Keybind", "Color", "Checkbox" }) do
		local target = n == "Checkbox" and "Toggle" or n
		tab[n] = function(_, a, b)
			local c = NA(a, b)
			if n == "Checkbox" then c.Type = "Checkbox" end
			return EL[target](host, c)
		end
	end
	return tab
end

function WM:SelectTab(idx)
	local t
	if type(idx) == "number" then t = self.Tabs[idx]
	else
		for _, tb in ipairs(self.Tabs) do if tb.Title == idx then t = tb; break end end
	end
	if t and t.Select then t.Select() end
end

local L = {
	vi = {
		enable = "Bật", success = "Thành công", settings = "Cài đặt",
		language = "Ngôn ngữ", theme = "Giao diện", font = "Phông chữ",
		transparency = "Độ trong suốt", acrylic = "Acrylic", acrylic_desc = "Hiệu ứng kính mờ",
		auto_bounty = "Tự động Bounty", combat = "Chiến đấu", farming = "Cày cuốc",
		teleport = "Dịch chuyển", player = "Người chơi", misc = "Khác",
		power = "Power", auto_power = "Tự động Power", power_skill = "Kỹ năng Power",
		power_cd = "Hồi chiêu Power (s)", sword = "Sword", auto_sword = "Tự động Kiếm",
		sword_skill = "Kỹ năng Kiếm", sword_range = "Tầm Kiếm", style = "Style",
		auto_style = "Tự động Style", style_skill = "Kỹ năng Style", style_mode = "Chế độ Style",
		auto_attack = "Tự động tấn công", auto_dodge = "Tự động né", kill_aura = "Kill Aura",
		flee_hp = "Máu bỏ chạy (%)", weapon = "Vũ khí ưu tiên",
		melee = "Cận chiến", fruit = "Power", gun = "Súng",
		auto_farm = "Tự động cày", farm_mode = "Chế độ cày",
		farm_mob = "Cày quái", farm_boss = "Cày Boss", farm_quest = "Cày nhiệm vụ", farm_chest = "Nhặt rương",
		auto_quest = "Ưu tiên nhiệm vụ", auto_chest = "Tự động nhặt rương",
		teleport_island = "Chọn đảo", teleport_boss = "Chọn Boss", teleport_chest = "Chọn rương",
		tp_go_island = "Đến đảo đã chọn", tp_go_boss = "Đến Boss đã chọn", tp_go_chest = "Đến rương đã chọn",
		refresh = "Làm mới danh sách", tp_not_found = "Không tìm thấy điểm đến trong map", tp_done = "Đã dịch chuyển",
		speed = "Tốc độ chạy", jump = "Lực nhảy", inf_jump = "Nhảy vô hạn",
		noclip = "Xuyên tường", god = "Bất tử (hồi máu)", antiafk = "Chống AFK",
		auto_rejoin = "Tự động vào lại khi mất kết nối", server_hop = "Đổi server",
		hopping = "Đang tìm server mới...", fps_boost = "Tăng FPS",
		fps_boost_desc = "Tắt bóng và hiệu ứng nặng", show_fps = "Hiện FPS / Ping", fix_lag = "Tối ưu đồ họa",
		fix_lag_desc = "Giảm hiệu ứng hạt và độ phân giải",
		graphics = "Đồ họa", reset_pos = "Đặt lại vị trí cửa sổ",
		destroy_ui = "Gỡ bỏ hoàn toàn UI", reset = "Đặt lại",
		on = "BẬT", off = "TẮT", ping = "Ping",
		custom_color = "Màu nhấn tùy chỉnh", keybind = "Phím ẩn/hiện UI",
	},
	en = {
		enable = "Enable", success = "Success", settings = "Settings",
		language = "Language", theme = "Theme", font = "Font",
		transparency = "Transparency", acrylic = "Acrylic", acrylic_desc = "Frosted glass effect",
		auto_bounty = "Auto Bounty", combat = "Combat", farming = "Farming",
		teleport = "Teleport", player = "Người chơi", misc = "Misc",
		power = "Power", auto_power = "Auto Power", power_skill = "Power Skills",
		power_cd = "Power Cooldown (s)", sword = "Sword", auto_sword = "Auto Sword",
		sword_skill = "Sword Skills", sword_range = "Sword Range", style = "Style",
		auto_style = "Auto Style", style_skill = "Style Skills", style_mode = "Style Mode",
		auto_attack = "Auto Attack", auto_dodge = "Auto Dodge", kill_aura = "Kill Aura",
		flee_hp = "Flee HP (%)", weapon = "Priority Weapon",
		melee = "Melee", fruit = "Fruit", gun = "Gun",
		auto_farm = "Auto Farm", farm_mode = "Farm Mode",
		farm_mob = "Farm Mobs", farm_boss = "Farm Bosses", farm_quest = "Quest Farm", farm_chest = "Chest Farm",
		auto_quest = "Prioritize Quests", auto_chest = "Auto Collect Chests",
		teleport_island = "Select Island", teleport_boss = "Select Boss", teleport_chest = "Select Chest",
		tp_go_island = "Teleport to Island", tp_go_boss = "Teleport to Boss", tp_go_chest = "Teleport to Chest",
		refresh = "Refresh List", tp_not_found = "Destination not found in map", tp_done = "Teleported",
		speed = "Walk Speed", jump = "Jump Power", inf_jump = "Infinite Jump",
		noclip = "NoClip", god = "God Mode (Heal)", antiafk = "Anti AFK",
		auto_rejoin = "Auto Rejoin on Disconnect", server_hop = "Server Hop",
		hopping = "Finding a new server...", fps_boost = "FPS Boost",
		fps_boost_desc = "Disable shadows and heavy effects", show_fps = "Show FPS / Ping", fix_lag = "Optimize Graphics",
		fix_lag_desc = "Reduce particles and rendering quality",
		graphics = "Graphics", reset_pos = "Reset Window Position",
		destroy_ui = "Unload UI Completely", reset = "Reset",
		on = "ON", off = "OFF", ping = "Ping",
		custom_color = "Custom Accent Color", keybind = "UI Toggle Keybind",
	},
}

W.Lang = "vi"
W._loc = L.vi
local LocItems = {}
local LocTabs = {}
local LocCallbacks = {}

local function T(k) return W._loc[k] or L.en[k] or tostring(k) end

local function regLoc(E, tk, dk, lblFn)
	table.insert(LocItems, { E = E, tk = tk, dk = dk, lblFn = lblFn })
	return E
end

function W:T(k) return T(k) end

function W:SetLang(l)
	if not L[l] then return false end
	self.Lang = l
	self._loc = L[l]
	for i = #LocItems, 1, -1 do
		local it = LocItems[i]
		local ok = pcall(function() return it.E.ElementFrame.Parent end)
		if not ok or not it.E.ElementFrame.Parent then
			table.remove(LocItems, i)
		else
			if it.tk and it.E.SetTitle then it.E:SetTitle(T(it.tk)) end
			if it.dk and it.E.SetDesc then it.E:SetDesc(T(it.dk)) end
			if it.lblFn and it.E.SetLabels then it.E:SetLabels(it.lblFn()) end
		end
	end
	for i = #LocTabs, 1, -1 do
		local lt = LocTabs[i]
		if lt.tab and lt.tab._lbl and lt.tab._lbl.Parent then
			lt.tab:SetTitle(T(lt.key))
		else
			table.remove(LocTabs, i)
		end
	end
	for _, f in ipairs(LocCallbacks) do task.spawn(SC, f, l) end
	return true
end

for k, v in pairs({
	auto_bounty = "Auto Bounty", aim = "Aim", movement = "Di chuyển", misc = "Tiện ích",
	speed_on = "Bật tốc độ chạy", jump_on = "Bật lực nhảy",
	speed_val = "Tốc độ chạy", jump_val = "Lực nhảy", fly = "Bay (Fly)", fly_speed = "Tốc độ bay",
	fly_key = "Phím tắt bật/tắt Fly",
	silent_aim = "Silent Aim", silent_part = "Bộ phận ngắm", silent_fov = "Tầm FOV Silent Aim",
	silent_pred = "Dự đoán độ trễ (s)", silent_wall = "Kiểm tra vật cản (Wall Check)",
	silent_team = "Không nhắm đồng đội", silent_onlytool = "Chỉ hoạt động khi cầm vũ khí",
	silent_remote = "Chuyển hướng Remote kỹ năng", show_fov = "Hiện vòng tròn FOV",
	target_src = "Nguồn mục tiêu", tp_name_part = "Bộ phận",
	camlock = "Camlock (khóa camera)", camlock_fov = "FOV Camlock", camlock_smooth = "Độ mượt Camlock",
	src_players = "Người chơi", src_both = "Người + Quái", src_mobs = "Quái vật",
	lag_level = "Mức độ Fix Lag", lag_light = "Nhẹ", lag_strong = "Mạnh", lag_extreme = "Cực mạnh",
	restore_gfx = "Khôi phục đồ họa gốc", time_of_day = "Giờ trong ngày", brightness = "Độ sáng",
	fps_pos = "Vị trí bảng FPS", fps_reset = "Đặt lại vị trí bảng FPS",
	unstun = "Chống choáng (Unstun)", follow_player = "Đi theo ngườ chơi", follow_dist = "Khoảng cách đi theo",
	select_player = "Chọn ngườ chơi", tp_player = "Dịch chuyển tới ngườ chơi",
	refresh_players = "Làm mới danh sách ngườ chơi", esp = "ESP ngườ chơi", esp_hp = "Hiện máu trong ESP",
	esp_color = "Màu ESP", no_target = "Chưa chọn mục tiêu",
	hop_mode = "Chế độ đổi server", hop_ping = "Ping thấp nhất", hop_players = "Ít ngườ nhất", hop_random = "Ngẫu nhiên",
	join_job = "Vào server theo Job ID", join_job_go = "Kết nối tới Job ID",
	rejoin_now = "Vào lại server hiện tại", copy_job = "Copy Job ID đã sao chép", copied = "Đã sao chép Job ID",
	ui_scale = "Tỷ lệ giao diện (%)", config = "Cấu hình (Config)", autosave_cfg = "Tự động lưu cấu hình",
	save_cfg = "Lưu cấu hình", load_cfg = "Tải cấu hình đã lưu", export_cfg = "Copy Config JSON",
	import_cfg = "Nhập Config từ JSON bên dưới", import_box = "Dán chuỗi Config JSON vào đây", cfg_json = "Nhập Config JSON",
	reset_cfg = "Đặt lại cấu hình mặc định", cfg_saved = "Đã lưu cấu hình", cfg_loaded = "Đã tải cấu hình",
	cfg_none = "Chưa tìm thấy file cấu hình đã lưu", cfg_err = "Cấu hình không hợp lệ", cfg_copied = "Đã copy Config vào bộ nhớ tạm",
	silent_hook_err = "Trình thực thi của bạn không hỗ trợ hook (getrawmetatable/hookmetamethod) nên Silent Aim bắn thẳng sẽ không hoạt động",
	silent_hook_ok = "Đã kích hoạt hook Silent Aim",
}) do L.vi[k] = v end

for k, v in pairs({
	player = "Player",
	auto_bounty = "Auto Bounty", aim = "Aim", movement = "Movement", misc = "Misc",
	speed_on = "Enable Walk Speed", jump_on = "Enable Jump Power",
	speed_val = "Walk Speed Value", jump_val = "Jump Power Value", fly = "Fly", fly_speed = "Fly Speed",
	fly_key = "Fly Toggle Keybind",
	silent_aim = "Silent Aim", silent_part = "Target Part", silent_fov = "Silent Aim FOV",
	silent_pred = "Prediction (s)", silent_wall = "Wall Check",
	silent_team = "Ignore Teammates", silent_onlytool = "Only When Tool Equipped",
	silent_remote = "Redirect Skill Remotes", show_fov = "Show FOV Circle",
	target_src = "Target Source",
	camlock = "Camera Lock (Camlock)", camlock_fov = "Camlock FOV", camlock_smooth = "Camlock Smoothness",
	src_players = "Players", src_both = "Players & Mobs", src_mobs = "Mobs",
	lag_level = "Fix Lag Level", lag_light = "Light", lag_strong = "Strong", lag_extreme = "Extreme",
	restore_gfx = "Restore Original Graphics", time_of_day = "Time of Day", brightness = "Brightness",
	fps_pos = "FPS Meter Position", fps_reset = "Reset FPS Meter Position",
	unstun = "Unstun", follow_player = "Follow Player", follow_dist = "Follow Distance",
	select_player = "Select Player", tp_player = "Teleport to Player",
	refresh_players = "Refresh Player List", esp = "Player ESP", esp_hp = "Show HP in ESP",
	esp_color = "ESP Color", no_target = "No target selected",
	hop_mode = "Server Hop Mode", hop_ping = "Lowest Ping", hop_players = "Fewest Players", hop_random = "Random",
	join_job = "Join Server by Job ID", join_job_go = "Connect to Job ID",
	rejoin_now = "Rejoin Current Server", copy_job = "Copy Job ID", copied = "Job ID copied to clipboard",
	ui_scale = "UI Scale (%)", config = "Configuration", autosave_cfg = "Auto-save Config",
	save_cfg = "Save Config", load_cfg = "Load Saved Config", export_cfg = "Copy Config JSON",
	import_cfg = "Import Config from JSON below", import_box = "Paste Config JSON here", cfg_json = "Import Config JSON",
	reset_cfg = "Reset to Default Config", cfg_saved = "Config saved", cfg_loaded = "Config loaded",
	cfg_none = "No saved config file found", cfg_err = "Invalid config data", cfg_copied = "Config copied to clipboard",
	silent_hook_err = "Your executor lacks hooking APIs (getrawmetatable/hookmetamethod), Silent Aim ray redirection unavailable",
	silent_hook_ok = "Silent Aim hook enabled",
}) do L.en[k] = v end
L.vi.src_players = "Người chơi"
L.vi.src_both = "Người + Quái"

for k, v in pairs({
	home = "Trang chủ", home_player = "NGƯỜI CHƠI", home_session = "PHIÊN CHƠI", home_env = "MÔI TRƯỜNG",
	home_display = "Tên hiển thị", home_username = "Tên người dùng", home_userid = "User ID", home_accountage = "Tuổi tài khoản",
	home_gamename = "Tên game", home_placeid = "Place ID", home_universe = "Universe ID", home_jobid = "Job ID",
	home_servertype = "Loại server", home_uptime = "Thời gian server", home_players = "Người chơi", home_ping = "Ping",
	home_fps = "FPS", home_playtime = "Thời gian chơi", home_executor = "Executor", home_clipboard = "Clipboard",
	home_fileio = "Lưu file", home_http = "HTTP", home_gui = "Nơi gắn UI",
	home_notif = "THÔNG BÁO GẦN ĐÂY", home_notif_list = "Lịch sử", home_notif_empty = "Chưa có thông báo nào.",
	music = "Nhạc", music_now = "ĐANG PHÁT", music_playlist = "DANH SÁCH PHÁT", music_id = "Audio ID",
	music_add = "Thêm vào danh sách", music_play = "Phát / Tạm dừng", music_stop = "Dừng", music_prev = "Bài trước",
	music_next = "Bài sau", music_volume = "Âm lượng", music_loop = "Lặp bài", music_mute = "Tắt tiếng",
	music_clear = "Xoá danh sách", music_empty = "Danh sách trống. Nhập Audio ID ở trên rồi bấm Thêm.",
	music_none = "Chưa có bài nào", music_hint = "Nhập Audio ID để bắt đầu",
	music_stopped = "Đã dừng", music_loading = "Đang tải...", music_playing = "Đang phát", music_paused = "Tạm dừng", music_err = "Lỗi phát",
	cursor = "Chuột", cursor_on = "Bật chuột overlay", cursor_size = "Kích thước", cursor_thickness = "Độ dày",
	cursor_transparency = "Độ trong suốt", cursor_color = "Màu chuột", cursor_outline = "Viền đen",
	cursor_always = "Luôn hiện", cursor_rainbow = "Màu cầu vồng", cursor_shiftlock = "Khoá Shift",
	cursor_offset = "Lệch camera", cursor_reset = "Đặt lại chuột",
	cursor_hint = "Chuột vẽ bằng UI overlay, không cần file PNG",
	servers_title = "DANH SÁCH SERVER", servers_scan = "Quét server", servers_sort = "Sắp xếp",
	servers_pages = "Số trang quét", servers_maxping = "Ping tối đa (0 = tất cả)", servers_none = "Chưa quét server nào. Bấm Quét server.",
	sea_island_now = "Đảo hiện tại",
}) do L.vi[k] = v end

for k, v in pairs({
	home = "Home", home_player = "PLAYER", home_session = "SESSION", home_env = "ENVIRONMENT",
	home_display = "Display name", home_username = "Username", home_userid = "User ID", home_accountage = "Account age",
	home_gamename = "Game name", home_placeid = "Place ID", home_universe = "Universe ID", home_jobid = "Job ID",
	home_servertype = "Server type", home_uptime = "Server uptime", home_players = "Players", home_ping = "Ping",
	home_fps = "FPS", home_playtime = "Time in game", home_executor = "Executor", home_clipboard = "Clipboard",
	home_fileio = "File storage", home_http = "HTTP", home_gui = "UI mounted on",
	home_notif = "RECENT NOTIFICATIONS", home_notif_list = "History", home_notif_empty = "No notification yet.",
	music = "Music", music_now = "NOW PLAYING", music_playlist = "PLAYLIST", music_id = "Audio ID",
	music_add = "Add to playlist", music_play = "Play / Pause", music_stop = "Stop", music_prev = "Previous",
	music_next = "Next", music_volume = "Volume", music_loop = "Loop track", music_mute = "Mute",
	music_clear = "Clear playlist", music_empty = "Playlist is empty. Enter an Audio ID above and press Add.",
	music_none = "No track loaded", music_hint = "Enter an Audio ID to start",
	music_stopped = "Stopped", music_loading = "Loading...", music_playing = "Playing", music_paused = "Paused", music_err = "Playback error",
	cursor = "Cursor", cursor_on = "Enable overlay cursor", cursor_size = "Size", cursor_thickness = "Thickness",
	cursor_transparency = "Transparency", cursor_color = "Cursor color", cursor_outline = "Outline",
	cursor_always = "Always show", cursor_rainbow = "Rainbow", cursor_shiftlock = "Force Shift Lock",
	cursor_offset = "Camera offset", cursor_reset = "Reset cursor",
	cursor_hint = "Cursor is drawn with UI overlay, no PNG file needed",
	servers_title = "SERVER LIST", servers_scan = "Scan servers", servers_sort = "Sort by",
	servers_pages = "Pages to scan", servers_maxping = "Max ping (0 = off)", servers_none = "No server scanned yet. Press Scan servers.",
	sea_island_now = "Current island",
}) do L.en[k] = v end

for k, v in pairs({
	sea = "Meme Sea", sea_live = "THÔNG TIN TRỰC TIẾP",
	sea_level = "Cấp", sea_exp = "EXP", sea_cash = "Tiền", sea_gems = "Gems",
	sea_race = "Race", sea_power = "Power", sea_aura = "Aura", sea_quest = "Nhiệm vụ",
	sea_hp = "HP", sea_dmg = "Sát thương", sea_unknown = "Chưa có",
	sea_hud = "Hiện HUD thông tin", sea_hud_desc = "Bảng Level / Cash / Gems / Nhiệm vụ trên màn hình",
	sea_rescan = "Làm mới dữ liệu", sea_rescan_done = "Đã quét lại dữ liệu người chơi",
	sea_islands = "ĐẢO", sea_bosses = "BOSS", sea_tp_island = "Đến đảo", sea_tp_boss = "Đến boss",
	sea_codex = "HỒ SƠ", sea_codex_list = "Danh sách tra cứu", sea_cat = "Nhóm", sea_search = "Tìm kiếm",
	sea_search_ph = "Nhập từ khoá...", sea_quests = "NHIỆM VỤ", sea_quest_list = "Chuỗi nhiệm vụ đầu tiên",
	sea_note = "Lưu ý", sea_note_desc = "Tọa độ XYZ của từng NPC/đảo chưa được nguồn nào xác nhận, nên Vanh tìm model trong map theo tên rồi mới dịch chuyển. Giá và phần thưởng nên kiểm tra lại trực tiếp trong game.",
	sea_notfound = "Không tìm thấy trong map", sea_nochar = "Chưa có nhân vật", sea_tp_done = "Đã dịch chuyển tới",
	sea_no_result = "Không có kết quả phù hợp.",
	gfx_shadows = "Tắt bóng đổ", gfx_shadows_desc = "Tắt CastShadow và GlobalShadows",
	gfx_particles = "Tắt hạt", gfx_particles_desc = "Tắt particle / trail / smoke / fire / sparkle",
	gfx_post = "Tắt post effect", gfx_post_desc = "Tắt Atmosphere và mọi hiệu ứng hậu kỳ",
	gfx_materials = "Vật liệu nhẹ", gfx_materials_desc = "Ép vật liệu về SmoothPlastic, bỏ phản xạ",
	gfx_water = "Nước đơn giản", gfx_water_desc = "Tắt sóng nước và Decoration của Terrain",
	gfx_sky = "Tắt sky", gfx_sky_desc = "Tắt Sky và Clouds trong Lighting",
	gfx_quality = "Chất lượng thấp", gfx_quality_desc = "Đưa QualityLevel về mức thấp nhất",
	gfx_textures = "Tắt texture", gfx_textures_desc = "Ẩn Decal và Texture (gây mất texture)",
	gfx_restored = "Đã khôi phục đồ họa gốc",
	font_locked = "Phông chữ", font_locked_desc = "Vanh tự dùng phông chữ đậm cỡ lớn ngay khi vào game, không cần chỉnh tay.",
}) do L.vi[k] = v end

for k, v in pairs({
	sea = "Meme Sea", sea_live = "LIVE INFO",
	sea_level = "Level", sea_exp = "EXP", sea_cash = "Cash", sea_gems = "Gems",
	sea_race = "Race", sea_power = "Power", sea_aura = "Aura", sea_quest = "Quest",
	sea_hp = "HP", sea_dmg = "Damage", sea_unknown = "N/A",
	sea_hud = "Show info HUD", sea_hud_desc = "Level / Cash / Gems / Quest overlay on screen",
	sea_rescan = "Rescan data", sea_rescan_done = "Player data rescanned",
	sea_islands = "ISLANDS", sea_bosses = "BOSSES", sea_tp_island = "Teleport to island", sea_tp_boss = "Teleport to boss",
	sea_codex = "CODEX", sea_codex_list = "Reference list", sea_cat = "Category", sea_search = "Search",
	sea_search_ph = "Type a keyword...", sea_quests = "QUESTS", sea_quest_list = "First quest chain",
	sea_note = "Note", sea_note_desc = "No verified XYZ coordinates for NPCs/islands, so Vanh searches the map by name before teleporting. Prices and rewards should be double-checked in game.",
	sea_notfound = "Not found in map", sea_nochar = "No character loaded", sea_tp_done = "Teleported to",
	sea_no_result = "No matching entry.",
	gfx_shadows = "Remove Shadows", gfx_shadows_desc = "Disable CastShadow and GlobalShadows",
	gfx_particles = "Remove Particles", gfx_particles_desc = "Disable particle / trail / smoke / fire / sparkle",
	gfx_post = "Remove Post Effects", gfx_post_desc = "Disable Atmosphere and every post effect",
	gfx_materials = "Smooth Materials", gfx_materials_desc = "Force SmoothPlastic and drop reflectance",
	gfx_water = "Simple Water", gfx_water_desc = "Disable water waves and terrain decoration",
	gfx_sky = "Remove Sky", gfx_sky_desc = "Disable Sky and Clouds",
	gfx_quality = "Low Quality Level", gfx_quality_desc = "Set QualityLevel to the lowest tier",
	gfx_textures = "Remove Textures", gfx_textures_desc = "Hide Decals and Textures",
	gfx_restored = "Original graphics restored",
	font_locked = "Font", font_locked_desc = "Vanh applies a large bold font automatically on load, nothing to configure.",
}) do L.en[k] = v end

pcall(function()
	local env = (type(getgenv) == "function" and getgenv()) or _G
	if type(env.VanhUnload) == "function" then env.VanhUnload() end
end)

W.Theme = W.Themes.Dark
W.CurrentThemeName = "Dark"

local Win = W:CreateWindow({
	Title = "Vanh",
	Author = "",
	Size = UDim2.fromOffset(760, 620),
	Theme = "Dark",
	ToggleKey = Enum.KeyCode.RightShift,
})
W._cleanups = W._cleanups or {}

pcall(function()
	local env = (type(getgenv) == "function" and getgenv()) or _G
	env.Vanh = Win
	env.VanhUnload = function() pcall(function() W:Unload() end) end
end)

local function makeLocTab(key, icon)
	local t = Win:Tab({ Title = T(key), Icon = icon })
	table.insert(LocTabs, { tab = t, key = key })
	return t
end

local Home = makeLocTab("home", "home")
local Auto = makeLocTab("auto_bounty", "sword")
local Com = makeLocTab("combat", "target")
local Aim = makeLocTab("aim", "crosshair")
local Farm = makeLocTab("farming", "package")
local Tp = makeLocTab("teleport", "compass")
local Move = makeLocTab("movement", "move")
local PlrTab = makeLocTab("player", "user")
local Misc = makeLocTab("misc", "sliders")
local Sea = makeLocTab("sea", "compass")
local MusicTab = makeLocTab("music", "music")
local CurTab = makeLocTab("cursor", "target")
local Cfg = makeLocTab("settings", "settings")

local function LT(tab, method, tk, cfg, dk, lblFn)
	cfg = cfg or {}
	local c = {}
	for k, v in pairs(cfg) do c[k] = v end
	if tk then c.Title = T(tk) end
	if dk then c.Desc = T(dk) end
	local E = tab[method](tab, c)
	return regLoc(E, tk, dk, lblFn)
end

local function weaponLabels()
	return { Melee = T("melee"), Sword = T("sword"), Power = T("fruit"), Gun = T("gun") }
end
local function farmLabels()
	return { Mob = T("farm_mob"), Boss = T("farm_boss"), Quest = T("farm_quest"), Chest = T("farm_chest") }
end
local function lagLabels()
	return { Light = T("lag_light"), Strong = T("lag_strong"), Extreme = T("lag_extreme") }
end
local function hopLabels()
	return { Ping = T("hop_ping"), Players = T("hop_players"), Random = T("hop_random") }
end
local function srcLabels()
	return { Players = T("src_players"), Both = T("src_both"), Mobs = T("src_mobs") }
end

local S = {
	AutoBounty = false, AutoPower = false, AutoSword = false, AutoStyle = false,
	AutoAttack = false, KillAura = false, AutoFarm = false, InfJump = false,
	NoClip = false, God = false, AntiAFK = true, AutoRejoin = false,
	FPSBoost = false, ShowFPS = false, FixLag = true,
	GfxShadows = true, GfxParticles = true, GfxPost = true, GfxMaterials = true,
	GfxWater = true, GfxSky = true, GfxQuality = true, GfxTextures = false,
	SeaHUD = true, SeaCat = "Tất cả", SeaSearch = "", SeaIsland = "", SeaBoss = "",
	AutoDodge = false, AutoQuest = false, AutoChest = false,
	SpeedOn = false, JumpOn = false, Fly = false, Unstun = false,
	Follow = false, ESP = false, ESPHP = true,
	SilentAim = false, SilentWall = true, SilentTeam = true, SilentOnlyTool = true, SilentRemote = false, ShowFOV = true,
	Camlock = false,
	AutoSaveCfg = false, _Loading = false,
	FleeHP = 30, SwordRange = 15, PowerCD = 0.5,
	Speed = 16, Jump = 50, FlySpeed = 100, FollowDist = 4, FollowTarget = "",
	SilentFOV = 220, SilentPred = 0.1, CamlockFOV = 220, CamlockSmooth = 0.25,
	SilentPart = "Head", SilentSrc = "Players", LagLevel = "Strong", HopMode = "Ping",
	Weapon = "Sword", PowerSkill = "All", SwordSkill = "All", StyleSkill = "All",
	StyleMode = "Combo", FarmMode = "Mob",
	ESPColor = RGB(0, 200, 120),
	ClockTime = LG.ClockTime, Brightness = LG.Brightness,
	JobIdInput = "", CfgImportInput = "",
	TpIsland = "", TpBoss = "", TpChest = "",
}

local forwardServerHop, forwardApplyGraphics, forwardRefreshTp, forwardTpIsland, forwardTpBoss, forwardTpChest
local forwardSaveCfg, forwardLoadCfg, forwardExportCfg, forwardImportCfg, forwardResetCfg, forwardJoinJob, forwardRejoinNow
local forwardTpToPlayer, forwardRefreshPlayers, installSilentHook, computeCamlockTarget

--[[ =============================================================================
      VANH :: PERFORMANCE ENGINE
      Nâng cấp từ RELAX Project - tách từng lớp tối ưu để bật/tắt độc lập:
      bóng đổ, hạt, post effect, vật liệu, texture, nước, sky, chất lượng render.
      Mọi thay đổi đều được ghi lại để khôi phục nguyên trạng.
============================================================================= ]]
local Gfx = {
	Flags = {
		shd = true, ptc = true, pst = true, mat = true,
		tex = false, wtr = true, sky = true, low = true,
	},
	Orig = {},
	Conns = {},
	Light = nil,
	Terrain = nil,
	Quality = nil,
	Busy = false,
}

local GFX_KIND = {
	part = function(o) return o:IsA("BasePart") end,
	decal = function(o) return o:IsA("Decal") or o:IsA("Texture") end,
	ptc = function(o) return o:IsA("ParticleEmitter") or o:IsA("Trail") or o:IsA("Beam")
		or o:IsA("Smoke") or o:IsA("Fire") or o:IsA("Sparkles") or o:IsA("Explosion") end,
	pst = function(o) return o:IsA("PostEffect") or o:IsA("Atmosphere") end,
	light = function(o) return o:IsA("PointLight") or o:IsA("SpotLight") or o:IsA("SurfaceLight") end,
	sky = function(o) return o:IsA("Sky") or o:IsA("Clouds") end,
}

local function gfxKind(o)
	for name, fn in pairs(GFX_KIND) do
		if fn(o) then return name end
	end
	return nil
end

local function gfxCapture(o)
	local d = Gfx.Orig[o]
	if d then return d end
	local k = gfxKind(o)
	if not k then return nil end
	d = { k = k }
	if k == "part" then
		d.castShadow = o.CastShadow
		d.material = o.Material
		d.reflectance = o.Reflectance
		if o:IsA("MeshPart") or o:IsA("UnionOperation") then d.fidelity = o.RenderFidelity end
	elseif k == "decal" then
		d.transparency = o.Transparency
	else
		d.enabled = o.Enabled
	end
	Gfx.Orig[o] = d
	return d
end

local function gfxApply(o, d)
	local f = Gfx.Flags
	if d.k == "part" then
		if f.shd then o.CastShadow = false end
		if f.mat then
			if o.Material ~= Enum.Material.Plastic and o.Material ~= Enum.Material.SmoothPlastic then
				o.Material = Enum.Material.SmoothPlastic
			end
			o.Reflectance = 0
		end
		if f.low and d.fidelity then o.RenderFidelity = Enum.RenderFidelity.Performance end
	elseif d.k == "decal" then
		if f.tex then o.Transparency = 1 end
	elseif d.k == "ptc" then
		if f.ptc then o.Enabled = false end
	elseif d.k == "pst" then
		if f.pst then o.Enabled = false end
	elseif d.k == "light" then
		if f.ptc then o.Enabled = false end
	elseif d.k == "sky" then
		if f.sky then o.Enabled = false end
	end
end

local function gfxRestore(o, d)
	if d.k == "part" then
		o.CastShadow = d.castShadow
		o.Material = d.material
		o.Reflectance = d.reflectance
		if d.fidelity then o.RenderFidelity = d.fidelity end
	elseif d.k == "decal" then
		o.Transparency = d.transparency
	else
		o.Enabled = d.enabled
	end
end

local function gfxScan(root)
	if not root then return end
	local t = os.clock()
	for _, o in ipairs(root:GetDescendants()) do
		if W.Unloaded then return end
		pcall(function()
			local d = gfxCapture(o)
			if d then gfxApply(o, d) end
		end)
		if os.clock() - t > 0.003 then
			task.wait()
			t = os.clock()
		end
	end
end

local function gfxSyncFlags()
	local s = S
	Gfx.Flags.shd = s.GfxShadows ~= false
	Gfx.Flags.ptc = s.GfxParticles ~= false
	Gfx.Flags.pst = s.GfxPost ~= false
	Gfx.Flags.mat = s.GfxMaterials ~= false
	Gfx.Flags.tex = s.GfxTextures == true
	Gfx.Flags.wtr = s.GfxWater ~= false
	Gfx.Flags.sky = s.GfxSky ~= false
	Gfx.Flags.low = s.GfxQuality ~= false
	if s.FPSBoost then
		Gfx.Flags.shd = true
		Gfx.Flags.ptc = true
		Gfx.Flags.pst = true
		Gfx.Flags.low = true
	end
end

local function gfxApplyGlobal()
	pcall(function()
		if not Gfx.Light then
			Gfx.Light = {
				GlobalShadows = LG.GlobalShadows, FogStart = LG.FogStart, FogEnd = LG.FogEnd,
				Brightness = LG.Brightness, Ambient = LG.Ambient, OutdoorAmbient = LG.OutdoorAmbient,
				EnvironmentDiffuseScale = LG.EnvironmentDiffuseScale,
				EnvironmentSpecularScale = LG.EnvironmentSpecularScale,
			}
		end
		if not Gfx.Terrain then
			local t = workspace:FindFirstChildOfClass("Terrain")
			if t then
				Gfx.Terrain = {
					WaterWaveSize = t.WaterWaveSize, WaterWaveSpeed = t.WaterWaveSpeed,
					WaterReflectance = t.WaterReflectance, WaterTransparency = t.WaterTransparency,
					Decoration = t.Decoration,
				}
			end
		end
		if not Gfx.Quality then
			Gfx.Quality = settings().Rendering.QualityLevel
		end
		if Gfx.Flags.shd then LG.GlobalShadows = false end
		if Gfx.Flags.low then
			settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
			pcall(function()
				local us = UserSettings():GetService("UserGameSettings")
				us.SavedQualityLevel = Enum.SavedQualitySetting.QualityLevel1
			end)
		end
		if Gfx.Flags.wtr then
			local t = workspace:FindFirstChildOfClass("Terrain")
			if t then
				t.WaterWaveSize = 0
				t.WaterWaveSpeed = 0
				t.WaterReflectance = 0
				t.Decoration = false
			end
		end
	end)
end

local function gfxRestoreAll()
	for _, c in ipairs(Gfx.Conns) do pcall(function() c:Disconnect() end) end
	Gfx.Conns = {}
	for o, d in pairs(Gfx.Orig) do
		if o and o.Parent then pcall(function() gfxRestore(o, d) end) end
		Gfx.Orig[o] = nil
	end
	pcall(function()
		if Gfx.Light then
			LG.GlobalShadows = Gfx.Light.GlobalShadows
			LG.FogStart = Gfx.Light.FogStart

			LG.FogEnd = Gfx.Light.FogEnd
			LG.Brightness = Gfx.Light.Brightness
			LG.Ambient = Gfx.Light.Ambient


			LG.OutdoorAmbient = Gfx.Light.OutdoorAmbient
			LG.EnvironmentDiffuseScale = Gfx.Light.EnvironmentDiffuseScale
			LG.EnvironmentSpecularScale = Gfx.Light.EnvironmentSpecularScale
			Gfx.Light = nil
		end
		if Gfx.Terrain then
			local t = workspace:FindFirstChildOfClass("Terrain")
			if t then
				t.WaterWaveSize = Gfx.Terrain.WaterWaveSize
				t.WaterWaveSpeed = Gfx.Terrain.WaterWaveSpeed
				t.WaterReflectance = Gfx.Terrain.WaterReflectance
				t.WaterTransparency = Gfx.Terrain.WaterTransparency
				t.Decoration = Gfx.Terrain.Decoration
			end
			Gfx.Terrain = nil
		end
		if Gfx.Quality then
			pcall(function() settings().Rendering.QualityLevel = Gfx.Quality end)
			Gfx.Quality = nil
		end
	end)
end

local function gfxApplyAll()
	if Gfx.Busy then return end
	Gfx.Busy = true
	task.spawn(function()
		gfxSyncFlags()
		gfxApplyGlobal()
		gfxScan(workspace)
		gfxScan(LG)
		for _, c in ipairs(Gfx.Conns) do pcall(function() c:Disconnect() end) end
		Gfx.Conns = {}
		table.insert(Gfx.Conns, workspace.DescendantAdded:Connect(function(o)
			task.defer(function()
				if W.Unloaded or not (S.FixLag or S.FPSBoost) then return end
				pcall(function()
					local d = gfxCapture(o)
					if d then gfxApply(o, d) end
				end)
			end)
		end))
		table.insert(Gfx.Conns, LG.DescendantAdded:Connect(function(o)
			task.defer(function()
				if W.Unloaded or not (S.FixLag or S.FPSBoost) then return end
				pcall(function()
					local d = gfxCapture(o)
					if d then gfxApply(o, d) end
				end)
			end)
		end))
		Gfx.Busy = false
	end)
end

forwardApplyGraphics = function(forceRestore)
	if forceRestore then
		gfxRestoreAll()
		return
	end
	if S.FixLag or S.FPSBoost then gfxApplyAll() else gfxRestoreAll() end
end

table.insert(W._cleanups, function()
	S.FixLag = false
	S.FPSBoost = false
	gfxRestoreAll()
end)

task.spawn(function()
	while not W.Unloaded do
		task.wait(5)
		if W.Unloaded then break end
		if S.FixLag or S.FPSBoost then
			gfxSyncFlags()
			local t = os.clock()
			for _, o in ipairs(workspace:GetDescendants()) do
				pcall(function()
					if o:IsA("ParticleEmitter") or o:IsA("Fire") or o:IsA("Smoke")
						or o:IsA("Trail") or o:IsA("Beam") or o:IsA("Sparkles") then
						if o.Enabled then o.Enabled = false end
					elseif o:IsA("BasePart") and Gfx.Flags.shd and o.CastShadow then
						o.CastShadow = false
					end
				end)
				if os.clock() - t > 0.01 then break end
			end
		end
	end
end)

LT(Auto, "Toggle", "enable", { Desc = T("auto_bounty"), Flag = "AutoBounty", Value = false, Callback = function(v)
	if not S._Loading then
		W:Notify({ Type = v and "Success" or "Info", Title = T("auto_bounty"), Content = v and T("on") or T("off") })
	end
end }, "auto_bounty")
LT(Auto, "Slider", "flee_hp", { Flag = "FleeHP", Value = { Min = 0, Max = 100, Default = 30 }, Step = 1 })
LT(Auto, "Dropdown", "weapon", { Flag = "Weapon", Values = { "Melee", "Sword", "Power", "Gun" },
	Labels = weaponLabels(), Value = "Sword" }, nil, weaponLabels)

local secPower = Com:Section({ Title = T("power") })
regLoc(secPower, "power", nil)
LT(Com, "Toggle", "auto_power", { Flag = "AutoPower", Value = false })
LT(Com, "Dropdown", "power_skill", { Flag = "PowerSkill", Values = { "Z", "X", "C", "V", "All" }, Value = "All" })
LT(Com, "Slider", "power_cd", { Flag = "PowerCD", Value = { Min = 0.1, Max = 5, Default = 0.5 }, Step = 0.1 })

local secSword = Com:Section({ Title = T("sword") })
regLoc(secSword, "sword", nil)
LT(Com, "Toggle", "auto_sword", { Flag = "AutoSword", Value = false })
LT(Com, "Dropdown", "sword_skill", { Flag = "SwordSkill", Values = { "Z", "X", "C", "V", "All" }, Value = "All" })
LT(Com, "Slider", "sword_range", { Flag = "SwordRange", Value = { Min = 5, Max = 50, Default = 15 }, Step = 1 })

local secStyle = Com:Section({ Title = T("style") })
regLoc(secStyle, "style", nil)
LT(Com, "Toggle", "auto_style", { Flag = "AutoStyle", Value = false })
LT(Com, "Dropdown", "style_skill", { Flag = "StyleSkill", Values = { "Z", "X", "C", "V", "All" }, Value = "All" })
LT(Com, "Dropdown", "style_mode", { Flag = "StyleMode", Values = { "Combo", "Spam", "Defensive" }, Value = "Combo" })

local secCombat = Com:Section({ Title = T("combat") })
regLoc(secCombat, "combat", nil)
LT(Com, "Toggle", "auto_attack", { Flag = "AutoAttack", Value = false })
LT(Com, "Toggle", "auto_dodge", { Flag = "AutoDodge", Value = false })
LT(Com, "Toggle", "kill_aura", { Flag = "KillAura", Value = false })

local secSA = Aim:Section({ Title = "SILENT AIM" })
LT(Aim, "Toggle", "silent_aim", { Flag = "SilentAim", Value = false, Callback = function(v)
	if v and installSilentHook then installSilentHook() end
end })
LT(Aim, "Toggle", "show_fov", { Flag = "ShowFOV", Value = true })
LT(Aim, "Slider", "silent_fov", { Flag = "SilentFOV", Value = { Min = 40, Max = 1000, Default = 220 }, Step = 5 })
LT(Aim, "Dropdown", "silent_part", { Flag = "SilentPart", Values = { "Head", "HumanoidRootPart", "Torso", "UpperTorso" }, Value = "Head" })
LT(Aim, "Dropdown", "target_src", { Flag = "SilentSrc", Values = { "Players", "Both", "Mobs" }, Labels = srcLabels(), Value = "Players" }, nil, srcLabels)
LT(Aim, "Slider", "silent_pred", { Flag = "SilentPred", Value = { Min = 0, Max = 0.5, Default = 0.1 }, Step = 0.01 })
LT(Aim, "Toggle", "silent_wall", { Flag = "SilentWall", Value = true })
LT(Aim, "Toggle", "silent_team", { Flag = "SilentTeam", Value = true })
LT(Aim, "Toggle", "silent_onlytool", { Flag = "SilentOnlyTool", Value = true })
LT(Aim, "Toggle", "silent_remote", { Flag = "SilentRemote", Value = false })

local secCL = Aim:Section({ Title = "CAMLOCK" })
regLoc(secCL, "camlock", nil)
LT(Aim, "Toggle", "camlock", { Flag = "Camlock", Value = false })
LT(Aim, "Slider", "camlock_fov", { Flag = "CamlockFOV", Value = { Min = 50, Max = 1000, Default = 220 }, Step = 10 })
LT(Aim, "Slider", "camlock_smooth", { Flag = "CamlockSmooth", Value = { Min = 0.01, Max = 1, Default = 0.25 }, Step = 0.01 })

LT(Farm, "Toggle", "auto_farm", { Flag = "AutoFarm", Value = false })
LT(Farm, "Dropdown", "farm_mode", { Flag = "FarmMode", Values = { "Mob", "Boss", "Quest", "Chest" },
	Labels = farmLabels(), Value = "Mob" }, nil, farmLabels)
LT(Farm, "Toggle", "auto_quest", { Flag = "AutoQuest", Value = false })
LT(Farm, "Toggle", "auto_chest", { Flag = "AutoChest", Value = false })

local function getRoot(m)
	if not m then return nil end
	return m:FindFirstChild("HumanoidRootPart") or m:FindFirstChild("Torso") or m.PrimaryPart
end
local function getHum(m) return m and m:FindFirstChildOfClass("Humanoid") or nil end
local function aliveModel(m)
	local h = getHum(m)
	return h ~= nil and h.Health > 0 and getRoot(m) ~= nil
end
local function getHRP() local c = LP.Character return c and c:FindFirstChild("HumanoidRootPart") or nil end
local function getCharHum() return getHum(LP.Character) end
local function modelCF(m)
	if not m then return nil end
	if m:IsA("BasePart") then return m.CFrame end
	if m.PrimaryPart then return m.PrimaryPart.CFrame end
	if m:IsA("Model") then
		local ok, cf = pcall(function() return m:GetBoundingBox() end)
		if ok then return cf end
	end
	local r = getRoot(m)
	return r and r.CFrame or nil
end

local islandMap = {}
local bossRefs = {}
local chestRefs = {}

local function refreshIslands()
	local out, seen = {}, {}
	local function add(n, cf)
		if n and cf and not seen[n] then
			seen[n] = true
			table.insert(out, n)
			islandMap[n] = cf
		end
	end
	for _, ch in ipairs(workspace:GetChildren()) do
		if ch:IsA("Model") or ch:IsA("Folder") then
			local ln = ch.Name:lower()
			if ln:find("island") or ln:find("đảo") or ln:find("isla") then
				local cf = modelCF(ch)
				if cf then add(ch.Name, cf) end
			end
		elseif ch:IsA("SpawnLocation") then
			add(ch.Name, ch.CFrame)
		end
	end
	local mapF = workspace:FindFirstChild("Map") or workspace:FindFirstChild("Islands")
	if mapF then
		for _, ch in ipairs(mapF:GetChildren()) do
			if ch:IsA("Model") then
				local cf = modelCF(ch)
				if cf then add(ch.Name, cf) end
			end
		end
	end
	if #out == 0 then
		local idx = 0
		for _, sp in ipairs(workspace:GetDescendants()) do
			if sp:IsA("SpawnLocation") then
				idx = idx + 1
				add("Spawn #" .. idx, sp.CFrame)
			end
		end
	end
	table.sort(out)
	return #out > 0 and out or { "--" }
end

local function scanBosses()
	local list = {}
	for _, m in ipairs(workspace:GetDescendants()) do
		if m:IsA("Model") and aliveModel(m) and not Plr:GetPlayerFromCharacter(m) then
			local h = getHum(m)
			local n = m.Name:lower()
			if h.MaxHealth >= 15000 or n:find("boss") then table.insert(list, m) end
		end
	end
	return list
end

local bossListCB = function()
	bossRefs = scanBosses()
	local names, seen = {}, {}
	local mapped = {}
	for _, m in ipairs(bossRefs) do
		if m.Parent then
			local nm = m.Name
			local key = nm
			local i = 2
			while seen[key] do key = nm .. " #" .. i; i = i + 1 end
			seen[key] = true
			table.insert(names, key)
			mapped[key] = m
		end
	end
	bossRefs = mapped
	return #names > 0 and names or { "--" }
end

local chestCache = { t = 0, list = {} }
local function getAllChests(force)
	local now = os.clock()
	if not force and now - chestCache.t < 3 then return chestCache.list end
	local out = {}
	for _, o in ipairs(workspace:GetDescendants()) do
		if o:IsA("BasePart") or o:IsA("Model") then
			local n = o.Name:lower()
			if n:find("chest") or n:find("rương") or n:find("treasure") then
				local pos
				if o:IsA("BasePart") then pos = o.Position
				elseif o:IsA("Model") then local cf = modelCF(o); if cf then pos = cf.Position end end
				if pos then
					table.insert(out, { obj = o, pos = pos })
					if #out >= 200 then break end
				end
			end
		end
	end
	chestCache.t = now
	chestCache.list = out
	return out
end

local chestListCB = function()
	chestRefs = {}
	local all = {}
	local hrp = getHRP()
	for _, c in ipairs(getAllChests(true)) do
		if c.pos then table.insert(all, { pos = c.pos, d = hrp and (hrp.Position - c.pos).Magnitude or 0 }) end
	end
	table.sort(all, function(a, b) return a.d < b.d end)
	local names = {}
	for i = 1, math.min(#all, 60) do
		local label = string.format("Rương #%d (%.0fm)", i, all[i].d)
		names[i] = label
		chestRefs[label] = all[i].pos
	end
	return #names > 0 and names or { "--" }
end

local iv = refreshIslands()
local ddIsland = LT(Tp, "Dropdown", "teleport_island", { Flag = "TpIsland", Values = iv, Value = iv[1], AllowNone = true })
forwardTpIsland = function()
	local cf = islandMap[S.TpIsland]
	if not cf then W:Notify({ Type = "Warning", Title = T("teleport"), Content = T("tp_not_found") }); return end
	local hrp = getHRP()
	if hrp then hrp.CFrame = cf + Vector3.new(0, 6, 0); W:Notify({ Type = "Success", Title = T("teleport"), Content = T("tp_done") }) end
end
LT(Tp, "Button", "tp_go_island", { Callback = function() forwardTpIsland() end })

local bv = bossListCB()
local ddBoss = LT(Tp, "Dropdown", "teleport_boss", { Flag = "TpBoss", Values = bv, Value = bv[1], AllowNone = true })
forwardTpBoss = function()
	local m = bossRefs[S.TpBoss]
	local cf = modelCF(m)
	if not cf then W:Notify({ Type = "Warning", Title = T("teleport"), Content = T("tp_not_found") }); return end
	local hrp = getHRP()
	if hrp then hrp.CFrame = CFrame.new(cf.Position + Vector3.new(0, 8, -6)); W:Notify({ Type = "Success", Title = T("teleport"), Content = T("tp_done") }) end
end
LT(Tp, "Button", "tp_go_boss", { Callback = function() forwardTpBoss() end })

local cv = chestListCB()
local ddChest = LT(Tp, "Dropdown", "teleport_chest", { Flag = "TpChest", Values = cv, Value = cv[1], AllowNone = true })
forwardTpChest = function()
	local pos = chestRefs[S.TpChest]
	if not pos then W:Notify({ Type = "Warning", Title = T("teleport"), Content = T("tp_not_found") }); return end
	local hrp = getHRP()
	if hrp then hrp.CFrame = CFrame.new(pos + Vector3.new(0, 3, 0)); W:Notify({ Type = "Success", Title = T("teleport"), Content = T("tp_done") }) end
end
LT(Tp, "Button", "tp_go_chest", { Callback = function() forwardTpChest() end })

forwardRefreshTp = function()
	ddIsland:SetValues(refreshIslands(), false)
	ddBoss:SetValues(bossListCB(), false)
	ddChest:SetValues(chestListCB(), false)
end
LT(Tp, "Button", "refresh", { Callback = function() forwardRefreshTp() end })

local secSrv = Tp:Section({ Title = "SERVER" })
LT(Tp, "Dropdown", "hop_mode", { Flag = "HopMode", Values = { "Ping", "Players", "Random" }, Labels = hopLabels(), Value = "Ping" }, nil, hopLabels)
LT(Tp, "Button", "server_hop", { Callback = function() forwardServerHop() end })
LT(Tp, "Input", "join_job", { Flag = "JobIdInput", Value = "", Placeholder = "Job ID", Callback = function(v) S.JobIdInput = tostring(v) end })
LT(Tp, "Button", "join_job_go", { Callback = function() forwardJoinJob(S.JobIdInput) end })
LT(Tp, "Button", "rejoin_now", { Callback = function() forwardRejoinNow() end })
LT(Tp, "Button", "copy_job", { Title = T("copy_job"), Callback = function()
	if type(setclipboard) == "function" and game.JobId ~= "" then
		pcall(function() setclipboard(game.JobId) end)
		W:Notify({ Type = "Success", Title = T("teleport"), Content = T("copied") })
	else
		W:Notify({ Type = "Warning", Title = T("teleport"), Content = game.JobId ~= "" and game.JobId or "Job ID N/A" })
	end
end })

LT(Move, "Toggle", "speed_on", { Flag = "SpeedOn", Value = false, Callback = function(v)
	local h = getCharHum()
	if h and not v then h.WalkSpeed = 16 end
end })
LT(Move, "Slider", "speed_val", { Flag = "Speed", Value = { Min = 16, Max = 400, Default = 16 }, Step = 1, Callback = function(v)
	local h = getCharHum()
	if h and S.SpeedOn then h.WalkSpeed = v end
end })
LT(Move, "Toggle", "jump_on", { Flag = "JumpOn", Value = false, Callback = function(v)
	local h = getCharHum()
	if h and not v then h.JumpPower = 50 end
end })
LT(Move, "Slider", "jump_val", { Flag = "Jump", Value = { Min = 20, Max = 500, Default = 50 }, Step = 1, Callback = function(v)
	local h = getCharHum()
	if h and S.JumpOn then h.UseJumpPower = true; h.JumpPower = v end
end })
LT(Move, "Toggle", "fly", { Flag = "Fly", Value = false })
LT(Move, "Slider", "fly_speed", { Flag = "FlySpeed", Value = { Min = 20, Max = 500, Default = 100 }, Step = 5 })
LT(Move, "Keybind", "fly_key", { Flag = "FlyKey", Value = Enum.KeyCode.Unknown })
LT(Move, "Toggle", "noclip", { Flag = "NoClip", Value = false })
LT(Move, "Toggle", "inf_jump", { Flag = "InfJump", Value = false })

local playerLabelMap = {}
local function playerNames()
	playerLabelMap = {}
	local names = {}
	for _, p in ipairs(Plr:GetPlayers()) do
		if p ~= LP then
			local label = string.format("%s (@%s)", p.DisplayName or p.Name, p.Name)
			playerLabelMap[label] = p
			table.insert(names, label)
		end
	end
	table.sort(names)
	return #names > 0 and names or { T("no_target") }
end

local ddPlayer = LT(PlrTab, "Dropdown", "select_player", {

	Flag = "FollowTarget", Values = playerNames(), Value = nil, AllowNone = true,
})
local function refreshPlayerListDD()
	local cur = ddPlayer.Value
	ddPlayer:SetValues(playerNames(), false)
	if cur and playerLabelMap[cur] then ddPlayer:Set(cur, false) end
end
forwardRefreshPlayers = refreshPlayerListDD

LT(PlrTab, "Button", "tp_player", { Callback = function() forwardTpToPlayer() end })
forwardTpToPlayer = function()
	local p = playerLabelMap[S.FollowTarget]
	local th = p and p.Character and getRoot(p.Character)
	local hrp = getHRP()
	if th and hrp then
		hrp.CFrame = th.CFrame * CFrame.new(0, 1, 4)
		W:Notify({ Type = "Success", Title = T("teleport"), Content = T("tp_done") })
	else
		W:Notify({ Type = "Warning", Title = T("teleport"), Content = T("tp_not_found") })
	end
end
LT(PlrTab, "Toggle", "follow_player", { Flag = "Follow", Value = false })
LT(PlrTab, "Slider", "follow_dist", { Flag = "FollowDist", Value = { Min = 2, Max = 20, Default = 4 }, Step = 0.5 })
LT(PlrTab, "Button", "refresh_players", { Callback = function() forwardRefreshPlayers() end })

local secPState = PlrTab:Section({ Title = "STATE" })
LT(PlrTab, "Toggle", "unstun", { Flag = "Unstun", Value = false })
LT(PlrTab, "Toggle", "god", { Flag = "God", Value = false })
LT(PlrTab, "Toggle", "antiafk", { Flag = "AntiAFK", Value = true })
LT(PlrTab, "Toggle", "auto_rejoin", { Flag = "AutoRejoin", Value = false })

local secESP = PlrTab:Section({ Title = "ESP" })
LT(PlrTab, "Toggle", "esp", { Flag = "ESP", Value = false })
LT(PlrTab, "Toggle", "esp_hp", { Flag = "ESPHP", Value = true })
LT(PlrTab, "Color", "esp_color", { Flag = "ESPColor", Value = S.ESPColor })

--[[ ===== VANH :: UI FIX LAG (bật sẵn khi vào game) ===== ]]
local GfxToggles = {}
local GFX_MASTER = { "GfxShadows", "GfxParticles", "GfxPost", "GfxMaterials", "GfxWater", "GfxSky", "GfxQuality" }

LT(Misc, "Toggle", "fix_lag", { Flag = "FixLag", Value = true, Desc = T("fix_lag_desc"), Callback = function(v)
	if S._Loading then return end
	for _, key in ipairs(GFX_MASTER) do
		local el = GfxToggles[key]
		if el then el:Set(v, true) end
	end
	if not v then
		local el = GfxToggles["GfxTextures"]
		if el then el:Set(false, true) end
	end
	forwardApplyGraphics()
end }, "fix_lag_desc")

GfxToggles.GfxShadows = LT(Misc, "Toggle", "gfx_shadows", { Flag = "GfxShadows", Value = true, Desc = T("gfx_shadows_desc"), Callback = function() forwardApplyGraphics() end })
GfxToggles.GfxParticles = LT(Misc, "Toggle", "gfx_particles", { Flag = "GfxParticles", Value = true, Desc = T("gfx_particles_desc"), Callback = function() forwardApplyGraphics() end })
GfxToggles.GfxPost = LT(Misc, "Toggle", "gfx_post", { Flag = "GfxPost", Value = true, Desc = T("gfx_post_desc"), Callback = function() forwardApplyGraphics() end })
GfxToggles.GfxMaterials = LT(Misc, "Toggle", "gfx_materials", { Flag = "GfxMaterials", Value = true, Desc = T("gfx_materials_desc"), Callback = function() forwardApplyGraphics() end })
GfxToggles.GfxWater = LT(Misc, "Toggle", "gfx_water", { Flag = "GfxWater", Value = true, Desc = T("gfx_water_desc"), Callback = function() forwardApplyGraphics() end })
GfxToggles.GfxSky = LT(Misc, "Toggle", "gfx_sky", { Flag = "GfxSky", Value = true, Desc = T("gfx_sky_desc"), Callback = function() forwardApplyGraphics() end })
GfxToggles.GfxQuality = LT(Misc, "Toggle", "gfx_quality", { Flag = "GfxQuality", Value = true, Desc = T("gfx_quality_desc"), Callback = function() forwardApplyGraphics() end })
GfxToggles.GfxTextures = LT(Misc, "Toggle", "gfx_textures", { Flag = "GfxTextures", Value = false, Desc = T("gfx_textures_desc"), Callback = function() forwardApplyGraphics() end })

LT(Misc, "Toggle", "fps_boost", { Flag = "FPSBoost", Value = false, Desc = T("fps_boost_desc"), Callback = function() forwardApplyGraphics() end }, "fps_boost_desc")
LT(Misc, "Button", "restore_gfx", { Callback = function()
	S.FixLag = false
	S.FPSBoost = false
	for _, key in ipairs(GFX_MASTER) do
		local el = GfxToggles[key]
		if el then el:Set(false, true) end
	end
	local tex = GfxToggles["GfxTextures"]
	if tex then tex:Set(false, true) end
	forwardApplyGraphics(true)
	W:Notify({ Type = "Success", Title = T("graphics"), Content = T("gfx_restored") })
end })

--[[ =============================================================================
      VANH :: MEME SEA MODULE
      - Bảng thông tin trực tiếp: Level / EXP / Cash / Gems / Race / Power / Quest
      - HUD kéo-thả trên màn hình
      - Hồ sơ: đảo, NPC, boss, quái, vật phẩm, hệ thống, nhiệm vụ
      - Tìm model trong map để dịch chuyển tới đảo / boss
      Nguồn dữ liệu: Meme Sea - Hồ Sơ Tổng Hợp (Update 4, 01/01/2027)
============================================================================= ]]
local SEA_ISLANDS = {
	{ n = "Floppa Island", lv = 1, d = "Đảo khởi đầu: Quest Board, NPC cửa hàng, 2 quầy Gacha, đổi Race, dịch vụ thuyền." },
	{ n = "Snow Island", lv = 300, d = "Giga Chad (mở Flash Step), Dancing Banana (nhiệm vụ Race V2)." },
	{ n = "Gorilla Island", lv = 600, d = "Egg Dog, Popcat, Gorilla King; Cat Food rơi từ boss." },
	{ n = "Sand Island", lv = 750, d = "Khu vực boss: Smiling Cat, Killer Fish, Bingius, Obamid." },
	{ n = "Pumpkin Island", lv = 950, d = "Gravestone cần $3.500.000 + vật phẩm Nugget Man." },
	{ n = "Moai Island", lv = 1250, d = "NPC Noob; boss Troll Face, Uncanny Cat, Quandale Dingle, Moai." },
	{ n = "Sus Island", lv = 1500, d = "Red Sus, Sus Duck; Sussy Orb dùng để triệu hồi Lord Sus." },
	{ n = "PvP Arena", lv = 2000, d = "Đấu trường PvP, NPC buff riêng, đổi màu Aura." },
	{ n = "MrBeast Island", lv = 2100, d = "Baller, Meme Man, cổng vào Raid." },
	{ n = "Halloween Island", lv = 0, d = "Floppy, Creepy Head, Scary Skull, Giant Pumpkin (Flame Orb)." },
	{ n = "Forgotten Island", lv = 0, d = "Aura Master; Lord Sus, Sigma Man, Dancing Cat, Toothless Dragon, Manly Nugget." },
	{ n = "Noob Arena", lv = 0, d = "Trận boss Evil Noob." },
	{ n = "Sus Mountain", lv = 0, d = "Trận boss Pink Absorber." },
}

local SEA_NPCS = {
	{ i = "Floppa Island", n = "Quest Board", d = "Nhận nhiệm vụ theo level." },
	{ i = "Floppa Island", n = "Maxwell", d = "Đổi phong cách chiến đấu (Combat miễn phí)." },
	{ i = "Floppa Island", n = "Doge", d = "NPC cửa hàng." },
	{ i = "Floppa Island", n = "Watermelon Man", d = "Reroll Race - 250 Gems." },
	{ i = "Floppa Island", n = "Aura Color Storage", d = "Lưu / chuyển màu Aura - 10 Gems." },
	{ i = "Floppa Island", n = "Cheems", d = "NPC cửa hàng, cần vật phẩm Cheems Cola." },
	{ i = "Floppa Island", n = "Boat Spawner", d = "Gọi / mua thuyền để qua các đảo." },
	{ i = "Floppa Island", n = "Popcat", d = "Bán Quest Scroll giá $1.000.000 (mở thêm 1 ô nhiệm vụ)." },
	{ i = "Floppa Island", n = "Nugget Man", d = "Bán Instinct giá $2.500.000." },
	{ i = "Floppa Island", n = "Floppa Gacha", d = "Quay Power bằng $25.000 (cần Lv.50)." },
	{ i = "Floppa Island", n = "Doge Gacha", d = "Quay Power bằng 25 Gems (cần Lv.50)." },
	{ i = "Floppa Island", n = "Hanger", d = "NPC cửa hàng trong hang (nguồn không thống nhất giá)." },
	{ i = "Floppa Island", n = "Cool Floppa", d = "Nhiệm vụ click Lava Floppa 1.000 lần." },
	{ i = "Snow Island", n = "Giga Chad", d = "Mở khóa Flash Step - $100.000." },
	{ i = "Snow Island", n = "Dancing Banana", d = "Nhiệm vụ Race V2 (đánh 100 Sogga -> Awakening Orb)." },
	{ i = "Gorilla Island", n = "Smiling Cat", d = "NPC cửa hàng, bán Cat Food." },
	{ i = "Pumpkin Island", n = "Gravestone", d = "Cần $3.500.000 + Nugget Man." },
	{ i = "Moai Island", n = "Noob", d = "NPC đặc biệt liên quan boss Noob." },
	{ i = "Forgotten Island", n = "Aura Master", d = "Mở khóa Aura - 1 Meme Cube + $10.000.000." },
	{ i = "MrBeast Island", n = "Baller", d = "NPC gắn với hệ thống Baller." },
	{ i = "MrBeast Island", n = "Meme Man", d = "NPC cửa hàng, đổi Money Bag." },
	{ i = "PvP Arena", n = "PvP Buff Expert", d = "Tăng buff sát thương / phòng thủ trong PvP." },
	{ i = "PvP Arena", n = "Halfed Sorcerer", d = "Đổi / mua màu Aura - 10 Gems." },
	{ i = "PvP Arena", n = "Ohio Popcat", d = "Phần thưởng Popcat theo số lần click." },
}

local SEA_BOSSES = {
	{ i = "Floppa Island", n = "Big Floppa", d = "Boss Lv.100 trong chuỗi nhiệm vụ đầu." },
	{ i = "Floppa Island", n = "Walter Dog", d = "Boss Lv.250, rơi Cheems Cola." },
	{ i = "Gorilla Island", n = "Gorilla King", d = "Boss, rơi Cat Food." },
	{ i = "Sand Island", n = "Smiling Cat", d = "Boss khu vực Sand." },
	{ i = "Sand Island", n = "Killer Fish", d = "Boss khu vực Sand." },
	{ i = "Sand Island", n = "Bingius", d = "Boss khu vực Sand." },
	{ i = "Sand Island", n = "Obamid", d = "Boss khu vực Sand." },
	{ i = "Moai Island", n = "Troll Face", d = "Boss Moai Island." },
	{ i = "Moai Island", n = "Uncanny Cat", d = "Boss Moai Island." },
	{ i = "Moai Island", n = "Quandale Dingle", d = "Boss Moai Island." },
	{ i = "Moai Island", n = "Moai", d = "Boss, rơi Noob Head." },
	{ i = "Halloween Island", n = "Scary Skull", d = "Boss, liên quan Flame Orb." },
	{ i = "Halloween Island", n = "Giant Pumpkin", d = "Boss, rơi Nugget Man (vật phẩm)." },
	{ i = "Forgotten Island", n = "Lord Sus", d = "Boss, triệu hồi bằng Sussy Orb." },
	{ i = "Forgotten Island", n = "Sigma Man", d = "Boss Forgotten Island." },
	{ i = "Forgotten Island", n = "Dancing Cat", d = "Boss Forgotten Island." },
	{ i = "Forgotten Island", n = "Toothless Dragon", d = "Boss Forgotten Island." },
	{ i = "Forgotten Island", n = "Manly Nugget", d = "Boss Forgotten Island." },
	{ i = "MrBeast Island", n = "MrBeast", d = "Boss MrBeast Island." },
	{ i = "Noob Arena", n = "Evil Noob", d = "Boss Noob Arena." },
	{ i = "Sus Mountain", n = "Pink Absorber", d = "Boss Sus Mountain." },
	{ i = "Raid", n = "Super Popcat", d = "Boss wave trong Raid." },
	{ i = "Raid", n = "Reverse Master", d = "Boss wave trong Raid." },
	{ i = "Biển", n = "Meme Beast", d = "Boss biển theo chu kỳ ~30 phút, rơi Meme Cube + Portal." },
}

local SEA_MOBS = {
	{ i = "Floppa Island", n = "Floppa", d = "Quái Lv.1 - mục tiêu nhiệm vụ đầu." },
	{ i = "Floppa Island", n = "Golden Floppa", d = "Quái Lv.50." },
	{ i = "Floppa Island", n = "Doge", d = "Quái Lv.150." },
	{ i = "Floppa Island", n = "Cheems", d = "Quái Lv.200." },
	{ i = "Snow Island", n = "Staring Fish", d = "Quái Snow Island." },
	{ i = "Snow Island", n = "Hamster", d = "Quái Snow Island." },
	{ i = "Snow Island", n = "Snow Tree", d = "Quái Snow Island." },
	{ i = "Snow Island", n = "The Rock", d = "Quái Snow Island." },
	{ i = "Snow Island", n = "Banana Cat", d = "Quái Snow Island." },
	{ i = "Snow Island", n = "Sus Face", d = "Quái Snow Island." },
	{ i = "Snow Island", n = "Sogga", d = "Quái Snow Island (100 Sogga -> Awakening Orb)." },
	{ i = "Gorilla Island", n = "Egg Dog", d = "Quái Gorilla Island." },
	{ i = "Gorilla Island", n = "Popcat", d = "Quái Gorilla Island." },
	{ i = "Moai Island", n = "Troll Face", d = "Quái Moai Island." },
	{ i = "Moai Island", n = "Uncanny Cat", d = "Quái Moai Island." },
	{ i = "Moai Island", n = "Quandale Dingle", d = "Quái Moai Island." },
	{ i = "Moai Island", n = "Moai", d = "Quái Moai Island." },
	{ i = "Sus Island", n = "Red Sus", d = "Quái Sus Island, rơi Sussy Orb." },
	{ i = "Sus Island", n = "Sus Duck", d = "Quái Sus Island, rơi Sussy Orb." },
	{ i = "Halloween Island", n = "Floppy", d = "Quái Halloween Island." },
	{ i = "Halloween Island", n = "Creepy Head", d = "Quái Halloween Island." },
	{ i = "Halloween Island", n = "Scary Skull", d = "Quái Halloween Island." },
	{ i = "Halloween Island", n = "Giant Pumpkin", d = "Quái Halloween Island." },
	{ i = "Forgotten Island", n = "Lord Sus", d = "Quái Forgotten Island." },
	{ i = "Forgotten Island", n = "Sigma Man", d = "Quái Forgotten Island." },
	{ i = "Forgotten Island", n = "Dancing Cat", d = "Quái Forgotten Island." },
	{ i = "Forgotten Island", n = "Toothless Dragon", d = "Quái Forgotten Island." },
	{ i = "Forgotten Island", n = "Manly Nugget", d = "Quái Forgotten Island." },
	{ i = "MrBeast Island", n = "Baller", d = "Quái MrBeast Island." },
	{ i = "MrBeast Island", n = "Slicer", d = "Quái MrBeast Island." },
	{ i = "MrBeast Island", n = "Rick Roller", d = "Quái MrBeast Island." },
	{ i = "MrBeast Island", n = "Gigachad", d = "Quái MrBeast Island." },
	{ i = "MrBeast Island", n = "MrBeast", d = "Quái MrBeast Island." },
	{ i = "MrBeast Island", n = "Handsome Man", d = "Quái MrBeast Island." },
}

local SEA_ITEMS = {
	{ n = "Cheems Cola", d = "Rơi từ Walter Dog, dùng tại NPC Cheems." },
	{ n = "Cat Food", d = "Rơi từ Gorilla King, dùng tại NPC Smiling Cat." },
	{ n = "Nugget Man (vật phẩm)", d = "Rơi từ Giant Pumpkin, cần cho Gravestone (khác NPC Nugget Man)." },
	{ n = "Flame Orb", d = "Liên quan boss Scary Skull và nhiệm vụ Giant Pumpkin." },
	{ n = "Noob Head", d = "Rơi từ Moai, liên quan nhiệm vụ Evil Noob." },
	{ n = "Sussy Orb", d = "Rơi từ Red Sus / Sus Duck, dùng triệu hồi Lord Sus." },
	{ n = "Awakening Orb", d = "Phần thưởng nhiệm vụ Race V2 ở Snow Island." },
	{ n = "Meme Cube", d = "Rơi từ Meme Beast, cần mua Aura tại Aura Master." },
	{ n = "Quest Scroll", d = "Popcat bán giá $1.000.000, dùng 1 lần mở thêm 1 ô nhiệm vụ." },
	{ n = "Portal", d = "Rơi từ Meme Beast." },
}

local SEA_SYSTEMS = {
	{ n = "Level & EXP", d = "Cấp tối đa ghi nhận 2400; hạ quái / hoàn thành nhiệm vụ để tăng EXP." },
	{ n = "Quest", d = "Nhận ở Quest Board hoặc NPC; Quest Scroll tăng số ô nhiệm vụ được nhận." },
	{ n = "Cash & Gems", d = "Cash cho phần lớn dịch vụ, Gems cho quay / đổi đặc biệt." },
	{ n = "Race", d = "Human, Bird, Fish, Rabbit. Watermelon Man reroll 250 Gems; Race V2 ở Snow Island." },
	{ n = "Power Gacha", d = "Floppa Gacha $25.000, Doge Gacha 25 Gems, cần Lv.50." },
	{ n = "Instinct", d = "Mua ở NPC Nugget Man (Floppa Island) giá $2.500.000." },
	{ n = "Flash Step", d = "Mua ở Giga Chad (Snow Island) giá $100.000." },
	{ n = "Aura", d = "Aura Master mở khóa (1 Meme Cube + $10.000.000); đổi màu 10 Gems." },
	{ n = "Boat", d = "Boat Spawner ở Floppa Island để di chuyển giữa các đảo." },
	{ n = "PvP", d = "PvP Arena có NPC buff riêng." },
	{ n = "Raid", d = "MrBeast Island: cần Lv.1000, tối đa 10 người, 10 wave, 3 mạng, 10 phút -> Gems + Power." },
	{ n = "Meme Beast", d = "Boss biển theo chu kỳ ~30 phút, rơi Meme Cube và Portal." },
	{ n = "Power spawn", d = "Power xuất hiện ở điểm spawn theo chu kỳ (~1h), tồn tại ~30 phút." },
	{ n = "Trading", d = "Trao đổi vật phẩm giữa người chơi, giá do cộng đồng quyết định." },
	{ n = "Leaderboard", d = "Có bảng xếp hạng người chơi, cập nhật theo chu kỳ." },
}

local SEA_QUESTS = {
	{ lv = 1, t = "Floppa", c = 5, cash = "$1.000", exp = "7.500 EXP" },
	{ lv = 50, t = "Golden Floppa", c = 4, cash = "$1.500", exp = "15.000 EXP" },
	{ lv = 100, t = "Big Floppa (Boss)", c = 1, cash = "$10.000", exp = "60.000 EXP" },
	{ lv = 150, t = "Doge", c = 5, cash = "$2.000", exp = "45.000 EXP" },
	{ lv = 200, t = "Cheems", c = 4, cash = "$2.500", exp = "60.000 EXP" },
	{ lv = 250, t = "Walter Dog (Boss)", c = 1, cash = "$12.500", exp = "150.000 EXP" },
}

--[[ ==== đọc dữ liệu người chơi trực tiếp từ game ==== ]]
local SEA_KEYS = {
	{ k = "Level", a = { "level", "lvl", "levelvalue", "playlevel", "cap" } },
	{ k = "EXP", a = { "exp", "experience", "expvalue", "xpexp" } },
	{ k = "Cash", a = { "cash", "money", "coins", "coin", "cashvalue", "currency" } },
	{ k = "Gems", a = { "gems", "gem", "gemvalue" } },
	{ k = "Race", a = { "race", "racetype", "racename", "racev2", "race2" } },
	{ k = "Power", a = { "power", "powerlevel", "powername", "powerlevelvalue" } },
	{ k = "Aura", a = { "aura", "auracolor", "auraname", "auralevel" } },
	{ k = "Quest", a = { "quest", "questprogress", "questname", "questcount", "questlevel", "kills", "killcount", "mobkills" } },
	{ k = "HP", a = { "hp", "health", "maxhealth" } },
	{ k = "DMG", a = { "damage", "melee", "weapon", "attack", "attackdamage", "weapondamage" } },
}

local SeaState = { found = {}, alias = nil, last = 0 }

local function seaNorm(s)
	return tostring(s or ""):lower():gsub("[^%w]", "")
end

local function seaAlias()
	if SeaState.alias then return SeaState.alias end
	local m = {}
	for _, e in ipairs(SEA_KEYS) do
		m[seaNorm(e.k)] = e.k
		for _, a in ipairs(e.a) do m[seaNorm(a)] = e.k end
	end
	SeaState.alias = m
	return m
end

local function seaScan(force)
	if not force and (os.clock() - SeaState.last) < 2.5 then return SeaState.found end
	SeaState.last = os.clock()
	local alias = seaAlias()
	local roots = {}
	local function push(v)
		if typeof(v) ~= "Instance" then return end
		for _, r in ipairs(roots) do if r == v then return end end
		table.insert(roots, v)
	end
	push(LP)
	for _, ch in ipairs(LP:GetChildren()) do
		if ch:IsA("Folder") then push(ch) end
	end
	local found = {}
	local function assign(key, val)
		if val == nil then return end
		if type(val) == "string" and val == "" then return end
		if found[key] == nil then found[key] = val end
	end
	for _, root in ipairs(roots) do
		local n = 0
		for _, d in ipairs(root:GetDescendants()) do
			n = n + 1
			if n > 900 then break end
			local key = alias[seaNorm(d.Name)]
			if key then
				pcall(function()
					if d:IsA("IntValue") or d:IsA("NumberValue") then
						assign(key, d.Value)
					elseif d:IsA("StringValue") then
						assign(key, d.Value)
					elseif d:IsA("ObjectValue") then
						assign(key, d.Value and d.Value.Name or nil)
					end
				end)
			end
		end
	end
	for _, e in ipairs(SEA_KEYS) do
		local av = LP:GetAttribute(e.k)
		if av ~= nil then assign(e.k, av) end
		for _, a in ipairs(e.a) do
			local av2 = LP:GetAttribute(a)
			if av2 ~= nil then assign(e.k, av2) end
		end
	end
	SeaState.found = found
	return found
end

local function seaFmt(key, v)
	if v == nil then return T("sea_unknown") end
	if key == "Cash" and type(v) == "number" then
		local s = tostring(math.floor(v))
		local grouped = s:reverse():gsub("(%d%d%d)", "%1."):reverse()
		grouped = grouped:gsub("^%.", "")
		return "$" .. grouped
	end
	if type(v) == "number" then
		if v >= 1000000000 then return string.format("%.2fB", v / 1000000000) end
		if v >= 1000000 then return string.format("%.2fM", v / 1000000) end
		if v >= 1000 then return string.format("%.1fK", v / 1000) end
		return tostring(math.floor(v))
	end
	return tostring(v)
end

--[[ ==== tìm model trong map để dịch chuyển ==== ]]
local SeaIndex = { t = 0, map = {} }

local function seaModels()
	if (os.clock() - SeaIndex.t) < 10 and next(SeaIndex.map) then return SeaIndex.map end
	local map = {}
	for _, d in ipairs(workspace:GetDescendants()) do
		if d:IsA("Model") then
			local k = seaNorm(d.Name)
			if k ~= "" and map[k] == nil then map[k] = d end
		end
	end
	SeaIndex.t = os.clock()
	SeaIndex.map = map
	return map
end

local function seaFindModel(name)
	name = tostring(name or "")
	local key = seaNorm(name)
	if key == "" then return nil end
	local map = seaModels()
	if map[key] then return map[key] end
	local best, bestScore = nil, 0
	for k, m in pairs(map) do
		if #key >= 4 and k:find(key, 1, true) then
			local score = #key / #k
			if score > bestScore then best, bestScore = m, score end
		end
	end
	return best
end

local function seaTeleport(name)
	local m = seaFindModel(name)
	local hrp = getHRP()
	if not m then
		W:Notify({ Type = "Warning", Title = T("sea"), Content = T("sea_notfound") .. " (" .. tostring(name) .. ")" })
		return false
	end
	if not hrp then
		W:Notify({ Type = "Warning", Title = T("sea"), Content = T("sea_nochar") })
		return false
	end
	local cf = modelCF(m)
	if not cf then
		W:Notify({ Type = "Warning", Title = T("sea"), Content = T("sea_notfound") .. " (" .. tostring(name) .. ")" })
		return false
	end
	hrp.CFrame = cf * CFrame.new(0, 6, 0)
	W:Notify({ Type = "Success", Title = T("sea"), Content = T("sea_tp_done") .. " " .. m.Name })
	return true
end

--[[ ==== giao diện tab Meme Sea ==== ]]
local SEA_ROWS = {
	{ k = "Level", tk = "sea_level" },
	{ k = "EXP", tk = "sea_exp" },
	{ k = "Cash", tk = "sea_cash" },
	{ k = "Gems", tk = "sea_gems" },
	{ k = "Race", tk = "sea_race" },
	{ k = "Power", tk = "sea_power" },
	{ k = "Aura", tk = "sea_aura" },
	{ k = "Quest", tk = "sea_quest" },
	{ k = "HP", tk = "sea_hp" },
	{ k = "DMG", tk = "sea_dmg" },
}

local SeaPanel = { Rows = {} }

local secSeaLive = Sea:Section({ Title = T("sea_live") })
regLoc(secSeaLive, "sea_live", nil)

local seaPanelFrame = Cr("Frame", { Name = "SeaInfo", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1, Parent = Sea.Container })
Lst(seaPanelFrame, 4)
for _, r in ipairs(SEA_ROWS) do
	local row = Cr("Frame", { Size = UDim2.new(1, 0, 0, 24), BackgroundTransparency = 1, Parent = seaPanelFrame })
	Txt({ Text = T(r.tk), TextSize = 13, Font = "Medium", Size = UDim2.new(0.42, 0, 1, 0),
		Position = UDim2.new(0, 0, 0, 0), Theme = { TextColor3 = "SubText" }, Parent = row })
	local v = Txt({ Text = T("sea_unknown"), TextSize = 13, Font = "Bold", Size = UDim2.new(0.58, -4, 1, 0),
		Position = UDim2.new(0.42, 4, 0, 0), TextXAlignment = Enum.TextXAlignment.Right,
		Theme = { TextColor3 = "Accent" }, Parent = row })
	SeaPanel.Rows[r.k] = v
end
if secSeaLive and secSeaLive.ElementFrame then
	seaPanelFrame.LayoutOrder = secSeaLive.ElementFrame.LayoutOrder + 0.5
end

LT(Sea, "Toggle", "sea_hud", { Flag = "SeaHUD", Value = true, Desc = T("sea_hud_desc"), Callback = function(v)
	S.SeaHUD = v
end }, "sea_hud_desc")
LT(Sea, "Button", "sea_rescan", { Callback = function()
	seaScan(true)
	W:Notify({ Type = "Info", Title = T("sea"), Content = T("sea_rescan_done") })
end })

local secSeaIsland = Sea:Section({ Title = T("sea_islands") })
regLoc(secSeaIsland, "sea_islands", nil)
local islandNames = {}
for _, it in ipairs(SEA_ISLANDS) do
	table.insert(islandNames, it.n .. (it.lv > 0 and (" (Lv." .. it.lv .. ")") or ""))
end
local SeaIslandEl = LT(Sea, "Dropdown", "sea_island", { Flag = "SeaIsland", Values = islandNames, Value = islandNames[1], AllowNone = true })
SeaIslandEl:OnChanged(function(v) S.SeaIsland = tostring(v) end)
LT(Sea, "Button", "sea_tp_island", { Callback = function()
	local raw = tostring(S.SeaIsland or "")
	local name = raw:gsub("%s*%(Lv%.%d+%)$", "")
	seaTeleport(name)
end })

local secSeaBoss = Sea:Section({ Title = T("sea_bosses") })
regLoc(secSeaBoss, "sea_bosses", nil)
local bossNames = {}
local bossSeen = {}
for _, it in ipairs(SEA_BOSSES) do
	if not bossSeen[it.n] then
		bossSeen[it.n] = true
		table.insert(bossNames, it.n .. " - " .. it.i)
	end
end
local SeaBossEl = LT(Sea, "Dropdown", "sea_boss", { Flag = "SeaBoss", Values = bossNames, Value = bossNames[1], AllowNone = true })
SeaBossEl:OnChanged(function(v) S.SeaBoss = tostring(v) end)
LT(Sea, "Button", "sea_tp_boss", { Callback = function()
	local raw = tostring(S.SeaBoss or "")
	local name = raw:gsub("%s*%-%s.*$", "")
	seaTeleport(name)
end })

local secSeaCodex = Sea:Section({ Title = T("sea_codex") })
regLoc(secSeaCodex, "sea_codex", nil)
local SEA_CATS = { "Tất cả", "Đảo", "NPC", "Boss", "Quái", "Vật phẩm", "Hệ thống", "Nhiệm vụ" }
LT(Sea, "Dropdown", "sea_cat", { Flag = "SeaCat", Values = SEA_CATS, Value = "Tất cả" })
local SeaSearchEl = LT(Sea, "Input", "sea_search", { Flag = "SeaSearch", Value = "", Placeholder = T("sea_search_ph") })
local SeaCodexEl = LT(Sea, "Paragraph", "sea_codex_list", { Title = T("sea_codex_list"), Content = "" })

local function seaRenderCodex()
	local cat = tostring(S.SeaCat or "Tất cả")
	local q = string.lower(tostring(S.SeaSearch or ""))
	local lines = {}
	local function add(c, txt)
		if cat ~= "Tất cả" and cat ~= c then return end
		if q ~= "" and not string.find(string.lower(txt), q, 1, true) then return end
		table.insert(lines, txt)
	end
	for _, it in ipairs(SEA_ISLANDS) do
		add("Đảo", "• [" .. (it.lv > 0 and ("Lv." .. it.lv) or "?") .. "] " .. it.n .. " - " .. it.d)
	end
	for _, it in ipairs(SEA_NPCS) do
		add("NPC", "• [" .. it.i .. "] " .. it.n .. " - " .. it.d)
	end
	for _, it in ipairs(SEA_BOSSES) do
		add("Boss", "• [" .. it.i .. "] " .. it.n .. " - " .. it.d)
	end
	for _, it in ipairs(SEA_MOBS) do
		add("Quái", "• [" .. it.i .. "] " .. it.n .. " - " .. it.d)
	end
	for _, it in ipairs(SEA_ITEMS) do
		add("Vật phẩm", "• " .. it.n .. " - " .. it.d)
	end
	for _, it in ipairs(SEA_SYSTEMS) do
		add("Hệ thống", "• " .. it.n .. " - " .. it.d)
	end
	for _, it in ipairs(SEA_QUESTS) do
		add("Nhiệm vụ", "• Lv." .. it.lv .. ": " .. it.t .. " x" .. it.c .. " -> " .. it.cash .. " / " .. it.exp)
	end
	local text
	if #lines == 0 then
		text = T("sea_no_result")
	elseif #lines > 36 then
		local cut = {}
		for i = 1, 36 do cut[i] = lines[i] end
		cut[37] = "... (+" .. (#lines - 36) .. ")"
		text = table.concat(cut, "\n")
	else
		text = table.concat(lines, "\n")
	end
	SeaCodexEl:SetDesc(text)
end

SeaSearchEl:OnChanged(function(v)
	S.SeaSearch = tostring(v)
	seaRenderCodex()
end)
local seaCatEl = Win.Flags.SeaCat
if seaCatEl and seaCatEl.OnChanged then
	seaCatEl:OnChanged(function(v)
		S.SeaCat = tostring(v)
		seaRenderCodex()
	end)
end
seaRenderCodex()

local secSeaQuest = Sea:Section({ Title = T("sea_quests") })
regLoc(secSeaQuest, "sea_quests", nil)
local questLines = {}
for _, it in ipairs(SEA_QUESTS) do
	table.insert(questLines, string.format("• Lv.%d: %s x%d -> %s / %s", it.lv, it.t, it.c, it.cash, it.exp))
end
LT(Sea, "Paragraph", "sea_quest_list", { Title = T("sea_quest_list"), Content = table.concat(questLines, "\n") })
LT(Sea, "Paragraph", "sea_note", { Title = T("sea_note"), Content = T("sea_note_desc") })

--[[ ==== HUD trên màn hình ==== ]]
local seaHudGui, seaHud = nil, nil
local seaHudRows = {}

local function ensureSeaHud()
	if seaHud and seaHud.Parent then return seaHud end
	seaHudGui = NSG("Vanh_SeaHUD", 10018)
	seaHud = Cr("Frame", { Name = "SeaHUD", Size = UDim2.fromOffset(198, 108), BackgroundTransparency = 0.28,
		BackgroundColor3 = BK, Position = UDim2.fromOffset(10, 46), BorderSizePixel = 0, ZIndex = 4, Parent = seaHudGui })
	Cor(10, seaHud)
	Cr("UIStroke", { Thickness = 1, Transparency = 0.45, Theme = { Color = "Stroke" }, Parent = seaHud })
	Txt({ Name = "T", Text = "MEME SEA", TextSize = 13, Font = "Bold", Size = UDim2.new(1, -20, 0, 20),
		Position = UDim2.fromOffset(10, 6), Theme = { TextColor3 = "Accent" }, Parent = seaHud })
	local list = Cr("Frame", { Name = "L", Size = UDim2.new(1, -20, 1, -32), Position = UDim2.fromOffset(10, 28),
		BackgroundTransparency = 1, Parent = seaHud })
	Lst(list, 2)
	for _, r in ipairs({ { "Level", "Level" }, { "Cash", "Cash" }, { "Gems", "Gems" }, { "Quest", "Quest" } }) do
		local row = Cr("Frame", { Size = UDim2.new(1, 0, 0, 18), BackgroundTransparency = 1, Parent = list })
		Txt({ Text = r[1], TextSize = 12, Font = "Medium", Size = UDim2.new(0.45, 0, 1, 0),
			Position = UDim2.new(0, 0, 0, 0), Theme = { TextColor3 = "SubText" }, Parent = row })
		local v = Txt({ Text = T("sea_unknown"), TextSize = 12, Font = "Bold", Size = UDim2.new(0.55, -4, 1, 0),
			Position = UDim2.new(0.45, 4, 0, 0), TextXAlignment = Enum.TextXAlignment.Right,
			Theme = { TextColor3 = "Text" }, Parent = row })
		seaHudRows[r[2]] = v
	end
	local sp, sm
	OD2(seaHud, function()
		sp = seaHud.Position
		sm = MPos()
	end, function()
		if not sp or not sm then return end
		local m = MPos()
		seaHud.Position = UDim2.new(0, sp.X.Offset + m.X - sm.X, 0, sp.Y.Offset + m.Y - sm.Y)
	end, function() sp = nil end)
	return seaHud
end

table.insert(W._cleanups, function()
	if seaHud then pcall(function() seaHud:Destroy() end) end
	if seaHudGui then pcall(function() seaHudGui:Destroy() end) end
end)

task.spawn(function()
	while not W.Unloaded do
		local found = seaScan(false)
		for _, r in ipairs(SEA_ROWS) do
			local lbl = SeaPanel.Rows[r.k]
			if lbl then lbl.Text = seaFmt(r.k, found[r.k]) end
		end
		if S.SeaHUD then
			local hud = ensureSeaHud()
			if hud then
				hud.Visible = true
				for k, lbl in pairs(seaHudRows) do
					lbl.Text = seaFmt(k, found[k])
				end
			end
		elseif seaHud then
			seaHud.Visible = false
		end
		task.wait(0.6)
	end
end)
--[[ ===== VANH :: HOME - thong tin phien, nguoi choi, moi truong ===== ]]
local StatsSvc = GS("Stats")
local HomeInfo = { Rows = {} }
local vanhNotifHistory = {}
local vanhHistoryLabel = nil

local function vanhInfoPanel(tab, titleKey)
	local sec = tab:Section({ Title = T(titleKey) })
	regLoc(sec, titleKey, nil)
	local frame = Cr("Frame", { Name = "Info", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
		BackgroundTransparency = 1, Parent = tab.Container })
	Lst(frame, 3)
	if sec and sec.ElementFrame then frame.LayoutOrder = sec.ElementFrame.LayoutOrder + 0.5 end
	return frame
end

local function vanhInfoRow(frame, key, label)
	local row = Cr("Frame", { Size = UDim2.new(1, 0, 0, 22), BackgroundTransparency = 1, Parent = frame })
	Txt({ Text = label, TextSize = 13, Font = "Medium", Size = UDim2.new(0.45, 0, 1, 0),
		Position = UDim2.new(0, 0, 0, 0), Theme = { TextColor3 = "SubText" }, Parent = row })
	local v = Txt({ Text = T("sea_unknown"), TextSize = 13, Font = "Bold", Size = UDim2.new(0.55, -4, 1, 0),
		Position = UDim2.new(0.45, 4, 0, 0), TextXAlignment = Enum.TextXAlignment.Right,
		Theme = { TextColor3 = "Accent" }, Parent = row })
	HomeInfo.Rows[key] = v
	return v
end

local function vanhSet(key, text)
	local lbl = HomeInfo.Rows[key]
	if lbl then lbl.Text = tostring(text) end
end

local secHomePlayer = Home:Section({ Title = T("home_player") })
regLoc(secHomePlayer, "home_player", nil)
local homePlayerFrame = Cr("Frame", { Name = "HomePlayer", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1, Parent = Home.Container })
Lst(homePlayerFrame, 3)
if secHomePlayer and secHomePlayer.ElementFrame then homePlayerFrame.LayoutOrder = secHomePlayer.ElementFrame.LayoutOrder + 0.5 end
vanhInfoRow(homePlayerFrame, "display", T("home_display"))
vanhInfoRow(homePlayerFrame, "username", T("home_username"))
vanhInfoRow(homePlayerFrame, "userid", T("home_userid"))
vanhInfoRow(homePlayerFrame, "accountage", T("home_accountage"))

local secHomeSession = Home:Section({ Title = T("home_session") })
regLoc(secHomeSession, "home_session", nil)
local homeSessionFrame = Cr("Frame", { Name = "HomeSession", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1, Parent = Home.Container })
Lst(homeSessionFrame, 3)
if secHomeSession and secHomeSession.ElementFrame then homeSessionFrame.LayoutOrder = secHomeSession.ElementFrame.LayoutOrder + 0.5 end
vanhInfoRow(homeSessionFrame, "gamename", T("home_gamename"))
vanhInfoRow(homeSessionFrame, "placeid", T("home_placeid"))
vanhInfoRow(homeSessionFrame, "universe", T("home_universe"))
vanhInfoRow(homeSessionFrame, "jobid", T("home_jobid"))
vanhInfoRow(homeSessionFrame, "servertype", T("home_servertype"))
vanhInfoRow(homeSessionFrame, "uptime", T("home_uptime"))
vanhInfoRow(homeSessionFrame, "players", T("home_players"))
vanhInfoRow(homeSessionFrame, "ping", T("home_ping"))
vanhInfoRow(homeSessionFrame, "fps", T("home_fps"))
vanhInfoRow(homeSessionFrame, "playtime", T("home_playtime"))

local secHomeEnv = Home:Section({ Title = T("home_env") })
regLoc(secHomeEnv, "home_env", nil)
local homeEnvFrame = Cr("Frame", { Name = "HomeEnv", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1, Parent = Home.Container })
Lst(homeEnvFrame, 3)
if secHomeEnv and secHomeEnv.ElementFrame then homeEnvFrame.LayoutOrder = secHomeEnv.ElementFrame.LayoutOrder + 0.5 end
vanhInfoRow(homeEnvFrame, "executor", T("home_executor"))
vanhInfoRow(homeEnvFrame, "clipboard", T("home_clipboard"))
vanhInfoRow(homeEnvFrame, "fileio", T("home_fileio"))
vanhInfoRow(homeEnvFrame, "http", T("home_http"))
vanhInfoRow(homeEnvFrame, "gui", T("home_gui"))

LT(Home, "Button", "home_copy_place", { Callback = function()
	if type(setclipboard) == "function" then
		pcall(function() setclipboard(tostring(game.PlaceId)) end)
		W:Notify({ Type = "Success", Title = "Vanh", Content = "Đã copy Place ID" })
	end
end })
LT(Home, "Button", "home_copy_job", { Callback = function()
	if type(setclipboard) == "function" and game.JobId ~= "" then
		pcall(function() setclipboard(game.JobId) end)
		W:Notify({ Type = "Success", Title = "Vanh", Content = "Đã copy Job ID" })
	else
		W:Notify({ Type = "Warning", Title = "Vanh", Content = "Không có Job ID trong phiên này" })
	end
end })
LT(Home, "Button", "home_rejoin", { Callback = function() forwardRejoinNow() end })

local secHomeNotif = Home:Section({ Title = T("home_notif") })
regLoc(secHomeNotif, "home_notif", nil)
vanhHistoryLabel = LT(Home, "Paragraph", "home_notif_list", { Title = T("home_notif_list"), Content = T("home_notif_empty") })

local vanhOrigNotify = W.Notify
W.Notify = function(self, c)
	if type(c) == "table" then
		table.insert(vanhNotifHistory, { Type = c.Type, Title = c.Title, Content = c.Content, Time = os.date("%H:%M:%S") })
		while #vanhNotifHistory > 40 do table.remove(vanhNotifHistory, 1) end
		if vanhHistoryLabel then
			local lines = {}
			for i = #vanhNotifHistory, 1, -1 do
				local e = vanhNotifHistory[i]
				table.insert(lines, e.Time .. "  [" .. tostring(e.Type) .. "] " .. tostring(e.Title or "") .. " - " .. tostring(e.Content or ""))
			end
			vanhHistoryLabel:SetDesc(#lines > 0 and table.concat(lines, "\n") or T("home_notif_empty"))
		end
	end
	return vanhOrigNotify(self, c)
end

task.spawn(function()
	local started = os.clock()
	local gameName = game.Name
	pcall(function()
		local MKS = GS("MarketplaceService")
		local info = MKS:GetProductInfo(game.PlaceId)
		if type(info) == "table" and info.Name then gameName = info.Name end
	end)
	local execName = "Roblox client"
	pcall(function()
		if type(identifyexecutor) == "function" then
			local ok, n, v = pcall(identifyexecutor)
			if ok and n then execName = tostring(n) .. (v and (" " .. tostring(v)) or "") end
		end
	end)
	while not W.Unloaded do
		local ping = 0
		pcall(function() ping = math.floor(StatsSvc.Network.ServerStatsItem["Data Ping"]:GetValue()) end)
		local fps = 0
		pcall(function() fps = math.floor(1 / math.max(RS:GetLastStep(), 0.001)) end)
		vanhSet("display", LP.DisplayName or "?")
		vanhSet("username", "@" .. LP.Name)
		vanhSet("userid", tostring(LP.UserId))
		vanhSet("accountage", tostring(LP.AccountAge) .. " ngay")
		vanhSet("gamename", gameName)
		vanhSet("placeid", tostring(game.PlaceId))
		vanhSet("universe", tostring(game.GameId))
		vanhSet("jobid", game.JobId ~= "" and game.JobId or "N/A")
		local okPid, pid = pcall(function() return game.PrivateServerId end)
		local stype = "Public server"
		if okPid and type(pid) == "string" and pid ~= "" then stype = "Private/VIP server" end
		vanhSet("servertype", stype)
		vanhSet("uptime", string.format("%02d:%02d:%02d", math.floor(workspace.DistributedGameTime / 3600) % 24,
			math.floor(workspace.DistributedGameTime / 60) % 60, math.floor(workspace.DistributedGameTime) % 60))
		vanhSet("players", tostring(#Plr:GetPlayers()) .. " / " .. tostring(Plr.MaxPlayers))
		vanhSet("ping", tostring(ping) .. " ms")
		vanhSet("fps", tostring(fps))
		local pt = os.clock() - started
		vanhSet("playtime", string.format("%02d:%02d:%02d", math.floor(pt / 3600), math.floor(pt / 60) % 60, math.floor(pt) % 60))
		vanhSet("executor", execName)
		vanhSet("clipboard", type(setclipboard) == "function" and "Co" or "Khong")
		vanhSet("fileio", (type(writefile) == "function" and type(readfile) == "function") and "Co" or "Khong")
		vanhSet("http", (type(request) == "function" or type(http_request) == "function") and "Co" or "Khong")
		vanhSet("gui", type(gethui) == "function" and "gethui" or "PlayerGui")
		task.wait(1)
	end
end)

--[[ ===== VANH :: NHAC (port tu RELAX) ===== ]]
local MKS = GS("MarketplaceService")
local ContentProvider = GS("ContentProvider")
local Music = { Playlist = {}, Index = 0, Sound = nil, State = "Stopped", Volume = 0.5, Loop = false,
	Muted = false, Title = "", Artist = "", CurrentId = "", Err = "" }

local musicTitle, musicArtist, musicState, musicMetaL, musicPosL, musicLenL = nil, nil, nil, nil, nil, nil
local musicProgressFill, musicPlaylistHost = nil, nil

local function musicRefresh()
	if musicTitle then musicTitle.Text = Music.Title ~= "" and Music.Title or T("music_none") end
	if musicArtist then musicArtist.Text = Music.Artist ~= "" and Music.Artist or "" end
	if musicState then
		local map = { Stopped = T("music_stopped"), Loading = T("music_loading"), Playing = T("music_playing"),
			Paused = T("music_paused"), Error = T("music_err") }
		musicState.Text = map[Music.State] or Music.State
	end
	if musicMetaL then
		if Music.State == "Error" then
			musicMetaL.Text = Music.Err ~= "" and Music.Err or T("music_err")
		else
			musicMetaL.Text = Music.CurrentId ~= "" and ("Audio ID " .. Music.CurrentId .. "   |   " .. (Music.Title ~= "" and Music.Title or "?")) or T("music_hint")
		end
	end
end

local function musicMetaOf(id)
	local name, artist = "Audio " .. tostring(id), ""
	pcall(function()
		local info = MKS:GetProductInfo(tonumber(id))
		if type(info) == "table" then
			if info.Name then name = info.Name end
			if info.Creator and info.Creator.Name then artist = info.Creator.Name end
		end
	end)
	return name, artist
end

local function musicApplySound()
	if Music.Sound then
		pcall(function()
			Music.Sound.Volume = Music.Muted and 0 or Music.Volume
			Music.Sound.Looped = Music.Loop
		end)
	end
end

local function musicPlayIndex(i)
	local e = Music.Playlist[i]
	if not e then return end
	Music.Index = i
	Music.CurrentId = e.Id
	Music.Title = e.Title
	Music.Artist = e.Artist
	Music.State = "Loading"
	musicRefresh()
	if Music.Sound then pcall(function() Music.Sound:Destroy() end) end
	local snd = Instance.new("Sound")
	snd.SoundId = "rbxassetid://" .. tostring(e.Id)
	snd.Volume = Music.Muted and 0 or Music.Volume
	snd.Looped = Music.Loop
	snd.Parent = GS("SoundService")
	Music.Sound = snd
	pcall(function() ContentProvider:PreloadAsync({ snd.SoundId }) end)
	local ok = pcall(function() snd:Play() end)
	Music.State = ok and "Playing" or "Error"
	if not ok then Music.Err = "Khong phat duoc audio nay" end
	musicRefresh()
	musicRebuildPlaylist()
end

local function musicStop()
	if Music.Sound then pcall(function() Music.Sound:Stop() end) end
	Music.State = "Stopped"
	musicRefresh()
end

local function musicNext()
	if #Music.Playlist == 0 then return end
	local n = (Music.Index % #Music.Playlist) + 1
	musicPlayIndex(n)
end

local function musicPrev()
	if #Music.Playlist == 0 then return end
	local p = ((Music.Index - 2) % #Music.Playlist) + 1
	musicPlayIndex(p)
end

local function musicAdd(text)
	local id = tostring(text or ""):match("%d+")
	if not id then
		W:Notify({ Type = "Warning", Title = "Vanh", Content = "Audio ID khong hop le" })
		return false
	end
	local name, artist = musicMetaOf(id)
	table.insert(Music.Playlist, { Id = id, Title = name, Artist = artist })
	musicRebuildPlaylist()
	return true
end

function musicRebuildPlaylist()
	if not musicPlaylistHost then return end
	for _, c in ipairs(musicPlaylistHost:GetChildren()) do
		if c:IsA("GuiObject") then c:Destroy() end
	end
	if #Music.Playlist == 0 then
		Txt({ Text = T("music_empty"), TextSize = 12, Font = "Regular", Size = UDim2.new(1, 0, 0, 46),
			TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Center,
			Theme = { TextColor3 = "SubText" }, Parent = musicPlaylistHost })
		return
	end
	for i, e in ipairs(Music.Playlist) do
		local cur = (i == Music.Index)
		local row = Cr("TextButton", { Size = UDim2.new(1, 0, 0, 40), BackgroundTransparency = cur and 0.35 or 1,
			BackgroundColor3 = "Element", AutoButtonColor = false, LayoutOrder = i, Parent = musicPlaylistHost })
		Cor(7, row)
		Txt({ Text = tostring(i), TextSize = 12, Font = "SemiBold", Size = UDim2.fromOffset(22, 40),
			Position = UDim2.fromOffset(8, 0), Theme = { TextColor3 = cur and "Accent" or "Muted" }, Parent = row })
		Txt({ Text = e.Title, TextSize = 13, Font = "Medium", Size = UDim2.new(1, -80, 0, 19),
			Position = UDim2.fromOffset(34, 4), TextTruncate = Enum.TextTruncate.AtEnd,
			Theme = { TextColor3 = cur and "Accent" or "Text" }, Parent = row })
		Txt({ Text = (e.Artist ~= "" and e.Artist or "?") .. "  |  ID " .. e.Id, TextSize = 11, Font = "Regular",
			Size = UDim2.new(1, -80, 0, 15), Position = UDim2.fromOffset(34, 22), TextTruncate = Enum.TextTruncate.AtEnd,
			Theme = { TextColor3 = "SubText" }, Parent = row })
		local del = Cr("TextButton", { AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -6, 0.5, 0),
			Size = UDim2.fromOffset(24, 24), BackgroundTransparency = 1, AutoButtonColor = false, Parent = row })
		Cor(6, del)
		Txt({ Text = "x", TextSize = 13, Font = "Bold", Size = UDim2.new(1, 0, 1, 0),
			TextXAlignment = Enum.TextXAlignment.Center, Theme = { TextColor3 = "Muted" }, Parent = del })
		del.MouseButton1Click:Connect(function()
			table.remove(Music.Playlist, i)
			if Music.Index == i then Music.Index = 0 elseif Music.Index > i then Music.Index = Music.Index - 1 end
			musicRebuildPlaylist()
		end)
		row.MouseButton1Click:Connect(function() musicPlayIndex(i) end)
	end
end

local secMusicNow = MusicTab:Section({ Title = T("music_now") })
regLoc(secMusicNow, "music_now", nil)
local musicCard = Cr("Frame", { Name = "MusicCard", Size = UDim2.new(1, 0, 0, 92), BackgroundTransparency = 1, Parent = MusicTab.Container })
if secMusicNow and secMusicNow.ElementFrame then musicCard.LayoutOrder = secMusicNow.ElementFrame.LayoutOrder + 0.5 end
musicTitle = Txt({ Text = T("music_none"), TextSize = 16, Font = "Bold", Size = UDim2.new(1, -20, 0, 22),
	Position = UDim2.fromOffset(10, 8), TextTruncate = Enum.TextTruncate.AtEnd, Theme = { TextColor3 = "Text" }, Parent = musicCard })
musicArtist = Txt({ Text = "", TextSize = 12, Font = "Regular", Size = UDim2.new(1, -20, 0, 16),
	Position = UDim2.fromOffset(10, 30), TextTruncate = Enum.TextTruncate.AtEnd, Theme = { TextColor3 = "SubText" }, Parent = musicCard })
musicMetaL = Txt({ Text = "", TextSize = 11, Font = "Medium", Size = UDim2.new(1, -20, 0, 16),
	Position = UDim2.fromOffset(10, 48), TextTruncate = Enum.TextTruncate.AtEnd, Theme = { TextColor3 = "SubText" }, Parent = musicCard })
local seekTrack = Cr("Frame", { AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 10, 0, 66),
	Size = UDim2.new(1, -20, 0, 4), BackgroundColor3 = "Stroke", Parent = musicCard })
Cor(2, seekTrack)
musicProgressFill = Cr("Frame", { Size = UDim2.fromScale(0, 1), BackgroundColor3 = "Accent", Parent = seekTrack })
Cor(2, musicProgressFill)
musicPosL = Txt({ Text = "0:00", TextSize = 11, Font = "Medium", Size = UDim2.fromOffset(50, 14),
	Position = UDim2.fromOffset(10, 70), Theme = { TextColor3 = "SubText" }, Parent = musicCard })
musicLenL = Txt({ Text = "0:00", TextSize = 11, Font = "Medium", AnchorPoint = Vector2.new(1, 0),
	Position = UDim2.new(1, -10, 0, 70), Size = UDim2.fromOffset(50, 14), TextXAlignment = Enum.TextXAlignment.Right,
	Theme = { TextColor3 = "SubText" }, Parent = musicCard })

local MusicIdEl = LT(MusicTab, "Input", "music_id", { Flag = "MusicID", Value = "", Placeholder = "Audio ID / link", Callback = function(v) S.MusicID = tostring(v) end })
LT(MusicTab, "Button", "music_add", { Callback = function()
	local raw = S.MusicID
	if raw == nil or raw == "" then
		local okRaw, v = pcall(function() return MusicIdEl:GetValue() end)
		if okRaw and v then raw = tostring(v) end
	end
	if musicAdd(raw) then
		S.MusicID = ""
		pcall(function() MusicIdEl:Set("", false) end)
	end
end })
LT(MusicTab, "Button", "music_play", { Callback = function()
	if Music.State == "Playing" then
		if Music.Sound then pcall(function() Music.Sound:Pause() end) end
		Music.State = "Paused"
	elseif Music.State == "Paused" then
		if Music.Sound then pcall(function() Music.Sound:Play() end) end
		Music.State = "Playing"
	else
		if Music.Index > 0 then musicPlayIndex(Music.Index) elseif #Music.Playlist > 0 then musicPlayIndex(1) end
	end
	musicRefresh()
end })
LT(MusicTab, "Button", "music_stop", { Callback = function() musicStop() end })
LT(MusicTab, "Button", "music_prev", { Callback = function() musicPrev() end })
LT(MusicTab, "Button", "music_next", { Callback = function() musicNext() end })
LT(MusicTab, "Slider", "music_volume", { Flag = "MusicVolume", Value = { Min = 0, Max = 100, Default = 50 }, Step = 1, Callback = function(v)
	Music.Volume = (tonumber(v) or 50) / 100
	S.MusicVolume = Music.Volume
	musicApplySound()
end })
LT(MusicTab, "Toggle", "music_loop", { Flag = "MusicLoop", Value = false, Callback = function(v)
	Music.Loop = v == true
	S.MusicLoop = Music.Loop
	musicApplySound()
end })
LT(MusicTab, "Toggle", "music_mute", { Flag = "MusicMute", Value = false, Callback = function(v)
	Music.Muted = v == true
	S.MusicMute = Music.Muted
	musicApplySound()
end })
LT(MusicTab, "Button", "music_clear", { Callback = function()
	Music.Playlist = {}
	Music.Index = 0
	musicStop()
	musicRebuildPlaylist()
end })

local secMusicList = MusicTab:Section({ Title = T("music_playlist") })
regLoc(secMusicList, "music_playlist", nil)
musicPlaylistHost = Cr("Frame", { Name = "MusicList", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1, Parent = MusicTab.Container })
Lst(musicPlaylistHost, 2)
if secMusicList and secMusicList.ElementFrame then musicPlaylistHost.LayoutOrder = secMusicList.ElementFrame.LayoutOrder + 0.5 end
musicRebuildPlaylist()

task.spawn(function()
	while not W.Unloaded do
		local snd = Music.Sound
		local len, pos = 0, 0
		if snd then
			pcall(function() len = snd.Length end)
			pcall(function() pos = snd.TimePosition end)
			if not snd.Playing and Music.State == "Playing" and len > 0 and pos >= len - 0.15 then
				if Music.Loop then
					pcall(function() snd.TimePosition = 0 end)
				else
					musicNext()
				end
			end
		end
		if musicProgressFill then
			musicProgressFill.Size = UDim2.fromScale(len > 0 and math.clamp(pos / len, 0, 1) or 0, 1)
		end
		if musicPosL then musicPosL.Text = string.format("%d:%02d", math.floor(pos / 60), math.floor(pos) % 60) end
		if musicLenL then musicLenL.Text = string.format("%d:%02d", math.floor(len / 60), math.floor(len) % 60) end
		task.wait(0.5)
	end
end)

table.insert(W._cleanups, function()
	if Music.Sound then pcall(function() Music.Sound:Destroy() end) end
end)

--[[ ===== VANH :: CHUOT (overlay crosshair + shift lock) ===== ]]
local Cur = { Enabled = false, Size = 10, Thickness = 2, Transparency = 0, Color = Color3.new(1, 1, 1),
	Outline = true, Always = false, Rainbow = false, ShiftLock = false, Offset = 1.75 }
local curGui, curRoot, curDot = nil, nil, nil
local curLines = {}

local function ensureCursor()
	if curRoot and curRoot.Parent then return curRoot end
	curGui = NSG("Vanh_Cursor", 10016)
	curRoot = Cr("Frame", { Name = "Cursor", Size = UDim2.fromOffset(300, 300), BackgroundTransparency = 1,
		Visible = false, ZIndex = 30, Parent = curGui })
	curDot = Cr("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(4, 4),
		Position = UDim2.fromScale(0.5, 0.5), BackgroundColor3 = WH, BorderSizePixel = 0, Parent = curRoot })
	Cor(2, curDot)
	for _, dir in ipairs({ "up", "down", "left", "right" }) do
		local l = Cr("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(10, 2),
			BackgroundColor3 = WH, BorderSizePixel = 0, Parent = curRoot })
		Cor(1, l)
		curLines[dir] = l
	end
	return curRoot
end

local function curApplyColor(c)
	local col = Cur.Color
	if Cur.Rainbow then
		col = HSVToColor3((os.clock() * 0.4) % 1, 1, 1)
	end
	local tr = Cur.Transparency
	if curDot then
		pcall(function() curDot.BackgroundColor3 = col end)
		pcall(function() curDot.BackgroundTransparency = tr end)
		local st = curDot:FindFirstChildOfClass("UIStroke")
		if Cur.Outline then
			if not st then st = Cr("UIStroke", { Thickness = 1, Parent = curDot }) end
			pcall(function() st.Color = Color3.new(0, 0, 0); st.Transparency = tr + 0.25 end)
		elseif st then pcall(function() st.Transparency = 1 end) end
	end
	for _, l in pairs(curLines) do
		pcall(function() l.BackgroundColor3 = col end)
		pcall(function() l.BackgroundTransparency = tr end)
		local st = l:FindFirstChildOfClass("UIStroke")
		if Cur.Outline then
			if not st then st = Cr("UIStroke", { Thickness = 1, Parent = l }) end
			pcall(function() st.Color = Color3.new(0, 0, 0); st.Transparency = tr + 0.25 end)
		elseif st then pcall(function() st.Transparency = 1 end) end
	end
end

local function curApplyMouse()
	if Cur.ShiftLock then
		pcall(function() UIS.MouseBehavior = Enum.MouseBehavior.LockCenter end)
	else
		pcall(function()
			UIS.MouseBehavior = Enum.MouseBehavior.Default
			UIS.CameraOffset = Vector3.new(0, 0, Cur.Offset)
		end)
	end
end

Conn(RS.RenderStepped, function()
	if W.Unloaded then return end
	if not Cur.Enabled then
		if curRoot then curRoot.Visible = false end
		return
	end
	local root = ensureCursor()
	local m = MPos()
	local s = Cur.Size
	local th = Cur.Thickness
	local gap = s * 0.5 + 2
	root.Position = UDim2.fromOffset(m.X, m.Y)
	root.Visible = Cur.Always or not UIS:GetFocusedTextBox()
	if curDot then curDot.Size = UDim2.fromOffset(th, th) end
	if curLines.up then
		curLines.up.Size = UDim2.fromOffset(s, th)
		curLines.up.Position = UDim2.new(0.5, 0, 0.5, -gap)
	end
	if curLines.down then
		curLines.down.Size = UDim2.fromOffset(s, th)
		curLines.down.Position = UDim2.new(0.5, 0, 0.5, gap)
	end
	if curLines.left then
		curLines.left.Size = UDim2.fromOffset(th, s)
		curLines.left.Position = UDim2.new(0.5, -gap, 0.5, 0)
	end
	if curLines.right then
		curLines.right.Size = UDim2.fromOffset(th, s)
		curLines.right.Position = UDim2.new(0.5, gap, 0.5, 0)
	end
	curApplyColor()
end)

LT(CurTab, "Toggle", "cursor_on", { Flag = "CursorOn", Value = false, Desc = T("cursor_hint"), Callback = function(v)
	Cur.Enabled = v == true
	S.CursorOn = Cur.Enabled
	if Cur.Enabled then ensureCursor() end
end })
LT(CurTab, "Slider", "cursor_size", { Flag = "CursorSize", Value = { Min = 4, Max = 40, Default = 10 }, Step = 1, Callback = function(v)
	Cur.Size = tonumber(v) or 10
	S.CursorSize = Cur.Size
end })
LT(CurTab, "Slider", "cursor_thickness", { Flag = "CursorThick", Value = { Min = 1, Max = 6, Default = 2 }, Step = 1, Callback = function(v)
	Cur.Thickness = tonumber(v) or 2
	S.CursorThick = Cur.Thickness
end })
LT(CurTab, "Slider", "cursor_transparency", { Flag = "CursorTrans", Value = { Min = 0, Max = 0.9, Default = 0 }, Step = 0.05, Callback = function(v)
	Cur.Transparency = tonumber(v) or 0
	S.CursorTrans = Cur.Transparency
end })
LT(CurTab, "Color", "cursor_color", { Flag = "CursorColor", Value = Cur.Color, Callback = function(c)
	Cur.Color = c
	S.CursorColor = c
end })
LT(CurTab, "Toggle", "cursor_outline", { Flag = "CursorOutline", Value = true, Callback = function(v)
	Cur.Outline = v == true
	S.CursorOutline = Cur.Outline
end })
LT(CurTab, "Toggle", "cursor_always", { Flag = "CursorAlways", Value = false, Callback = function(v)
	Cur.Always = v == true
	S.CursorAlways = Cur.Always
end })
LT(CurTab, "Toggle", "cursor_rainbow", { Flag = "CursorRainbow", Value = false, Callback = function(v)
	Cur.Rainbow = v == true
	S.CursorRainbow = Cur.Rainbow
end })
LT(CurTab, "Toggle", "cursor_shiftlock", { Flag = "CursorShift", Value = false, Callback = function(v)
	Cur.ShiftLock = v == true
	S.CursorShift = Cur.ShiftLock
	curApplyMouse()
end })
LT(CurTab, "Slider", "cursor_offset", { Flag = "CursorOffset", Value = { Min = 0, Max = 4, Default = 1.75 }, Step = 0.25, Callback = function(v)
	Cur.Offset = tonumber(v) or 1.75
	S.CursorOffset = Cur.Offset
	curApplyMouse()
end })
LT(CurTab, "Button", "cursor_reset", { Callback = function()
	Cur.Size = 10
	Cur.Thickness = 2
	Cur.Transparency = 0
	Cur.Outline = true
	Cur.Always = false
	Cur.Rainbow = false
	Cur.Offset = 1.75
	for _, k in ipairs({ "CursorSize", "CursorThick", "CursorTrans", "CursorOutline", "CursorAlways", "CursorRainbow", "CursorOffset" }) do
		local el = Win.Flags[k]
		if el then pcall(function() el:Set(S[k], true) end) end
	end
	W:Notify({ Type = "Success", Title = "Vanh", Content = "Đã đặt lại chuột" })
end })

table.insert(W._cleanups, function()
	pcall(function() UIS.MouseBehavior = Enum.MouseBehavior.Default end)
end)

--[[ ===== VANH :: DANH SACH SERVER (nang cap server hop) ===== ]]
local ServerState = { List = {}, Pages = 2, MaxPing = 0, Sort = "Ping" }
local serverListHost = nil

local function serverApiGet(url)
	local body = nil
	pcall(function()
		local req = (type(request) == "function" and request)
			or (type(http) == "table" and type(http.request) == "function" and http.request)
			or (type(http_request) == "function" and http_request)
		if req then
			local res = req({ Url = url, Method = "GET" })
			if type(res) == "table" then body = res.Body or res.body end
		end
	end)
	if not body then pcall(function() body = game:HttpGet(url) end) end
	return body
end

local function serverJoin(sv)
	if not sv or not sv.id then return end
	W:Notify({ Type = "Info", Title = "Vanh", Content = "Đang vào server..." })
	task.spawn(function()
		local ok = pcall(function() TeleportS:TeleportToPlaceInstance(game.PlaceId, sv.id, LP) end)
		if not ok then pcall(function() TeleportS:Teleport(game.PlaceId, LP) end) end
	end)
end

local function serverRenderList()
	if not serverListHost then return end
	for _, c in ipairs(serverListHost:GetChildren()) do
		if c:IsA("GuiObject") then c:Destroy() end
	end
	if #ServerState.List == 0 then
		Txt({ Text = T("servers_none"), TextSize = 12, Font = "Regular", Size = UDim2.new(1, 0, 0, 44),
			TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Center,
			Theme = { TextColor3 = "SubText" }, Parent = serverListHost })
		return
	end
	local list = {}
	for _, sv in ipairs(ServerState.List) do table.insert(list, sv) end
	local key = ServerState.Sort
	table.sort(list, function(a, b)
		if key == "Players" then return a.playing < b.playing end
		if key == "FPS" then return a.fps > b.fps end
		return a.ping < b.ping
	end)
	for i = 1, math.min(#list, 12) do
		local sv = list[i]
		local row = Cr("TextButton", { Size = UDim2.new(1, 0, 0, 32), BackgroundTransparency = 1,
			BackgroundColor3 = "Element", AutoButtonColor = false, LayoutOrder = i, Parent = serverListHost })
		Cor(7, row)
		Txt({ Text = string.format("%d ms  |  %d/%d  |  %d fps", sv.ping, sv.playing, sv.max, sv.fps),
			TextSize = 12, Font = "Medium", Size = UDim2.new(1, -16, 1, 0), Position = UDim2.fromOffset(8, 0),
			Theme = { TextColor3 = "Text" }, Parent = row })
		row.MouseButton1Click:Connect(function() serverJoin(sv) end)
	end
end

local function serverScan(silent)
	local base = "https://games.roblox.com/v1/games/" .. tostring(game.PlaceId) .. "/servers?sortOrder=Asc&limit=100"
	local cursor, list = nil, {}
	for _ = 1, math.max(1, ServerState.Pages) do
		local url = base
		if cursor then url = url .. "&cursor=" .. tostring(cursor) end
		local body = serverApiGet(url)
		if not body then break end
		local ok, data = pcall(function() return HttpS:JSONDecode(body) end)
		if not ok or type(data) ~= "table" then break end
		cursor = data.nextPageCursor
		local got = 0
		for _, sv in ipairs(data.data or {}) do
			if type(sv) == "table" and sv.id and sv.id ~= game.JobId then
				local ping = tonumber(sv.ping) or 999
				if ServerState.MaxPing <= 0 or ping <= ServerState.MaxPing then
					got = got + 1
					table.insert(list, { id = sv.id, playing = tonumber(sv.playing) or 0,
						max = tonumber(sv.maxPlayers) or 0, ping = ping, fps = tonumber(sv.fps) or 0 })
				end
			end
		end
		if got == 0 or not cursor then break end
	end
	ServerState.List = list
	serverRenderList()
	if not silent then
		W:Notify({ Type = #list > 0 and "Success" or "Warning", Title = "Vanh",
			Content = "Quét xong: " .. #list .. " server phù hợp" })
	end
end

local secServerList = Tp:Section({ Title = T("servers_title") })
regLoc(secServerList, "servers_title", nil)
LT(Tp, "Button", "servers_scan", { Callback = function() serverScan(false) end })
LT(Tp, "Dropdown", "servers_sort", { Flag = "ServerSort", Values = { "Ping", "Players", "FPS" }, Value = "Ping", Callback = function(v)
	ServerState.Sort = tostring(v)
	serverRenderList()
end })
LT(Tp, "Slider", "servers_pages", { Flag = "ServerPages", Value = { Min = 1, Max = 8, Default = 2 }, Step = 1, Callback = function(v)
	ServerState.Pages = tonumber(v) or 2
	S.ServerPages = ServerState.Pages
end })
LT(Tp, "Slider", "servers_maxping", { Flag = "ServerMaxPing", Value = { Min = 0, Max = 400, Default = 0 }, Step = 10, Callback = function(v)
	ServerState.MaxPing = tonumber(v) or 0
	S.ServerMaxPing = ServerState.MaxPing
end })
serverListHost = Cr("Frame", { Name = "ServerList", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y,
	BackgroundTransparency = 1, Parent = Tp.Container })
Lst(serverListHost, 3)
if secServerList and secServerList.ElementFrame then serverListHost.LayoutOrder = secServerList.ElementFrame.LayoutOrder + 0.5 end
serverRenderList()

--[[ ===== VANH :: NANG CAP M-EM-SE (boss theo ten + dang o dao) ===== ]]
local SEA_BOSS_NAMES = {}
for _, it in ipairs(SEA_BOSSES) do SEA_BOSS_NAMES[seaNorm(it.n)] = true end
local SEA_MOB_NAMES = {}
for _, it in ipairs(SEA_MOBS) do SEA_MOB_NAMES[seaNorm(it.n)] = true end

local function seaIsBossModel(m)
	return SEA_BOSS_NAMES[seaNorm(m.Name)] == true
end
local function seaIsMobModel(m)
	return SEA_MOB_NAMES[seaNorm(m.Name)] == true
end

scanBosses = function()
	local list = {}
	for _, m in ipairs(workspace:GetDescendants()) do
		if m:IsA("Model") and aliveModel(m) and not Plr:GetPlayerFromCharacter(m) then
			local h = getHum(m)
			local n = m.Name:lower()
			if (h and h.MaxHealth >= 15000) or n:find("boss") or seaIsBossModel(m) then
				table.insert(list, m)
			end
		end
	end
	return list
end

local function seaCurrentIsland()
	local hrp = getHRP()
	if not hrp then return nil end
	local best, bestD = nil, math.huge
	for _, it in ipairs(SEA_ISLANDS) do
		local m = seaFindModel(it.n)
		if m then
			local cf = modelCF(m)
			if cf then
				local d = (cf.Position - hrp.Position).Magnitude
				if d < bestD then best, bestD = it.n, d end
			end
		end
	end
	return best
end

local SeaIslandNow = LT(Sea, "Paragraph", "sea_island_now", { Title = T("sea_island_now"), Content = T("sea_unknown") })

task.spawn(function()
	while not W.Unloaded do
		local isl = seaCurrentIsland()
		SeaIslandNow:SetDesc(isl and (isl .. "  (" .. T("sea_island_now") .. ")") or T("sea_unknown"))
		task.wait(2)
	end
end)

LT(Misc, "Toggle", "show_fps", { Flag = "ShowFPS", Value = false })
LT(Misc, "Slider", "time_of_day", { Flag = "ClockTime", Value = { Min = 0, Max = 24, Default = S.ClockTime }, Step = 0.5, Callback = function(v)
	pcall(function() LG.ClockTime = v end)
end })
LT(Misc, "Slider", "brightness", { Flag = "Brightness", Value = { Min = 0, Max = 3, Default = S.Brightness }, Step = 0.1, Callback = function(v)
	pcall(function() LG.Brightness = v end)
end })

LT(Cfg, "Dropdown", "language", { Flag = "Lang", Values = { "vi", "en" }, Value = W.Lang,
	Callback = function(v) W:SetLang(v) end })
LT(Cfg, "Dropdown", "theme", { Flag = "Theme", Values = W.ThemeOrder, Value = W.CurrentThemeName,
	Callback = function(v) W:SetTheme(v) end })
LT(Cfg, "Paragraph", "font_locked", { Title = T("font_locked"), Content = T("font_locked_desc") })
LT(Cfg, "Slider", "transparency", { Flag = "Transparency", Value = { Min = 0, Max = 1, Default = 0.5 }, Step = 0.05,
	Callback = function(v) W:SetTransparency(v) end })
LT(Cfg, "Toggle", "acrylic", { Flag = "Acrylic", Value = false, Desc = T("acrylic_desc"), Callback = function(v) W.Acrylic = v; AT(false) end }, "acrylic_desc")
LT(Cfg, "Color", "custom_color", { Flag = "AccentColor", Value = W.Theme.Accent, Callback = function(c)
	local th = W.Theme
	th.Accent = c
	th.OnAccent = AOA(c)
	AT(false)
end })
local uiScaleObj = Cr("UIScale", { Scale = 1, Parent = Win.Root })
LT(Cfg, "Slider", "ui_scale", { Flag = "UIScale", Value = { Min = 70, Max = 130, Default = 100 }, Step = 5,
	Callback = function(v) uiScaleObj.Scale = (tonumber(v) or 100) / 100 end })
LT(Cfg, "Keybind", "keybind", { Flag = "UIKey", Value = Win.ToggleKey or Enum.KeyCode.RightShift,
	Callback = function(k) if typeof(k) == "EnumItem" and k ~= Enum.KeyCode.Unknown then Win.ToggleKey = k end end })
LT(Cfg, "Button", "reset_pos", { Callback = function() Win:ResetPosition() end })

local secCfg = Cfg:Section({ Title = T("config") })
regLoc(secCfg, "config", nil)
LT(Cfg, "Toggle", "autosave_cfg", { Flag = "AutoSaveCfg", Value = false })
LT(Cfg, "Button", "save_cfg", { Callback = function() forwardSaveCfg(false) end })
LT(Cfg, "Button", "load_cfg", { Callback = function() forwardLoadCfg(false) end })
LT(Cfg, "Button", "export_cfg", { Callback = function() forwardExportCfg() end })
LT(Cfg, "Input", "cfg_json", { Flag = "CfgImportInput", Value = "", Placeholder = T("import_box"), Width = 190,
	Callback = function(v) S.CfgImportInput = tostring(v) end })
LT(Cfg, "Button", "import_cfg", { Callback = function() forwardImportCfg() end })
LT(Cfg, "Button", "reset_cfg", { Callback = function() forwardResetCfg() end })
LT(Cfg, "Button", "destroy_ui", { Title = T("destroy_ui"), Callback = function() W:Unload() end })

for k, v in pairs(Win.Flags) do
	if S[k] ~= nil then
		local el = v
		el:OnChanged(function(val) S[k] = val end)
	end
end
S.ClockTime = Win.Flags.ClockTime and Win.Flags.ClockTime.Value or S.ClockTime
S.Brightness = Win.Flags.Brightness and Win.Flags.Brightness.Value or S.Brightness

local function copyColor3(c) return Color3.new(c.R, c.G, c.B) end

local function getSilentTargetPart(m)
	if not m then return nil end
	local p = S.SilentPart
	if p and m:FindFirstChild(p) then return m:FindFirstChild(p) end
	return m:FindFirstChild("Head") or getRoot(m)
end

local silentTargetPart = nil
local silentTargetPos = nil

local function wallVisible(fromPos, part, ignoreChar)
	local cam = workspace.CurrentCamera
	if not cam then return true end
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	params.FilterDescendantsInstances = { LP.Character, ignoreChar }
	params.IgnoreWater = true
	local ok, res = pcall(function() return workspace:Raycast(fromPos, part.Position - fromPos, params) end)
	if not ok then return true end
	if res and res.Instance and res.Instance.Parent then
		local m = res.Instance.Parent
		if m and m:FindFirstChildOfClass("Humanoid") then return true end
		return false
	end
	return true
end

local function computeSilentTarget()
	local cam = workspace.CurrentCamera
	if not cam then return nil end
	local center = Vector2.new(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2)
	local fov = S.SilentFOV or 220
	local bestPart, bestScore = nil, fov
	local list = {}
	local src = S.SilentSrc or "Players"
	if src == "Players" or src == "Both" then
		for _, p in ipairs(Plr:GetPlayers()) do
			if p ~= LP and p.Character and (not S.SilentTeam or p.Team == nil or LP.Team == nil or p.Team ~= LP.Team) then
				table.insert(list, p.Character)
			end
		end
	end
	if src == "Mobs" or src == "Both" then
		local enf = workspace:FindFirstChild("Enemies") or workspace
		for _, m in ipairs(enf:GetChildren()) do
			if m:IsA("Model") and m ~= LP.Character and not Plr:GetPlayerFromCharacter(m) then
				table.insert(list, m)
			end
		end
	end
	for _, m in ipairs(list) do
		if aliveModel(m) then
			local part = getSilentTargetPart(m)
			local rt = getRoot(m)
			if part and rt then
				local sp, onScreen = cam:WorldToViewportPoint(part.Position)
				if onScreen and sp.Z > 0 then
					local scr = Vector2.new(sp.X, sp.Y)
					local d = (scr - center).Magnitude
					if d <= bestScore then
						if (not S.SilentWall) or wallVisible(cam.CFrame.Position, part, m) then
							bestScore = d
							bestPart = part
						end
					end
				end
			end
		end
	end
	return bestPart
end

local getSilentPosImpl = function()
	local part = silentTargetPart
	if not part or not part.Parent then
		part = computeSilentTarget()
		silentTargetPart = part
	end
	if not part or not part.Parent then return nil end
	local pos = part.Position
	local rt = part.Parent and (part.Parent:FindFirstChild("HumanoidRootPart") or part)
	if rt and S.SilentPred and S.SilentPred > 0 then
		local ok, vel = pcall(function() return rt.AssemblyLinearVelocity end)
		if ok and typeof(vel) == "Vector3" then pos = pos + vel * S.SilentPred end
	end
	return pos
end

local silentInstalled = false
local function installHookImpl()
	if silentInstalled then return true end
	local ok = pcall(function()
		if type(getrawmetatable) ~= "function" or type(newcclosure) ~= "function" or type(getnamecallmethod) ~= "function" then
			error("missing hook apis")
		end
		local mt = getrawmetatable(game)
		if not mt or type(mt.__namecall) ~= "function" then error("no __namecall") end
		local orig = mt.__namecall
		local function handler(self, ...)
			if W.Unloaded or not S.SilentAim then return orig(self, ...) end
			if type(checkcaller) == "function" then
				local okc, isc = pcall(checkcaller)
				if okc and isc then return orig(self, ...) end
			end
			local m
			pcall(function() m = getnamecallmethod() end)
			local hasTool = LP.Character and LP.Character:FindFirstChildOfClass("Tool") ~= nil
			if S.SilentOnlyTool and not hasTool then return orig(self, ...) end
			local args = table.pack(...)
			if m == "FindPartOnRay" or m == "FindPartOnRayWithIgnoreList" or m == "FindPartOnRayWithWhitelist" then
				local ray = args[1]
				if typeof(ray) == "Ray" then
					local tp = getSilentPosImpl()
					if tp then
						local d = tp - ray.Origin
						if d.Magnitude > 0.1 then
							args[1] = Ray.new(ray.Origin, d.Unit * ray.Direction.Magnitude)
							return orig(self, table.unpack(args, 1, args.n))
						end
					end
				end
			elseif m == "Raycast" then
				local origin, dir = args[1], args[2]
				if typeof(origin) == "Vector3" and typeof(dir) == "Vector3" then
					local tp = getSilentPosImpl()
					if tp then
						local d = tp - origin
						if d.Magnitude > 0.5 then
							args[2] = d.Unit * dir.Magnitude
							return orig(self, table.unpack(args, 1, args.n))
						end
					end
				end
			elseif m == "FireServer" and S.SilentRemote and hasTool then
				local tp = getSilentPosImpl()
				if tp then
					local changed = false
					for i = 1, args.n do
						if typeof(args[i]) == "Vector3" and args[i].Magnitude > 20 then
							args[i] = tp
							changed = true
						end
					end
					if changed then return orig(self, table.unpack(args, 1, args.n)) end
				end
			end
			return orig(self, table.unpack(args, 1, args.n))
		end
		local wrapped = newcclosure(handler)
		if type(hookmetamethod) == "function" then
			hookmetamethod(game, "__namecall", wrapped)
		elseif type(hookfunction) == "function" then
			hookfunction(orig, wrapped)
		elseif type(setreadonly) == "function" then
			setreadonly(mt, false)
			mt.__namecall = wrapped
		else
			error("cannot hook __namecall")
		end
		silentInstalled = true
		table.insert(W._cleanups, function()
			pcall(function()
				if type(hookmetamethod) == "function" then hookmetamethod(game, "__namecall", orig) return end
				if type(hookfunction) == "function" then hookfunction(wrapped, orig) return end
				local m2 = getrawmetatable(game)
				if type(setreadonly) == "function" then setreadonly(m2, false) end
				m2.__namecall = orig
			end)
		end)
	end)
	if not ok and not silentInstalled then
		W:Notify({ Type = "Warning", Title = "Silent Aim", Content = T("silent_hook_err"), Duration = 6 })
		return false
	end
	W:Notify({ Type = "Success", Title = "Silent Aim", Content = T("silent_hook_ok"), Duration = 3 })
	return true
end
installSilentHook = installHookImpl


--[[ module do hoa cu da duoc thay bang PERFORMANCE ENGINE moi o tren ]]

if VU then
	Conn(LP.Idled, function()
		if S.AntiAFK and not W.Unloaded then
			pcall(function() VU:CaptureController(); VU:ClickButton2(Vector2.new(0, 0)) end)
		end
	end)
end

Conn(UIS.InputBegan, function(i, gp)
	if W.Unloaded or gp or UIS:GetFocusedTextBox() then return end
	local fk = Win.Flags.FlyKey and Win.Flags.FlyKey:GetValue() or nil
	if fk and fk ~= Enum.KeyCode.Unknown and i.KeyCode == fk then
		local tgl = Win.Flags.Fly
		if tgl then tgl:Set(not S.Fly) end
	end
end)

Conn(UIS.JumpRequest, function()
	if S.InfJump then
		local h = getCharHum()
		if h then pcall(function() h:ChangeState(Enum.HumanoidStateType.Jumping) end) end
	end
end)

local clipCache = {}
local function restoreNoClip()
	for part, orig in pairs(clipCache) do
		if part and part.Parent then pcall(function() part.CanCollide = orig end) end
	end
	table.clear(clipCache)
end
table.insert(W._cleanups, restoreNoClip)
table.insert(W._cleanups, function()
	local h = getCharHum()
	if h then pcall(function() h.WalkSpeed = 16; h.JumpPower = 50 end) end
end)
table.insert(W._cleanups, function()
	local h = getCharHum()
	if h then h.AutoRotate = true end
end)

local STUN_NAMES = {
	stun = true, stunned = true, isstun = true, isstunned = true, freeze = true, frozen = true, isfrozen = true,
	immobilized = true, rooted = true, ragdolled = true, stunvalue = true, stuntime = true,
	movementdisabled = true, walkdisabled = true, jumpdisabled = true,
}
local function clearStun()
	local character = LP.Character
	local humanoid = getCharHum()
	if not character or not humanoid then return end
	for attributeName, value in pairs(character:GetAttributes()) do
		if STUN_NAMES[string.lower(attributeName)] then
			pcall(function()
				if type(value) == "boolean" then character:SetAttribute(attributeName, false)
				elseif type(value) == "number" then character:SetAttribute(attributeName, 0) end
			end)
		end
	end
	for _, obj in ipairs(character:GetDescendants()) do
		if obj:IsA("BoolValue") and STUN_NAMES[string.lower(obj.Name)] then obj.Value = false
		elseif obj:IsA("NumberValue") and STUN_NAMES[string.lower(obj.Name)] then obj.Value = 0 end
	end
	pcall(function()
		if humanoid.PlatformStand then humanoid.PlatformStand = false end
		if humanoid.Sit then humanoid.Sit = false end
		local baseSpeed = S.SpeedOn and S.Speed or 16
		local baseJump = S.JumpOn and S.Jump or 50
		if humanoid.WalkSpeed < baseSpeed then humanoid.WalkSpeed = baseSpeed end
		humanoid.UseJumpPower = true
		if humanoid.JumpPower < baseJump then humanoid.JumpPower = baseJump end
	end)
	local root = getHRP()
	if root then
		pcall(function() if root.Anchored then root.Anchored = false end end)
	end
	local torso = character:FindFirstChild("Torso") or character:FindFirstChild("UpperTorso")
	if torso then
		for _, jn in ipairs({ "Neck", "Waist" }) do
			local m6 = torso:FindFirstChild(jn)
			if m6 and m6:IsA("Motor6D") and not m6.Enabled then m6.Enabled = true end
		end
	end
end

local flyRig = { att = nil, lv = nil, ao = nil }
local function destroyFlyRig()
	pcall(function() if flyRig.lv then flyRig.lv:Destroy() end end)
	pcall(function() if flyRig.ao then flyRig.ao:Destroy() end end)
	pcall(function() if flyRig.att then flyRig.att:Destroy() end end)
	flyRig.att, flyRig.lv, flyRig.ao = nil, nil, nil
	local h = getCharHum()
	if h then h.AutoRotate = true end
end
table.insert(W._cleanups, destroyFlyRig)

Conn(RS.RenderStepped, function(dt)
	if W.Unloaded then return end
	local hrp = getHRP()
	local hum = getCharHum()
	local cam = workspace.CurrentCamera
	if S.Fly and hrp and hum and hum.Health > 0 and cam then
		if not flyRig.lv or not flyRig.lv.Parent or flyRig.att.Parent ~= hrp then
			destroyFlyRig()
			hum.AutoRotate = false
			local att = Instance.new("Attachment")
			att.Name = "VanhFlyAtt"
			att.Parent = hrp
			local lv = Instance.new("LinearVelocity")
			lv.Name = "VanhFlyVel"
			lv.Attachment0 = att
			lv.RelativeTo = Enum.ActuatorRelativeTo.World
			lv.VelocityConstraintMode = Enum.VelocityConstraintMode.Vector
			lv.ForceLimitsEnabled = false
			lv.MaxForce = math.huge
			lv.VectorVelocity = Vector3.zero
			lv.Parent = hrp
			local ao = Instance.new("AlignOrientation")
			ao.Name = "VanhFlyRot"
			ao.Attachment0 = att
			ao.Mode = Enum.OrientationAlignmentMode.OneAttachment
			ao.MaxTorque = math.huge
			ao.Responsiveness = 40
			ao.Parent = hrp
			flyRig.att, flyRig.lv, flyRig.ao = att, lv, ao
		end
		local dir = Vector3.zero
		local look = cam.CFrame.LookVector
		local right = cam.CFrame.RightVector
		if UIS:IsKeyDown(Enum.KeyCode.W) then dir = dir + look end
		if UIS:IsKeyDown(Enum.KeyCode.S) then dir = dir - look end
		if UIS:IsKeyDown(Enum.KeyCode.D) then dir = dir + right end
		if UIS:IsKeyDown(Enum.KeyCode.A) then dir = dir - right end
		if UIS.TouchEnabled and hum.MoveDirection.Magnitude > 0 then dir = dir + hum.MoveDirection end
		if UIS:IsKeyDown(Enum.KeyCode.Space) then dir = dir + Vector3.yAxis end
		if UIS:IsKeyDown(Enum.KeyCode.LeftControl) or UIS:IsKeyDown(Enum.KeyCode.LeftShift) then dir = dir - Vector3.yAxis end
		local vel = dir.Magnitude > 0 and dir.Unit * (S.FlySpeed or 100) or Vector3.zero
		pcall(function()
			flyRig.lv.VectorVelocity = vel
			hum.Sit = false
			local horiz = Vector3.new(look.X, 0, look.Z)
			if horiz.Magnitude > 0.05 then flyRig.ao.CFrame = CFrame.lookAt(hrp.Position, hrp.Position + horiz.Unit) end
		end)
	elseif flyRig.lv ~= nil then
		destroyFlyRig()
	end
end)

local lastMisc = 0
local lastFollowTick = 0
Conn(RS.Heartbeat, function(dt)
	if W.Unloaded then return end
	local now = os.clock()

	pcall(function()
		local h = getCharHum()
		if not h then return end
		if S.SpeedOn then h.WalkSpeed = S.Speed end
		if S.JumpOn then h.UseJumpPower = true; h.JumpPower = S.Jump end
		if S.God and h.MaxHealth > 0 and h.Health < h.MaxHealth then h.Health = h.MaxHealth end
	end)

	if S.NoClip then
		local c = LP.Character
		if c then
			for _, p in ipairs(c:GetDescendants()) do
				if p:IsA("BasePart") then
					if clipCache[p] == nil then clipCache[p] = p.CanCollide end
					if p.CanCollide then p.CanCollide = false end
				end
			end
		end
	elseif next(clipCache) ~= nil then
		restoreNoClip()
	end

	local interval = (S.Unstun or S.Follow or S.AutoDodge) and 0.05 or 0.15
	if now - lastMisc >= interval then
		local elapsed = now - lastMisc
		lastMisc = now
		if S.Unstun then pcall(clearStun) end
		if S.Follow and now - lastFollowTick >= 0.05 then
			lastFollowTick = now
			pcall(function()

				local p = playerLabelMap[S.FollowTarget]
				local th = p and p ~= LP and p.Character and getRoot(p.Character)
				local hrp = getHRP()
				if th and hrp then
					hrp.CFrame = th.CFrame * CFrame.new(0, 0, S.FollowDist or 4)
				end
			end)
		end
		if S.AutoDodge then
			pcall(function()
				local tgt = getPlayerTarget(20)
				local th = tgt and getRoot(tgt)
				local hrp = getHRP()
				if th and hrp and now - (S._lastDodge or 0) > 1.4 then
					S._lastDodge = now
					local dir = hrp.Position - th.Position
					local side = Vector3.new(-dir.Z, 0, dir.X)
					if side.Magnitude < 0.1 then side = Vector3.new(1, 0, 0) end
					hrp.CFrame = hrp.CFrame + side.Unit * 14
				end
			end)
		end
	end
end)

Conn(LP.CharacterAdded, function(char)
	restoreNoClip()
	destroyFlyRig()
	task.wait(0.6)
	if W.Unloaded or LP.Character ~= char then return end
	local h = getCharHum()
	if h then
		if S.SpeedOn then h.WalkSpeed = S.Speed end
		if S.JumpOn then h.UseJumpPower = true; h.JumpPower = S.Jump end
	end
end)

local ESPMap = {}
local function cleanESPOne(p)
	local d = ESPMap[p]
	if d then
		pcall(function() if d.hl then d.hl:Destroy() end end)
		pcall(function() if d.bb then d.bb:Destroy() end end)
		ESPMap[p] = nil
	end
end
local function cleanESPAll()
	for p in pairs(ESPMap) do cleanESPOne(p) end
end
table.insert(W._cleanups, cleanESPAll)

local function buildESP(p)
	cleanESPOne(p)
	local c = p.Character
	local head = c and c:FindFirstChild("Head")
	if not c or not head then return end
	local hl = Instance.new("Highlight")
	hl.Name = "VanhESP"
	hl.FillColor = S.ESPColor or W.Theme.Accent
	hl.OutlineColor = S.ESPColor or W.Theme.Accent
	hl.FillTransparency = 0.65
	hl.OutlineTransparency = 0.1
	hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	hl.Adornee = c
	hl.Parent = c

	local bb = Instance.new("BillboardGui")
	bb.Name = "VanhESPBB"
	bb.Adornee = head
	bb.Size = UDim2.fromOffset(180, 42)
	bb.StudsOffset = Vector3.new(0, 3, 0)
	bb.AlwaysOnTop = true
	local l1 = Instance.new("TextLabel")
	l1.Size = UDim2.new(1, 0, 0, 20)
	l1.BackgroundTransparency = 1
	l1.TextColor3 = Color3.new(1, 1, 1)
	l1.TextStrokeTransparency = 0.3
	l1.Font = Enum.Font.GothamBold
	l1.TextSize = 12
	l1.Text = p.DisplayName or p.Name
	l1.Parent = bb
	local l2 = Instance.new("TextLabel")
	l2.Size = UDim2.new(1, 0, 0, 18)
	l2.Position = UDim2.fromOffset(0, 20)
	l2.BackgroundTransparency = 1
	l2.TextColor3 = S.ESPColor or W.Theme.Accent
	l2.TextStrokeTransparency = 0.3
	l2.Font = Enum.Font.Gotham
	l2.TextSize = 11
	l2.Parent = bb
	bb.Parent = head

	ESPMap[p] = { hl = hl, bb = bb, l2 = l2, char = c }
end

task.spawn(function()
	local acc = 0
	while not W.Unloaded do
		task.wait(0.2)
		if W.Unloaded then break end
		if not S.ESP then
			if next(ESPMap) ~= nil then cleanESPAll() end
		else
			pcall(function()
				local myPos = (getHRP() and getHRP().Position) or Vector3.zero
				local seen = {}
				for _, p in ipairs(Plr:GetPlayers()) do
					if p ~= LP and p.Character then
						seen[p] = true
						local d = ESPMap[p]
						if not d or d.char ~= p.Character or not d.hl.Parent or not d.bb.Parent then
							buildESP(p)
							d = ESPMap[p]
						end
						if d then
							local col = S.ESPColor or W.Theme.Accent
							d.hl.FillColor = col
							d.hl.OutlineColor = col
							local rt = getRoot(p.Character)
							local hu = getHum(p.Character)
							local dist = rt and math.floor((rt.Position - myPos).Magnitude) or 0
							if S.ESPHP and hu then
								d.l2.Text = string.format("HP %d/%d | %dm", math.floor(hu.Health), math.floor(hu.MaxHealth), dist)
							else
								d.l2.Text = tostring(dist) .. "m"
							end
						end
					end
				end
				for p in pairs(ESPMap) do if not seen[p] then cleanESPOne(p) end end
			end)
		end
	end
end)

Conn(Plr.PlayerAdded, function() task.wait(0.5); if S.Follow or Win.ActiveTab == PlrTab then refreshPlayerListDD() end end)
Conn(Plr.PlayerRemoving, function(p)
	cleanESPOne(p)
	task.wait(0.2)
	refreshPlayerListDD()
end)

local function getPlayerTarget(range, selfPos)
	local hrp = getHRP()
	if not hrp then return nil, math.huge end
	local best, bestD = nil, range or 100
	local origin = selfPos or hrp.Position
	for _, p in ipairs(Plr:GetPlayers()) do
		if p ~= LP and p.Character and (p.Team == nil or LP.Team == nil or p.Team ~= LP.Team) then
			local m = p.Character
			if aliveModel(m) then
				local rt = getRoot(m)
				local d = (origin - rt.Position).Magnitude
				if d < bestD then best, bestD = m, d end
			end
		end
	end
	return best, bestD
end

local function isBossModel(m)
	local h = getHum(m)
	if not h then return false end
	if h.MaxHealth >= 15000 or m:GetAttribute("IsBoss") == true then return true end
	return m.Name:lower():find("boss") ~= nil
end

local function getMobTarget(range, bossOnly, fromPos)
	local hrp = getHRP()
	if not hrp then return nil, math.huge end
	local origin = fromPos or hrp.Position
	local folders = {}
	local enf = workspace:FindFirstChild("Enemies")
	if enf then table.insert(folders, enf) else table.insert(folders, workspace) end
	local best, bestD = nil, range or 500
	for _, folder in ipairs(folders) do
		for _, m in ipairs(folder:GetChildren()) do
			if m:IsA("Model") and m ~= LP.Character and not Plr:GetPlayerFromCharacter(m) and aliveModel(m) then
				if not bossOnly or isBossModel(m) then
					local rt = getRoot(m)
					local d = (origin - rt.Position).Magnitude
					if d < bestD then best, bestD = m, d end
				end
			end
		end
	end
	return best, bestD
end

local FRUIT_WORDS = { "fruit", "power", "paw", "dragon", "flame", "ice", "light", "dark", "magma", "venom",
	"spirit", "leopard", "dough", "buddha", "phoenix", "rumble", "portal", "sound", "gravity", "shadow",
	"blood", "acid", "spike", "kitsune", "t-rex", "t rex", "rex", "mammoth", "gas", "ghost", "barrier",
	"love", "pain", "spin", "kilo", "spring", "bomb", "smoke", "sand", "chop", "rocket", "diamond", "falcon",
	"blade", "quake", "tremor", "gura", "mera", "goro", "pika", "hie", "suna", "moku" }

local function getToolKind(t)
	if not t then return nil end
	local n = (t.Name or ""):lower() .. " " .. (t.ToolTip or ""):lower()
	for _, w in ipairs({ "sword", "katana", "cutlass", "saber", "sabre", "kiếm", "bisento" }) do
		if n:find(w, 1, true) then return "Sword" end
	end
	for _, w in ipairs({ "gun", "pistol", "rifle", "revolver", "bazooka", "sniper", "súng", "flintlock", "musket" }) do
		if n:find(w, 1, true) then return "Gun" end
	end
	for _, w in ipairs(FRUIT_WORDS) do
		if n:find(w, 1, true) then return "Power" end
	end
	for _, w in ipairs({ "style", "combat", "black leg", "electro", "fishman", "dragon breath", "superhuman",
		"godhuman", "sanguine", "sharkman", "death step", "demonic", "boxing", "karate" }) do
		if n:find(w, 1, true) then return "Melee" end
	end
	return "Melee"
end

local lastEquip = 0
local function equippedTool()
	local c = LP.Character
	return c and c:FindFirstChildOfClass("Tool") or nil
end
local function getBackpack() return LP:FindFirstChildOfClass("Backpack") or LP:FindFirstChild("Backpack") end

local function findTool(kind)
	local function inCont(cont)
		if not cont then return nil end
		for _, t in ipairs(cont:GetChildren()) do
			if t:IsA("Tool") and getToolKind(t) == kind then return t end
		end
		return nil
	end
	return inCont(LP.Character) or inCont(getBackpack())
end

local function equipKind(kind)
	if not kind then return equippedTool() end
	local cur = equippedTool()
	if cur and getToolKind(cur) == kind then return cur end
	if os.clock() - lastEquip < 0.25 then return cur end
	local c = LP.Character
	local hum = getCharHum()
	if not c or not hum then return nil end
	local t = findTool(kind)
	if t and t.Parent ~= c then
		lastEquip = os.clock()
		pcall(function() hum:EquipTool(t) end)
		return t
	end
	return cur or t
end

local VIM = nil
pcall(function() VIM = GS("VirtualInputManager") end)

local function sendKey(kName)
	local kc = Enum.KeyCode[kName]
	if not kc then return end
	local done = pcall(function()
		if VIM then
			VIM:SendKeyEvent(true, kc, false, game)
			VIM:SendKeyEvent(false, kc, false, game)
		else error("novim") end
	end)
	if not done and type(keypress) == "function" then
		pcall(function()
			local vk = ({ Z = 0x5A, X = 0x58, C = 0x43, V = 0x56, F = 0x46 })[kName] or 0x5A
			keypress(vk)
			task.wait(0.03)
			if type(keyrelease) == "function" then keyrelease(vk) end
		end)
	end
end

local function attackBasic()
	local t = equippedTool()
	if t then pcall(function() t:Activate() end) end
end

local lastKeyCast = {}
local function castSkill(sel, kind, cd, mode, now)
	local keys
	if sel and sel ~= "All" then keys = { sel }
	else
		if kind == "Sword" then keys = { "Z", "X" }
		elseif kind == "Power" then keys = { "Z", "X", "C", "V" }
		elseif mode == "Spam" then keys = { "Z", "X" }
		else keys = { "Z", "X", "C", "V" } end
	end
	local cdGroup = kind .. ":" .. tostring(sel)
	local last = lastKeyCast[cdGroup] or 0
	if now - last < (cd or 0.4) then return end
	local idx = ((lastKeyCast[cdGroup .. ":i"] or 0) % #keys) + 1
	local key = keys[idx]
	lastKeyCast[cdGroup] = now
	lastKeyCast[cdGroup .. ":i"] = idx
	sendKey(key)
end

local function faceTarget(thPos)
	local hrp = getHRP()
	if not hrp then return end
	local pos = hrp.Position
	local flat = Vector3.new(thPos.X - pos.X, 0, thPos.Z - pos.Z)
	if flat.Magnitude < 0.05 then return end
	pcall(function() hrp.CFrame = CFrame.lookAt(pos, pos + flat.Unit) end)
end

local function fireTouch(part)
	if not part then return end
	if type(firetouchinterest) == "function" then
		local hrp = getHRP()
		if hrp then
			pcall(function() firetouchinterest(hrp, part, 0) end)
			pcall(function() firetouchinterest(hrp, part, 1) end)
		end
	end
end

local chestCooldowns = {}
Conn(RS.Heartbeat, function(dt)
	if W.Unloaded then return end
	local now = os.clock()
	local c = LP.Character
	local hrp = getHRP()
	local hum = getCharHum()
	if not c or not hrp or not hum or hum.Health <= 0 then return end

	if S.AutoBounty then
		pcall(function()
			local tgt = getPlayerTarget(160)
			local th = tgt and getRoot(tgt)
			if th then
				local hpPct = (hum.Health / math.max(hum.MaxHealth, 1)) * 100
				if hpPct <= (S.FleeHP or 30) then
					local dir = hrp.Position - th.Position
					local flat = Vector3.new(dir.X, 0, dir.Z)
					if flat.Magnitude < 0.1 then flat = Vector3.new(0, 0, 1) end
					hrp.CFrame = hrp.CFrame + flat.Unit * math.min(7, 95 * dt)
				else
					hrp.CFrame = CFrame.new(th.Position + Vector3.new(0, 3.5, 0))
					faceTarget(th.Position)
					local wk = ({ Melee = "Melee", Sword = "Sword", Power = "Power", Gun = "Gun" })[S.Weapon] or "Sword"
					local tool = equipKind(wk)
					if tool then
						attackBasic()
						if wk == "Power" then castSkill(S.PowerSkill, "Power", S.PowerCD, nil, now)
						elseif wk == "Sword" then castSkill(S.SwordSkill, "Sword", 0.35, nil, now)
						else castSkill(S.StyleSkill, "Melee", 0.35, S.StyleMode, now) end
					end
				end
			end
		end)
	end

	if S.AutoPower and not S.AutoBounty then
		pcall(function()
			local tgt = getMobTarget(60, false)
			local ptgt = getPlayerTarget(60)
			local pos = tgt and getRoot(tgt) and getRoot(tgt).Position or (ptgt and getRoot(ptgt) and getRoot(ptgt).Position)
			if pos and now - (lastKeyCast.gPower or 0) >= (S.PowerCD or 0.5) then
				if equipKind("Power") then
					castSkill(S.PowerSkill, "Power", S.PowerCD, nil, now)
					lastKeyCast.gPower = now
				end
			end
		end)
	end

	if S.AutoSword and not S.AutoBounty then
		pcall(function()
			local rng = S.SwordRange or 15
			local tgt = getPlayerTarget(rng + 15)
			local m = tgt or getMobTarget(rng + 15, false)
			local rt = m and getRoot(m)
			if rt and (hrp.Position - rt.Position).Magnitude <= rng then
				if equipKind("Sword") then
					faceTarget(rt.Position)
					attackBasic()
					castSkill(S.SwordSkill, "Sword", 0.3, nil, now)
				end
			end
		end)
	end

	if S.AutoStyle and not S.AutoBounty then
		pcall(function()
			local m = getPlayerTarget(22) or getMobTarget(22, false)
			local rt = m and getRoot(m)
			if rt and (hrp.Position - rt.Position).Magnitude <= 22 then
				if S.StyleMode == "Defensive" and (hum.Health / math.max(hum.MaxHealth, 1)) > 0.5 then return end
				if equipKind("Melee") then
					faceTarget(rt.Position)
					attackBasic()
					castSkill(S.StyleSkill, "Melee", S.StyleMode == "Spam" and 0.2 or 0.4, S.StyleMode, now)
				end
			end
		end)
	end

	if S.AutoAttack or S.KillAura then
		pcall(function()
			local range = S.KillAura and 40 or 18
			local m = getPlayerTarget(range) or getMobTarget(range, false)
			local rt = m and getRoot(m)
			if rt and (hrp.Position - rt.Position).Magnitude <= range then
				local wk = ({ Melee = "Melee", Sword = "Sword", Power = "Power", Gun = "Gun" })[S.Weapon] or "Sword"
				local t = equipKind(wk)
				faceTarget(rt.Position)
				if t then attackBasic() end
				if S.KillAura then sendKey("Z") end
			end
		end)
	end

	if S.AutoFarm then
		pcall(function()
			if S.FarmMode == "Chest" then
				local all = getAllChests(false)
				local best, bestD = nil, math.huge
				for _, entry in ipairs(all) do
					if entry.obj and entry.obj.Parent and (chestCooldowns[entry.obj] or 0) < now then
						local d = (hrp.Position - entry.pos).Magnitude
						if d < bestD then best, bestD = entry, d end
					end
				end
				if not best and #all > 0 then chestCooldowns = {}
				elseif best then
					chestCooldowns[best.obj] = now + 35
					hrp.CFrame = CFrame.new(best.pos + Vector3.new(0, 3, 0))
					for _, p in ipairs(best.obj:IsA("Model") and best.obj:GetDescendants() or { best.obj }) do
						if p:IsA("BasePart") then fireTouch(p) end
					end
				end
			else
				local bossOnly = S.FarmMode == "Boss"
				local tgt = getMobTarget(1500, bossOnly)
				if not tgt and bossOnly then tgt = getMobTarget(1500, false) end
				local th = tgt and getRoot(tgt)
				if th then
					hrp.CFrame = CFrame.new(th.Position + Vector3.new(0, 6, 0))
					faceTarget(th.Position)
					local wk = ({ Melee = "Melee", Sword = "Sword", Power = "Power", Gun = "Gun" })[S.Weapon] or "Sword"
					local t = equipKind(wk)
					if t then
						attackBasic()
						local tk = getToolKind(t)
						if tk == "Power" then castSkill("All", "Power", math.max(0.4, S.PowerCD or 0.5), nil, now)
						elseif tk == "Sword" then castSkill("All", "Sword", 0.4, nil, now)
						else castSkill("All", "Melee", 0.4, S.StyleMode, now) end
					end
				end
			end
		end)
	elseif S.AutoChest then
		pcall(function()
			local all = getAllChests(false)
			local best, bestD = nil, math.huge
			for _, entry in ipairs(all) do
				if entry.obj and entry.obj.Parent and (chestCooldowns[entry.obj] or 0) < now then
					local d = (hrp.Position - entry.pos).Magnitude
					if d < bestD then best, bestD = entry, d end
				end
			end
			if not best and #all > 0 then chestCooldowns = {}
			elseif best then
				chestCooldowns[best.obj] = now + 35
				hrp.CFrame = CFrame.new(best.pos + Vector3.new(0, 3, 0))
				for _, p in ipairs(best.obj:IsA("Model") and best.obj:GetDescendants() or { best.obj }) do
					if p:IsA("BasePart") then fireTouch(p) end
				end
			end
		end)
	end
end)

local saCircle, clCircle, circleGui
local function ensureCircles()
	if saCircle and saCircle.Parent then return end
	circleGui = NSG("Vanh_FOV", 10015)
	local function mkCircle()
		local f = Cr("Frame", {
			AnchorPoint = Vector2.new(0.5, 0.5), Size = UDim2.fromOffset(200, 200), BackgroundTransparency = 1,
			Visible = false, ZIndex = 30, Parent = circleGui,
		})
		Cor(UDim.new(1, 0), f)
		Cr("UIStroke", { Thickness = 1.5, Transparency = 0.25, Color = WH, Parent = f })
		return f
	end
	saCircle = mkCircle()
	clCircle = mkCircle()
end

Conn(RS.RenderStepped, function()
	if W.Unloaded then return end
	local cam = workspace.CurrentCamera
	if not cam then return end
	if S.SilentAim or S.Camlock then ensureCircles() end
	local vp = cam.ViewportSize
	local insetY = Inset().Y
	local cx, cy = vp.X / 2, vp.Y / 2 - insetY
	if saCircle then
		local vis = S.SilentAim and S.ShowFOV
		saCircle.Visible = vis and true or false
		if saCircle.Visible then
			saCircle.Position = UDim2.fromOffset(cx, cy)
			saCircle.Size = UDim2.fromOffset(S.SilentFOV * 2, S.SilentFOV * 2)
			local uiSt = saCircle:FindFirstChildOfClass("UIStroke")
			if uiSt then uiSt.Color = (S.SilentAim and Color3.fromRGB(255, 255, 255) or WH) end
		end
	end
	if clCircle then
		clCircle.Visible = S.Camlock and true or false
		if clCircle.Visible then
			clCircle.Position = UDim2.fromOffset(cx, cy)
			clCircle.Size = UDim2.fromOffset(S.CamlockFOV * 2, S.CamlockFOV * 2)
		end
	end

	if S.SilentAim then
		silentTargetPart = computeSilentTarget()
	else
		silentTargetPart = nil
	end

	if S.Camlock and not UIS:GetFocusedTextBox() then
		local target = computeCamlockTarget(cam, cx, cy + insetY)
		if target then
			local cf = CFrame.lookAt(cam.CFrame.Position, target.Position)
			cam.CFrame = cam.CFrame:Lerp(cf, math.clamp(S.CamlockSmooth or 0.25, 0.01, 1))
		end
	end
end)

computeCamlockTarget = function(cam, cx, cy)
	local center = Vector2.new(cx, cy)
	local best, bestD = nil, S.CamlockFOV or 220
	for _, p in ipairs(Plr:GetPlayers()) do
		if p ~= LP and p.Character and aliveModel(p.Character) and (p.Team == nil or LP.Team == nil or p.Team ~= LP.Team) then
			local part = p.Character:FindFirstChild("Head") or getRoot(p.Character)
			if part then
				local sp, onScreen = cam:WorldToViewportPoint(part.Position)
				if onScreen and sp.Z > 0 then
					local d = (Vector2.new(sp.X, sp.Y) - center).Magnitude
					if d < bestD and ((not S.SilentWall) or wallVisible(cam.CFrame.Position, part, p.Character)) then
						best, bestD = part, d
					end
				end
			end
		end
	end
	return best
end

local fpsLabel, fpsGui
local function ensureFPS()
	if fpsLabel and fpsLabel.Parent then return fpsLabel end
	fpsGui = NSG("Vanh_FPS", 10020)
	fpsLabel = Cr("TextLabel", { Name = "FPS", Size = UDim2.new(0, 190, 0, 30),
		Position = UDim2.new(0, 12, 0, 12), BackgroundTransparency = 0.45,
		BackgroundColor3 = BK, Text = "FPS: 60 | Ping: 0ms", Font = "SemiBold", TextSize = 13,
		ZIndex = 5, Parent = fpsGui })
	Cor(8, fpsLabel)
	Cr("UIStroke", { Thickness = 1, Transparency = 0.5, Theme = { Color = "Stroke" }, Parent = fpsLabel })
	local fsp, fsm = nil, nil
	OD2(fpsLabel, function()
		fsp = fpsLabel.Position
		fsm = MPos()
	end, function()
		if not fsp or not fsm then return end
		local m = MPos()
		fpsLabel.Position = UDim2.new(0, fsp.X.Offset + m.X - fsm.X, 0, fsp.Y.Offset + m.Y - fsm.Y)
	end, function() fsp = nil end)
	return fpsLabel
end

local fpsFrames, fpsTime = 0, 0
local StatsS = GS("Stats")
Conn(RS.RenderStepped, function(dt)
	fpsFrames = fpsFrames + 1
	fpsTime = fpsTime + dt
	if fpsTime >= 0.5 then
		local fps = math.max(0, math.floor(fpsFrames / math.max(fpsTime, 0.001)))
		if S.ShowFPS and not W.Unloaded then
			local lbl = ensureFPS()
			lbl.Visible = true
			local ping = 0
			pcall(function() ping = math.floor(StatsS.Network.ServerStatsItem["Data Ping"]:GetValue()) end)
			lbl.Text = string.format("FPS: %d | Ping: %dms", fps, ping)
			lbl.TextColor3 = fps >= 50 and RGB(90, 230, 140) or (fps >= 30 and RGB(255, 200, 60) or RGB(245, 90, 90))
		elseif fpsLabel and fpsLabel.Parent then
			fpsLabel.Visible = false
		end
		fpsFrames = 0
		fpsTime = 0
	end
end)

local lastRejoin = 0
local function rejoinInternal(force)
	if W.Unloaded then return end
	if not force and (not S.AutoRejoin or os.clock() - lastRejoin < 15) then return end
	lastRejoin = os.clock()
	task.spawn(function()
		task.wait(1)
		local ok = pcall(function() TeleportS:TeleportToPlaceInstance(game.PlaceId, game.JobId, LP) end)
		if not ok then pcall(function() TeleportS:Teleport(game.PlaceId, LP) end) end
	end)
end
forwardRejoinNow = function() rejoinInternal(true) end

forwardJoinJob = function(jobId)
	jobId = tostring(jobId or ""):gsub("%s+", "")
	if jobId == "" then
		W:Notify({ Type = "Warning", Title = T("join_job"), Content = "Job ID trống!" })
		return
	end
	W:Notify({ Type = "Info", Title = T("join_job"), Content = "Đang kết nối...", Duration = 4 })
	task.spawn(function()
		local ok = pcall(function() TeleportS:TeleportToPlaceInstance(game.PlaceId, jobId, LP) end)
		if not ok then
			W:Notify({ Type = "Error", Title = T("join_job"), Content = "Không thể vào Job ID này (sai ID hoặc server đã đầy/đóng)" })
		end
	end)
end

pcall(function()
	if GUI and GUI.ErrorMessageChanged then Conn(GUI.ErrorMessageChanged, function() rejoinInternal(false) end) end
end)
pcall(function()
	local cg = GS("CoreGui")
	local prompt = cg:FindFirstChild("RobloxPromptGui")
	local overlay = prompt and prompt:FindFirstChild("promptOverlay")
	if overlay then TrackConn(overlay.ChildAdded:Connect(function() task.delay(2, function() rejoinInternal(false) end) end)) end
end)

forwardServerHop = function()
	W:Notify({ Type = "Info", Title = T("server_hop"), Content = T("hopping"), Duration = 4 })
	task.spawn(function()
		local candidates = {}
		local nextCursor = nil
		for pageCursor = 1, 3 do
			local url = "https://games.roblox.com/v1/games/" .. tostring(game.PlaceId) .. "/servers/Public?sortOrder=Asc&limit=100"
			if nextCursor then url = url .. "&cursor=" .. tostring(nextCursor) end
			local body = nil
			pcall(function()
				local req = (type(request) == "function" and request)
					or (type(http) == "table" and type(http.request) == "function" and http.request)
					or (type(http_request) == "function" and http_request)
				if req then
					local res = req({ Url = url, Method = "GET" })
					if type(res) == "table" then body = res.Body or res.body end
				end
			end)
			if not body then pcall(function() body = game:HttpGet(url) end) end
			nextCursor = nil
			if body then
				pcall(function()
					local data = HttpS:JSONDecode(body)
					nextCursor = data.nextPageCursor
					for _, sv in ipairs(data.data or {}) do
						if type(sv) == "table" and sv.id and sv.id ~= game.JobId
							and tonumber(sv.playing or 0) < tonumber(sv.maxPlayers or 0) then
							table.insert(candidates, sv)
						end
					end
				end)
			end
			if not nextCursor or #candidates >= 100 then break end
		end
		local ok = false
		if #candidates > 0 then
			local mode = S.HopMode or "Ping"
			if mode == "Ping" then
				table.sort(candidates, function(a, b) return tonumber(a.ping or 99999) < tonumber(b.ping or 99999) end)
			elseif mode == "Players" then
				table.sort(candidates, function(a, b) return tonumber(a.playing or 0) < tonumber(b.playing or 0) end)
			end
			local tried = {}
			local attempts = math.min(10, #candidates)
			for i = 1, attempts do
				local sv
				if mode == "Random" then
					sv = candidates[math.random(#candidates)]
				else
					sv = candidates[math.random(1, math.min(i + 2, #candidates))]
				end
				if sv and not tried[sv.id] then
					tried[sv.id] = true
					ok = pcall(function() TeleportS:TeleportToPlaceInstance(game.PlaceId, sv.id, LP) end)
					if ok then break end
					task.wait(0.4)
				end
			end
		end
		if not ok then
			pcall(function() TeleportS:Teleport(game.PlaceId, LP) end)
		end
	end)
end

local function buildConfigData()
	local data = { _hub = "Vanh" }
	for flag, el in pairs(W.Options) do
		if type(el.GetValue) == "function" and type(el.Set) == "function" and flag ~= "CfgImportInput" then
			local ok, v = pcall(function() return el:GetValue() end)
			if ok then
				if typeof(v) == "EnumItem" then data[flag] = { __enum = v.Name }
				elseif typeof(v) == "Color3" then data[flag] = string.format("#%02X%02X%02X", math.floor(v.R * 255 + 0.5), math.floor(v.G * 255 + 0.5), math.floor(v.B * 255 + 0.5))
				elseif type(v) == "string" or type(v) == "number" or type(v) == "boolean" then data[flag] = v
				elseif type(v) == "table" then
					local arr = {}
					for _, it in ipairs(v) do if type(it) == "string" or type(it) == "number" then table.insert(arr, it) end end
					data[flag] = arr
				end
			end
		end
	end
	return data
end

local function applyConfigData(data)
	if type(data) ~= "table" then return false end
	S._Loading = true
	for flag, el in pairs(W.Options) do
		if data[flag] ~= nil and type(el.Set) == "function" then
			local val = data[flag]
			if type(val) == "table" and val.__enum then val = tostring(val.__enum) end
			pcall(function()
				el:Set(val, false)
				local cur = el:GetValue()
				if S[flag] ~= nil then S[flag] = cur end
				if type(el.Changed) == "function" then SC(el.Changed, cur) end
				if type(el.Callback) == "function" then SC(el.Callback, cur) end
			end)
		end

	end
	for k, v in pairs(S) do
		if k ~= "_Loading" and type(v) ~= "function" then
			local el = W.Options[k]
			if el and type(el.Set) == "function" and data[k] ~= nil then S[k] = el:GetValue() end
		end
	end
	pcall(function() forwardApplyGraphics(true) end)
	if S.FixLag or S.FPSBoost then forwardApplyGraphics() end
	uiScaleObj.Scale = ((tonumber(Win.Flags.UIScale and Win.Flags.UIScale.Value) or 100)) / 100
	if data.AccentColor and type(data.AccentColor) == "string" then
		local ac = Win.Flags.AccentColor
		if ac then ac:Set(data.AccentColor, true) end
	end
	if data.UIScale then uiScaleObj.Scale = (tonumber(Win.Flags.UIScale.Value) or 100) / 100 end
	S._Loading = false
	return true
end

local CFG_DIR = "Vanh"
local CFG_FILE = "Vanh/config.json"
local function hasFS() return type(writefile) == "function" and type(readfile) == "function" end
local function writeCfgFile(jsonStr)
	local ok = pcall(function()
		if type(isfolder) == "function" and type(makefolder) == "function" and not isfolder(CFG_DIR) then
			makefolder(CFG_DIR)
		end
		writefile(CFG_FILE, jsonStr)
	end)
	return ok
end

forwardSaveCfg = function(quiet)
	local ok, jsonStr = pcall(function() return HttpS:JSONEncode(buildConfigData()) end)
	if not ok then return false end
	if hasFS() then
		if writeCfgFile(jsonStr) then
			if not quiet then W:Notify({ Type = "Success", Title = T("config"), Content = T("cfg_saved") }) end
			return true
		end
	end
	if type(setclipboard) == "function" then
		pcall(function() setclipboard(jsonStr) end)
	end
	if not quiet then W:Notify({ Type = "Warning", Title = T("config"), Content = T("cfg_copied") }) end
	return true
end

forwardLoadCfg = function(quiet)
	if hasFS() and type(isfile) == "function" then
		local exists = false
		pcall(function() exists = isfile(CFG_FILE) end)
		if exists then
			local okRead, content = pcall(function() return readfile(CFG_FILE) end)
			if okRead and content then
				local okDec, data = pcall(function() return HttpS:JSONDecode(content) end)
				if okDec and applyConfigData(data) then
					if not quiet then W:Notify({ Type = "Success", Title = T("config"), Content = T("cfg_loaded") }) end
					return true
				end
			end
		end
	end
	if not quiet then W:Notify({ Type = "Warning", Title = T("config"), Content = T("cfg_none") }) end
	return false
end

forwardExportCfg = function()
	local ok, jsonStr = pcall(function() return HttpS:JSONEncode(buildConfigData()) end)
	if ok and type(setclipboard) == "function" then
		pcall(function() setclipboard(jsonStr) end)
		W:Notify({ Type = "Success", Title = T("config"), Content = T("cfg_copied") })
	else
		W:Notify({ Type = "Warning", Title = T("config"), Content = "Executor không hỗ trợ setclipboard" })
	end
end

forwardImportCfg = function()
	local text = S.CfgImportInput
	if (not text or text == "") and Win.Flags.CfgImportInput then text = Win.Flags.CfgImportInput:GetValue() end
	local okDec, data = pcall(function() return HttpS:JSONDecode(tostring(text or "")) end)
	if okDec and applyConfigData(data) then
		W:Notify({ Type = "Success", Title = T("config"), Content = T("cfg_loaded") })
	else
		W:Notify({ Type = "Error", Title = T("config"), Content = T("cfg_err") })
	end
end

forwardResetCfg = function()
	local defaults = {
		AutoBounty = false, AutoPower = false, AutoSword = false, AutoStyle = false, AutoAttack = false,
		KillAura = false, AutoFarm = false, SpeedOn = false, JumpOn = false, Fly = false, NoClip = false,
		InfJump = false, Unstun = false, Follow = false, ESP = false, SilentAim = false, Camlock = false,
		FixLag = true, FPSBoost = false, ShowFPS = false, AutoChest = false, AutoQuest = false,
		GfxShadows = true, GfxParticles = true, GfxPost = true, GfxMaterials = true,
		GfxWater = true, GfxSky = true, GfxQuality = true, GfxTextures = false,
		SeaHUD = true, SeaCat = "Tất cả", SeaSearch = "", SeaIsland = "", SeaBoss = "",
		MusicID = "", MusicVolume = 0.5, MusicLoop = false, MusicMute = false,
		CursorOn = false, CursorSize = 10, CursorThick = 2, CursorTrans = 0,
		CursorColor = RGB(255, 255, 255), CursorOutline = true, CursorAlways = false,
		CursorRainbow = false, CursorShift = false, CursorOffset = 1.75,
		ServerSort = "Ping", ServerPages = 2, ServerMaxPing = 0,
		FleeHP = 30, Speed = 16, Jump = 50, FlySpeed = 100, SilentFOV = 220, CamlockFOV = 220,
	}
	applyConfigData(defaults)
	W:Notify({ Type = "Success", Title = T("config"), Content = "Đã đặt lại các tùy chọn chính" })
end

task.spawn(function()
	task.wait(5)
	while not W.Unloaded do
		if S.AutoSaveCfg and not S._Loading then
			forwardSaveCfg(true)
		end
		task.wait(6)
	end
end)

task.defer(function()
	task.wait(0.8)
	if not W.Unloaded then forwardLoadCfg(true) end
end)

--[[ ==== khoi dong: Fix Lag bat san + quet du lieu game + HUD ==== ]]
task.defer(function()
	if W.Unloaded then return end
	S.FixLag = true
	local fl = Win.Flags.FixLag
	if fl then pcall(function() fl:Set(true, false) end) end
	forwardApplyGraphics()
	pcall(function() seaScan(true) end)
	W:Notify({ Type = "Success", Title = "Vanh", Content = "Đã tải Vanh! Fix Lag bật sẵn, phông chữ đậm đã áp dụng. Nhấn RightShift để ẩn/hiện.", Duration = 6 })
end)
