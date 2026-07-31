-- Certifique-se de que o executor suporta a biblioteca Rayfield
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- Cria a Janela Principal
local Window = Rayfield:CreateWindow({
   Name = "Painel Exemplo | Rayfield UI",
   LoadingTitle = "Carregando Interface...",
   LoadingSubtitle = "por Seu Nome",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = "MeuScriptConfig", -- Nome da pasta no workspace do executor
      FileName = "ConfigExemplo"
   },
   Discord = {
      Enabled = false,
      Invite = "noinvite", -- Link do discord se houver
      RememberJoins = true
   },
   KeySystem = false, -- Defina como true se quiser adicionar um sistema de chave/senha
   KeySettings = {
      Title = "Sistema de Chave",
      Subtitle = "Insira a chave para continuar",
      Note = "Pegue a chave no nosso Discord",
      FileName = "ChaveAcesso",
      SaveKey = true,
      GrabKeyFromSite = false,
      Key = {"12345"}
   }
})

-- Criação da Aba Principal
local TabPrincipal = Window:CreateTab("Principal", 4483362458) -- Ícone opcional

-- Seção dentro da Aba
local SecaoJogador = TabPrincipal:CreateSection("Configurações do Jogador")

-- Botão Simples
TabPrincipal:CreateButton({
   Name = "Dar Velocidade (SpeedBoost)",
   Callback = function()
      local player = game.Players.LocalPlayer
      if player.Character and player.Character:FindFirstChild("Humanoid") then
         player.Character.Humanoid.WalkSpeed = 50
         Rayfield:Notify({
            Title = "Sucesso!",
            Content = "Sua velocidade foi aumentada para 50.",
            Duration = 3,
            Image = 4483362458,
         })
      end
   end,
})

-- Toggle (Interruptor Liga/Desliga)
local TogglePulo = TabPrincipal:CreateToggle({
   Name = "Super Pulo (JumpPower Alto)",
   CurrentValue = false,
   Flag = "TogglePuloFlag", -- Identificador para salvar a config
   Callback = function(Value)
      local player = game.Players.LocalPlayer
      if player.Character and player.Character:FindFirstChild("Humanoid") then
         if Value then
            player.Character.Humanoid.JumpPower = 120
         else
            player.Character.Humanoid.JumpPower = 50 -- Valor padrão do Roblox
         end
      end
   end,
})

-- Slider (Controle deslizante)
local SliderFOV = TabPrincipal:CreateSlider({
   Name = "Campo de Visão (FOV)",
   Range = {50, 120},
   Increment = 1,
   CurrentValue = 70,
   Flag = "SliderFOVFlag",
   Callback = function(Value)
      workspace.CurrentCamera.FieldOfView = Value
   end,
})

-- Nova Seção para Scripts Externos na mesma aba
local SecaoScripts = TabPrincipal:CreateSection("Scripts Externos")

-- Botão Volt Hub
TabPrincipal:CreateButton({
   Name = "Volt Hub",
   Callback = function()
      Rayfield:Notify({
         Title = "Volt Hub",
         Content = "Executando o script...",
         Duration = 3,
         Image = 4483362458,
      })
      
      -- Executa o loadstring do Volt Hub
      loadstring(game:HttpGet("https://raw.githubusercontent.com/Dev-VoltHub/VoltHub/refs/heads/main/volt.lua"))()
   end,
})

-- Botão Banana Hub
TabPrincipal:CreateButton({
   Name = "Banana Hub",
   Callback = function()
      Rayfield:Notify({
         Title = "Banana Hub",
         Content = "Executando o script...",
         Duration = 3,
         Image = 4483362458,
      })
      
      -- Executa o loadstring do Banana Hub
      loadstring(game:HttpGet("https://raw.githubusercontent.com/x2RunE/Immortal/refs/heads/main/BananaCat-Loader.lua"))()
   end,
})

-- Botão Quantum Onyx
TabPrincipal:CreateButton({
   Name = "Quantum Onyx",
   Callback = function()
      Rayfield:Notify({
         Title = "Quantum Onyx",
         Content = "Executando o script...",
         Duration = 3,
         Image = 4483362458,
      })
      
      -- Executa o loadstring do Quantum Onyx
      loadstring(game:HttpGet("https://raw.githubusercontent.com/flazhy/QuantumOnyx/refs/heads/main/QuantumOnyx.lua"))()
   end,
})

-- Aba secundária para Teleporte
local TabTeleporte = Window:CreateTab("Teleporte", 4483362458)

TabTeleporte:CreateSection("Locais do Mapa")

-- Dropdown (Lista suspensa)
local DropdownLocal = TabTeleporte:CreateDropdown({
   Name = "Selecione o Destino",
   Options = {"Spawn", "Base 1", "Base 2", "Área Secreta"},
   CurrentOption = "Spawn",
   Flag = "DropdownLocalFlag",
   Callback = function(Option)
      local player = game.Players.LocalPlayer
      if player.Character and player.Character:FindFirstChild("HumanoidRootPart") then
         local raiz = player.Character.HumanoidRootPart
         if Option == "Spawn" then
            raiz.CFrame = CFrame.new(0, 10, 0)
         elseif Option == "Base 1" then
            raiz.CFrame = CFrame.new(100, 10, 100)
         elseif Option == "Base 2" then
            raiz.CFrame = CFrame.new(-100, 10, -100)
         elseif Option == "Área Secreta" then
            raiz.CFrame = CFrame.new(500, 50, 500)
         end
         
         Rayfield:Notify({
            Title = "Teleportado",
            Content = "Você foi para: " .. Option,
            Duration = 2,
         })
      end
   end,
})

-- Carrega as configurações salvas anteriormente (se houver)
Rayfield:LoadConfiguration()
