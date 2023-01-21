# Dynamic Pickups
## Creation
### Parameters
`constructor(modelid: number, type: number, x: number, y: number, z: number, worldid = -1, interiorid = -1, playerid = -1, streamdistance = DynamicPickup.STREAMER_PICKUP_SD, areaid = -1, priority = 0)`

### Example
```ts
let x, y, z;
[x, y, z] = samp.callNative("GetPlayerPos", "iFFF", playerid, x, y, z);
const pickup = new DynamicPickup(281, 0, x, y, z);
samp.callNative("SendClientMessage", "iis", playerid, -1, `Dynamic Pickup ID: ${pickup.id}`);
```

## Getters
* DynamicPickup()**.id** `Returns the pickup's ID.`
* DynamicPickup()**.x** `Returns the pickup's X coordinate.`
* DynamicPickup()**.y** `Returns the pickup's Y coordinate.`
* DynamicPickup()**.z** `Returns the pickup's Z coordinate.`
* DynamicPickup()**.type** `Returns the type of the pickup.`
* DynamicPickup()**.modelid** `Returns the modelid of the pickup.`
* DynamicPickup()**.worldid** `Returns the VirtualWorld ID of the pickup.`
* DynamicPickup()**.interiorid** `Returns the InteriorID of the pickup.`
* DynamicPickup()**.playerid** `Returns the ID of the player to which the pickup is attached (-1 if not defined).`
* DynamicPickup()**.streamdistance** `Returns the streamdistance assigned to the pickup.`
* DynamicPickup()**.areaid** `Returns the ID of the Area to wich the pickup is attached (-1 if not defined).`
* DynamicPickup()**.vehicleid** `Returns the ID of the Vehicle to wich the pickup is attached (undefined if not defined)`

## Natives as Methods
* DynamicPickup()**.destroy()** `Deletes the current pickup.`

## Static functions
* DynamicPickup**.IsValidDynamicPickup(pickupid)** `Check if the pickupid exists. Returns true or false.`