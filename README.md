DeadIsland Story Parts 1-5
===========================

Requirements:
- ESX Legacy
- ox_inventory

Installation:
1. Extract this resource folder into your server resources directory.
2. Rename the folder to: deadisland_story (or update the ensure line below).
3. Add this line to server.cfg AFTER es_extended and ox_inventory:
   ensure deadisland_story

Missions and rewards:
Part 1 - James:
  Required: 50 wood
  Reward: $5000 cash + 1 rolex

Part 2 - Max:
  Required: 20 cloth + 30 scrap
  Reward: $2000 cash + 5 bread + 5 water

Part 3 - Alex:
  Required: 40 iron + 20 scrap
  Reward: $2000 cash

Part 4 - Injured Man (E marker; no ped):
  Required: 1 pistol
  Reward: 1 lootbox

Part 5 - John:
  Required: 100 gunpowder
  Reward: $2000 cash

Important:
- Item names must match ox_inventory item names exactly. If your server uses different item IDs, edit Config.Missions in config.lua.
- Missions unlock in order. A player must complete the previous part before starting the next.
- Progress is stored per player using resource KVP and survives resource/server restarts.
- Each part can be completed only once per player.
- All mission item checks and rewards are handled server-side.
- Part 4 uses a marker at vector3(226.16, 7426.81, 20.89); press E there.
- Blips are named DeadIsland Story Part 1 through Part 5.

Narrative update: Parts 2-5 have expanded cinematic dialogue and a connected mystery leading to the hidden research facility and the DEAD ISLAND project. Objectives and rewards are unchanged.
