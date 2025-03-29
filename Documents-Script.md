## Spawner Entities
```lua
local spawner = loadstring(game:HttpGet("https://raw.githubusercontent.com/RegularVynixu/Utilities/main/Doors/Entity%20Spawner/V2/Source.lua"))()

---====== Create entity ======---

local entity = spawner.Create({
	Entity = {
		Name = "Template Entity",
		Asset = "https://github.com/RegularVynixu/Utilities/raw/main/Doors/Entity%20Spawner/Assets/Entities/Rush.rbxm",
		HeightOffset = 0
	},
	Lights = {
		Flicker = {
			Enabled = true,
			Duration = 1
		},
		Shatter = true,
		Repair = false
	},
	Earthquake = {
		Enabled = true
	},
	CameraShake = {
		Enabled = true,
		Range = 100,
		Values = {1.5, 20, 0.1, 1} -- Magnitude, Roughness, FadeIn, FadeOut
	},
	Movement = {
		Speed = 100,
		Delay = 2,
		Reversed = false
	},
	Rebounding = {
		Enabled = true,
		Type = "Ambush", -- "Blitz"
		Min = 1,
		Max = 1,
		Delay = 2
	},
	Damage = {
		Enabled = true,
		Range = 40,
		Amount = 125
	},
	Crucifixion = {
		Enabled = true,
		Range = 40,
		Resist = false,
		Break = true
	},
	Death = {
		Type = "Guiding", -- "Curious"
		Hints = {"Death", "Hints", "Go", "Here"},
		Cause = ""
	}
})

---====== Debug entity ======---

entity:SetCallback("OnSpawned", function()
    print("Entity has spawned")
end)

entity:SetCallback("OnStartMoving", function()
    print("Entity has started moving")
end)

entity:SetCallback("OnEnterRoom", function(room, firstTime)
    if firstTime == true then
        print("Entity has entered room: ".. room.Name.. " for the first time")
    else
        print("Entity has entered room: ".. room.Name.. " again")
    end
end)

entity:SetCallback("OnLookAt", function(lineOfSight)
	if lineOfSight == true then
		print("Player is looking at entity")
	else
		print("Player view is obstructed by something")
	end
end)

entity:SetCallback("OnRebounding", function(startOfRebound)
    if startOfRebound == true then
        print("Entity has started rebounding")
	else
        print("Entity has finished rebounding")
	end
end)

entity:SetCallback("OnDespawning", function()
    print("Entity is despawning")
end)

entity:SetCallback("OnDespawned", function()
    print("Entity has despawned")
end)

entity:SetCallback("OnDamagePlayer", function(newHealth)
	if newHealth == 0 then
		print("Entity has killed the player")
	else
		print("Entity has damaged the player")
	end
end)

--[[

DEVELOPER NOTE:
By overwriting 'CrucifixionOverwrite' the default crucifixion callback will be replaced with your custom callback.

entity:SetCallback("CrucifixionOverwrite", function()
    print("Custom crucifixion callback")
end)

]]--

---====== Run entity ======---

entity:Run()
```
## Asset
Depth Smiler G-95 And A-60 X-60
## Items
```lua
local spawner = loadstring(game:HttpGet("https://raw.githubusercontent.com/RegularVynixu/Utilities/main/Doors/Item%20Spawner/V1/Source.lua"))()

---====== Create item ======---

local tool = LoadCustomInstance("https://github.com/RegularVynixu/Utilities/blob/main/Doors/Item%20Spawner/Assets/Template%20Item.rbxm?raw=true")

tool.TextureId = LoadCustomAsset("https://raw.githubusercontent.com/RegularVynixu/Utilities/main/Doors/Item%20Spawner/Assets/Template_Item.png")

local item = spawner.Create({
    Item = {
        Name = "Example Item",
        Asset = tool,
        DestroyOnPickup = true,
        PickupOnTouch = true
    },
    Prompt = {
        Range = 7,
        Duration = 0,
        LineOfSight = false
    },
    Locations = {
        Dresser = {
            Enabled = true, Offset = CFrame.new()
        },
        Drawer = {
            Enabled = true, Offset = CFrame.new()
        },
        Table = {
            Enabled = true, Offset = CFrame.new()
        },
        Chest = {
            Enabled = true, Offset = CFrame.new()
        },
        Bed = {
            Enabled = true, Offset = CFrame.new()
        },
        Floor = {
            Enabled = true, Offset = CFrame.new()
        },
        Fireplace = {
            Enabled = true, Offset = CFrame.new()
        },
        Doorframe = {
            Enabled = true, Offset = CFrame.new()
        },
        Wall = {
            Enabled = true, Offset = CFrame.new()
        }
    }
})

---====== Debug item ======---

item:SetCallback("OnInputBegan", function()
    -- Note: only applied when prompt duration greater than 0
    print("Item model prompt input began.")
end)

item:SetCallback("OnInputEnded", function()
    -- Note: only applied when prompt duration greater than 0
    print("Item model prompt input ended.")
end)

item:SetCallback("OnPromptTriggered", function()
    print("Item model prompt triggered.")
end)

item:SetCallback("OnPickedUp", function()
    print("Item tool picked up.")
end)

item:SetCallback("OnEquipped", function()
    print("Item tool equipped.")
end)

item:SetCallback("OnActivated", function()
    print("Item tool activated.")
end)

item:SetCallback("OnUnequipped", function()
    print("Item tool unequipped.")
end)

item:SetCallback("OnDespawned", function()
    print("Item model despawned.")
end)

---====== Spawn item ======---

local currentRoomIndex = game:GetService("Players").LocalPlayer:GetAttribute("CurrentRoom") -- current number index of room player is in

item:Spawn(currentRoomIndex) -- spawn item in current room
```
## Custom Shop
```lua
local Functions = loadstring(game:HttpGet("https://raw.githubusercontent.com/RegularVynixu/Utilities/main/Functions.lua"))()
local CustomShop = loadstring(game:HttpGet("https://raw.githubusercontent.com/RegularVynixu/Utilities/main/Doors/Custom%20Shop%20Items/Source.lua"))()


-- Create your tool here
local exampleTool = LoadCustomInstance("rbxassetid://11397433017")


-- Create custom shop item
CustomShop.CreateItem(exampleTool, {
    Title = "Example Item",
    Desc = "Example description",
    Image = "https://cdn.discordapp.com/attachments/1034486774627573821/1035460240352747541/ExampleImage.png",
    Price = 999,
    Stack = 1,
})
```
