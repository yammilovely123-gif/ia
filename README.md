local ReplicatedStorage = game:GetService("ReplicatedStorage")
local ChatService = game:GetService("Chat")

local remote = ReplicatedStorage:WaitForChild("LumiRemote")

local npc = workspace:WaitForChild("LumiNPC")
local head = npc.Head

local emotions = {
	feliz = {"hehe 💖 fico feliz!", "aii que legal 😄"},
	triste = {"aaah 😢 sinto muito...", "vem cá 💔"},
	curiosa = {"hmm 🤔 me conta mais!", "sério??"},
	animada = {"AAA ✨✨", "que incrível!!!"}
}

local function detectar(msg)
	msg = msg:lower()
	if msg:find("triste") then return "triste" end
	if msg:find("amo") or msg:find("legal") then return "feliz" end
	if msg:find("wow") or msg:find("uau") then return "animada" end
	return "curiosa"
end

remote.OnServerEvent:Connect(function(player, msg)
	local emotion = detectar(msg)
	local resposta = emotions[emotion][math.random(#emotions[emotion])]

	ChatService:Chat(head, resposta, Enum.ChatColor.Pink)
	remote:FireClient(player, resposta, emotion)
end)
