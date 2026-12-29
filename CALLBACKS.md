# Callbacks

Players can use World Code in custom worlds get functions they've written to run when game events happen. These special functions are called callbacks. The world code can be viewed by pressing F8 by default. Initially the world code will have this comment, which can be removed:

```text
tick onClose onPlayerJoin onPlayerLeave onPlayerJump onRespawnRequest
playerCommand onPlayerChat onPlayerAttemptChangeBlock onPlayerChangeBlock
onPlayerDropItem onPlayerPickedUpItem onPlayerSelectInventorySlot
onBlockStand onBlockStandStart onBlockStandStop onPlayerAttemptCraft
onPlayerCraft onPlayerAttemptOpenChest onPlayerOpenedChest
onPlayerMoveItemOutOfInventory onPlayerMoveInvenItem onPlayerMoveItemIntoIdxs
onPlayerSwapInvenSlots onPlayerMoveInvenItemWithAmt onPlayerAttemptAltAction
onPlayerAltAction onPlayerClick onPlayerClickUp onClientOptionUpdated
onMobSettingUpdated onInventoryUpdated onChestUpdated
onWorldAttemptChangeBlock onWorldChangeBlock onCreateBloxdMeshEntity
onEntityCollision onPlayerAttemptSpawnMob onWorldAttemptSpawnMob
onPlayerSpawnMob onWorldSpawnMob onWorldAttemptDespawnMob onMobDespawned
onPlayerAttemptSpawnVehicle onWorldAttemptSpawnVehicle onPlayerSpawnVehicle
onWorldSpawnVehicle onVehicleDespawned onEntityDeleted onPlayerAttack
onPlayerDamagingOtherPlayer onPlayerDamagingMob onMobDamagingPlayer
onMobDamagingOtherMob onAttemptKillPlayer onPlayerKilledOtherPlayer
onMobKilledPlayer onPlayerKilledMob onMobKilledOtherMob onPlayerPotionEffect
onPlayerReceivingKnockback onPlayerDamagingMeshEntity onPlayerBreakMeshEntity
onPlayerUsedThrowable onPlayerThrowableHitTerrain onTouchscreenActionButton
onTaskClaimed onChunkLoaded onPlayerRequestChunk onItemDropCreated
onPlayerStartChargingItem onPlayerFinishChargingItem onPlayerAttemptFish
onPlayerSucceededFishCatch onPlayerFailedFishCatch onPlayerFinishQTE
onPlayerToggledShopMenu onPlayerPlayedEmote onPlayerEnteredVehicle
onPlayerExitedVehicle onPlayerBoughtShopItem onPlayerPressedButton
onPlayerReleasedButton onUiRequestResponded doPeriodicSave

To use a callback, just assign a function to it in the world code!
tick = () => {}			 or			 function tick() {}
```

You can use `api.setCallbackValueFallback("callbackName", defaultValue)` to set a default value to be returned by your callback code if it throws an error.

## doPeriodicSave
Called every so often.

You should save custom db values/s3 objects here.

Persisted items ARE saved on graceful shutdown (e.g. uncaught error, update, etc),

but this helps prevent large data-loss on non-graceful shutdowns.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|









## onAttemptKillPlayer
Called when a player is about to be killed

Return "preventDeath" to prevent the player from being killed

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| killedPlayer | `PlayerId` | The id of the player being killed |
| attackingLifeform | `LifeformId` | The optional id of the lifeform attacking the player |


### Returns:
`void \| "preventDeath"`











## onBlockStand
Called when a player stands on a block

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that stood on the block |
| x | `number` | The x coordinate of the block that was stood on |
| y | `number` | The y coordinate of the block that was stood on |
| z | `number` | The z coordinate of the block that was stood on |
| blockName | `BlockName` | The name of the block that was stood on |








## onBlockStandStart
Called when a player enters a block. Only called once per block until the player leaves the block.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that entered the block |
| x | `number` | The x coordinate of the block that was entered |
| y | `number` | The y coordinate of the block that was entered |
| z | `number` | The z coordinate of the block that was entered |
| blockName | `BlockName` | The name of the block that was entered |








## onBlockStandStop
Called when a player leaves a block. Stepping from one block onto another calls onBlockStandStart for the new block first and onBlockStandStop for the old one after it, so check blockName (or x, y, z) before undoing what onBlockStandStart did, or stepping onto the block you care about cancels it at once.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that left the block |
| x | `number` | The x coordinate of the block that was left |
| y | `number` | The y coordinate of the block that was left |
| z | `number` | The z coordinate of the block that was left |
| blockName | `BlockName` | The name of the block that was left |








## onChestUpdated
Called when a chest is updated by a player

x, y, z, will be null if isMoonstoneChest is true

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| initiatorEId | `PlayerId` | The id of the player who updated the chest |
| isMoonstoneChest | `boolean` | Whether the chest is a moonstone chest |
| x | `number \| null` | The x coordinate of the chest |
| y | `number \| null` | The y coordinate of the chest |
| z | `number \| null` | The z coordinate of the chest |








## onChunkLoaded
Called when a chunk is first loaded

API Methods that modify the chunk like setBlock cannot be used here to make

persisted changes, and will introduce client-server desync most cases,

but might have some creative uses if you know what you're doing.

For most use cases, consider using another callback e.g. tick.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| chunkId | `string` | The id of the chunk being loaded |
| chunk | `LoadedChunk` | The chunk being loaded, which can be modified by this callback  * For world code callbacks this value will always be null. |
| wasPersistedChunk | `boolean` | Whether the chunk was persisted |








## onClientOptionUpdated
Called when a client option is updated

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player whose option was updated |
| option | `ClientOption` | The option that was updated |
| value | `any` | The new value of the option, always null for custom code |








## onClose
Called when the lobby is shutting down

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| serverIsShuttingDown | `boolean` | Whether the server is shutting down |








## onCreateBloxdMeshEntity
Called when a mesh entity is created

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` | The id of the mesh entity |
| type | `string` | The type of mesh entity |
| initiatorId | `EntityId \| null` | The id of the entity that created the mesh entity, if any |








## onEntityCollision
Called when a entity collides with another entity

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` | The id of the entity |
| otherEId | `EntityId` | The id of the other entity |








## onEntityDeleted
Called when any non-player entity is deleted, after any type specific callback such as "onMobDespawned".

Not called when an item drop is picked up or expires, or when a throwable expires or hits something.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` | The id of the entity deleted |
| entityType | `EntityType` | What the entity was: for a mob, its mob type (e.g. "Draugr Zombie"), never "mob"; "Item" for an item drop |








## onInventoryUpdated
Called when a player's inventory is updated

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player whose inventory was updated |








## onItemDropCreated
Called when an item drop is created

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| itemEId | `EntityId` | The id of the item drop |
| itemName | `string` | The name of the item dropped |
| itemAmount | `number` | The amount dropped |
| x | `number` | The x coordinate of the item drop |
| y | `number` | The y coordinate of the item drop |
| z | `number` | The z coordinate of the item drop |








## onMobDamagingOtherMob
Called when a mob is damaging another mob

Return "preventDamage" to prevent damage

Return number to change damage dealt to that amount

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| attackingMob | `MobId` | the id of the mob attacking |
| damagedMob | `MobId` | the id of the mob being damaged |
| damageDealt | `number` | the amount of damage dealt |
| withItem | `string` | the item used to attack |
| damageInfo | `DamageInfo` | what dealt the hit: a melee swing, an explosion, a projectile, etc. |


### Returns:
`number \| void \| "preventDamage"`











## onMobDamagingPlayer
Called when a mob is damaging a player

Return "preventDamage" to prevent damage

Return number to change damage dealt to that amount

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| attackingMob | `MobId` | the id of the mob damaging the player |
| damagedPlayer | `PlayerId` | the id of the player being damaged |
| damageDealt | `number` | the amount of damage dealt |
| withItem | `string` | the item used to attack |
| damageInfo | `DamageInfo` | what dealt the hit: a melee swing, an explosion, a projectile, etc. |


### Returns:
`number \| void \| "preventDamage"`











## onMobDespawned
Called when a mob is gone for any reason: killed, despawned by the world, or removed by code. Use it to know when mobs you spawned are dead.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` | The id of the mob despawned |








## onMobKilledOtherMob
Called when a mob kills another mob

Return "preventDrop" to prevent the mob from dropping items

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| attackingMob | `MobId` | The id of the mob attacking |
| killedMob | `MobId` | The id of the mob killed |
| damageDealt | `number` | The amount of damage dealt |
| withItem | `string` | The item used to attack |


### Returns:
`void \| "preventDrop"`











## onMobKilledPlayer
Called when a mob kills a player

Return "keepInventory" to not drop the player's inventory

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| attackingMob | `any` | The id of the mob attacking |
| killedPlayer | `any` | The id of the player killed |
| damageDealt | `any` | The amount of damage dealt |
| withItem | `any` | The item used to attack |


### Returns:
`void \| "keepInventory"`











## onMobSettingUpdated
Called when a mob setting is updated

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` | The id of the mob whose setting was updated |
| setting | `MobSetting` | The setting that was updated |
| value | `any` | The new value of the setting |








## onPlayerAltAction
Called when player completes an alt action. Right click, the interact bind (E by default) and a mobile tap all arrive here; a left click does not, so this is the callback to use for anything a player should have to choose to do rather than trigger by swinging.

Keeps firing while the input is held, roughly every 50-150ms. That is harmless for anything idempotent, but an interaction that grants an item, charges a currency or advances a conversation has to swallow the repeats itself - open shops with toggle off, and debounce the rest per player.

The co-ordinates will be undefined if there is no targeted block (and block will be "Air")

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player completing the alt action |
| x | `number` | The x coordinate of the targeted block |
| y | `number` | The y coordinate of the targeted block |
| z | `number` | The z coordinate of the targeted block |
| block | `BlockName` | The name of the targeted block |
| targetEId | `EntityId \| null` | The id of the targeted entity |








## onPlayerAttack
Called when a player attacks another player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `string` | The id of the player attacking |








## onPlayerAttemptAltAction
Called when player alt actions (right click on pc).

The co-ordinates will be undefined if there is no targeted block (and block will be "Air")

Some actions can be prevented by returning "preventAction",

but this may not work as well for certain actions which the game client predicts to succeed -

test it to see if it works for your use case, feel free to report any broken ones.

Crafting stations (Workbench, Furnace, Artisan Bench, Potion Table, Salvaging Table, Enchanting Tables) and the Iron Chest's

passkey screen open on the player's device straight away, so preventing one closes it again a moment later.

To stop players sleeping in beds, return "preventAction" when `block` is a bed; that also stops them setting their respawn point with it.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player attempting the alt action |
| x | `number` | The x coordinate of the targeted block |
| y | `number` | The y coordinate of the targeted block |
| z | `number` | The z coordinate of the targeted block |
| block | `BlockName` | The name of the targeted block |
| targetEId | `EntityId \| null` | The id of the targeted entity |


### Returns:
`void \| "preventAction"`











## onPlayerAttemptChangeBlock
Called before a player changes a block.

Return "preventChange" to stop it. Then onPlayerChangeBlock will not run.

Growing EZ placements validate at request time and again at completion; keep validation free of rewards or charges.

When placing, fromBlock is Air, or the slab a matching slab completes. When breaking, toBlock is Air.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player trying to change the block |
| x | `number` | The block's x coordinate |
| y | `number` | The block's y coordinate |
| z | `number` | The block's z coordinate |
| fromBlock | `BlockName` | The current block |
| toBlock | `BlockName` | The proposed block |
| droppedItem | `BlockName \| null` | The item that would drop |
| fromBlockInfo | `MultiBlockInfo` | The current multiblock info |
| toBlockInfo | `MultiBlockInfo` | The proposed multiblock info |


### Returns:
`void \| "preventChange"`











## onPlayerAttemptCraft
Called when a player attempts to craft an item

Return "preventCraft" to prevent a craft from happening

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that is attempting to craft the item |
| itemName | `string` | The name of the item that is being crafted |
| craftingIdx | `number` | The index of the used recipe in the item's recipe list |
| craftTimes | `number` | The number of times the craft recipe is used at once (e.g. shift held while crafting) |


### Returns:
`void \| "preventCraft"`











## onPlayerAttemptFish
Called once when a fishing hook first enters water. Coordinates are the bob's position at water entry.

Return "preventFish" to cancel, or { caughtItemName?, biteDelayMs?, qte? } to select the fish and override the rod's bite delay

and nine-second timed-click QTE. Default delays are Rusty 7–9 seconds, Sturdy 5–7, and Carbon/other rods 2–4.

The selected fish is fixed for the attempt; omitting caughtItemName uses the engine's default fish selection.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| rodName | `string` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |


### Returns:
`void \| FishingAttemptOptions \| "preventFish"`











## onPlayerAttemptOpenChest
Called when a player attempts to open a chest

Return "preventOpen" to prevent the player from opening the chest

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that is attempting to open the chest |
| x | `number` | The x coordinate of the chest that the player is attempting to open |
| y | `number` | The y coordinate of the chest that the player is attempting to open |
| z | `number` | The z coordinate of the chest that the player is attempting to open |
| isMoonstoneChest | `boolean` | Whether the chest is a moonstone chest |
| isIronChest | `boolean` | Whether the chest is an iron chest |


### Returns:
`void \| "preventOpen"`











## onPlayerAttemptSpawnMob
Called when a player attempts to spawn a mob, e.g. using a spawn orb.

Return "preventSpawn" to prevent the mob from spawning.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player |
| mobType | `MobType` | The type of mob |
| x | `number` | The potential x coordinate of the mob |
| y | `number` | The potential y coordinate of the mob |
| z | `number` | The potential z coordinate of the mob |


### Returns:
`void \| "preventSpawn"`











## onPlayerAttemptSpawnVehicle
Called when a vehicle is spawned on a player's behalf.

Return "preventSpawn" to prevent the vehicle from spawning.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player |
| vehicleType | `MeshEntityVehicleType` | The type of vehicle |
| x | `number` | The potential x coordinate of the vehicle |
| y | `number` | The potential y coordinate of the vehicle |
| z | `number` | The potential z coordinate of the vehicle |


### Returns:
`void \| "preventSpawn"`











## onPlayerBoughtShopItem
Called after a player successfully buys a shop item

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that bought the item |
| categoryKey | `ShopCategoryKey` | The shop category key |
| itemKey | `ShopItemKey` | The shop item key |
| item | `BoughtShopItem` | The resolved shop item (with per-player overrides applied, internal properties stripped) |
| userInput | `string` | The user input provided, if the item has a userInput config |








## onPlayerBreakMeshEntity
Called when a player breaks a mesh entity, only one the player's canAttack setting allows

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player breaking the mesh entity |
| entityId | `EntityId` | The id of the mesh entity being broken |








## onPlayerChangeBlock
In World Code, called once after all attempt callbacks allow a player block change, before the block is set.

The current block and its data are still available. Return "preventChange" to cancel the request.

Return "preventDrop" to stop the engine item drop, or [x, y, z] to set its position.

Drop returns do not skip built-in validation or change notifications; any "preventDrop" takes precedence over a position.

A block written here with api.setBlock is preserved, with normal drops/inventory charges unless the request is cancelled.

Cancellation does not undo your own script effects. Built-in change effects run after this callback.

For growing EZ placements this runs at request time only; completion validates again without repeating this callback.

Writing the target yourself completes that EZ request immediately, without delayed growth or a growth refund.

Native games/plugins receive uninterrupted before-commit notifications and must veto in onPlayerAttemptChangeBlock.

When placing, fromBlock is Air, or the slab a matching slab completes. When breaking, toBlock is Air.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that changed the block |
| x | `number` | The x coordinate of the block that was changed |
| y | `number` | The y coordinate of the block that was changed |
| z | `number` | The z coordinate of the block that was changed |
| fromBlock | `BlockName` | The old block that was replaced |
| toBlock | `BlockName` | The new block that was placed |
| droppedItem | `BlockName \| null` | The item that was dropped |
| fromBlockInfo | `MultiBlockInfo` | The info of the old block that was replaced |
| toBlockInfo | `MultiBlockInfo` | The info of the new block that was placed |
| dropsPrevented | `boolean` | Whether earlier notifications prevented drops; false during World Code validation |


### Returns:
`void \| "preventChange" \| "preventDrop" \| [number, number, number]`











## onPlayerChat
Called when a player sends a chat message

Return false or null to prevent the broadcast of the message.

Return a string or CustomTextStyling to add a prefix to message.

Return for most flexibility: an object where keys are playerIds -

the value for a playerId being false means that player won't receive the message. Every player needs a key: one left out doesn't receive it either, so give the players who should see it {} (or a prefixContent).

Otherwise playerId values should be an object with (optional) keys

prefixContent and chatContent to modify the prefix and the chat.

CustomTextStyling[] prefixContent is expected, e.g. [["prefix"]] or [[{ str: "prefix" }]]. A colour goes inside style: [[{ str: "[Red]", style: { color: "red" } }]]; any other key makes the whole return value invalid, and the message goes to everyone.

World code is not permitted to specify chatContent, it will be ignored.

A message world code sends while handling the chat that shows the player's name and their message, e.g. "Bob: hi" or "hi there - Bob", counts as their chat: players who ignore them don't get it, and others can report it as their chat or as the game's message. Text of two or more words and 8+ characters can sit anywhere in it; shorter text must end it, straight after the name.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that sent the message |
| chatMessage | `string` | The message that the player sent |
| channelName | `string` | The name of the channel that the message was sent in |


### Returns:
`boolean \| void \| ChatTags \| OnPlayerChatObjectResponse`











## onPlayerClick
Called when a player clicks

Don't have important functionality depending on wasAltClick,

as it'll always be false for touchscreen players.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player clicking |
| wasAltClick | `boolean` | Whether the click was an alt click (e.g. right click |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |
| block | `BlockName` |  |
| targetEId | `EntityId \| null` |  |








## onPlayerClickUp
Called when a player releases a click (mouse-up on desktop, touch-end on mobile).

Fires for both primary and secondary click releases.

Keep in mind wasAltClick will always be false for touchscreen players.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player releasing click |
| wasAltClick | `boolean` | Whether the released click was an alt click (e.g. right click |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |
| block | `BlockName` |  |
| targetEId | `EntityId \| null` |  |








## onPlayerCraft
Called when a player crafts an item

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that crafted the item |
| itemName | `string` | The name of the item that was crafted |
| craftingIdx | `number` | The index of the used recipe in the item's recipe list |
| recipe | `RecipesForItem[number]` | The recipe that was used to craft the item |
| craftTimes | `number` | The number of times the craft recipe is used at once (e.g. shift held while crafting) |








## onPlayerDamagingMeshEntity
Called when a player is damaging a mesh entity. A melee hit only counts on one the player's canAttack setting allows

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player damaging the mesh entity |
| damagedId | `EntityId` | The id of the mesh entity being damaged |
| damageDealt | `number` | The amount of damage dealt |
| withItem | `string` | The item used to attack |








## onPlayerDamagingMob
Called when a player is damaging a mob

Return "preventDamage" to prevent damage

Return number to change damage dealt to that amount

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player damaging the mob |
| mobId | `MobId` | The id of the mob being damaged |
| damageDealt | `number` | The amount of damage dealt |
| withItem | `string` | The item used to attack |
| damagerDbId | `PlayerDbId` | The database id of the player attacking |
| damageInfo | `DamageInfo` | What dealt the hit: a melee swing, an explosion, a projectile, etc. |


### Returns:
`number \| void \| "preventDamage"`











## onPlayerDamagingOtherPlayer
Called when a player is damaging another player

Return "preventDamage" to prevent damage

Return number to change damage dealt to that amount

Sometimes the damager will have left the game (e.g. spikes placer);

in this case, attackingPlayer will be the damagedPlayer,

but we pass damagerDbId for use cases where it's important.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| attackingPlayer | `PlayerId` | The id of the player attacking |
| damagedPlayer | `PlayerId` | The id of the player being damaged |
| damageDealt | `number` | The amount of damage dealt |
| withItem | `string` | The item used to attack |
| bodyPartHit | `LifeformBodyPart` | The body part hit |
| damagerDbId | `PlayerDbId` | The database id of the player attacking |
| damageInfo | `DamageInfo` | What dealt the hit: a melee swing, an explosion, a projectile, etc. |


### Returns:
`number \| void \| "preventDamage"`











## onPlayerDropItem
Called when a player drops an item

Return "preventDrop" to prevent the player from dropping the item at all.

Return "allowButNoDroppedItemCreated" to allow discarding items without dropping them.

If api.setItemSlot, here or in onItemDropCreated for this drop, leaves the dropping player's slot at fromIdx holding something other than it held when the drop began, the slot stays as you set it and the dropped item is not removed from it.

If that slot ends up holding what it held when the drop began, or you only set another slot or another player's slot, the dropped item is still removed from it.

With "allowButNoDroppedItemCreated", any api.setItemSlot on that slot leaves it as you set it.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that dropped the item |
| x | `number` | The x coordinate of the item that was dropped |
| y | `number` | The y coordinate of the item that was dropped |
| z | `number` | The z coordinate of the item that was dropped |
| itemName | `ItemName` | The name of the item that was dropped |
| itemAmount | `number` | The amount of the item that was dropped |
| fromIdx | `number` | The index of the item that was dropped from the player's inventory |


### Returns:
`void \| "preventDrop" \| "allowButNoDroppedItemCreated"`











## onPlayerEnteredVehicle
Called when a player enters a vehicle

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that entered the vehicle |
| vehicleType | `MeshEntityVehicleType` | The type of the vehicle |
| vehicleEId | `EntityId` | The id of the vehicle |








## onPlayerExitedVehicle
Called when a player exits a vehicle

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that exited the vehicle |
| vehicleType | `MeshEntityVehicleType` | The type of the vehicle |
| vehicleEId | `EntityId` | The id of the vehicle |








## onPlayerFailedFishCatch
Called after the fishing QTE fails or its time window expires, after removing the bob/session.

Coordinates are the fishing position captured at water entry. Retracting, switching rods, dying, and leaving cancel silently.

caughtItemName is the item selected for the failed attempt; no reward is given.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| rodName | `string` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |
| caughtItemName | `ItemName` |  |








## onPlayerFinishChargingItem
Called when a player finishes charging an item

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player charging the item |
| used | `boolean` | Whether the item was used |
| itemName | `string` | The name of the charged item |
| duration | `number` | The duration of the charge |








## onPlayerFinishQTE


### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| qteId | `QTERequestId` |  |
| result | `boolean` |  |








## onPlayerJoin
Called when a player joins the lobby. A player shown an ad as they join holds their place in the lobby during it, but only joins, and is only in getPlayerIds, once it ends, unless the game turns that off (api.setJoinsWaitForAds)

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `string` | The id of the player that joined |
| fromGameReset | `boolean` | Whether this call is from a game reset (used by SessionBasedGame) |








## onPlayerJoinProductRefund
Called when a player joins your game after some of their purchases of your products were refunded: take back what they bought here. When a store refunds or charges back money paid for SuperGems, Bloxd takes those SuperGems back. If the player has too few left, purchases they made with SuperGems, in your game or others, are refunded to cover them. You aren't paid for a refunded purchase. It's called only while you're in monetisation (joined from Studio's Monetise tab): refunds wait until then.



Players can buy a product more than once, so `productIds` has one entry per refunded purchase: a product bought twice and refunded twice is in it twice. It is called shortly after `onPlayerJoin` and the player's `onPlayerMembershipChanged` calls; other callbacks for the player, a purchase's included, may run first.



Each refund is normally passed once, after this returns without throwing or running out of time. If it throws, runs out of time or isn't defined, or that join's `onPlayerJoin` threw or ran out of time, the same refunds come again at the player's next join, or when your code restarts while they're in your game. A refund made while the player is in your game comes at their next join. Rarely, such as when a server restarts just then, the same refund comes twice. Test purchases and memberships are never refunded here.



```js
onPlayerJoinProductRefund = (playerId, productIds) => {
  for (const productId of productIds) {
    if (productId === "diamonds_10") {
      // They may have used some already: take back what is left, up to 10
      const held = api.getInventoryItemAmount(playerId, "Diamond")
      api.removeItemName(playerId, "Diamond", Math.min(held, 10))
    }
  }
}
```



### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player whose purchases were refunded |
| productIds | `string[]` | The product's ID for World Code, once for each refunded purchase, oldest refund first |








## onPlayerJump
Called when a player jumps

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `string` | The id of the player that jumped |








## onPlayerKilledMob
Called when a player kills a mob

Return "preventDrop" to prevent the mob from dropping items

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player killed |
| mobId | `MobId` | The id of the mob that killed the player |
| damageDealt | `number` | The amount of damage dealt |
| withItem | `string` | The item used to attack |


### Returns:
`void \| "preventDrop"`











## onPlayerKilledOtherPlayer
Called when a player kills another player

Return "keepInventory" to not drop the player's inventory

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| attackingPlayer | `string` | The id of the player attacking |
| killedPlayer | `string` | The id of the player killed |
| damageDealt | `number` | The amount of damage dealt |
| withItem | `string` | The item used to attack |


### Returns:
`void \| "keepInventory"`











## onPlayerLeave
Called when a player leaves the lobby

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `string` | The id of the player that left |
| serverIsShuttingDown | `boolean` | Whether the server is shutting down |








## onPlayerMembershipChanged
Called when a player becomes or stops being a member of one of your game's memberships. Give members their perks here. It is called only while the player is in your game, at these times:

- after `onPlayerJoin`, once for each membership they have, and again for each when your code restarts.

- when they join one through `api.promptMembershipPurchase`, before `onPurchasePromptClosed`. A join can still go through when the prompt ended "failed". If they left the game before it went through, it comes when they next join.

- with `isActive` false when one ends while they are here, usually within seconds.



A membership ends when:

- the player ends it in My MemberCores, which they can do once its 7-day lock is over.

- their MemberCore plan ends. This can be an hour or more after their paid time is up.

- their plan moves to a smaller one that doesn't cover it.

- their plan is refunded.



A membership doesn't end when you stop selling it, Bloxd takes it off sale, you unpublish your game or you can't sell. Members keep it. In the first three cases, or if Bloxd takes away your right to sell, they can end it straight away, before its 7-day lock is over.



A test membership, joined in the world you export your game from, ends the second time its player leaves, so you can check its perks come back when they rejoin. It also ends if they don't rejoin within a day.



This isn't called when a player leaves, even for a test membership. It isn't called either when a membership ends while they are away, or if its end call is missed: it just isn't announced at their next join. So never save who is a member: give perks only from this callback or `api.getPlayerMemberships`.



```js
onPlayerMembershipChanged = (playerId, membershipId, isActive, isTest) => {
  if (membershipId !== "vip") {
    return
  }
  // For this visit only: never save who is a member
  api.setClientOption(playerId, "speedMultiplier", isActive ? 1.5 : 1)
  if (!isActive) {
    api.sendMessage(playerId, "Your VIP membership has ended.")
  }
}
```



### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player |
| membershipId | `string` | The membership's ID for World Code |
| isActive | `boolean` | Whether they are a member now |
| isTest | `boolean` | A test membership, joined in the world you export your game from: it uses no MemberCores and ends the second time its player leaves |








## onPlayerMoveInvenItem
Called for all types of inventory item movement.

Certain methods of moving item can result in splitting a stack

into multiple slots. (e.g. shift-click).

toStartIdx and toEndIdx provide the min and max idxs moved into.

Return "preventChange" to prevent item movement.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player moving the item |
| fromIdx | `number` | The index that the item is being moved from |
| toStartIdx | `number` | The start index that the item is being moved into |
| toEndIdx | `number` | The end index that the item is being moved into |
| amt | `number` | The amount of the item being moved |


### Returns:
`void \| "preventChange"`











## onPlayerMoveInvenItemWithAmt
Return "preventChange" to prevent the movement

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player moving the item |
| i | `number` | The index of the first slot |
| j | `number` | The index of the second slot |
| amt | `number` | The amount of the item being moved |


### Returns:
`void \| "preventChange"`











## onPlayerMoveItemIntoIdxs
Called when a player moves an item into an index within a range of inventory slots

Return "preventChange" to prevent the movement

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player moving the item |
| start | `number` | The start index of the range |
| end | `number` | The end index of the range |
| moveIdx | `number` | The index of the item being moved |
| itemAmount | `number` | The amount of the item being moved |


### Returns:
`void \| "preventChange"`











## onPlayerMoveItemOutOfInventory
Called when a player moves an item out of their inventory

Return "preventChange" to prevent the movement

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player moving the item |
| itemName | `string` | The name of the item being moved |
| itemAmount | `number` | The amount of the item being moved |
| fromIdx | `number` | The index which the item is being moved from |
| movementType | `string` | The type of movement that occurred |


### Returns:
`void \| "preventChange"`











## onPlayerOpenedChest
Called when a player opens a chest

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that opened the chest |
| x | `number` | The x coordinate of the chest that was opened |
| y | `number` | The y coordinate of the chest that was opened |
| z | `number` | The z coordinate of the chest that was opened |
| isMoonstoneChest | `boolean` | Whether the chest is a moonstone chest |
| isIronChest | `boolean` | Whether the chest is an iron chest |








## onPlayerPickedUpItem
Called when a player picks up an item

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that picked up the item |
| itemName | `string` | The name of the item that was picked up |
| itemAmount | `number` | The amount of the item that was picked up |
| itemEntityId | `EntityId` | The entityId of the item that was picked up |








## onPlayerPlayedEmote
/** Called after a player plays an emote from the emote wheel. */

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| emoteId | `string` |  |








## onPlayerPotionEffect
Called when a player is affected by a new potion effect

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| initiatorId | `string` | The id of the player who initiated the potion effect |
| targetId | `string` | The id of the player who has started being affected |
| effectName | `"Damage" \| "Speed" \| "Damage Reduction" \| "Invisible" \| "Jump Boost" \| "Knockback" \| "Poisoned" \| "Slowness" \| "Weakness" \| "Cleansed" \| "Instant Damage" \| "Health Regen" \| "Healing Pulse" \| "Instant Health" \| "Haste" \| "Shield" \| "Double Jump" \| "Heat Resistance" \| "Thief" \| "X-Ray Vision" \| "Mining Yield" \| "Brain Rot" \| "Aura" \| "Wall Climbing" \| "Air Walk" \| "Pickpocketer" \| "Lifesteal" \| "Bounciness" \| "Blindness" \| "Poopy" \| "Glowing" \| "Night Vision"` | The name of the potion effect |


### Returns:
`void \| "preventEffect"`











## onPlayerPressedButton
Called when a player presses a custom button

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player pressing the button |
| buttonId | `string` | The id of the button pressed |








## onPlayerProductPurchased
Called when a player has paid for one of your game's products through `api.promptProductPurchase`, while they are still in your game: give them what they bought here. Called once per purchase; `onPurchasePromptClosed` follows.



### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player who bought it |
| productId | `string` | The product's ID for World Code |
| promptId | `string` | The id `api.promptProductPurchase` returned |
| isTest | `boolean` | A test purchase, in the world you export your game from: nothing was charged |








## onPlayerReceivingKnockback
Called before a player takes knockback from a lifeform's hit (withItem: the held item or throwable) or from an Arrow of Knockback's effect

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| attackingId | `string` |  |
| knockedPlayer | `string` |  |
| withItem | `string` |  |


### Returns:
`number \| void`



A multiplier for that knockback; anything but a finite number of 0 or more leaves it unchanged







## onPlayerReleasedButton
Called when a player releases a custom button

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player releasing the button |
| buttonId | `string` | The id of the button released |








## onPlayerRequestChunk
Called when a player requests a chunk

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player requesting the chunk |
| chunkX | `number` | The x coordinate of the chunk being requested |
| chunkY | `number` | The y coordinate of the chunk being requested |
| chunkZ | `number` | The z coordinate of the chunk being requested |
| chunkId | `string` | The id of the chunk being requested |








## onPlayerSelectInventorySlot
Called when a player selects a different inventory slot.

This will be called eventually when you have already set the slot using

api.setSelectedInventorySlotI so be careful not to cause an infinite loop doing this.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that selected the inventory slot |
| slotIndex | `number` | The index of the inventory slot that was selected |








## onPlayerSpawnMob
Called when a mob is spawned by a player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player who spawned the mob |
| mobId | `MobId` | The id of the mob |
| mobType | `MobType` | The type of mob |
| x | `number` | The x coordinate of the mob |
| y | `number` | The y coordinate of the mob |
| z | `number` | The z coordinate of the mob |
| mobHerdId | `MobHerdId` | The herd id of the mob |
| playSoundOnSpawn | `boolean` | Whether to play a sound on spawn |








## onPlayerSpawnVehicle
Called when a vehicle is spawned by a player, e.g. by placing a boat

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player who spawned the vehicle |
| vehicleEId | `EntityId` | The id of the vehicle |
| vehicleType | `MeshEntityVehicleType` | The type of vehicle |
| x | `number` | The x coordinate of the vehicle |
| y | `number` | The y coordinate of the vehicle |
| z | `number` | The z coordinate of the vehicle |








## onPlayerStartChargingItem
Called when a player starts charging an item

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player charging the item |
| itemName | `string` | The name of the item being charged |


### Returns:
`void \| "preventCharge"`











## onPlayerSucceededFishCatch
Called after the fishing QTE succeeds and the bob/session have been removed.

Coordinates are the fishing position captured at water entry. caughtItemName is the item selected for the attempt.

Returning nothing gives one of that item, or drops it if the inventory is full.

Return "preventDrop" to suppress the default reward and award custom catches here instead.

Return "preventItemGrant" to deliver the item yourself while keeping the default catch effects.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| rodName | `string` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |
| caughtItemName | `ItemName` |  |


### Returns:
`void \| "preventDrop" \| "preventItemGrant"`











## onPlayerSwapInvenSlots
Return "preventChange" to prevent the swap

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player swapping the inventory slots |
| i | `number` | The index of the first slot |
| j | `number` | The index of the second slot |


### Returns:
`void \| "preventChange"`











## onPlayerThrowableHitTerrain
Called when a player's thrown projectile hits the terrain

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player that threw the throwable item |
| throwableName | `ThrowableItem` | The name of the throwable item |
| thrownEntityId | `EntityId` | The id of the entity which hit the terrain |








## onPlayerToggledShopMenu
Called when a player opens or closes the shop menu

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player whose shop menu changed |
| isOpen | `boolean` | Whether the shop menu is now open |








## onPlayerUsedThrowable
Called when a player uses a throwable item

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player using the throwable item |
| throwableName | `ThrowableItem` | The name of the throwable item |
| thrownEntityId | `EntityId` | The id of the projectile created by the player |








## onPurchasePromptClosed
Called once for every purchase prompt when it ends, after `onPlayerProductPurchased` or `onPlayerMembershipChanged` for a purchase, and after `onPlayerLeave` for a prompt still open when its player leaves. Not called for prompts open when the game resets.



```js
onPurchasePromptClosed = (playerId, promptId, outcome) => {
  if (outcome === "purchased") {
    api.playSound(playerId, "levelup", 0.6, 1)
  }
}
```



### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player who was prompted |
| promptId | `string` | The id the prompt method returned |
| outcome | `CreatorPurchasePromptOutcome` | "purchased"; "declined" (closed it); "failed" (not charged, or refunded; a membership may still join); "unavailable" (not charged, or refunded: it went off sale or changed price, they're a member already, they were prompted too often, or your code stopped defining onPlayerProductPurchased before the purchase completed, or onPlayerMembershipChanged before they pressed Join); "left" (left the game first) |








## onRespawnRequest
Called when a player requests to respawn.

Optionally return the respawn location. Defaults to [0, 0, 0].

Return true to handle yourself (good for async,

but be careful that the player isn't at the place they died,

as they could pick up their old items or hit the player they were fighting).

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `string` | The id of the player that requested to respawn |


### Returns:
`true \| void \| number[]`











## onTaskClaimed
Called when a player claims a task

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `string` | The id of the player claiming the task |
| taskId | `any` | The id of the task being claimed |
| isPromoTask | `any` | Whether the task is a promo task |
| claimedRewards | `any` | The rewards claimed by the player |


### Returns:
`any`











## onTouchscreenActionButton
Set client option `touchscreenActionButton` to take effect

Called when a player presses the touchscreen action button

Called for both touchDown and touchUp

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player pressing the touchscreen action button |
| touchDown | `boolean` | Whether the touchscreen action button was pressed or released |








## onUiRequestResponded
Called when a player responds to a UI request.



### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The id of the player responding to the UI request. |
| id | `UiRequestId` | The id of the UI request. |
| response | `boolean` | The response to the UI request. |








## onVehicleDespawned
Called when a vehicle is despawned

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| vehicleEId | `EntityId` | The id of the vehicle despawned |
| vehicleType | `MeshEntityVehicleType` | The type of vehicle despawned |








## onWorldAttemptChangeBlock
Called before the world changes a block.

Return "preventChange" to stop it. Then onWorldChangeBlock will not run.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number` | The block's x coordinate |
| y | `number` | The block's y coordinate |
| z | `number` | The block's z coordinate |
| fromBlock | `BlockName` | The current block |
| toBlock | `BlockName` | The proposed block |
| initiatorDbId | `string \| null` | The player who caused the change, or null for game code |
| extraInfo | `WorldBlockChangedInfo` | More information about the change |


### Returns:
`void \| "preventChange"`











## onWorldAttemptDespawnMob
Called when the world tries to despawn a mob, e.g. one far from every player. Not called when a mob is killed: use onMobDespawned for that.

Return "preventDespawn" to prevent the mob from despawning.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` | The id of the mob despawned |


### Returns:
`void \| "preventDespawn"`











## onWorldAttemptSpawnMob
Called when the world attempts to spawn a mob.

Return "preventSpawn" to prevent the mob from spawning.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobType | `MobType` | The type of mob |
| x | `number` | The potential x coordinate of the mob |
| y | `number` | The potential y coordinate of the mob |
| z | `number` | The potential z coordinate of the mob |


### Returns:
`void \| "preventSpawn"`











## onWorldAttemptSpawnVehicle
Called when the world attempts to spawn a vehicle.

Return "preventSpawn" to prevent the vehicle from spawning.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| vehicleType | `MeshEntityVehicleType` | The type of vehicle |
| x | `number` | The potential x coordinate of the vehicle |
| y | `number` | The potential y coordinate of the vehicle |
| z | `number` | The potential z coordinate of the vehicle |


### Returns:
`void \| "preventSpawn"`











## onWorldChangeBlock
In World Code, called after all attempt callbacks allow a world block change, before the block is set.

Read the old block/data here; return "preventChange" to cancel the request, or "preventDrop" to stop its engine item drop.

Drop prevention does not skip built-in validation or change notifications.

Blocks/data written here are preserved. Cancelling the original request does not undo your script effects.

Native games/plugins receive uninterrupted before-commit notifications and must veto in onWorldAttemptChangeBlock.

initiatorDbId is null for game code, such as a growing sapling.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number` | The x coordinate of the block |
| y | `number` | The y coordinate of the block |
| z | `number` | The z coordinate of the block |
| fromBlock | `BlockName` | The old block that was replaced |
| toBlock | `BlockName` | The new block that was placed |
| initiatorDbId | `string \| null` | The id of the player who updated the block |
| extraInfo | `WorldBlockChangedInfo` | Extra info about the block change |
| dropsPrevented | `boolean` | Whether earlier notifications prevented drops; false during World Code validation |


### Returns:
`void \| "preventChange" \| "preventDrop"`











## onWorldSpawnMob
Called when a mob is spawned by the world

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` | The id of the mob |
| mobType | `MobType` | The type of mob |
| x | `number` | The x coordinate of the mob |
| y | `number` | The y coordinate of the mob |
| z | `number` | The z coordinate of the mob |
| mobHerdId | `MobHerdId` | The herd id of the mob |
| playSoundOnSpawn | `boolean` | Whether to play a sound on spawn |








## onWorldSpawnVehicle
Called when a vehicle is spawned by the world

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| vehicleEId | `EntityId` | The id of the vehicle |
| vehicleType | `MeshEntityVehicleType` | The type of vehicle |
| x | `number` | The x coordinate of the vehicle |
| y | `number` | The y coordinate of the vehicle |
| z | `number` | The z coordinate of the vehicle |








## playerCommand
Called when a player sends a command, except staff in admin mode, whose commands world code never sees

Return true when the command was handled. Return nothing for any other: any value, false too, stops the game's own commands (e.g. /spawn) running.

A message world code sends while handling the command that ends with the player's name and then the command, its arguments or what follows its first argument, e.g. "[Whisper] Bob: hi" for "msg Alice hi", counts as their chat, as for onPlayerChat. So does one holding their name and, anywhere, what follows the first argument when that is two or more words and 8+ characters, e.g. "hi there - Bob".

While it handles a command holding a link, messages it sends other players are withheld (a broadcast reaches only the sender), and the sender is told not to post links.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `string` | The id of the player that sent the command |
| command | `string` | The command that the player sent |


### Returns:
`boolean`











## tick
Called every tick, 20 times per second

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| ms | `number` | The fixed timestep, can be used as "milliseconds since last tick" |






