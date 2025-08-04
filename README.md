-- Configurações
local espEnabled = true
local teamCheck = true
local localPlayer = GetLocalPlayer() -- substitua por função do seu ambiente de jogo

-- Interface simples
function drawESPBox(x, y, w, h, color)
    DrawRect(x, y, w, 1, color.r, color.g, color.b, 255) -- topo
    DrawRect(x, y + h, w, 1, color.r, color.g, color.b, 255) -- base
    DrawRect(x, y, 1, h, color.r, color.g, color.b, 255) -- esquerda
    DrawRect(x + w, y, 1, h, color.r, color.g, color.b, 255) -- direita
end

-- Cor de equipe
function getTeamColor(player)
    if player.team == localPlayer.team then
        return {r = 0, g = 255, b = 0} -- verde para aliados
    else
        return {r = 255, g = 0, b = 0} -- vermelho para inimigos
    end
end

-- Função principal ESP
function renderESP()
    if not espEnabled then return end

    for _, player in pairs(GetPlayers()) do
        if player ~= localPlayer and player.isAlive then
            if not teamCheck or (player.team ~= localPlayer.team) then
                local screenX, screenY = WorldToScreen(player.position)
                if screenX and screenY then
                    local boxWidth, boxHeight = 40, 80
                    local color = getTeamColor(player)
                    drawESPBox(screenX - boxWidth / 2, screenY - boxHeight, boxWidth, boxHeight, color)
                end
            end
        end
    end
end

-- Hook de render
RegisterRenderCallback(renderESP)

-- Interface de ativação
function toggleESP()
    espEnabled = not espEnabled
    print("ESP: " .. (espEnabled and "Ativado" or "Desativado"))
end

function toggleTeamCheck()
    teamCheck = not teamCheck
    print("Team Check: " .. (teamCheck and "Ativado" or "Desativado"))
end

-- Bind de teclas (ajuste conforme o ambiente)
BindKey("F6", toggleESP)
BindKey("F7", toggleTeamCheck)# Owv9w8
