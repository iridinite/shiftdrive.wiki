This page describes the development goals and architecture of the game. Much of it isn't set in stone, but the idea is that this design document gives the reader a good idea of what the game should be and what gameplay looks like.

### Core Concept
ShiftDrive is a networked multiplayer game: several players connect over LAN or Internet. The players control a spaceship together. Each player takes a separate role in the ship. These are:

* [Helmsman](Consoles#helmsman): controls flight and operates the Shift Drive. The helm can see a tactical map showing the surroundings of the ship. They can steer and throttle the ship.
* [Weapons](Consoles#weapons): controls the ship’s weapon array. They see a tactical map like Helm's, where they can target other ships and fire upon them.
* [Engineering](Consoles#engineering): controls power flow. Increasing power to subsystems improves their performance, but there's a very limited power supply to work with, so Engineering has to make choices.
* [Quartermaster](Consoles#quartermaster): controls crew movements and cargo hold.
* [Intelligence](Consoles#intelligence): controls scanners and communications.
* [Captain](Consoles#captain): instructs all crew; does not interact with the game directly.

The goal of the game is, mainly, to survive. You can defend friendly installations and seek out enemies, upgrade your ship, or follow quests and stories in scripted missions.

### Star Systems
A game world is divided into star systems. Each system has a beacon in it. The ship's Shift Drive allows for jumping between beacons.

Some systems are inhabited and may have starports, some do not. Encounters in a sector include:

* Stations – either friendly or hostile – which refuel, repair and resupply allies. They may offer trade goods, ship upgrades and weapon modules.
* Ships – either friendlies or hostile. Combat-capable vessels will defend friendly stations and attack hostiles. Haulers could simply run trade routes between two systems. Civilian ships are just kind *there*, or are on their way somewhere. Merchants could offer specialized goods, at better or worse prices.
* A sector may also have terrain and environmental hazards of some kind (see below).

Encounters can be simply as-is – a collection of ships – but the game will also include scripted events to spice things up. These scripts are to be written in Lua, allowing easy additions and modifications.

### Ships
These are the subsystems present in a ship. All subsystems draw power from the Reactor and are rendered inoperable without it (if fuel runs out).

* **Reactor** converts fuel cells to energy, powering the ship. If destroyed, it detonates, instantly destroying the ship.
* **Engines** propel a ship forward and are required to perform a Shift Jump.
* **Shift Drive** allows a ship to jump to another beacon.
* **Shields** protect a ship from incoming attacks, mitigating or absorbing damage.
* **Weapons** provide offense, allowing attacks on other vessels.
* **Life-Support** regulates oxygen on the ship. If disabled, oxygen drains, killing the crew if it runs out completely (in the case of the player ship, that’s a game-over).
* **Sensors** show the locations of objects in the sector, allow the scanning of ships in the sector, and reveal weaknesses in hostile ships. Only present in player ships.
* **Uplink** enables communication with other vessels. Only present in player ships.

All ships have a layout with a grid system. The ship is built from a set of rooms - 2x2, 1x2 or 2x3 grid cells - connected by corridors 1 cell wide, or connected by other rooms. Each room can optionally host one of the subsystems listed above.

### Economy
The universal currency is the Credit. (Might come up with a better name later.) Traveling merchants offer goods in exchange for Credits, and vice versa. Goods available at stations and merchants include fuel cells, missile ammunitions, weapon modules and trade goods.

The Intelligence console does all the interaction with the store. No other player console has access to the shop inventory. Fuel Cells and Missiles are primarily obtained from stations and merchants, but can also be gained as loot from encounters. Trade goods are special items that simply take up cargo space and can be re-sold elsewhere, at another merchant or possibly for a quest / encounter.

[Weapon modules](weapons), no matter their origin, have a chance of having special qualities. Such a variation has a 25% chance to be positive, 50% to be neutral, and 25% chance to be negative. A positive variation improves two stats (i.e. damage, cooldown, power draw). A neutral variation improves one stat and decreases one stat. A negative variation improves one stat, but decreases two. Prices change accordingly.

The player-controlled ship's reactor runs on hydrogen fuel cells. The ship stores a number of fuel cells on board, and the reservoir holds one 'active' fuel cell at any one time. Ship systems draw power from the reservoir through the Reactor, depleting its fuel cell over time. If the reservoir is drained, a fuel cell from storage is expended to replace the old one, thereby refilling the reservoir. If all fuel runs out, the Reactor shuts down. Notably, this disables Life-Support and will kill the crew; so that's a game-over.

AI-controlled ships do not need or use fuel (even though they have a Reactor) simply because that would add an unnecessary level of complexity to the AI logic.

### Environmental Hazards
* **Asteroid fields** are simply an obstruction, damaging a ship upon contact.
* **Nebulae** block sensors, hiding anyone who is inside from long-range scanners.
* **Black holes** are very dangerous, pulling in all nearby objects and destroying anything that gets too close to its gravitational center.
* **Plasma storms** happen only in nebulae and overload a ship’s core fusion plant, causing systems to operate at half capacity.
* **Mine fields** are a simple hazard, detonating when a ship is in close proximity.
* **Ice fields** are much like asteroid fields, except less dense. Because radiation reflects off the ice, background radiation is off the charts: scan speed is halved and communications are disrupted.
