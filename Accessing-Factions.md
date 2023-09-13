To access Eagle Factions services you need to get `EagleFactions` instance first. You can read [here](https://github.com/Aquerr/EagleFactionsAPI/wiki/Usage#accessing-eaglefactions-instance) to get to know how to get it.

# Accessing Factions

To get a faction you are interested in you can use `FactionLogic` interface.

One thing to remember is that by default **any Faction object is immutable**. To change its state you should use methods in `FactionLogic` interface.
```
FactionLogic factionLogic = eaglefactions.getFactionLogic();

// Getting faction by player. Returns Optional as player does not necessarily be in a faction.
Optional<Faction> faction = factionLogic.getFactionByPlayerUUID(playerUUID);

// Getting faction by name. Returns faction or null.
Faction faction1 = factionLogic.getFactionByName("my_faction_name");

// Getting faction by chunk. Return Optional as chunk may not be claimed by any faction.
Optional<Faction> faction2 = factionLogic.getFactionByChunk(worldUUID, chunkPosition);

// You can also loop through all factions if needed by fetching them with following
Map<String, Faction> factions = factionLogic.getFactions();
```

# Saving factions
```

```