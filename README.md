-- PAINEL MASTER ADMIN COMPLETO (LUAU 2026)
local IDs_PERMITIDOS = {
	[12345678] = true; -- SUBSTITUA PELO SEU ID DO ROBLOX
}

local Players = game:GetService("Players")
local Chat = game:GetService("TextChatService")
local DataStoreService = game:GetService("DataStoreService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local BanDataStore = DataStoreService:GetDataStore("MasterAdminBanSystem_v2")

-- ==========================================
-- TRAVAS DE SEGURANÇA (VERIFICAÇÃO DE ID)
-- ==========================================
local function verificarPermissao(player)
	if not player then return false end
	if not IDs_PERMITIDOS[player.UserId] then return false end
	if type(player.UserId) ~= "number" then return false end
	if not Players:GetPlayerByUserId(player.UserId) then return false end
	return true
end

-- Filtro de Entrada (Checagem Automática de Ban)
Players.PlayerAdded:Connect(function(player)
	local chaveBan = "Ban_" .. player.UserId
	local sucesso, estaBanido = pcall(function() return BanDataStore:GetAsync(chaveBan) end)
	if sucesso and estaBanido then
		player:Kick("Você está permanentemente banido deste jogo por um administrador.")
	end
end)

-- ==========================================
-- INFRAESTRUTURA DE REDE (REMOTE EVENTS)
-- ==========================================
local RemoteCrash = ReplicatedStorage:FindFirstChild("RemoteCrash") or Instance.new("RemoteEvent", ReplicatedStorage)
RemoteCrash.Name = "RemoteCrash"

local RemoteFly = ReplicatedStorage:FindFirstChild("RemoteFly") or Instance.new("RemoteEvent", ReplicatedStorage)
RemoteFly.Name = "RemoteFly"

-- ==========================================
-- CRIAÇÃO AUTOMÁTICA DA INTERFACE (GUI)
-- ==========================================
local function criarPainelGui(player)
	if player.PlayerGui:FindFirstChild("PainelAdminGui") then
		player.PlayerGui.PainelAdminGui:Destroy()
	end

	local screenGui = Instance.new("ScreenGui")
	screenGui.Name = "PainelAdminGui"
	screenGui.ResetOnSpawn = false
	screenGui.Parent = player.PlayerGui

	-- Frame Principal (Expandido para 390px de altura para acomodar os novos recursos)
	local frame = Instance.new("Frame")
	frame.Name = "MainFrame"
	frame.Size = UDim2.new(0, 350, 0, 390)
	frame.Position = UDim2.new(0.5, -175, 0.5, -195)
	frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
	frame.BorderSizePixel = 0
	frame.Active = true
	frame.Draggable = true
	frame.Parent = screenGui
	Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 12)

	-- Título Elegante
	local titulo = Instance.new("TextLabel")
	titulo.Size = UDim2.new(1, 0, 0, 45)
	titulo.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
	titulo.Text = "⚡ MASTER ADMIN PANEL ⚡"
	titulo.TextColor3 = Color3.fromRGB(255, 60, 60)
	titulo.Font = Enum.Font.SourceSansBold
	titulo.TextSize = 18
	titulo.Parent = frame
	Instance.new("UICorner", titulo).CornerRadius = UDim.new(0, 12)

	-- Botão Fechar
	local btnFechar = Instance.new("TextButton")
	btnFechar.Size = UDim2.new(0, 30, 0, 30)
	btnFechar.Position = UDim2.new(1, -38, 0, 7)
	btnFechar.BackgroundColor3 = Color3.fromRGB(180, 40, 40)
	btnFechar.Text = "X"
	btnFechar.TextColor3 = Color3.fromRGB(255, 255, 255)
	btnFechar.Font = Enum.Font.SourceSansBold
	btnFechar.Parent = frame
	btnFechar.MouseButton1Click:Connect(function() screenGui:Destroy() end)
	Instance.new("UICorner", btnFechar).CornerRadius = UDim.new(0, 6)

	-- Caixa de Entrada de Texto
	local input = Instance.new("TextBox")
	input.Size = UDim2.new(0, 310, 0, 40)
	input.Position = UDim2.new(0, 20, 0, 65)
	input.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
	input.PlaceholderText = "Nome do Alvo ou ID (para Unban)..."
	input.Text = ""
	input.TextColor3 = Color3.fromRGB(255, 255, 255)
	input.Font = Enum.Font.SourceSans
	input.TextSize = 14
	input.Parent = frame
	Instance.new("UICorner", input).CornerRadius = UDim.new(0, 6)

	-- Construtor de Botões em Grade
	local function criarBtn(texto, cor, pos)
		local btn = Instance.new("TextButton")
		btn.Size = UDim2.new(0, 145, 0, 40)
		btn.Position = pos
		btn.BackgroundColor3 = cor
		btn.Text = texto
		btn.TextColor3 = Color3.fromRGB(255, 255, 255)
		btn.Font = Enum.Font.SourceSansBold
		btn.TextSize = 14
		btn.Parent = frame
		Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
		return btn
	end

	-- Grid de Botões (Layout Limpo)
	local btnKick  = criarBtn("Expulsar (Kick)", Color3.fromRGB(210, 100, 40), UDim2.new(0, 20, 0, 120))
	local btnKill  = criarBtn("Eliminar (Kill)", Color3.fromRGB(180, 50, 50), UDim2.new(0, 185, 0, 120))
	local btnGod   = criarBtn("Modo Deus (God)", Color3.fromRGB(40, 150, 80), UDim2.new(0, 20, 0, 175))
	local btnFly   = criarBtn("Voar Interativo (Fly)", Color3.fromRGB(40, 100, 200), UDim2.new(0, 185, 0, 175))
	local btnBan   = criarBtn("Ban (DataStore)", Color3.fromRGB(120, 0, 0), UDim2.new(0, 20, 0, 230))
	local btnUnban = criarBtn("Desbanir (ID)", Color3.fromRGB(70, 70, 150), UDim2.new(0, 185, 0, 230))
	local btnCrash = criarBtn("💥 Derrubar (Crash)", Color3.fromRGB(150, 0, 150), UDim2.new(0, 20, 0, 285))

	-- ==========================================
	-- LÓGICA DE EXECUÇÃO DOS BOTÕES
	-- ==========================================
	local function acharJogador(nome)
		if nome == "" then return nil end
		for _, p in ipairs(Players:GetPlayers()) do
			if string.sub(string.lower(p.Name), 1, string.len(nome)) == string.lower(nome) then
				return p
			end
		end
		return nil
	end

	btnKick.MouseButton1Click:Connect(function()
		if not verificarPermissao(player) then return end
		local alvo = acharJogador(input.Text)
		if alvo then alvo:Kick("Expulso por Admin.") end
	end)

	btnKill.MouseButton1Click:Connect(function()
		if not verificarPermissao(player) then return end
		local alvo = acharJogador(input.Text)
		if alvo and alvo.Character and alvo.Character:FindFirstChild("Humanoid") then
			alvo.Character.Humanoid.Health = 0
		end
	end)

	btnGod.MouseButton1Click:Connect(function()
		if not verificarPermissao(player) then return end
		local alvo = acharJogador(input.Text)
		if alvo and alvo.Character and alvo.Character:FindFirstChild("Humanoid") then
			local hum = alvo.Character.Humanoid
			hum.MaxHealth = math.huge
			hum.Health = math.huge
			hum.HealthChanged:Connect(function() if hum.MaxHealth == math.huge then hum.Health = math.huge end end)
		end
	end)

	btnFly.MouseButton1Click:Connect(function()
		if not verificarPermissao(player) then return end
		local alvo = acharJogador(input.Text)
		if alvo then RemoteFly:FireClient(alvo) end
	end)

	btnBan.MouseButton1Click:Connect(function()
		if not verificarPermissao(player) then return end
		local alvo = acharJogador(input.Text)
		if alvo then
			pcall(function() BanDataStore:SetAsync("Ban_" .. alvo.UserId, true) end)
			alvo:Kick("Banido permanentemente do jogo via DataStore.")
		end
	end)

	btnUnban.MouseButton1Click:Connect(function()
		if not verificarPermissao(player) then return end
		local idAlvo = tonumber(input.Text)
		if idAlvo then
			local sucesso, erro = pcall(function() BanDataStore:SetAsync("Ban_" .. idAlvo, nil) end)
			input.Text = sucesso and "Desbanido com Sucesso!" or "Erro no DataStore."
		else
			input.Text = "Insira uma ID válida!"
		end
	end)

	btnCrash.MouseButton1Click:Connect(function()
		if not verificarPermissao(player) then return end
		local alvo = acharJogador(input.Text)
		if alvo and alvo ~= player then RemoteCrash:FireClient(alvo) end
	end)
end

-- ==========================================
-- INJEÇÃO DE LOCAL SCRIPTS (FLY & CRASH)
-- ==========================================
Players.PlayerAdded:Connect(function(p)
	local scriptsControle = Instance.new("LocalScript")
	scriptsControle.Name = "AdminClientHandler"
	scriptsControle.Source = [[
		local ReplicatedStorage = game:GetService("ReplicatedStorage")
		local Players = game:GetService("Players")
		local RunService = game:GetService("RunService")
		local UserInputService = game:GetService("UserInputService")

		local player = Players.LocalPlayer
		local voando = false
		local conexaoVoo = nil

		-- MECÂNICA DE CRASH
		ReplicatedStorage:WaitForChild("RemoteCrash").OnClientEvent:Connect(function()
			while true do end
		end)

		-- MECÂNICA DE FLY VIA TECLADO (W, A, S, D, Space, Shift)
		ReplicatedStorage:WaitForChild("RemoteFly").OnClientEvent:Connect(function()
			local char = player.Character
			if not char or not char:FindFirstChild("HumanoidRootPart") then return end
			local hrp = char.HumanoidRootPart
			local hum = char:FindFirstChildOfClass("Humanoid")

			if voando then
				voando = false
				if conexaoVoo then conexaoVoo:Disconnect() end
				if hrp:FindFirstChild("FlyVelocity") then hrp.FlyVelocity:Destroy() end
				if hum then hum.PlatformStand = false end
			else
				voando = true
				if hum then hum.PlatformStand = true end

				local bv = Instance.new("BodyVelocity")
				bv.Name = "FlyVelocity"
				bv.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
				bv.Velocity = Vector3.new(0, 0, 0)
				bv.Parent = hrp

				conexaoVoo = RunService.RenderStepped:Connect(function()
					if not char or not hrp.Parent then return end
					local camera = workspace.CurrentCamera
					local direcao = Vector3.new(0, 0, 0)

					if UserInputService:IsKeyDown(Enum.KeyCode.W) then direcao = direcao + camera.CFrame.LookVector end
					if UserInputService:IsKeyDown(Enum.KeyCode.S) then direcao = direcao - camera.CFrame.LookVector end
					if UserInputService:IsKeyDown(Enum.KeyCode.A) then direcao = direcao - camera.CFrame.RightVector end
					if UserInputService:IsKeyDown(Enum.KeyCode.D) then direcao = direcao + camera.CFrame.RightVector end
					if UserInputService:IsKeyDown(Enum.KeyCode.Space) then direcao = direcao + Vector3.new(0, 1, 0) end
					if UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) then direcao = direcao - Vector3.new(0, 1, 0) end

					bv.Velocity = direcao.Magnitude > 0 and direcao.Unit * 50 or Vector3.new(0, 0, 0)
				end)
			end
		end)
	]]
	scriptsControle.Parent = p:WaitForChild("PlayerGui")
Use o código com cuidado.end)-- ==========================================-- REGISTRO DO COMANDO /PAINEL-- ==========================================if Chat.TextChannelStyle == Enum.TextChannelStyle.ChatWindow thenlocal comandoAdmin = Instance.new("TextChatCommand", Chat:FindFirstChild("TextCommands"))comandoAdmin.Name = "ComandoPainelAdmin"comandoAdmin.PrimaryAlias = "/painel"comandoAdmin.Triggered:Connect(function(originator)local p = Players:GetPlayerByUserId(originator.UserId)if p and verificarPermissao(p) then criarPainelGui(p) endend)elsePlayers.PlayerAdded:Connect(function(p)p.Chatted:Connect(function(msg)if string.lower(msg) == "/painel" and verificarPermissao(p) then criarPainelGui(p) endend)end)end
