local Players = game:GetService("Players")
local player = Players.LocalPlayer

_G.KillNPCs = true  -- Mude para false para parar

task.spawn(function()
    while _G.KillNPCs do
        pcall(function()
            for _, npc in pairs(workspace.Enemies:GetChildren()) do
                if npc:FindFirstChild("Humanoid") and npc:FindFirstChild("HumanoidRootPart") then
                    npc.Humanoid.Health = 0  -- Mata instantaneamente
                end
            end
        end)
        task.wait(0.05)  -- Loop super rápido (ajuste se lagar)
    end
end)

print("🔥 NPC KILLER ATIVADO! Todos os NPCs morrem instantaneamente!")
print("Para parar: _G.KillNPCs = false")
