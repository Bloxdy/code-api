# API Reference

## addCustomKillfeedMessage
Add a custom killfeed message to the killfeed

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| killer | ` { eId: EntityId } \| { name: string; colour: string } ` | The entity ID or a custom name and colour for the killer |
| victim | ` { eId: EntityId } \| { name: string; colour: string } ` | The entity ID or a custom name and colour for the victim |
| withItem | `string` | The item used |





 

## addFollowingEntityToPlayer
Add following entity to an entity

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `EntityId` |  |
| eId | `EntityId` |  |
| offset | `number[]` |  |
| followsPlayerRotation | `boolean` |  |





 

## addQTE
Create and register the UI for the requested quicktime event (QTE) to the screen.

Handle the result via the onPlayerFinishQTE engine callback.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| qteParameters | `QTEClientParameters<T>` | includes type and parameters |



### Returns:
`QTERequestId`

 

an id that can be passed to deleteQTE

 

## addUiRequest
Add a request for the player to answer in the top right corner. E.g. accepting or denying a tprequest.



Use onUiRequestResponded to handle the response.



Example Usage:

```js
const myRequestId = api.addUiRequest(playerId, {
  type: "standard",
  title: "Do you want to join the game?",
}, 5000)

onUiRequestResponded = (playerId, uiRequestId, response) => {
  if (uiRequestId === myRequestId) {
    api.log(response)
  }
}
```

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The ID of the player to add the request to. |
| parameters | `UiRequestClientParameters` | The parameters of the request. |
| timeoutAfterMs | `number` | The timeout after which the request will be automatically deleted. A response will not be given and onUiRequestResponded will not be called. |
| fromPlayerId | `PlayerId` | The player the request is from, if any: it is silently not shown to a player who blocked or ignored them, or whom they blocked. |



### Returns:
`UiRequestId`

 

The ID of the request. Pass into deleteUiRequest or cross-reference with onUiRequestResponded.

 

## addUiRequestPopup
Add a request for the player to answer in the form of a popup. This blocks the player from doing anything else until they respond.



Use onUiRequestResponded to handle the response.



Example Usage:

```js
const myRequestId = api.addUiRequestPopup(playerId, "Do you want to join the game?")

onUiRequestResponded = (playerId, uiRequestId, response) => {
  if (uiRequestId === myRequestId) {
    api.log(response)
  }
}
```

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The ID of the player to add the request to. |
| requestText | `string` | The text of the request. |
| fromPlayerId | `PlayerId` | The player the request is from, if any: it is silently not shown to a player who blocked or ignored them, or whom they blocked. |



### Returns:
`UiRequestId | null`

 

The ID of the request, or null if the request was rate limited. Pass into deleteUiRequest or cross-reference with onUiRequestResponded.

 

## animateEntity
Animates the given entity. Pass `null` for `animation` to stop the entity's current animation (the

`initialTimeFraction` and `animationSpeed` arguments are ignored in that case). Keyframes can rotate, move and

scale each part; a scale multiplies the part's own, so `[2, 2, 2]` doubles a head `api.scalePlayerMeshNodes` enlarged.

Scale keyframe values are clamped to between -16 and 16.



Pass a clip name instead (such as `"animation.quadruped.head_wave"`, or just `"head_wave"`) to play a clip of the texture pack's or

Bloxd's built-in animation on a mob or vehicle that has animation. It adds onto the entity's automatic animation,

as a head nod plays over a walk, or replaces the parts it moves if the clip sets `override_previous_animation`. It

blends back out when a one-shot clip ends or the animation is stopped; a looping or held clip plays until

stopped or replaced. An entity without animation, or a name no clip has (or several share: give the full name),

plays nothing. A name must be 1 to 128 characters long, or the call throws.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| entityId | `EntityId` |  |
| animation | `AnimationSchema \| BlockbenchAnimationSchema \| string \| null` |  |
| initialTimeFraction | `number` |  |
| animationSpeed | `number` |  |





 

## applyAuraChange
Add (or remove if negative) aura to a player. Will not go over max level or under 0

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| auraDiff | `number` |  |



### Returns:
`number`

 

The actual change in aura

 

## applyEffect
Apply an effect to a lifeform.

Can be an inbuilt effect E.g. "Speed" (speed boost), "Damage" (damage boost).

For inbuilt just pass the name of the effect and the functionality is handled in-engine.

For inbuilt effects icon and displayName are ignored, with a warning.

For custom effect, you pass customEffectInfo. The icon can be an InGameIconName or a bloxd item name.

onEndCb, for inbuilt and custom effects, runs when the effect ends, is removed or is applied again; undo a custom effect in it.

It doesn't run if the lifeform despawns or leaves first, if the game resets, once the world's code reloads, or if the world's code is out of time when it ends.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |
| effectName | `string` |  |
| duration | `number \| null` |  |
| customEffectInfo | ` { icon?: IngameIconName \| ItemName; onEndCb?: () => void; displayName?: string \| TranslatedText } & Partial<InbuiltEffectInfo> ` |  |





 

## applyHealthChange


### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |
| changeAmount | `number` | Must be an integer. A positive amount will increase the entity's health. A negative amount will decrease the entity's shield first, then their health. |
| whoDidDamage | ` LifeformId \| { lifeformId: LifeformId; withItem: string } ` | Optional - If damage done by another player |
| broadcastLifeformHurt | `boolean` |  |



### Returns:
`boolean`

 



 

## applyImpulse
Apply an impulse to an entity

Throws an error if the entity doesn't have a physics body

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |
| xImpulse | `number` |  |
| yImpulse | `number` |  |
| zImpulse | `number` |  |





 

## applyMeleeHit
Make it as if hittingEId hit hitEId



A player's hit on another player who is in the air from their own jump is a critical hit (1.25x damage), unless the

attacker is in the air from theirs. If the attacker's `fallingCritMultiplier` client option is above 0, their hits while

falling are critical hits too, on players and mobs. No other hit is.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| hittingEId | `LifeformId` |  |
| hitEId | `LifeformId` |  |
| dirFacing | `number[]` |  |
| bodyPartHit | `LifeformBodyPart \| null` | The part hit |
| overrides | ` { damage?: number \| null heldItemName?: string \| null horizontalKbMultiplier?: number verticalKbMultiplier?: number } ` |  |



### Returns:
`boolean`

 

whether the attack damaged the lifeform

 

## attemptApplyDamage
Apply damage to a lifeform.

eId is the player initiating the damage, hitEId is the lifeform being hit.



It is recommended to self-inflict damage when the game code wants to apply damage to a lifeform.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| { eId, hitEId, attemptedDmgAmt, withItem, bodyPartHit = undefined, attackDir = undefined, showCritParticles = false, reduceVerticalKbVelocity = true, horizontalKbMultiplier = 1, verticalKbMultiplier = 1, broadcastEntityHurt = true, attackCooldownSettings = null, hittingSoundOverride = null, ignoreOtherEntitySettingCanAttack = false, isTrueDamage = false, damagerDbId = null, damageCause = null, } | `PlayerAttemptDamageOtherPlayerOpts` |  |



### Returns:
`boolean`

 

whether the attack damaged the lifeform

 

## attemptCreateAudioEntity
Create an invisible audio entity at a world position that loops a sound to

nearby players (e.g. a waterfall or fireplace).



Audio entities count against the same budget as physics-less mesh entities; returns null

if that budget is exhausted.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |
| soundName | `string` | The sound to loop. |
| volume | `number` |  |
| options | ` { refDistance?: number maxHearDist?: number rate?: number } ` | : number, maxHearDist: number, rate: number} refDistance: higher means the sound decreases less in volume with distance. Defaults to 3. Hitting is 4. Guns are 10 maxHearDist: sound is not played if player is further than this. Defaults to 30 rate: The speed of playback. Also affects pitch. 0.5-4. Lower playback = lower pitch. Good for varying the sound. E.g. item pickup sound has a random rate between 1 and 1.5. |



### Returns:
`EntityId | null`

 

the audio entity ID, or null if the entity budget is exhausted

 

## attemptCreateMeshEntity
Try to create a mesh entity. This creates an entity whose mesh position is synced with clients.

Set entity position using setPosition

There is a limit to the number of mesh entities that can be created: 400 without physics (audio entities count too), 100 with physics (throwables count too).

Separately, each player sees only the nearest 100 mesh entities of one kind (the mesh type, or the block name for a BloxdBlock); farther ones are hidden.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| type | `MeshType` |  |
| opts | `MeshEntityOpts[MeshType]` |  |
| name | `string` | The default name for the nametag |
| physicsOptions | `MeshEntityPhysicsOpts` | Physics Options. With doPhysics, the physics body is at most 25 blocks across, however big the mesh; the entity collision box is the body grown by widthExpandAmt and heightExpandAmt. |
| initiatorId | `EntityId` | The entity that initiated the creation of the mesh entity. |



### Returns:
`EntityId | null`

 

null if the entity creation failed, otherwise the entity ID.

 

## attemptCreateThrowable
Try to create a throwable entity.

Similar to creating a mesh entity and uses the same rate limiting.

However, this uses the predefined throwables system and physics used by throwable items with the game

Each throwable item has its own behaviour already, including default velocity, damage and gravity multipliers.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| throwerEId | `EntityId` |  |
| itemName | `ThrowableItem` | Must be an Item that is usually throwable in-engine |
| position | `[number, number, number]` | Starting position |
| direction | `[number, number, number]` |  |
| velocityMult | `number` | Multiplier for the default velocity of the throwable item |
| damageMult | `number` | Multiplier for the default damage of the throwable item |
| gravityMult | `number` | Multiplier for the default gravity of the throwable item |
| attributes | `ItemAttributes` | item attributes (currently used only for the "Boomerag" item) |



### Returns:
`string`

 

null if throwable creation failed, otherwise the entity ID.

 

## attemptSpawnMob
Try to spawn a mob into the world at a given position. Returns null on failure.

WARNING: Either the "onPlayerAttemptSpawnMob" or the "onWorldAttemptSpawnMob" game callback will be called

depending on whether "spawnerId" is provided. Calling this function inside those callbacks risks infinite recursion.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobType | `TMobType` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |
| opts | `MobSpawnOpts<TMobType>` | Includes: - mobHerdId The ID of this mob's herd. (A mob herd represents a collection of mobs that move together.) - spawnerId The ID of the player who tried to spawn this mob. - mobDbId A persistent ID for the mob. This can be useful when loading mob data from the database. If the DB ID is already taken, null will be returned. - name If set, gives the mob a name that will be displayed as a nametag above their head. - playSoundOnSpawn - variation - physicsOpts { width: number; height: number; collidesEntities: boolean }. The body is at most 25 blocks wide and 90 tall. |



### Returns:
`MobId | null`

 

null if the mob could not be spawned.
This can happen when there are too many mobs in the world for the current number
of players in the lobby, or if the area is protected e.g. by spawn area protection.

 

## attemptSpawnVehicle
Try to spawn a rideable vehicle, which players can mount with an alt action.

A player breaking it removes it without giving them an item: only a vehicle placed from an item gives that item back.

There is a limit to the number of mesh entities with physics that can be created.

WARNING: Either the "onPlayerAttemptSpawnVehicle" or the "onWorldAttemptSpawnVehicle" game callback will be called

depending on whether "spawnerId" is provided. Calling this function inside those callbacks risks infinite recursion.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| vehicleType | `MeshEntityVehicleType` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |
| opts | `VehicleSpawnOpts` | Includes: - spawnerId The ID of the player who spawned the vehicle (a player's id only, not a mob's). The vehicle faces away from them. |



### Returns:
`EntityId | null`

 

null if the vehicle could not be spawned, otherwise the entity ID of the vehicle.

 

## attemptWorldChangeBlock
Initiate a block change "by the world".

Calls onWorldAttemptChangeBlock, then onWorldChangeBlock if allowed.

initiatorDbId is null if the change was initiated by the game code.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| initiatorDbId | `PlayerDbId \| null` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |
| blockName | `BlockName` |  |
| extraInfo | `WorldBlockChangedInfo \| null` |  |



### Returns:
`"preventChange" | "preventDrop" | void`

 

"preventChange" if the change was prevented, "preventDrop" if the change was allowed but without dropping any items, and undefined if the change was allowed with an item drop

 

## blockCoordToChunkId
Get the unique id of the chunk containing pos in the current map

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| pos | `number[]` |  |



### Returns:
`string`

 



 

## blockIdToBlockName
Goes from block id to block name. The reverse of blockNameToBlockId

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| blockId | `BlockId` |  |



### Returns:
`BlockName`

 



 

## blockNameToBlockId
Get the numeric id of a block used in the ndarrays returned from getChunk

I.e. chunk.blockData.set(x, y, z, api.blockNameToBlockId("Dirt"))

or chunk.blockData.get(x, y, z) === api.blockNameToBlockId("Dirt")

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| blockName | `BlockName` |  |
| allowInvalidBlock | `boolean` | Don't throw an error if the block name is invalid. Defaults false. If true and name is invalid, returns null. |



### Returns:
`number | null`

 



 

## broadcastMessage
Send a message to everyone

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| message | `string \| CustomTextStyling` | The text contained within the message. Can use `Custom Text Styling`. |
| style | ` { fontWeight?: number \| string; color?: string; colour?: string } ` | An optional style argument. Can contain values for fontWeight and color of the message. style is ignored if message uses custom text styling (i.e. is not a string). |





 

## broadcastSound
See documentation for api.playSound

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| soundName | `string` |  |
| volume | `number` |  |
| rate | `number` |  |
| posSettings | ` { playerIdOrPos: EntityId \| number[] maxHearDist?: number refDistance?: number } ` |  |
| exceptPlayerId | `PlayerId \| null` |  |





 

## calcExplosionForce


### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |
| explosionType | `ExplosionType` |  |
| knockbackFactor | `number` |  |
| explosionRadius | `number` |  |
| explosionPos | `number[]` |  |
| ignoreProjectiles | `boolean` |  |



### Returns:
` { force: [number, number, number]; forceFrac: number; } `

 



 

## canOpenStandardChest
Checks if a player is able to open a chest at a given location,

as per the rules laid out by the "onPlayerAttemptOpenChest" game callback.

Returns true if the player can open the chest, false if they cannot, and void if the chest does not exist.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| chestX | `number` |  |
| chestY | `number` |  |
| chestZ | `number` |  |



### Returns:
`boolean | null`

 



 

## changePlayerIntoSkin
Change a part of a player's skin.

UGC code is restricted to cosmetics from packs with ugcSelectable; internal code can use any cosmetics.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | Player to change |
| cosmeticType | `CosmeticType` | Type of cosmetic |
| cosmeticName | `CosmeticName` | Chosen cosmetic, will be made lowercase automatically |





 

## checkValid
Check your game (and, optionally, a entity) is still valid and executing.

Useful if you're using async functions and await within your game.

If you use await/async or promises and do not check this, your game could have closed and then the rest of your

async code executes.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| entityId | `EntityId \| null` |  |



### Returns:
`boolean`

 



 

## chunkIdToBotLeftCoord
Get the co-ordinates of the block in the chunk with the lowest x, y, and z co-ordinates

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| chunkId | `string` |  |



### Returns:
`[number, number, number]`

 



 

## clearDirectionArrow
Clear a directional arrow from the player's screen.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player to clear the arrow for |
| id | `string \| null` | The arrow identifier to clear. If null, clears all arrows for this player. |





 

## clearInventory
Clear the players inventory

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |





 

## clearKillstreak
Clears the player's current killstreak

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |





 

## closeChestForPlayer
Close a chest for a player.

If the player does not have a chest open, do nothing.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |





 

## configureShopCategory
Set properties of a shop category.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| categoryKey | `ShopCategoryKey` | The key of the category to configure |
| config | `ShopCategoryConfig` | Category configuration properties |





 

## configureShopCategoryForPlayer
Configure a shop category for a specific player.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player to configure the category for |
| categoryKey | `ShopCategoryKey` | The key of the category to configure |
| config | `ShopCategoryConfig` | Category configuration properties |





 

## copyChunk
Copies chunk from one position to another.

A good use case for this is storing 'template' chunks that can be continuously copied to a new position.

In order to reset an area to the template, e.g. resetting a session-based game.



NOTE: Does nothing if the source chunk is not loaded.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| fromPos | `number[]` | A block coordinate within the chunk to copy from. |
| toPos | `number[]` | A block coordinate within the chunk to copy to. |





 

## createEnchantmentAttributesForItem
Create enchantment attributes for an item at a given enchantment level. Same behaviour as if that level of enchant was selected for the item in an enchanting table.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| itemName | `ItemName` |  |
| enchantmentLevel | `number` |  |



### Returns:
`EnchantmentAttributes`

 



 

## createItemDrop
Create a dropped item.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |
| itemName | `ItemName` | Name of the item. Any item name, including blocks and 'Air' |
| amount | `number \| null` | The amount of the item in the drop, up to a full inventory (46 stacks of 999). Defaults to 1 when omitted. Use 0 for a collect-only trigger that does not add to inventory (fires onPlayerPickedUpItem with itemAmount 0). |
| mergeItems | `boolean` | Whether to merge the item into a nearby item of same type, if one exists. Defaults to false. |
| attributes | `ItemAttributes` | Attributes of the item being dropped |
| timeTillDespawn | `number` | Time till the item automatically despawns in milliseconds. Defaults to 5 mins, max of 1 hour. |
| dropperId | `LifeformId \| null` | Who dropped the item. |
| options | `ItemDropOptions` | Additional options, such as doPhysics and size. With doPhysics, the physics body is at most 25 blocks across. |



### Returns:
`EntityId | null`

 

the id you can pass to setCantPickUpItem, or null if the item drop limit was reached

 

## createMobHerd
Create a mob herd. A mob herd represents a collection of mobs that move together.

### Returns:
`MobHerdId`

 



 

## createShopItem
Create a new shop item under the given category.

Will create a new category if it does not exist.

If the shop item already exists then it will be replaced.

If any per-player overrides exist under the same categoryKey and itemKey then they will be deleted.

A world's shop can hold 1,000 items in 12 categories, with up to 300 items in each. Items created for one player don't count.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| categoryKey | `ShopCategoryKey` | The key of the category to create the item in |
| itemKey | `ShopItemKey` | The unique key for the item |
| item | `ShopItem` | The shop item to create (will be mutated) |





 

## createShopItemForPlayer
Create a new shop item for a specific player.

Will create a new category if it does not exist.

Will replace any overrides this player already has for the same item.

Throws an error if the player's shop already has 1,000 items, or 300 in the category, counting the items everyone has. The limit of 12 categories applies too.

Items you create later with createShopItem can take a player past these limits.

Replacing an existing item is always allowed.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player to create the item for |
| categoryKey | `ShopCategoryKey` | The key of the category to create the item in |
| itemKey | `ShopItemKey` | The unique key for the item |
| item | `ShopItem` | The shop item to create (will be mutated) |





 

## deleteAllItems
Deletes all items dropped in the world



 

## deleteAllLobbyDbValues
Deletes all database values that are saved per lobby.



 

## deleteAllPlayerDbValues
Deletes all database values that are saved per player, including persisted currencies.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |





 

## deleteAudioEntity
Delete an audio entity by its entity ID (returned by attemptCreateAudioEntity).

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |





 

## deleteCurrency
Delete a currency from a player. This will make the currency unknown to the player.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| currencyId | `string` |  |





 

## deleteEntity
Delete any non-player entity (mesh entity, mob, audio entity, item drop, throwable, etc.) and dispose of their state.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |



### Returns:
`boolean`

 

whether the entity's replicated state existed and was deleted

 

## deleteItemDrop
Delete an item drop by item drop entity ID

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| itemId | `EntityId` |  |





 

## deleteLobbyDbValue
Deletes a database value that is saved per lobby.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| key | `string` |  |





 

## deleteMeshEntity
Delete a mesh entity

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |



### Returns:
`boolean`

 

whether the api successfully deleted the meshEntity

 

## deletePlayerDbValue
Deletes a database value that is saved per player.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| key | `string` |  |





 

## deleteQTE
Delete a quicktime event from the screen

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| id | `QTERequestId` | Returned from the addQTE request you want to cancel |





 

## deleteShopItem
Delete an existing shop item.

Throws an error if the item does not exist.

Will also delete all per-player overrides for the shop item.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| categoryKey | `ShopCategoryKey` | The key of the category containing the item |
| itemKey | `ShopItemKey` | The unique key for the item |





 

## deleteThrowable
Delete a throwable entity before it automatically removes itself.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |



### Returns:
`boolean`

 

true if the entity was deleted, false if it was not a throwable entity

 

## deleteUiRequest
Delete a request for a player.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| id | `UiRequestId` | Returned from the addUiRequest call you want to cancel |





 

## despawnMob
Dispose of a mob's state and remove them from the world without triggering "on death" flows.

Always succeeds.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` |  |





 

## despawnVehicle
Dispose of a vehicle's state and remove them from the world.

Always succeeds.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| vehicleId | `EntityId` |  |





 

## editItemCraftingRecipes
Edit the crafting recipes for a player.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemName | `ItemName` |  |
| recipesForItem | `RecipesForItem` |  |





 

## exitPlayerVehicle
Take a player off whatever they are riding, dropping them where it is. Does nothing if they are

not riding anything.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |





 

## findItem
Finds the index of a particular item in a player's inventory.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemName | `ItemName` |  |



### Returns:
`number | null`

 



 

## findStandardChestItem
Find the index of a particular item in a standard chest

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| chestPos | `number[]` |  |
| itemName | `ItemName` |  |



### Returns:
`number | null`

 



 

## forceRespawn
Force respawn a player, stopping their motion

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| respawnPos | `number[]` |  |





 

## getAuraInfo
Get the aura info for a player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
` { level: number; totalAura: number; auraPerLevel: number } `

 



 

## getBlock
Get the name of a block.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number \| number[]` | could be an array [x, y, z]. If so, the other params shouldn't be passed. |
| y | `number` |  |
| z | `number` |  |



### Returns:
`BlockName`

 



 

## getBlockCoordinatesPlayerStandingOn
Get the co-ordinates of the blocks the entity is standing on as a list. For example, if the centre of the entity is at 0,0,0

this function will return [[0, -1, 0], [-1, -1, 0], [0, -1, -1], [-1, -1, -1]]

If the entity is just standing on one block, the function would return e.g. [[0, 0, 0]]

If the entity is midair or has no physics body, returns an empty list [].

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `EntityId` |  |



### Returns:
`number[][]`

 



 

## getBlockData
Get stored data about a block in a performant manner. Data is cleared when block changes.

E.g. chest

Works well with blocks marked tickable (e.g. wheat)

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |



### Returns:
`any`

 



 

## getBlockId
Used to get the block id at a specific position.

Intended only for use in hot code paths - default to getBlock for most use cases

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |



### Returns:
`BlockId`

 



 

## getBlockSolidity
Returns whether a block is solid or not.

E.g. Grass block is solid, while water, ladder and water are not.

Will be true if the block is unloaded.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number \| number[]` |  |
| y | `number` |  |
| z | `number` |  |



### Returns:
`boolean`

 



 

## getBlockTypesPlayerStandingOn
Get the types of block the entity is standing on

For example, if an entity is standing on 4 dirt blocks, this will return ["Dirt", "Dirt", "Dirt", "Dirt"]

Returns an empty list if the entity is midair or has no physics body.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `EntityId` |  |



### Returns:
`any[]`

 



 

## getClientOption
Returns the current value of a client option

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| option | `PassedOption` |  |



### Returns:
`ClientOptions[PassedOption]`

 



 

## getCraftingRecipesForPlayer
Read a player's current crafting recipe set, keyed by output item name. Includes any

per-player overrides set via `editItemCraftingRecipes` / `removeItemCraftingRecipes`.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`Record<string, RecipesForItem>`

 



 

## getCurrencyAmount
Get the amount of a given currency a player has.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| currencyId | `string` |  |



### Returns:
`number | null`

 

The amount of the currency, or null if the currency is not defined.

 

## getCurrentKillstreak
Gets the player's current killstreak

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`number`

 



 

## getDefaultMobSetting
Returns the current default value for a mob setting.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobType | `TMobType` |  |
| setting | `TMobSetting` |  |



### Returns:
`MobSettings<TMobType>[TMobSetting]`

 



 

## getEffectLevel
Get the level of an effect on a lifeform, or 0 if they don't have it.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |
| name | `string` |  |



### Returns:
`number`

 



 

## getEffects
Get all the effects currently applied to a lifeform.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |



### Returns:
`string[]`

 



 

## getEmptyChunk
Use this to get a chunk ndarray you can edit and set in resetChunk.



Only use chunk helpers if you REALLY need the performance (i.e. you are iterating over tens of thousands of blocks)

ReturnedObject.blockData is a 32x32x32 ndarray of air.

(see https://www.npmjs.com/package/ndarray)

Each block id is a 16-bit number

### Returns:
`GameChunk`

 



 

## getEntitiesInRect
Get the entities in the rect between [minX, minY, minZ] and [maxX, maxY, maxZ]

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| minCoords | `number[]` |  |
| maxCoords | `number[]` |  |



### Returns:
`EntityId[]`

 



 

## getEntityHeading


### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| entityId | `EntityId` |  |



### Returns:
`number`

 



 

## getEntityName
Get the in game name of an entity: a player's name, or "" for one without a name tag, such as a mob nobody named or a dropped item. Use getEntityType for what kind of mob it is, or getItemDropName for which item. When World Code gets "", an error tells those who can edit it which call to use, once per lobby for dropped items and once for the rest.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| entityId | `EntityId` |  |



### Returns:
`string`

 



 

## getEntityRotation
Get the rotation for a server-auth entity.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| entityId | `EntityId` |  |



### Returns:
`[number, number, number]`

 



 

## getEntityType
What kind of entity it is: "Player", or a mob's type like "Draugr Zombie" or "Pig"

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| entityId | `EntityId` |  |



### Returns:
`EntityType`

 



 

## getHealth
Get the current health of a lifeform (a player or mob).

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |



### Returns:
`number`

 



 

## getHeldItem
Get the currently held item of a player

Returns null if no item is being held, or for a mob, which has no inventory (a mob's held item is its "heldItemName" mob setting)

If an item is held, return an object of the format {name: itemName, amount: amountOfItem}

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`InvenItem | null`

 



 

## getInitialItemMetadata
Get the metadata about a block or item before stats have been modified by any client options

(i.e. its entry in the initial metadata object)

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| itemName | `string` |  |



### Returns:
`Partial<BlockMetadataItem & NonBlockMetadataItem>`

 



 

## getInventoryFreeSlotCount
Get the amount of free slots in a player's inventory.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`number`

 

number

 

## getInventoryItemAmount
The amount of an itemName a player has.

Returns 0 if the player has none, and a negative number if infinite.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemName | `ItemName` |  |



### Returns:
`number`

 

number

 

## getItemAmount
Get the amount of an item in an item entity

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| itemId | `EntityId` |  |



### Returns:
`number`

 

number

 

## getItemDropName
Gets the item name of a dropped item

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| itemEId | `EntityId` | The ID of the dropped item from createItemDrop |



### Returns:
`ItemName | null`

 



 

## getItemIDsOverlappingWithPlayer
Returns all items overlapping with the given player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`EntityId[]`

 

the overlapping item entity IDs

 

## getItemSlot
Get the item at a specific index

Returns null if there is no item at that index

If there is an item, return an object of the format { name: string; amount: number | null; attributes: ItemAttributes; }

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemSlotIndex | `number` |  |



### Returns:
`InvenItem | null`

 



 

## getItemStat
Get stat info about a block or item

Either based on a client option for a player: (e.g. `DirtTtb`)

or its entry in the initial metadata object if no client option is set.



If null is passed for lifeformId, this is simply its entry in blockMetadata etc.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId \| null` |  |
| itemName | `ItemName` |  |
| stat | `K` |  |



### Returns:
`AnyMetadataItem[K]`

 



 

## getLifeformScale
Get the scale of a lifeform.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |



### Returns:
`number`

 



 

## getLobbyDbValue
Gets a database value that is saved per lobby.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| key | `string` |  |



### Returns:
`string | number | null`

 



 

## getLobbyName
Get the name of the lobby this game is running in.

### Returns:
`string`

 



 

## getLobbyType
Returns if the current lobby the game is running in is special - e.g. a discord guild or dm, or simply a standard lobby

### Returns:
`LobbyType`

 



 

## getMembershipInfo
Get one of your game's memberships by its ID, e.g. to show its price before prompting. Throws "This is not available" until you can sell: see Monetise your game in the docs.



```js
const info = api.getMembershipInfo("vip")
if (info) {
  api.sendMessage(playerId, info.name + ": " + info.priceMemberCores + " MemberCores")
}
```

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| membershipId | `string` | The membership's ID for World Code, from your game's Monetise tab in Studio: 1-32 of a-z, 0-9 and _, or it throws |



### Returns:
`CreatorMembershipInfo | null`

 

Its `name`, `description`, `icon` (an item or block name, or a Font Awesome icon name such as "star"), `priceMemberCores` and `isOnSale`: false while players can't join it in your published game, which is what it says in the world you export it from too (you can still join it there as a test). null if there's no membership with that ID to sell here: a product's ID (use api.getProductInfo), in a world that isn't exported yet, not added yet (a new one takes a minute or two to arrive), rejected before approval, or stopped

 

## getMetaInfo
Splits the block name by '|'. If no meta info, metaInfo is ''

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| blockName | `BlockName \| null \| undefined` |  |



### Returns:
`ItemMetaInfo`

 



 

## getMobAiState
Gets the current AI state for the given mob.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` |  |



### Returns:
` { state: MobAiState; params: MobAiStateParams<MobAiState> } `

 



 

## getMobDbId
Gets the persistent database ID for the given mob.

This can be useful for reasoning about mobs that have been loaded from the database, such as owned mobs.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` | The ID of the mob from spawnMob |



### Returns:
`MobDbId | null`

 

The persistent database ID for the mob, or null if the mob is not persistent

 

## getMobIds
Get the mob IDs of all mobs in the world.

### Returns:
`MobId[]`

 



 

## getMobSetting
Get the current value of a mob setting for a specific mob.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` |  |
| setting | `TMobSetting` |  |
| returnDefaultIfNotOverridden | `boolean` | If true, return the default setting if not overridden. |



### Returns:
`MobSettings<MobType>[TMobSetting]`

 



 

## getMoonstoneChestItems
Get all the items from a moonstone chest in order. Use this instead of repetitive calls to getMoonstoneChestItemSlot



Moonstone chests are a type of chest where a player accesses the same contents no matter the location of the moonstone chest

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`(InvenItem | null)[]`

 



 

## getMoonstoneChestItemSlot
Get the item in a player's moonstone chest slot. Null if empty



Moonstone chests are a type of chest where a player accesses the same contents no matter the location of the moonstone chest

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| idx | `number` |  |



### Returns:
`InvenItem | null`

 



 

## getNumMobs
Get the number of mobs in the world.

### Returns:
`number`

 



 

## getNumPlayers
Get the number of players in the room

### Returns:
`number`

 



 

## getOtherEntitySetting
Get the value of a player's other-entity setting for a specific entity.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| relevantPlayerId | `PlayerId` |  |
| targetedEntityId | `EntityId` |  |
| settingName | `Setting` |  |



### Returns:
`OtherEntitySettings[Setting]`

 



 

## getPlayerCosmetic
Get a single equipped cosmetic for a player.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| cosmeticType | `CosmeticType` | Type of cosmetic |



### Returns:
`CosmeticName`

 



 

## getPlayerDbId
Given a player, get their permanent identifier that doesn't change when leaving and re-entering

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`PlayerDbId`

 



 

## getPlayerDbValue
Gets a database value that is saved per player.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| key | `string` |  |



### Returns:
`string | number | null`

 



 

## getPlayerFacingInfo
Get the position of a player's camera and the direction (both in Euclidean and spherical coordinates) they are attempting to use an item.

The camPos has the same limitations described in getPlayerTargetInfo

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
` { camPos: [number, number, number]; dir: [number, number, number]; angleDir: AngleDir; moveHeading: number } `

 



 

## getPlayerGamemode
Get the gamemode of a player.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The ID of the player to get the gamemode of. |



### Returns:
`WorldGamemode`

 

The gamemode of the player.

 

## getPlayerId
Given the name of a player, get their id

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerName | `string` |  |



### Returns:
`PlayerId | null`

 



 

## getPlayerIdFromDbId
Returns null if player not in lobby

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| dbId | `PlayerDbId` |  |



### Returns:
`PlayerId | null`

 



 

## getPlayerIds
Get all the player ids.

### Returns:
`PlayerId[]`

 



 

## getPlayerMemberships
Get the memberships of your game a player has. Throws "This is not available" until you can sell: see Monetise your game in the docs.



```js
if (api.getPlayerMemberships(playerId).includes("vip")) {
  api.sendMessage(playerId, "Welcome back, VIP!")
}
```

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`string[]`

 

The IDs for World Code of the player's memberships of your game

 

## getPlayerPartyWhenJoined
Returns the party that the player was in when they joined the game. The returned object contains the playerDbIds, as well

as the playerIds if available, of the party leader and members.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
` { partyCode: string; playerDbIds: PlayerDbId[] } | null `

 



 

## getPlayerPhysicsState
Get physics state for player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`PlayerPhysicsState<PhysicsType>`

 



 

## getPlayerTargetInfo
Get the position of a player's target block and the block adjacent to it (e.g. where a block would be placed)





Note: This position is a tick ahead of the client's block target info (noa.targetedBlock),

since the client updates the blocktarget before the entities tick (and since it uses the renderposition of the camera)



This normally doesn't matter but if you are client predicting something based on noa.targetedBlock

(currently only applicable to in-engine code), you should not verify using this

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
` { position: [number, number, number]; normal: [number, number, number]; adjacent: [number, number, number] } `

 



 

## getPosition
Get position of a player / entity.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| entityId | `EntityId` |  |



### Returns:
`[number, number, number]`

 



 

## getProductInfo
Get one of your game's products by its ID, e.g. to show its price before prompting. Throws "This is not available" until you can sell: see Monetise your game in the docs.



```js
const info = api.getProductInfo("diamonds_10")
if (info) {
  api.sendMessage(playerId, info.name + ": " + info.priceSuperGems + " SuperGems")
}
```

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| productId | `string` | The product's ID for World Code, from your game's Monetise tab in Studio: 1-32 of a-z, 0-9 and _, or it throws |



### Returns:
`CreatorProductInfo | null`

 

Its `name`, `description`, `icon` (an item or block name, or a Font Awesome icon name such as "star"), `priceSuperGems` and `isOnSale`: false while players can't buy it in your published game, which is what it says in the world you export it from too (you can still buy it there as a test). null if there's no product with that ID to sell here: a membership's ID (use api.getMembershipInfo), in a world that isn't exported yet, not added yet (a new one takes a minute or two to arrive), rejected before approval, or stopped

 

## getQueuedStatus
Get the status of a queued command.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| id | `QueuedCommandId` | The ID of the queued command to get the status of. |



### Returns:
`QueuedStatusString`

 

NOT_IN_QUEUE, WAITING_TO_RUN, or CURRENTLY_RUNNING.

 

## getSchematicDimensions
Get a project schematic's stored dimensions as [x, y, z], including selection padding.

Uses the active project snapshot. Missing schematic paths throw an error.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| schematicPath | `string` | Project-relative path, including .bloxdschem. |



### Returns:
`[number, number, number]`

 



 

## getSelectedInventorySlotI
Get a player's currently selected inventory slot

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`number`

 



 

## getShieldAmount
Get the current shield of a lifeform (a player or mob).

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |



### Returns:
`number`

 



 

## getStandardChestFreeSlotCount
Get the amount of free slots in a standard chest

Returns null for non-chests

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| chestPos | `number[]` |  |



### Returns:
`number | null`

 

number

 

## getStandardChestItemAmount
The amount of an itemName a standard chest has.

Returns 0 if the standard chest has none, and a negative number if infinite.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| chestPos | `number[]` |  |
| itemName | `ItemName` |  |



### Returns:
`number`

 

number

 

## getStandardChestItems
Get all the items from a standard chest in order. Use this instead of repetitive calls to getStandardChestItemSlot

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| chestPos | `number[]` |  |



### Returns:
`(InvenItem | null)[]`

 



 

## getStandardChestItemSlot
Get the item at a chest slot. Null if empty otherwise format {name: itemName, amount: amountOfItem}

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| chestPos | `number[]` |  |
| idx | `number` |  |



### Returns:
`InvenItem | null`

 



 

## getUnitCoordinatesLifeformWithin
Get the up to 12 unit co-ordinates the entity is located within

(Samples the four horizontal corners at up to three vertical levels)

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `EntityId` |  |



### Returns:
`number[][]`

 

List of x, y, z positions e.g. [[-1, 0, 0], [-1, 1, 0], [-1, 2, 0]]

 

## getVariation
Get the current sub-variation name.

Returns `"default"` when there is no named sub-variation.

### Returns:
`string`

 



 

## getVehicleSeats
The seat layout for a vehicle entity - at minimum one driver seat (index 0), optionally more

passenger seats after it. Resolved from the spawned vehicle's def (`VehicleMeshEntityDef.seats`,

falling back to a single driver seat at the physics type/tier's own `riderOffset` default) or a

rideable mob's override (`getMobVehicleSeats`, falling back to its `rideHeight`). Throws if

`vehicleEId` is not a vehicle.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| vehicleEId | `EntityId` |  |



### Returns:
`VehicleSeat[]`

 



 

## getVehicleSetting
The current value of a physics setting for a specific vehicle entity: the value set via

`setVehicleSetting` if overridden, otherwise (when `returnDefaultIfNotOverridden`) the type/tier

default from the vehicle's physics state. Mirrors `getMobSetting`.



The one default not read from the type/tier is a mob's `riderOffset`, which comes from its ride height.



A vehicle whose definition gives it settings over its type/tier (e.g. the Monster Truck's driving icon, the

Amphibious Buggy's handling on water) is spawned with them as overrides, so they read as overridden here.



A per-block setting (e.g. `"IceCanAutoStep"`) is `undefined` when that block is unlisted, which means

the block does not change the setting rather than that the setting is off.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| vehicleEId | `EntityId` |  |
| setting | `TSetting` |  |
| returnDefaultIfNotOverridden | `boolean` |  |



### Returns:
`SettableVehicleSettingValue<TSetting>`

 



 

## getVelocity
Get the velocity of an entity

Will return [0, 0, 0] if the entity doesn't have a physics body

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |



### Returns:
`[number, number, number]`

 



 

## giveCurrencyAmount
Give a player an amount of currency. Can be negative to remove money.

The currency must exist for the player first, or this throws: make it with setCurrency (with an icon), e.g. in onPlayerJoin.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| currencyId | `string` |  |
| amount | `number` |  |





 

## giveItem
Inventory stuff

Give a player an item and a certain amount of that item.

Returns the amount of item added to the users inventory.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemName | `ItemName` |  |
| itemAmount | `number \| null` |  |
| attributes | `ItemAttributes` | An optional object for certain types of item. For guns this can contain the shotsLeft field which is the amount of ammo the gun currently has. |



### Returns:
`number`

 



 

## giveStandardChestItem
Give a standard chest an item and a certain amount of that item.

Returns the amount of item added to the chest.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| chestPos | `number[]` |  |
| itemName | `ItemName` |  |
| itemAmount | `number` |  |
| playerId | `PlayerId` | The player who is interacting with the chest. |
| attributes | `ItemAttributes` | An optional object for certain types of item. For guns this can contain the shotsLeft field which is the amount of ammo the gun currently has. |



### Returns:
`number`

 



 

## hasActiveQTE
Check whether the player has any qteRequests

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`boolean`

 



 

## hasEffect
Check if a lifeform has an effect.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |
| name | `string` |  |
| atOrAboveLevel | `number` | Checks whether the effect is at or above the given level |



### Returns:
`boolean`

 



 

## hasItem
Whether a player has an item

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemName | `ItemName` |  |



### Returns:
`boolean`

 

bool

 

## initiateMiddleScreenBar
This will initiate the MiddleScreenBar, starting at empty and filling up to full over the given duration.

Good to represent cooldowns (eg gun reload) or charged items (eg crossbow)

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| duration | `number` | ms over which the MiddleScreenBar fills up |
| chargeExpiresAutomatically | `boolean` | Defaults to true. If true, the bar will disappear upon reaching full. If false, the bar will remain at full until hidden with removeMiddleScreenBar |
| horizontalBarRemOffset | `number` | Offset the bar left or right (in css unit - rem) |





 

## inventoryIsFull
Whether the player has space in their inventory to get new blocks

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`boolean`

 



 

## isAlive
Whether a lifeform is alive or dead (or on the respawn screen, in a player's case).

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |



### Returns:
`boolean`

 



 

## isBlockInLoadedChunk
Check if the block at a specific position is in a loaded chunk.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |



### Returns:
`boolean`

 



 

## isInsideRect
Check if a position is within a cubic rectangle

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| coordsToCheck | `number[]` |  |
| pos1 | `number[]` | position of one corner |
| pos2 | `number[]` | position of opposite corner |
| addOneToMax | `boolean` |  |



### Returns:
`boolean`

 



 

## isMobile
Whether the player is on a mobile device or a computer.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`boolean`

 



 

## isNearInterrupt
Returns true if your code is about to be interrupted for exceeding its time budget.

Use this to break up long-running code into smaller chunks.





### Example:

```js
// Resume from where we stopped last time (or 0 on the first run)
let savedLoopCounter = 0

// ...

for (let i = savedLoopCounter; i < 1000; i++) {
	if (api.isNearInterrupt()) {
		// Out of time - remember our progress and stop before getting killed
		savedLoopCounter = i
		break
	}

	someExpensiveFunction()
}
```

### Returns:
`boolean`

 



 

## isPlayerCrouching
Check whether a player is crouching

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`boolean`

 



 

## isPublicLobby
Integer lobby names are public

### Returns:
`boolean`

 

boolean

 

## isUsingCustomGameTexturePack
Whether the player joined with this custom game's texture pack applied. False if they skipped applying it

(kicking them shows the prompt again when they rejoin).

Only published custom games prompt for their pack, so anywhere else this says so and returns true.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`boolean`

 



 

## kickPlayer
Kick a player from the lobby, showing them the reason.



NOTE: In a world's own lobby, World Code can't kick the world's owner or co-owners: they stay and see why.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| reason | `string` | Shown to the kicked player |





 

## killLifeform
Kill a lifeform, e.g. api.killLifeform(playerId).

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |
| whoKilled | ` LifeformId \| { lifeformId: LifeformId; withItem: string } ` | Optional: who killed them, as a lifeform id or { lifeformId, withItem }. Leave it out (not null) when nothing killed them |





 

## matchmakePlayer
Tell a player to disconnect from the current lobby and join a new one.



To connect to a specific variation, format is `gamename_variation`.

For Custom Games, this will be `classic_playerSchematic|XXXXXXXXXX` or

`classic_playerSchematic|XXXXXXXXXX|<varname>` for a named sub-variation.



NOTE: Players won't disconnect immediately (they may play an ad before being redirected).

In a world's own lobby, the world's owner and co-owners are asked first and can choose to stay.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| game | `string` | Defaults to the current game. |
| lobbyName | `string` | Defaults to "Quick Play" |





 

## matchmakeToVariation
Matchmake a player into a sub-variation of the current custom game.

Pass `"default"` for the default variation.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player to matchmake |
| varname | `string` | Sub-variation name (`[A-Za-z0-9_-]`, 1-32 chars), or `"default"` |





 

## now
Obtain Date.now() value saved at start of current game tick

### Returns:
`number`

 



 

## openChestForPlayer
Open a chest for a player.

If there is no chest, or the player cannot open it, do nothing.

WARNING: This may call "onPlayerAttemptOpenChest" to determine if the player has permission to open it. Using this function inside that callback risks infinite recursion.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |





 

## openShop
Open the shop UI for a player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| toggle | `boolean` | Whether to close the shop if it's already open. Leave this off when opening from an interaction: holding the interact button re-fires the alt action every ~50-150ms, so a toggle would flicker the shop open and closed until release. |
| forceCategoryKey | `ShopCategoryKey \| null` | If set, will change the shop to this category |
| onlyIfNonEmpty | `boolean` | If true, will only open the shop if the category (or shop, if no category is provided) is non-empty |





 

## passifyHostility
Clears any aggro the mob has towards the given lifeform.

If the mob is currently chasing or running away from it, this also transitions the mob back to idle.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` |  |
| targetLifeformId | `LifeformId` |  |





 

## playClientPredictedSound
See documentation for api.playSound

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| soundName | `string` |  |
| volume | `number` |  |
| rate | `number` |  |
| posSettings | ` { playerIdOrPos: EntityId \| number[] maxHearDist?: number refDistance?: number } ` |  |
| predictedBy | `EntityId` |  |





 

## playerIsInGame
Whether a player is currently in the game

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`boolean`

 



 

## playerIsLoggedIn
Whether a player is signed in to a Bloxd account: false for guests, who are still in the game.

To check that a player is still in the game, use playerIsInGame.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |



### Returns:
`boolean`

 



 

## playParticleEffect
Play particle effect on all clients, or only on some clients if clientPredictedBy is specified

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| opts | `TempParticleSystemOpts \| ParticlePresetOpts` |  |
| clientPredictedBy | `EntityId \| null` | Play only on clients where the entity clientPredictedBy is visible and not the viewing player |





 

## playSound


### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | hears the sound |
| soundName | `string` | Can also be a prefix. If so, a random sound with that prefix will be played |
| volume | `number` | 0-1. If it's too quiet and volume is 1, normalise your sound in audacity |
| rate | `number` | The speed of playback. Also affects pitch. 0.5-4. Lower playback = lower pitch Good for varying the sound. E.g. item pickup sound has a random rate between 1 and 1.5. |
| posSettings | ` { playerIdOrPos: EntityId \| number[] maxHearDist?: number refDistance?: number } ` | : EntityId \| number[], maxHearDist: number, refDistance: number} playerIdOrPos: The entity the sound originates from, or the position of the sound maxHearDist: sound is not played if player is further than this. Default 15 refDistance: higher means the sound decreases less in volume with distance. Default 3. Hitting is 4. Guns are 10 |





 

## preventFallDamageNextGrounding
Prevents the player from taking fall damage next time they land on the ground

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |





 

## progressBarUpdate
Update the progress bar in the bottom right corner.

Can be queued.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| toFraction | `number` | The fraction of the progress bar you want to be filled up. |
| toDuration | `number` | The time it takes for the bar to reach the given toFraction in ms. If this is too low and you queue multiple updates, this toFraction could be skipped. Treat 200ms as a minimum. |





 

## promptMembershipPurchase
Ask a player to join one of your game's memberships with their MemberCores. Bloxd shows them a popup with the membership's name, icon and price in MemberCores; nothing changes unless they press Join. A player who is a member already sees that they are instead, with no Join; closing it ends the prompt "declined". Give members their perks in onPlayerMembershipChanged, which also fires for each membership a player already has when they join, and when one ends while they are in your game. onPurchasePromptClosed tells you how every prompt ended. In the world you export your game from, joining is a test for players who can edit its code: it uses no MemberCores and ends the second time they leave, so they can check its perks come back when they rejoin. Throws "This is not available" until you can sell: see Monetise your game in the docs.



```js
onPlayerMembershipChanged = (playerId, membershipId, isActive, isTest) => {
  if (membershipId === "vip") {
    api.setClientOption(playerId, "speedMultiplier", isActive ? 1.5 : 1)
  }
}

api.promptMembershipPurchase(playerId, "vip")
```

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| membershipId | `string` | The membership's ID for World Code, from your game's Monetise tab in Studio: 1-32 of a-z, 0-9 and _, or it throws |



### Returns:
`string | null`

 

The prompt's id, or null if it couldn't open: there's no membership with that ID here (see api.getMembershipInfo), the player already has a prompt open or was prompted 10 times in the last minute, the membership isn't on sale (you can still join it as a test in the world you export your game from), you haven't defined onPlayerMembershipChanged or prompted from your code's top level, or it's a world that isn't exported yet or the player can't edit its code. Your Code Editor console says why, unless another prompt was open; in your published game it tells only you, while you're in it

 

## promptProductPurchase
Ask a player to buy one of your game's products for SuperGems. Bloxd shows them a purchase popup with the product's name, icon and price; nothing is charged unless they press Buy. Give them the product in onPlayerProductPurchased. onPurchasePromptClosed tells you how every prompt ended. In the world you export your game from, purchases by players who can edit its code are tests: nothing is charged. Throws "This is not available" until you can sell: see Monetise your game in the docs.



```js
onPlayerProductPurchased = (playerId, productId, promptId, isTest) => {
  if (productId === "diamonds_10") {
    api.giveItem(playerId, "Diamond", 10)
  }
}

api.promptProductPurchase(playerId, "diamonds_10")
```

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| productId | `string` | The product's ID for World Code, from your game's Monetise tab in Studio: 1-32 of a-z, 0-9 and _, or it throws |



### Returns:
`string | null`

 

The prompt's id, or null if it couldn't open: there's no product with that ID here (see api.getProductInfo), the player already has a prompt open or was prompted 10 times in the last minute, the product isn't on sale (you can still buy it as a test in the world you export your game from), you haven't defined onPlayerProductPurchased or prompted from your code's top level, or it's a world that isn't exported yet or the player can't edit its code. Your Code Editor console says why, unless another prompt was open; in your published game it tells only you, while you're in it

 

## queueCrosshairText
Schedule text to be displayed in the crosshair.

This text will be removed after the duration.

Stacking queued texts will schedule them to be displayed one after the other.

NOTE: Overriding the crosshairText client option may cause queued texts to be displayed incorrectly.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The ID of the player to display the text to. |
| text | `string \| CustomTextStyling` | The text to display. |
| duration | `number` | The duration of the text in milliseconds. |



### Returns:
`QueuedCommandId`

 

The ID of the queued command.

 

## queueMiddleTextLower
Schedule small text to be displayed in the middle of the screen (middleTextLower).

This text will be removed after the duration.

Stacking queued texts will schedule them to be displayed one after the other.

NOTE: Overriding the middleTextLower client option may cause queued texts to be displayed incorrectly.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The ID of the player to display the text to. |
| text | `string \| CustomTextStyling` | The text to display. |
| duration | `number` | The duration of the text in milliseconds. |



### Returns:
`QueuedCommandId`

 

The ID of the queued command.

 

## queueMiddleTextUpper
Schedule large text to be displayed in the middle of the screen (middleTextUpper).

This text will be removed after the duration.

Stacking queued texts will schedule them to be displayed one after the other.

NOTE: Overriding the middleTextUpper client option may cause queued texts to be displayed incorrectly.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The ID of the player to display the text to. |
| text | `string \| CustomTextStyling` | The text to display. |
| duration | `number` | The duration of the text in milliseconds. |



### Returns:
`QueuedCommandId`

 

The ID of the queued command.

 

## raycastForBlock
Raycast for a block in the world.

Given a position and a direction, find the first block that the "ray" hits.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| fromPos | `number[]` |  |
| dirVec | `number[]` |  |



### Returns:
`BlockRaycastResult`

 



 

## registerAnalyticsEvent
Register an event for analytics. Custom games only: anywhere else, World Code gets an error.

Special value is eventType "match" and eventValue "match_started" to mark the start of a match when calculating average quantities

Each player can send 20 events a minute. Each day a game can have 20 game categories, 20 event types in each and

50 event values for each type; once it goes past one, events at that level are dropped until midnight UTC

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `string` | The player associated with the event |
| eventType | `string` | The type of event e.g. "shop" or "death", at most 64 characters |
| eventValue | `string \| null` | The detail of the event e.g. the item bought or cause of death, at most 128 characters |
| gameCategoryId | `string \| null` | The game category id e.g. the map you're playing on or the variant of the game to filter by or compare, at most 128 characters |
| gameStartTimeMs | `number` | The time the game or match started in milliseconds since 1970, within the last 30 days - use to get event times relative to the start of the game. Each event also records the player's lifetime playtime |
| position | `[number, number, number] \| null` | Where the event happened, e.g. where the player died or the block they broke, shown on Studio's heatmap. In the same frame of reference as the game's registerAnalyticsPlayerPosition positions for this category. Without one, no position is recorded |
| numericValue | `number \| null` | A number the event measures, e.g. the coins earned, the round's score or the seconds it took. |





 

## registerAnalyticsPlayerPosition
Record where a player is for the analytics heatmap. Call it at a regular interval (e.g. once a second).

Custom games only: anywhere else, World Code gets an error.

Each player can send 120 positions a minute. Each day a game can send 100,000 different blocks (event positions

included); once it goes past that, positions are dropped until midnight UTC

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `string` | The player whose position to record |
| gameCategoryId | `string \| null` | The game category id e.g. the map you're playing on or the variant of the game to filter by, at most 128 characters |
| gameStartTimeMs | `number` | The time the game or match started in milliseconds since 1970, within the last 30 days - used to get a playback of positions |
| position | `[number, number, number] \| null` | The position of the player to record. Defaults to the player's global position. |





 

## removeAppliedSkin
Remove gamemode-applied skin from a player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |





 

## removeEffect
Remove an effect from a lifeform.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |
| name | `string` |  |





 

## removeFollowingEntityFromPlayer
Remove following entity from an entity. Does nothing for an entity that follows nothing, such as a dropped item

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `EntityId` |  |
| entityEId | `EntityId` |  |





 

## removeFromQueue
Remove a queued command from the queue.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| id | `QueuedCommandId` | The ID of the queued command to remove. |





 

## removeItemCraftingRecipes
Removes crafting recipes

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemName | `string \| null` | Removes all crafting recipes for the given player if null, otherwise removes the crafting recipes for the given item. |





 

## removeItemName
Remove an amount of item from a player's inventory

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemName | `ItemName` |  |
| amount | `number` |  |





 

## removeItemNameFromStandardChest
Remove an amount of item from a standardChest inventory

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| chestPos | `number[]` |  |
| itemName | `ItemName` |  |
| amount | `number` |  |
| playerId | `PlayerId` | The player who is interacting with the chest. |





 

## removeMiddleScreenBar
If there is any current middle screen bar running, this will hide it

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |





 

## resetCanChangeBlock
Remove any previous can/cant change block settings for a player at a specific co-ordinate

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |





 

## resetCanChangeBlockRect
Remove any previous can/cant change block rect settings for a player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| pos1 | `number[]` |  |
| pos2 | `number[]` |  |





 

## resetCanChangeBlockType
Remove any previous can/cant change block type settings for a player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| blockName | `BlockName` |  |





 

## resetCanPickUpItem
Reset a player's ability to pick up an item. itemId returned by createItemDrop.

Lifts one bar set by setCantPickUpItem: the player can pick the item up again only once every bar has been reset.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemId | `EntityId` |  |





 

## resetItemCraftingRecipes
Reset the crafting recipes for a given back to its original bloxd state

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemName | `string \| null` | Resets all crafting recipes for the given player if null, otherwise resets the crafting recipes for the given item. |





 

## resetShopItemForPlayer
Delete a specific player's overrides for a shop item.

Like other methods, it doesn't matter whether the overrides were created

using createShopItemForPlayer or by using updateShopItemForPlayer instead.

This method does nothing if the overrides don't exist or are defined internally by the engine.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player to reset the item for |
| categoryKey | `ShopCategoryKey` | The key of the category containing the item |
| itemKey | `ShopItemKey` | The unique key for the item |





 

## scalePlayerMeshNodes
Set an entity's meshScaling setting by 3d vector. Model node scaling is applied to lifeforms;

for mesh entities, this setting affects nametag placement and interaction reach, not the model's nodes.

State from prior calls to this api is lost so if you want to have multiple nodes scaled, pass in all the scales at once.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `EntityId` |  |
| nodeScales | `EntityMeshScalingMap` |  |





 

## sendFlyingMiddleMessage
Send a flying middle message to a specific player. "+N XP" messages that arrive faster than they show are added up into one ("+3 XP" twice shows "+6 XP"), and at most 6 of them fly at once.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | Id of the player |
| message | `string \| CustomTextStyling` | The text contained within the message. Can be either a string or use `Custom Text Styling`. |
| distanceFromAction | `number` | The distance from the action that has caused this message to be displayed, this value will be used to determine how the message flies across the screen. |
| lifetimeMs | `number` | How long the message will be visible in milliseconds. Defaults to 1000ms. |





 

## sendHitmarker
Show a hitmarker on the player's screen (the X-shaped crosshair flash indicating a successful hit).

Useful for custom weapons or things that need visual hit feedback.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player to show the hitmarker to |
| isCrit | `boolean` | If true, shows an enhanced critical-hit hitmarker with a longer, more dramatic animation |
| directionVector | `number[] \| null` | Optional [x, y, z] direction vector. When provided, the hitmarker appears at the projected screen position of that direction rather than at the centre of the screen. Same flow as mobile melee attacks where the tap point differs from screen centre. |





 

## sendMessage
Send a message to a specific player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | Id of the player |
| message | `string \| CustomTextStyling` | The text contained within the message. Can use `Custom Text Styling`. |
| style | ` { fontWeight?: number \| string; color?: string } ` | An optional style argument. Can contain values for fontWeight and color of the message. style is ignored if message uses custom text styling (i.e. is not a string). |





 

## sendOverShopInfo
Show a message over the shop in the same place that a shop item's onBoughtMessage is shown.

Displays for a couple seconds before disappearing

Use case is to show a dynamic message when player buys an item

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| info | `string \| CustomTextStyling` |  |





 

## sendTopRightHelper


### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| icon | `string` | Can be any icon from font-awesome. |
| text | `string` | The text to send. |
| opts | ` { duration?: number width?: number height?: number color?: string iconSizeMult?: number textAndIconColor?: string fontSize?: string } ` | Can include keys duration, width, height, color, iconSizeMult.  Default opts: { duration: 8, // seconds width: 400px, height: 100px, color: 'rgb(102, 102, 102)', // must be rgb in this format (hex not supported), iconSizeMult: 5, textAndIconColor: "white", // can be any colour supported by css (e.g. hex, rgb), fontSize: '17px', } |





 

## setAuraLevel
Set the aura level for a player - shortcut for setTotalAura(level * auraPerLevel)

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| level | `number` |  |





 

## setBlock
Set a block. Valid names are any block name, including 'Air'



This function is optimised for setting broad swathes of blocks. For example, if you have a 50x50x50 area you need to turn to air, it will run performantly if you call this in double nested loops.



IF you're only changing a few blocks, you want this to be super snappy for players, AND you're calling this outside of your _tick function, you can use api.setOptimisations(false).



If you want the optimisations for large quantities of blocks later on, then call api.setOptimisations(true) when you're done.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number \| number[]` | Can be an array |
| y | `number \| BlockName` | Should be blockname if first param is array |
| z | `number` |  |
| blockName | `BlockName` |  |





 

## setBlockData
Store data about a block in a performant manner. Data is cleared when block changes.

E.g. chest: `persisted.chestStr` is a JSON array of nulls and items, each with a string `name`; anything else in it is stored as a load reads it

Works well with blocks marked tickable (e.g. wheat)

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |
| data | `object` |  |





 

## setBlockRect
Helper function that sets all blocks in a rectangle to a specific block.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| pos1 | `number[]` | array [x, y, z] |
| pos2 | `number[]` | array [x, y, z] |
| blockName | `BlockName` |  |





 

## setBlockWalls
Create walls by providing two opposite corners of the cuboid

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| pos1 | `number[]` | array [x, y, z] |
| pos2 | `number[]` | array [x, y, z] |
| blockName | `BlockName` |  |
| hasFloor | `boolean` |  |
| hasCeiling | `boolean` |  |





 

## setCallbackValueFallback
Set a default value to be returned by your callback code if it throws an error.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| cbName | `UserCallbacks` | The name of the callback to set the default value for. |
| value | `any` | The default value to return. |





 

## setCameraDirection
Set the direction the player is looking.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| direction | `number[]` | a vector of the direction to look, format [x, y, z] |





 

## setCameraZoom
Set camera zoom for a player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| zoom | `number` |  |





 

## setCanChangeBlock
Let a player change a block at a specific co-ordinate. Useful when client option canChange is false.

Overrides blockRect and blockType settings, so also useful when you have disallowed changing of a block type with setCantChangeBlockType.

Using this on 1000s of blocks will cause lag - if that is needed, find a way to use setCanChangeBlockType.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |





 

## setCanChangeBlockRect
Make it so a player can Change blocks within two points. Coordinates are inclusive. E.g. if [0, 0, 0] is pos1

and [1, 1, 1] is pos2 then the 8 blocks contained within low and high will be able to be broken.

Overrides setCantChangeBlockType

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| pos1 | `number[]` | Arg as [x, y, z] |
| pos2 | `number[]` | Arg as [x, y, z] |





 

## setCanChangeBlockType
Lets a player Change a block type. Valid names are any block name, including 'Air'

Less priority than cant change block pos/can change block rect

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| blockName | `BlockName` |  |





 

## setCantChangeBlock
Prevents a player from changing a block at a specific co-ordinate. Useful when client option canChange is true.

Overrides blockRect and blockType settings, so also useful when you have allowed changing of a block type with setCantChangeBlockType.

Using this on 1000s of blocks will cause lag - if that is needed, find a way to use setCantChangeBlockType.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |





 

## setCantChangeBlockRect
Make it so a player cant Change blocks within two points. Coordinates are inclusive. E.g. if [0, 0, 0] is pos1

and [1, 1, 1] is pos2 then the 8 blocks contained within pos1 and pos2 won't be able to be broken.

Overrides setCanChangeBlockType

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| pos1 | `number[]` | Arg as [x, y, z] |
| pos2 | `number[]` | Arg as [x, y, z] |





 

## setCantChangeBlockType
Stops a player from changing a block type. Valid names are any block name, including 'Air'

Less priority than can change block pos/can change block rect

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| blockName | `BlockName` |  |





 

## setCantPickUpItem
Prevent a player from picking up an item. itemId returned by createItemDrop.

Each call adds one bar: the player can pick the item up again only once every bar has been reset with resetCanPickUpItem.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemId | `EntityId` |  |





 

## setChunkAsSchematic
Replace a world chunk with a chunk from a project schematic, including air and block data.

Both positions are block coordinates selecting their containing 32-block chunk.

Add schematics in the Code Editor. Missing paths or source chunks throw an error.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| schematicPath | `string` | Project-relative path, including .bloxdschem. |
| srcCoords | `[number, number, number]` | Block coordinates in the schematic's chunk grid (including selection padding). |
| destCoords | `[number, number, number]` | Block coordinates in the world. Existing blocks are replaced without break drops. |





 

## setClientOption
Modify a client option at runtime and send to the client if it changed

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| option | `PassedOption` | The name of the option |
| value | `ClientOptions[PassedOption]` | The new value of the option |





 

## setClientOptions
Modify client options at runtime

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| optionsObj | `Partial<ClientOptions>` | An object which contains key value pairs of new settings. E.g {canChange: true, speedMultiplier: false} |





 

## setClientOptionToDefault
Sets a client option to its default value. This will be the value stored in your game's defaultClientOptions, otherwise Bloxd's default.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| option | `ClientOption` |  |





 

## setCurrency
Dynamically define a currency for a player and show it on the HUD.

Amounts will persist between sessions if `persistent` is set to true.

Persistent currencies count towards db length limits.



Example usage:

```js
api.setCurrency(myId, "myCurrency", { amount: 100, icon: "coins", iconColour: "blue", persistent: true })
```

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| currencyId | `string` |  |
| info | `UgcCurrencyInfo` | { amount, icon } are required (icon is an icon name such as "coins"); iconColour, persistent, hidden and subtext are optional |





 

## setCurrencyAmount
Set the amount of a currency a player has. For persistent currencies, amount/subtext count towards db length limits.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| currencyId | `string` |  |
| amount | `number` |  |
| subtext | `string \| CustomTextStyling` |  |





 

## setDefaultMobSetting
Set the default value for a mob setting.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobType | `TMobType` |  |
| setting | `TMobSetting` |  |
| value | `MobSettings<TMobType>[TMobSetting]` |  |





 

## setDirectionArrow
Show a directional arrow indicator on the player's screen pointing toward a world position.

When the position is off-screen the indicator is a rotating chevron at the screen edge.

When the position is on-screen it becomes a small marker dot.



The arrow persists until explicitly cleared via `clearDirectionArrow`.

Calling again with the same `id` updates the existing arrow in-place.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player to show the arrow to |
| id | `string` | Unique identifier for this arrow (allows multiple concurrent arrows) |
| position | `number[]` | [x, y, z] world position the arrow should point toward |
| text | `string \| CustomTextStyling \| null` | Optional label rendered below the indicator. Supports CustomTextStyling for rich text with icons/colours. |
| showDistance | `boolean` | If true, displays the distance (in blocks) from the player to the arrow position. |
| style | `TextStyle \| null` | Optional style object (same format as CustomTextStyling's StyledText `style`). Controls chevron/marker colour, label typography, and opacity. |





 

## setEntityHeading


### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| entityId | `EntityId` |  |
| newHeading | `number` |  |





 

## setEntityRotation
Set the rotation for a server-auth entity.

A mob or player-shaped entity turns its head first; set the lockHeadToBody entity setting to turn its whole body.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| entityId | `EntityId` |  |
| xRotation | `number` |  |
| yRotation | `number` |  |
| zRotation | `number` |  |





 

## setEveryoneSettingForPlayer
Set a player's other-entity setting for every player, mob and Person mesh in the game.

includeNewJoiners=true means that the player will have the setting applied to new joiners.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| settingName | `Setting` |  |
| settingValue | `OtherEntitySettings[Setting]` |  |
| includeNewJoiners | `boolean` |  |





 

## setHealth
Set the current health of a lifeform (a player or mob).

If you want to set their health to more than their current max health, the optional increaseMaxHealthIfNeeded must be true.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |
| newHealth | `number \| null` | Can be null to make the player not have health |
| whoDidDamage | ` LifeformId \| { lifeformId: LifeformId; withItem: string } ` | Optional |
| increaseMaxHealthIfNeeded | `boolean` | Optional |



### Returns:
`boolean`

 



 

## setItemAmount
Set the amount of an item in an item entity

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| itemId | `EntityId` |  |
| newAmount | `number` |  |





 

## setItemSlot
Put an item in a specific index. Default hotbar is indexes 0-9

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemSlotIndex | `number` | 0-indexed |
| itemName | `ItemName` | Can be 'Air', in which case itemAmount will be ignored and the slot will be cleared. |
| itemAmount | `number \| null` | -1 for infinity. Should not be set, or null, for items that are not stackable. |
| attributes | `ItemAttributes` | An optional object for certain types of item. For guns this can contain the shotsLeft field which is the amount of ammo the gun currently has. `customAttributes.bar = { fraction, colour? }` (0 to 1, hex colour) draws a charge bar on the item's slot. A stack shares one bar, so make barred items unstackable. |
| tellClient | `boolean` | whether to tell client about it - results in desync between client and server if client doesnt locally perform the same action |





 

## setItemStat
Set a stat attribute for a block or item



NOTE: Only a subset of stats are customisable this way.

afterEatenItem requires an unstackable food.

minChargeStateToUse must be within the item's chargeStages and set on the base item, applying to all its charging variants.

fishingRodInfo adjusts existing rods; drops names the replacement mining drop.

fireInterval sets the ms between shots while fire is held (over 150), for an item that already fires on hold (Snowball Launcher, Paintball Guns).

Example: setItemStat(playerId, "Iron Dagger", "comboInfo", { comboWindowMs: 1000, comboMultipliers: [1, 1.5, 2] })

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| itemName | `ItemName` |  |
| stat | `K` |  |
| value | `AnyMetadataItem[K]` |  |





 

## setJoinsWaitForAds
Set whether a player who joins while an ad plays enters the world only once the ad ends, so nothing can hurt them

while they can't play. On by default. Turn it off in a round-based game, so a party's players are all in the lobby

when a round starts. Games using the `@plugins/sessionBasedGame` plugin have it off already.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| joinsWait | `boolean` |  |





 

## setLifeformScale
Set the visual + physical scale of a lifeform. A scale of 1 is the default size.

Bodies stop growing at 25 blocks wide and 90 tall (a player's at scale 50); past that only the model grows.

getLifeformScale returns the scale rounded to 32-bit precision (0.7 reads back as 0.699999988079071).

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |
| scale | `number` | Must be a positive number, from about 1.4e-45 to 3.4e38. |





 

## setLobbyDbValue
Sets a database value that is saved per lobby. This persists between sessions.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| key | `string` |  |
| value | `string \| number` |  |





 

## setMaxPlayers
Update the max players and soft max players matchmaking will use



softMaxPlayers is the number of players that matchmaking will route to using "Quick Play".

Once the softMaxPlayers limit is reached, this lobby can only be joined by requesting the lobby name or joining a friend.



maxPlayers is the absolute maximum: a lobby will not have more players than this.

Tip: softMaxPlayers should be around 90% of maxPlayers



WARNING: This change is not immediate, as it takes a while for matchmaking to find out.

Also, this will not kick players out of the lobby if set to a lower value than the current player count.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| softMaxPlayers | `number` | a whole number of players |
| maxPlayers | `number` | a whole number of players |





 

## setMobAiState
Sets the current AI state for the given mob.

Some AI states will require context such as the ID of the lifeform being chased.

The mob's AI normally moves on by itself after a few seconds, or when a player comes near.

Pass `{ hold: true }` to keep it in this state until you set another one.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` |  |
| state | `TState` |  |
| params | `MobAiStateParams<TState>` |  |
| opts | `MobAiStateOptions` | hold: never time out, ignore nearby players and don't fight back when hit. If its target leaves the game, or turns invisible while chased or watched, the mob goes idle and its AI takes over again. Taming it also ends the hold. |





 

## setMobSetting
Set the current value of a mob setting for a specific mob.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| mobId | `MobId` |  |
| setting | `TMobSetting` |  |
| value | `MobSettings<MobType>[TMobSetting]` |  |





 

## setMoonstoneChestItemSlot
Moonstone chests are a type of chest where a player accesses the same contents no matter the location of the moonstone chest

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| idx | `number` | 0-indexed |
| itemName | `ItemName` | Can be 'Air', in which case itemAmount will be ignored and the slot will be cleared. |
| itemAmount | `number \| null` | -1 for infinity. Should not be set, or null, for items that are not stackable. |
| metadata | `ItemAttributes` | An optional object for certain types of item. For guns this can contain the shotsLeft field which is the amount of ammo the gun currently has. |





 

## setOtherEntitySetting
Set a player's other-entity setting for a specific entity.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| relevantPlayerId | `PlayerId` |  |
| targetedEntityId | `EntityId` |  |
| settingName | `Setting` |  |
| settingValue | `OtherEntitySettings[Setting]` |  |





 

## setOtherEntitySettings
Set many of a player's other-entity settings for a specific entity.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| relevantPlayerId | `PlayerId` |  |
| targetedEntityId | `EntityId` |  |
| settingsObject | `Partial<OtherEntitySettings>` |  |





 

## setOtherEntitySettingToDefault
Reset a player's other-entity setting for a specific entity to the game's default value.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| relevantPlayerId | `PlayerId` |  |
| targetedEntityId | `EntityId` |  |
| settingName | `Setting` |  |





 

## setPlayerDbValue
Sets a database value that is saved per player. For custom games this persists between sessions and

between lobbies, and is shared across all of the game's variations (e.g. a hub and its sub-modes).

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| key | `string` |  |
| value | `string \| number` |  |





 

## setPlayerGamemode
Set the gamemode of a player. This is persistent across lobbies for custom games.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The ID of the player to set the gamemode of. |
| gamemode | `WorldGamemode` | The gamemode to set the player to. |





 

## setPlayerOpacity
Set an entity's opacity

A simple helper that calls setTargetedPlayerSettingForEveryone

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `EntityId` |  |
| opacity | `number` |  |





 

## setPlayerOpacityForOnePlayer
Set the opacity of an entity for one player

A simple helper that calls setOtherEntitySetting

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerIdWhoViewsOpacityPlayer | `PlayerId` | The player who sees that with opacity |
| playerIdOfOpacityPlayer | `EntityId` | The entity whose opacity is changed |
| opacity | `number` |  |





 

## setPlayerPhysicsState
Set physics state of player (vehicle type and tier).



For types that have tiers (e.g. BOAT, GLIDER, CAR), a `tier` of `null` defaults to the first

tier (0). Types without tiers (e.g. DEFAULT) must be given a `null` tier.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| physicsState | `PlayerPhysicsState<PhysicsType>` |  |
| positionOffset | `[number, number, number]` | Optional offset to adjust the player's collision box, which is at most 25 blocks wide and 90 tall |





 

## setPlayerPose
Set the pose of the player

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| pose | `PlayerPose` |  |
| poseOffset | `[number, number, number]` |  |





 

## setPlayerVehicle
Seat a player in a vehicle. Seat 0 drives; other seats follow the vehicle without movement control.

The player leaves their current vehicle and replaces anyone occupying the requested seat.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| vehicleEId | `EntityId` | A spawned vehicle or a rideable mob. |
| seatIndex | `number` | Seat index (default 0). |





 

## setPosition
Set position of a player / entity.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| entityId | `EntityId` |  |
| x | `number \| number[]` | Can also be an array, in which case y and z shouldn't be passed |
| y | `number` |  |
| z | `number` |  |





 

## setSelectedInventorySlotI
Force the player to have the ith inventory slot selected. E.g. newI 0 makes the player have the 0th inventory slot selected

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| newI | `number` | integer from 0-9 |





 

## setShieldAmount
Set the current shield of a lifeform.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| lifeformId | `LifeformId` |  |
| newShieldAmount | `number` |  |





 

## setStandardChestItemSlot


### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| chestPos | `number[]` |  |
| idx | `number` | 0-indexed |
| itemName | `ItemName` | Can be 'Air', in which case itemAmount will be ignored and the slot will be cleared. |
| itemAmount | `number \| null` | -1 for infinity. Should not be set, or null, for items that are not stackable. |
| playerId | `PlayerId` | The player who is interacting with the chest. |
| attributes | `ItemAttributes` | An optional object for certain types of item. For guns this can contain the shotsLeft field which is the amount of ammo the gun currently has. |





 

## setTargetedPlayerSettingForEveryone
Set every player's other-entity setting to a specific value for a particular entity.

includeNewJoiners=true means that new players joining the game will also have this other player setting applied.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| targetedPlayerId | `EntityId` |  |
| settingName | `Setting` |  |
| settingValue | `OtherEntitySettings[Setting]` |  |
| includeNewJoiners | `boolean` |  |





 

## setTotalAura
Sets the total aura for a player. Will not go over max level or under 0

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| totalAura | `number` |  |





 

## setVehicleSetting
Override a physics setting for a specific vehicle entity, replacing the type/tier default for that

vehicle's rider. The override is stored on the shared Bloxd and, when the vehicle currently has a

rider, replicated to that rider's client. Mirrors `setMobSetting`.



A setting can also be overridden for one block by naming the block first, e.g.

`setVehicleSetting(boatId, "IceCanAutoStep", true)`. That is stored as an entry of the matching

`<setting>ByBlock` record, which the physics tick reads as a precomputed block lookup.



An object setting such as `steering` is replaced whole, including one the vehicle's definition gave it: to change

one field, spread the current value, e.g. `{ ...getVehicleSetting(eId, "steering"), turnRate: 3 }`.



The rider's body is at most 25 blocks wide and 90 tall: a larger `width` or `height` acts as that.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| vehicleEId | `EntityId` |  |
| setting | `TSetting` |  |
| value | `SettableVehicleSettingValue<TSetting>` |  |





 

## setVelocity
Set the velocity of an entity

Throws an error if the entity doesn't have a physics body

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |
| x | `number` |  |
| y | `number` |  |
| z | `number` |  |





 

## setWalkThroughRect
Allow a player to walk through (or not walk through) voxels that are located within a given rectangle.

For blocks that are normally solid and not seethrough, the player will experience slight visual glitches while inside the block.



You could set both pos1 and pos2 to [0, 0, 0] to make only 0, 0, 0 walkthrough, for example.



A player standing inside a voxel that turns solid for them is lifted onto it if there is room above, including onto a CANT_WALK_THROUGH rect.

To let them stay where they are, remove the block before removing its exemption.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| pos1 | `number[]` | The one corner of the cuboid. Format [x, y, z] |
| pos2 | `number[]` | The top right corner of the cuboid. Format [x, y, z] |
| updateType | `WalkThroughType` | The type of update. Whether to make a rect solid, or able to be walked through. Pass DEFAULT_WALK_THROUGH with a previously passed rect to disable any walkthrough setting for that rect. |





 

## setWalkThroughType
Allow a player to walk through a type of block. For blocks that are normally solid and not seethrough, the player will experience slight visual glitches while inside the block.



A player standing inside a block that turns solid for them is lifted onto it if there is room above. To let them stay where they are, remove the block before making its type solid again.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| blockName | `BlockName` |  |
| disable | `boolean` | If you've enabled a player to walk through a block and want to make the block solid for them again, pass this with true. Otherwise you only need to pass playerId and blockName |





 

## shakePlayerCamera
Shake a player's camera.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |
| intensity | `number` | Shake "power" (0..1); the client clamps the accumulated power to 1. |
| durationMs | `number` | How long the shake lasts, in milliseconds. |





 

## showShopTutorial
Show the shop tutorial for a player. Will not be shown if they have ever seen the shop tutorial in your game before.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` |  |





 

## updateAudioEntity
Update an audio entity's config (sound, volume, falloff, rate). Only the provided fields

change.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |
| opts | `Partial<AudioEntityOpts>` | Any subset of soundName, volume, refDistance, maxHearDist, rate. |





 

## updateEntityNodeMeshAttachment
Attach/detach mesh instances to/from an entity

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |
| node | `EntityNamedNode` | node to attach to |
| type | `MeshType \| null` | if null, detaches mesh from this node |
| opts | `MeshEntityOpts[MeshType]` |  |
| offset | `[number, number, number]` |  |
| rotation | `[number, number, number]` |  |





 

## updateMeshEntity
Update a mesh entity. If used on a non-mesh entity, will do nothing.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| eId | `EntityId` |  |
| type | `MeshType` |  |
| opts | `MeshEntityOpts[MeshType]` |  |





 

## updateMeshParticleSystems
Updates the particle systems of multiple mesh entities at specified nodes

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| updates | `MeshParticleSystemUpdates` |  |





 

## updateShopItem
Update selected properties of an existing shop item.

For example, { canBuy: true } to allow players to purchase the item.

Throws an error if the item does not exist.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| categoryKey | `ShopCategoryKey` | The key of the category containing the item |
| itemKey | `ShopItemKey` | The unique key for the item |
| changes | `Partial<ShopItem>` | Partial shop item properties to update |





 

## updateShopItemForPlayer
Update selected properties of an existing shop item for a specific player.

For example, { canBuy: true } to allow this player to purchase the item.

Throws an error if the item does not exist.

### Parameters:
| Parameter | Type | Description |
|-----------|------|-------------|
| playerId | `PlayerId` | The player to update the item for |
| categoryKey | `ShopCategoryKey` | The key of the category containing the item |
| itemKey | `ShopItemKey` | The unique key for the item |
| changes | `Partial<ShopItem>` | Partial shop item properties to update |




