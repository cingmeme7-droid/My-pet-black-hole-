local blackHole = script.Parent
local attractionForce = 1000

while true do
    wait(0.1)
    for _, pet in pairs(game.Workspace.Pets:GetChildren()) do
        if pet:FindFirstChild("HumanoidRootPart") then
            local distance = (blackHole.Position - pet.HumanoidRootPart.Position).Magnitude
            if distance < 50 then
                local force = attractionForce / distance
                pet.HumanoidRootPart.Velocity = (blackHole.Position - pet.HumanoidRootPart.Position).Unit * force
            end
        end
    end
end
