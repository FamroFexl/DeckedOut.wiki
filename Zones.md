# Dungeon Zones

**Zones are where treasure drops, mobs spawn, clank is detected, and from which artifacts are retrieved. Zones are a key part of the dungeon, and they generally replace the functionality of dispensers, hoppers, and shriekers.**

## Components
There are several components that every zone has:
* A name, which indicates to you useful information about the zone, such as its location
* Two Coordinates define the bounds of the zone
* A level number indicates which level the zone is on
* A [Rate](https://github.com/FamroFexl/DeckedOut/wiki/Rates), which determines what the zone will do when activated.

## Types
There are several zone types that you will use when designing:
* Treasure Zones
  * Spawn treasure such as Coins, Keys, and Crowns both passively and actively.
  * Also spawn Frost Embers when they are queued.
  * This [Rate](https://github.com/FamroFexl/DeckedOut/wiki/Rates) spawns items using [The Inventory Item Format](https://minecraft.wiki/w/Player.dat_format#Item_structure) for storage.
* Clank Zones
  * These zones generate clank by checking if the player is standing in them.
  * They will only generate one clank for the period of time the player is standing in one, and will reset when the player leaves the zone.
  * The chance of generating a clank while in the zone is dependent on the number of valid blocks within that zone.
  * This [Rate](https://github.com/FamroFexl/DeckedOut/wiki/Rates) currently doesn't have a purpose.
* Mob Zones
  * Spawn mobs as the player progresses throughout the dungeon.
  * Each level's mobs will spawn when the player enters it.
  * This [Rate](https://github.com/FamroFexl/DeckedOut/wiki/Rates) spawns mobs using the <nbt> (nbt_compound_tag) format of the [Summon Command](https://minecraft.wiki/w/Commands/summon#Arguments).
* Artifact Zones
  * Determine the spot where the player's compass will ultimately drop to retrieve an artifact.
  * When the player's compass is detected on the expected block, an artifact will spawn in that block.
  * This [Rate](https://github.com/FamroFexl/DeckedOut/wiki/Rates) spawns items using [The Inventory Item Format](https://minecraft.wiki/w/Player.dat_format#Item_structure) for storage.
* The Spawn Zone
  * Only one of these zones is allowed, and it describes the dungeon entrance; i.e. where the players spawn.