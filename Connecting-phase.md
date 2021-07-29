"Connecting phase" occurs when the Terraria client connects to the server. On server and client have fields to save state of the phase.

`Netplay.Clients[this.whoAmI].State` used to store remote client connection state (this state is stored on server, not client itself), used to control send and receive packet with proper op-code at proper time. It maybe set with following values:
* `0`, newly created connection.
* `-1`, only enter this state if server is password protected, or in other words, server is waiting for `SendPassword = 38` packet from remote client.
* `1`, server receives `Connect = 1` or `SendPassword = 38` packet from remote client.
* `2`, if remote client's current state is `1`, and server receives `RequestWorldInfo = 6` packet.
* `3`, if remote client's current state is `2`, and server receives `RequestTileData = 8` packet.
* `10`, if remote client's current state is `3`, and server receives `SpawnPlayer = 12` packet.

`Netplay.Connection.State` used to remote server connection state, this state is stored on client itself. It maybe set with following values:
* `0`: Default value.
* `1`: Transition from `0`, status text on screen is "Found Server", send `Connect = 1` packet.
* `2`: Transition from `1` when client receives `SetPlayerSlot = 3` packet, status text on screen is "Send player data".  
If current player id different from received player id (in case transitions between servers occur - done by game coordinator), client will still accept new player id, and do neccessary things to move current to new slot in `Main.player` array.  
    * Client sends character information with `SyncPlayer = 4` packet.
    * Client sends UUID with `ClientUUID = 68` packet.
    * Client sends character health with `PlayerHealth = 16` packet.
    * Client sends character mana with `PlayerMana = 42` packet.
    * Client sends character buffs with `PlayerBuffs = 50` packet.
    * Client sends all player inventory to server with `InventorySlot = 5` packets.
    * Client send `RequestWorldInfo = 6` to request world information from server.

    After all, change state from `2` to `3`, if the current state is `2`.  
    (See in MessageBuffer.GetData | case 3)

* `3`: Transition from `2`, status text on screen is "Requesting world information".  
In this state, client is waiting for `ResponseWorldInfo = 7` packet from server, and will read world information from the packet when it arrives.  
After all, change state from `3` to `4`, if the current state is `3`.  
(See in MessageBuffer.GetData | case 7)
* `4`: Transition from `3`. Clear the current world map, prepare to load new map and transit to state `5`.
* `5`: Transition from `4`. Wait until world map is cleared, then client will transit to state `6` and request tiles around spawn area by sending `RequestTileData = 8` packet to server.
* `6`: Transition from `5`. Status text is "Requesting tile data ...". Via `StatusText = 9` packet received from server, client will show default or custom status text, e.g. "_Receiving tile data_ ..."). When percent reach 100%, status text will change to "Complete!".
* `10`: Transition from `6` when client receives `StartPlaying = 49` packet from server. Client enters game world, spawns character, and send `SpawnPlayer = 12` packet to server.

Reading decompiled source code of the `Terraria.MessageBuffer` class, in the GetData method:
* A constraint (an if statement) stating that when client state (stored on the server in `Netplay.Clients[this.whoAmI].State`) less than 10 (not equal to 10), only following packet op-codes will be accepted, otherwise clients will be booted with the reason "Invalid operation at this state.":
    * Connect = 1,
    * Disconnect = 2,
    * SetPlayerSlot = 3,
    * SyncPlayer = 4,
    * InventorySlot = 5,
    * RequestWorldInfo = 6,
    * ResponseWorldInfo = 7,
    * RequestTileData = 8,
    * StatusText = 9,
    * TitleSection = 10,
    * FrameSection = 11,
    * SpawnPlayer = 12,
    * SocialHandshake = 93,
    * PlayerHealth = 16,
    * PlayerMana = 42,
    * PlayerBuffs = 50,
    * SendPassword = 38,
    * ClientUUID = 68

|Client|Server|
|---|---|
|Remote server connection state transits to `1`.||
|`Connect = 1`||
||Remote client connection state transits to `1`.|
||`SetPlayerSlot = 3`|
|Remote server connection state transits to `2`.||
|`SyncPlayer = 4`||
|`ClientUUID = 68`||
|`PlayerHealth = 16`||
|`PlayerMana = 42`||
|`PlayerBuffs = 50`||
|`InventorySlot = 5 []`||
|`RequestWorldInfo = 6`||
|Remote server connection state transits to `3`.||
||Remote client connection state transits to `2`.|
||`ResponseWorldInfo = 7`|
|Remote server connection state transits to `4`.||
|Remote server connection state transits to `5`.||
|Remote server connection state transits to `6`.||
|`RequestTileData = 8`||
||Remote client connection state transits to `3`.|
||`StatusText = 9`|
||`TitleSection = 10 [], FrameSection = 11 []`|
||`SyncItem = 21 []` |
||`ItemOwner = 22 []`|
||`SyncNPC = 23 []`|
||`SpawnProjectTile = 27 []`|
||`NPCKillCountDeathTally = 83 []`|
||`StartPlaying = 49`|
||`TileCounts = 57`|
||`ResponseWorldInfo = 7`|
||`MoonLordCountDown = 103`|
||`UpdateTowerShieldStrengths = 101`|
||`SyncCavernMonsterType = 136`|
|_After receives `StartPlaying = 49`_||
|Remote server connection state transits to `10` (after received `StartPlaying = 49`).||
|`SpawnPlayer = 12`||
||Remote client connection state transit to `10`.|
||Many packets are used to sync are sending now.|
||`FinshedConnectingToServer = 129`|

When switching between servers, _connection state of remote client_ on server will be updated to 0, but _connection state of remote server_ on client will be unchanged (client does not automatically have awareness about the switching).  
This situation is the reason causes client and server out of sync connection state, remote client connection state can not reach to `10` and client will be booted out of server in connecting phase because of sending some packets are not allowed when remote client connection state less than `10` (see constraint about packet op-codes when remote client connection state has not entered `10` yet).

Game developers may design source code to support switching, but game coordinator still need some workarounds to help client work properly.  
Game coordinator must manually send following packets to server on behalf of client:
|Packet|Condition|
|---|---|
|`Connect = 1`|When switching occurs.|
|`RequestTileData = 8`|Immediately after `ResponseWorldInfo = 7` is send by server.|
|`SpawnPlayer = 12`|Immediately after `StartPlaying = 49` is send by server.|

* Before sending packet `Connect = 1`, add a filter to only allow some allowed packet op-codes from client pass through to server (see describe about the packet op-code constraint on remote client connection state).
* After sending packet `SpawnPlayer = 12`, remove the added filter, allow all packets pass through.
