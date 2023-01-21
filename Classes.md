# **[DynamicObject](https://github.com/TommS2/samp-node-streamer/wiki/Classes#dynamicobject)**

## Creation
### Parameters
`constructor(modelid: number, x: number, y: number, z: number, rx: number, ry: number, rz: number, worldid: number = -1, interiorid: number = -1, playerid: number = -1, streamdistance: number = STREAMER_OBJECT_SD, drawdistance: number = STREAMER_OBJECT_DD, areaid: number = -1, priority: number = 0)`
### Example
```ts
let x, y, z;
[x, y, z] = samp.callNative("GetPlayerPos", "iFFF", playerid, x, y, z);
const modelid = 19320; // Pumpkin modelid
const object = new DynamicObject(modelid, x, y, z, 0, 0, 0);
samp.callNative("SendClientMessage", "iis", playerid, -1, `Object ID: ${object.id}`);
```

## Getters
* DynamicObject()**.id** `Returns the ID of the object.`;
* DynamicObject()**.x** `Returns the X position of the object.`
* DynamicObject()**.y** `Returns the Y position of the object.`
* DynamicObject()**.z** `Returns the Z position of the object.`
* DynamicObject()**.rx** `Returns the X rotation of the object.`
* DynamicObject()**.ry** `Returns the Y rotation of the object.`
* DynamicObject()**.rz** `Returns the Z rotation of the object.`
* DynamicObject()**.modelid** `Returns the modelid of the object.`
* DynamicObject()**.worldid** `Returns the VirtualWorld ID of the object.`
* DynamicObject()**.interiorid** `Returns the InteriorID of the object.`
* DynamicObject()**.playerid** `Returns the ID of the player to which the item is attached (-1 if not defined).`
* DynamicObject()**.streamdistance** `Returns the streamdistance assigned to the object.`
* DynamicObject()**.areaid** `Returns the ID of the Area to wich the item is attached (-1 if not defined).`
* DynamicObject()**.vehicleid** `Returns the ID of the Vehicle to wich the item is attached (undefined if not defined)`

## Natives as methods
* DynamicObject()**.destroy()** `Destroys the current object.`
* DynamicObject()**.getPosition()** `Returns the current object position as an Array [x, y, z].`
* DynamicObject()**.setPosition(x, y, z)** `Change the object's position to the specified coordinates.`
* DynamicObject()**.getRotation()** `Returns the current object's rotation as an Array [rx, ry, rz].`
* DynamicObject()**.setRotation(rx, ry, rz)** `Change the object's rotation to the specified angles.`
* DynamicObject()**.move(x, y, z, speed, rx = -1000.0, ry = -1000.0, rz = -1000.0)** `Moves the current object to the specified coordinates with the specified speed an angles.`
* DynamicObject()**.stop()** `Stops the object's movement.`
* DynamicObject()**.isMoving()** `Checks if the object is moving. 1 = true - 0 = false`
* DynamicObject()**.attachPlayerCameraTo(playerid)** `Attach the player's camera to the object. If returns false the introduced playerid is not connected.`
* DynamicObject()**.attachToObject(attachtoid, offsetx, offsety, offsetz, rx, ry, rz, syncrotation = 1)** `Attach the object to another object with the specified parameters.`
* DynamicObject()**.attachToPlayer(playerid, offsetx, offsety, offsetz, rx, ry, rz)** `Attach the object to a player with the specified parameters. If returns false the introduced playerid is not connected.`
* DynamicObject()**.attachToVehicle(vehicleid, offsetx, offsety, offsetz, rx, ry, rz)** `Attach the objecto to a vehicle. If returns false the introduced vehicleid is not valid.`
* DynamicObject()**.setPlayerToEdit(playerid)** `Puts the player to edit the object. If returns false the introduced playerid is not connected.`
* DynamicObject()**.isMaterialUsed(materialindex)** `Checks if that MaterialIndex is being used.`
* DynamicObject()**.removeMateiral(materialindex)** `Clears the MaterialIndex.`
* DynamicObject()**.getMaterial(materialindex, modelid, txdname, texturename, materialcolor, maxtxdname = txdname.length, maxtexturename = texturename.length)** `Not specified yet.`
* DynamicObject()**.setMaterial(materialindex, modelid, txdname, texturename, materialcolor = 0)** `Not specified yet.`
* DynamicObject()**.isMaterialTextUsed(materialindex)** `Not specified yet.`
* DynamicObject()**.removeMaterialText(materialindex)** `Not specified yet.`
* DynamicObject()**.getMaterialText(materialindex, text, materialsize, fontface, fontsize, bold, fontcolor, backcolor, textalignment, maxtext = text.length, maxfontface = fontface.length)** `Not specified yet.`
* DynamicObject()**.setMaterialText(materialindex, text, materialsize, fontface = "Arial", fontsize = 24, bold = 1, fontcolor = 0xFFFFFFFF, backcolor = 0, textalignment = 0)** `Not specified yet.`

## Static functions
* IsValidDynamicObject(objectid) `Check if an object is valid through its ID. Returns true or false.`