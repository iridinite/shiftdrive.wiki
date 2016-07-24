The server and client communicate over a TCP connection. The first byte of all packets is an identifier that determines the packets functionality. Any following bytes form the payload (any additional information).

Below is a listing of all TCP packets and their function.

|ID No. |Sent By |Name                    |Payload|
|------:|--------|------------------------|-------|
|      1|C, S    |Initiate Connection     |byte (protocol version)|
|      2|S       |Lobby State             |bool (sim active) + ushort (player count) + byte (taken roles)|
|      3|C, S    |Pick Role               |(C) byte (role id); (S) byte (roles bitmask)|
|      4|C       |Ready                   |bool (ready)|
|      5|S       |Enter Game              |none|
|      6|S       |Object Update           |serialized / compressed object state|
|      7|S       |Announcement            |string (message)|
|      8|C       |Helm: Steering          |float (new bearing)|
|      9|C       |Helm: Throttle          |float (new throttle)|
|     10|C       |Helm: Engage Shift      |byte (target sector)|
|     11|C       |Weap: Toggle Shields    |bool|
|     12|C       |Weap: Set Target        |byte (mount) + ushort (target object ID)|
|     13|C       |Weap: Load Missile      |byte (mount)|
|     14|C       |Weap: Launch Missile    |byte (mount)|
|     15|C       |Engi: Set Power         |byte (system) + byte (level)|
|     16|S       |Engi: Damage Report     |string (message)|
|     17|C       |Quar: Order Crew        |byte (crew ID) + byte (x) + byte (y)|
|     18|C       |Intel: Scan Object      |ushort (object ID)|
|     19|S       |Intel: Incoming Text    |string (sender) + string (body)|
|     20|S       |Intel: Shop Info        |TBD|
|     21|C       |Intel: Send Message     |ushort (object ID) + byte (command)|
|     22|C       |Intel: Buy Item         |byte (type) + byte (slot)|