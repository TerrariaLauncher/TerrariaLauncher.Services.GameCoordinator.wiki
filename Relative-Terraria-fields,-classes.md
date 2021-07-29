There are some important fields relative to game networking mechanism:
* `Main.netMode = 1`, running as client mode.
* `Main.netMode = 2`, running as server mode.

`Terraria.MessageBuffer` class is used as a buffer Terraria packets, it has separate read buffer and write buffer for incoming and outgoing packets, respectively.
* Method `GetData` is used to process incoming packets.

`Terraria.NetMessage` class is used to create outgoing packets. Internally, it creates 257 instances of `Terraria.MessageBuffer`, for 257 players, respectively.
* Method `SendData` is used to create outgoing packets.

There are 257 players, from 0 to 256, these numbers also refer to player's ids; 0 - 255 are remote players, 256 is a special player - server player. Each player has a `MessageBuffer` instance, with `this.whoAmI` field will have a value set to the player's id that instance linked to.
