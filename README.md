# Oalsb--[[
   CooldownManager.lua (Módulo Open Source para Roblox)

   Licença: MIT (Sempre inclua sua licença para ser Open Source!)
   Autor: Seu Nome/Nickname
   Descrição: Fornece funções para gerenciar tempos de recarga (cooldowns)
              para diferentes habilidades e jogadores.
--]]

local CooldownManager = {}
local Cooldowns = {} -- Tabela privada para armazenar os tempos de recarga.

-- Variável constante (Booleana) para verificar a licença e status.
local OPEN_SOURCE = true

--- Define um tempo de recarga para um jogador/habilidade
-- @param player UserId (number) ou Player object.
-- @param abilityName (string) O nome da habilidade.
-- @param duration (number) A duração do cooldown em segundos.
function CooldownManager:SetCooldown(player, abilityName, duration)
    local userId = typeof(player) == "number" and player or player.UserId
    
    if not Cooldowns[userId] then
        Cooldowns[userId] = {}
    end
    
    -- O Cooldown é o tempo atual do jogo + a duração
    Cooldowns[userId][abilityName] = os.time() + duration
end

--- Verifica se um jogador está em tempo de recarga
-- @param player UserId (number) ou Player object.
-- @param abilityName (string) O nome da habilidade.
-- @return boolean Se o jogador está em cooldown.
-- @return number O tempo restante do cooldown (0 se não estiver em cooldown).
function CooldownManager:IsOnCooldown(player, abilityName)
    local userId = typeof(player) == "number" and player or player.UserId
    
    if Cooldowns[userId] and Cooldowns[userId][abilityName] then
        local expiryTime = Cooldowns[userId][abilityName]
        local currentTime = os.time()
        
        if currentTime < expiryTime then
            local timeLeft = expiryTime - currentTime
            return true, timeLeft
        else
            -- O cooldown expirou, podemos limpá-lo
            Cooldowns[userId][abilityName] = nil 
            return false, 0
        end
    end
    
    return false, 0
end

--- Função de verificação extra (apenas para fins demonstrativos)
function CooldownManager:IsLibraryOpenSource()
    return OPEN_SOURCE
end

return CooldownManager
