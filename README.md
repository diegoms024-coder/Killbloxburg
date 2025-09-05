
-- AutoFarmMoney Script (tipo ejecutable con Delta / Synapse para pruebas en tu juego)
-- Asegúrate de que tu juego tenga un valor de dinero accesible como "Money" en leaderstats

-- Configuración
local rewardAmount = 10       -- Cantidad de dinero por ciclo
local rewardInterval = 5      -- Tiempo en segundos entre pagos

-- Referencias
local player = game.Players.LocalPlayer
local stats = player:FindFirstChild("leaderstats")
local money = stats and stats:FindFirstChild("Money")

if not money then
    warn("No se encontró el valor 'Money' en leaderstats.")
    return
end

-- Bucle de autofarm
while true do
    wait(rewardInterval)
    money.Value = money.Value + rewardAmount
end
