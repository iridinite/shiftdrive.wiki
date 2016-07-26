# Destroy All
In this game mode, the players begins with a mediocre ship. They will upgrade it throughout the level. Their objective is to destroy all enemies in the level. The levels will be randomly generated as will the encounters with every sector.

### Sectors
The level will consist of a certain amount of sectors (15 for example). These sectors are separate levels in connected to each other by warp jumps (2 or 3 connections per sector). Traveling back and forth from sectors is possible. Every sector will have something in it. Enemies, traders, natural hazards, a base, wrecks, etc. The starting sector will always have a friendly base. The players can refuel, repair and restock before venturing out again.

* Intelligence will be able to confirm a lot of information about each sector. Enemy activity, enemy or friendly bases, certain natural hazards. But not everything, stealth enemies, traders, wrecks, certain natural hazards.

* Helms must travel to the edge of a sector to be able to warp to another sector. Intelligence must give the direction in which to travel to the next sector.

### Encounters

**Enemies**
* Hostile enemies will attack the player immediately.
* They will taunt the player ship.
* They count towards victory conditions.

**Stealth enemies**
* Not visible on intelligence sector map.
* Hostile enemies will wait for the player to come close and then attack.
* They will then taunt the player.
* They count towards victory conditions.

**Pirates**
* They will open communication with intelligence and demand a X amount of credits, fuel, ammo, fuel cells.
* They will flee if the player is visibly way stronger.
* They will engage if the player refuses their demands, move to much distance, attacks them or takes to long to respond.
* They will disengage if the pirate is at 50% hull.

**Stealth Pirates**
* Not visible on intelligence sector map.
* They will open communication with intelligence and demand a X amount of credits, fuel, ammo, fuel cells.
* They will flee if the player is visibly way stronger.
* They will engage if the player refuses their demands, move to much distance, attacks them or takes to long to respond.
* They will disengage if the pirate is at 50% hull.

**Asteroid Fields**
* May be in combination with any other encounter except enemy bases and friendly bases.
* Blocks projectiles.
* Damages ships with a linear relation in speed and damage. Counts as kinetic damage.

**Icy Fields**
* May be in combination with any other encounter except enemy bases and friendly bases.
* Treats scanners as being 50% more damaged than it actually is for the purpose of scanner efficiency.

**Mine (fields)**
* May be in combination with any other encounter except enemy bases and friendly bases.
* Mines are invisible for Helms but visible for Intelligence.
* If Intelligence scans the mines, they become visible for Helms.
* AI will avoid mines at all costs.
* If a ship comes too close to a mine, it explodes for massive damage.

**Nebulae**
* Is visible on the sector map without being scanned.
* If Intelligence scans this sector, he will get no further information.
* May be in combination with any other encounter except plasma storms, enemy bases and friendly bases.
* If in combination with **Enemies** or **pirates** the encounter will use the stealth rules.
* The **scanners** room is deactivated.

**Plasma Storms**
* Is visible on the sector map without being scanned.
* May be in combination with asteroid fields and icy fields.
* Randomly deals damage to the player ship. First the shields, then random rooms. The damage is thermal.
* If the shields are damaged, there is a small change that the shields room will be disable for a couple of seconds.

**Hostile base**
* The base will taunt the player immediately.
* Players are out of range of the bases weapons.
* Sends out fighters to attack the player.

**Trader**
* Player can refuel, repair and restock.
* Player have a small selection of weapons and enhancements.

**Friendly Base**
* Player can refuel, repair and restock.
* Player have a wide selection of weapons and enhancements.
