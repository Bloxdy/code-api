# Client Options

A player's "Client Options" impact what they are capable of doing in the world. For example you can give them a double jump by setting the player's `airJumpCount` to `1`. Alternatively their health bar can be increased by setting their `maxHealth` to `200`. These API methods allow you to modify the client options:

```js
/**
 * Modify a client option at runtime and send to the client if it changed
 *
 * @param {PlayerId} playerId
 * @param {PassedOption} option - The name of the option
 * @param {ClientOptions[PassedOption]} value - The new value of the option
 * @returns {void}
 */
setClientOption(playerId, option, value)

/**
 * Returns the current value of a client option
 *
 * @param {PlayerId} playerId
 * @param {PassedOption} option
 * @returns {ClientOptions[PassedOption]}
 */
getClientOption(playerId, option)

/**
 * Modify client options at runtime
 *
 * @param {PlayerId} playerId
 * @param {Partial<ClientOptions>} optionsObj - An object which contains key value pairs of new settings. E.g {canChange: true, speedMultiplier: false}
 * @returns {void}
 */
setClientOptions(playerId, optionsObj)

/**
 * Sets a client option to its default value. This will be the value stored in your game's defaultClientOptions, otherwise Bloxd's default.
 *
 * @param {PlayerId} playerId
 * @param {ClientOption} option
 * @returns {void}
 */
setClientOptionToDefault(playerId, option)
```

Here is the full list of available client options:


## airAccScale

**Type:** `number`

**Default:** `1`

Amount of acceleration to apply to airborne players.

 Only change if absolutely necessary i.e. Rocket Obby uses 0.25.

 Players are used to the default bloxd movement behaviour and speed,

 and may be put off from your game if different muscle memory is required.

 We suggest applying speed or slowness effects instead, using api.applyEffect.

 



## airFrictionScale

**Type:** `number`

**Default:** `1`

Amount of friction to apply to airborne players.

 Only change if absolutely necessary i.e. Rocket Obby uses 0.

 Players are used to the default bloxd movement behaviour and speed,

 and may be put off from your game if different muscle memory is required.

 We suggest applying speed or slowness effects instead, using api.applyEffect.

 



## airJumpCount

**Type:** `number`

**Default:** `0`

Amount of air jumps the player has

 



## airKeepsSurfaceVelocity

**Type:** `boolean`

**Default:** `false`

Whether a player who leaves a moving surface (a conveyor block's `surfaceVelocity`), by a jump, a jump pad or off

 its edge, keeps moving with it until they land, swim, climb, glide, float, fly or meet a cobweb: their steering,

 friction and drag stay relative to it, as on it, so a `setVelocity` mid-air is pulled back toward its speed. Off,

 the air takes the carried speed away as soon as they steer (the default).

 



## airMomentumConservation

**Type:** `boolean`

**Default:** `false`

Whether to allow the player to strafe and conserve momentum while airborne.

 Only change if absolutely necessary i.e. only Rocket Obby uses true.

 Players are used to the default bloxd movement behaviour and speed,

 and may be put off from your game if different muscle memory is required.

 We suggest applying speed or slowness effects instead, using api.applyEffect.

 



## ambientLightColourOverride

**Type:** `string`

**Default:** `null`

Ambient (absence of sky light) colour override - hex string e.g. #ffffff.

 



## arrowPotionEffectDuration

**Type:** `number`

**Default:** `6000`

Duration of arrow potion effects

 



## auraPerLevel

**Type:** `number`

**Default:** `100`

How much Aura XP is required per level.

 



## autoRespawn

**Type:** `boolean`

**Default:** `false`

If true, player will respawn automatically after secsToRespawn seconds

 



## blockReach

**Type:** `number`

**Default:** `6`

How far, in blocks from the eye, the player can break, place and use blocks. 0 to 20.

 



## bounciness

**Type:** `number`

**Default:** `0`

How much the player bounces off of solid blocks.

 A value of 1 is equivalent to every block acting as a mushroom.

 



## bunnyhopMaxMultiplier

**Type:** `number`

**Default:** `1.3`

Maximum multiplier for jump height when bunnyhopping

 



## cameraPositionOffset

**Type:** `[number, number, number]`

**Default:** `[0, 0, 0]`

Offsets the third-person camera from it's origin by [x, y, z] world units

 



## cameraRoll

**Type:** `number`

**Default:** `0`

Roll angle of the camera in radians. Useful for disorientation effects, death effects, etc.

 



## cameraRollTransitionMs

**Type:** `number`

**Default:** `0`

Duration in ms to animate/transition to the camera roll angle (when you change cameraRoll). 0 = instant.

 Useful for smooth camera roll transitions.

 



## cameraRotationOffset

**Type:** `[number, number, number]`

**Default:** `[0, 0, 0]`

Rotates the third-person camera around it's origin by [x, y, z] radians

 



## cameraTint

**Type:** `[number, number, number, number]`

**Default:** `null`

RGBA array [r, g, b, a] for camera screen tint effect. Values fall between 0 and 1.

 



## canAltAction

**Type:** `boolean`

**Default:** `true`

Whether the player can use the alt action key (right click on PC)

 



## canChange

**Type:** `boolean`

**Default:** `true`

Whether the player can change blocks

 



## canClimbWalls

**Type:** `boolean`

**Default:** `false`

Whether the player can climb walls

 



## canCraft

**Type:** `boolean`

**Default:** `true`

Whether to allow the player to craft items

 useFullInventory must be true for this to work

 



## canCrouch

**Type:** `boolean`

**Default:** `true`

Whether the player can crouch

 



## canCustomiseChar

**Type:** `boolean`

**Default:** `true`

Whether the player can customise their character

 



## canFish

**Type:** `boolean`

**Default:** `true`

Whether to allow players to fish with the default

 fishing gameplay in Bloxd. Disable this if you want

 to write custom (non-QTE) fishing mechanics

 



## canFly

**Type:** `boolean`

**Default:** `false`

Whether the player can fly without the rest of creative mode, e.g. as a reward. They double-tap jump to start or

 stop, or tap the Fly key on touch screens, and take no fall damage while this is on. If you turn it off while they

 are in the air they fall, and that one landing doesn't hurt them.

 

 `creative: true` lets the player fly too, whatever this is set to. `useCreativeInventory` is separate: set both to

 give both without the rest of creative mode.

 



## canPickBlocks

**Type:** `boolean`

**Default:** `true`

Whether the player can pick blocks (middle mouse click on PC), ignored unless `creative` or `useCreativeInventory` is true

 



## canPickUpItems

**Type:** `boolean`

**Default:** `true`

Whether to allow the player to pick up items

 



## canRecordReplays

**Type:** `boolean`

**Default:** `true`

When false, players can't record replays or save clips. Turning it off mid-game discards any recording in progress. Set it for the whole game, not per area: chunks load before players reach them, and turning it back on lets new clips include every loaded chunk.

 



## canSeeNametagsThroughWalls

**Type:** `boolean`

**Default:** `true`

Whether the player can see name tags through walls

 



## cantBreakError

**Type:** `string | CustomTextStyling`

**Default:** `null`

Error message for when the player fails to break a block

 



## cantBuildError

**Type:** `string | CustomTextStyling`

**Default:** `null`

Error message for when the player fails to place a block

 



## cantChangeError

**Type:** `string | CustomTextStyling`

**Default:** `"You cannot modify this block"`

Error message for when the player fails to change a block

 



## canUseZoomKey

**Type:** `boolean`

**Default:** `true`

Whether the player can use the zoom key

 



## chatChannels

**Type:** ` { channelName: string; elementContent: string | CustomTextStyling; elementBgColor: string; }[] `

**Default:** `null`

Allows player to select a channel that is passed as argument to onPlayerChat. See engineGameplayTypes.ts for expected format

 



## compassTarget

**Type:** `string | number | number[]`

**Default:** `[0, 0, 0]`

The target the compass will point towards

 



## creative

**Type:** `boolean`

**Default:** `false`

Whether the player is in creative mode: they can fly, take any item from the creative menu, place blocks without

 using them up and break blocks almost instantly.

 

 `true` turns on both `canFly` and `useCreativeInventory`, whatever they are set to. To give only one of those, leave

 `creative` as `false` and set that option. Setting `creative` back to `false` leaves the other two as you set them.

 



## crosshairText

**Type:** `string | CustomTextStyling`

**Default:** `""`

Text to display by the crosshair

 



## crouchingSpeed

**Type:** `number`

**Default:** `2`

Speed multiplier for the player when crouching.

 Players are used to the default bloxd movement behaviour and speed,

 and may be put off from your game if different muscle memory is required.

 We suggest applying speed or slowness effects instead, using api.applyEffect.

 



## crouchMobDetectionRadiusMultiplier

**Type:** `number`

**Default:** `2`

Mult for the radius within which mobs can detect the player when crouching.

 If a player's mult is 2, then mobs will think they are twice as far away.

 



## customButtons

**Type:** `CustomButtonsType`

**Default:** `null`

Custom buttons to show in game

 



## customVariationTitle

**Type:** `string`

**Default:** `""`

Overridden subtitle after the game name in the top-left header.

 



## dealingDamageDefaultMultiplier

**Type:** `number`

**Default:** `1`

Mult for when the player hits neither a leg or a head. Only applies to guns

 



## dealingDamageHeadMultiplier

**Type:** `number`

**Default:** `1.75`

Damage multiplier for when the player hits a head. Only applies to guns

 



## dealingDamageLegMultiplier

**Type:** `number`

**Default:** `1`

Damage multiplier for when the player hits a leg. Only applies to guns

 



## dealingDamageMultiplier

**Type:** `number`

**Default:** `1`

Damage multiplier for all types of damage

 



## defaultBlock

**Type:** `string`

**Default:** `"Block of Gold"`

The default block the player can change blocks to, used if canChange is true but useInventory is false

 



## dialogue

**Type:** ` { line: DialogueText; speakerName?: string | CustomTextStyling; voice?: SpeechVoice; animateIn?: boolean; } `

**Default:** `null`

A line of dialogue in the panel below the crosshair, revealed word by word with a blip in its voice per syllable.

 Each new value is a new line, which replays its reveal; null hides the panel.

 A line stays up until it is replaced or hidden, so World Code can use `sayDialogue` from `@plugins/dialogue` to hide it after a while.

 The voice presets are "soft", "regular", "dark", "high-pitched", "gruff", "lively", "posh" and "mechanical".

 ```ts
 {
     line: string | TranslatedText                 // `[[Item Name]]` shows the item's icon inline
     speakerName?: string | CustomTextStyling      // Shown above the line, such as a portrait icon and a name
     voice?: SpeechVoicePreset | SpeechSynth       // A preset such as "regular" or "soft", or every synth parameter. Omit for a silent line
     animateIn?: boolean                           // False shows the line whole, without its reveal or voice
 }
 ```

 



## droppedItemScale

**Type:** `number`

**Default:** `1`

Scale factor to use for dropped item meshes

 



## effectDamageDuration

**Type:** `number`

**Default:** `8000`

Duration of the +damage effect from plum

 



## effectDamageReductionDuration

**Type:** `number`

**Default:** `13000`

Duration of +damage reduction effect from pear

 



## effectHealthRegenDuration

**Type:** `number`

**Default:** `5000`

Duration of +health regen effect from cherry

 



## effectSpeedDuration

**Type:** `number`

**Default:** `8000`

Duration of +speed effect from cracked coconut

 



## ezBridging

**Type:** `boolean`

**Default:** `true`

Assisted bridging. When on, the player can place a block off the edge of the block they are

 standing on without aiming back at it, but that block grows in place and only becomes solid

 when finished - nothing can be placed off it until then.

 

 A block takes 900ms to finish, making assisted bridging 1.11 blocks/s: slower than crouch

 bridging and far slower than speed bridging, so the skill ceiling is preserved. A growing

 cell is never valid support, and the assist stops at one rather than looking past it, so

 bridging out along a single aim is paced one block at a time. In creative the block is

 placed instantly, as there is nothing to pace. `ezBridgingGrowMs` changes the growth time.

 



## ezBridgingGrowMs

**Type:** `number`

**Default:** `null`

How long, in whole milliseconds (0 to 60000), an ez bridging block takes to grow before it becomes

 solid. 0 places it instantly. Applies in creative too when set. Null uses the default: 900ms, or

 instant in creative.

 



## ezTowering

**Type:** `boolean`

**Default:** `true`

Assisted towering: a player with no movement input can place a block on the one beneath them - into

 their own feet: they jump and it is placed beneath them as their feet clear it. A player who can't

 jump up (flying, no jump, or able to fly) gets it grown there for `ezToweringGrowMs` instead, then

 lifted onto it. Only blocks ez bridging can place can be towered with.

 



## ezToweringGrowMs

**Type:** `number`

**Default:** `null`

How long, in whole milliseconds (0 to 60000), an ez towering block takes to grow before it becomes

 solid, for players who can't jump up (flying, no jump, or able to fly); everyone else jumps instead,

 so it doesn't change their towering speed. 0 places it instantly. Applies in creative too

 when set. Null uses the default: 900ms, or instant in creative.

 



## fallDamage

**Type:** `boolean`

**Default:** `false`

Whether to deal damage to the player when they fall

 



## fallingCritMultiplier

**Type:** `number`

**Default:** `0`

Damage multiplier for the player's melee hits while they are falling, shown as critical hits. From 0 to 10.

 0 means hits while falling are normal hits. 1.35 is 35% more damage, the falling crit Bloxd had before 21st December 2026.

 Works on players and mobs.

 



## fillBrokenBlocksWithWater

**Type:** `boolean`

**Default:** `false`

Whether a block the player breaks fills with flowing water when Water touches it from the side or above, rather than Air. The fill is no source: it drains once no Water touches it. With fluidFlow on, still Water fills it beside still Water, and the fill beside only flowing water.

 



## flySpeedMultiplier

**Type:** `number`

**Default:** `1.5`

Multiplier for the flying speed, for players who can fly (`creative` or `canFly`)

 



## fogBlockDistanceOverride

**Type:** `number`

**Default:** `null`

Blocks from the eye at which fog turns solid, thickening all the way out from the eye. Overrides

 fogChunkDistanceOverride and graphic settings when set.

 



## fogChunkDistanceOverride

**Type:** `number`

**Default:** `null`

Fog distance which overrides graphic settings. Uses graphic settings if null.

 



## fogColourOverride

**Type:** `string`

**Default:** `null`

RGB string for fog colour override. e.g. #ffffff

 



## fogOnSkybox

**Type:** `boolean`

**Default:** `false`

Applies fog to the skybox, which is otherwise unaffected by fog.

 



## forcedCameraDirection

**Type:** `[number, number, number]`

**Default:** `null`

Force the camera to look in a specific direction [x, y, z]. Set to null to allow free camera movement.

 



## forcedCameraDirectionTransitionMs

**Type:** `number`

**Default:** `0`

Duration in ms to animate/transition to the forced camera direction (when you change forcedCameraDirection). 0 = instant.

 Useful for smooth camera movements.

 



## gameCamera

**Type:** `CameraSettings`

**Default:** `{ mode: "default" }`

Takes over the player's camera. `mode` picks the kind of camera:

 - `"default"`: the player's own first or third person camera.

 - `"fixed"`: stands at `position`, looking at `lookAt` (a position or entity id, the player if left out) or along `lookDirection`.

 - `"follow"`: moves with `target` (the player if left out), `offset` blocks away (0 if left out); `offsetSpace: "target"` turns the offset with the target, +z ahead of it. Good for top-down, side-on and chase cameras. Set `avoidTerrain: true` to move in rather than go through terrain between the camera and the target. `anchor: "eye"` puts the offset from the target's eye rather than their feet, and looks where they look unless `lookAt` or `lookDirection` is set: watch another player through their eyes, their body hidden while the camera is inside it.

 - `"path"`: flies through `keyframes`, each with a `timeMs` and a `position`, and optionally `lookAt`, `lookDirection`, `fov` and `easing`. It stays on the last keyframe at the end, or set `loop: true` to go round again.

 - `"frame"`: keeps every one of `targets` (up to 64 positions or entity ids) in view, looking down `viewElevation` degrees (45 if left out) towards `viewHeading` (0, along +z), with `padding` blocks around them, between `closestDistance` and `furthestDistance` blocks away. Good for board game overviews, arenas and boss fights.

 `blendInMs` glides from the current view to the new camera over that many ms, or cuts straight to it at 0.

 Every mode, `"default"` included, also takes:

 - `transition: { colour, outMs, holdMs, inMs }`: fades through a colour instead of blending. The screen fades out to `colour` (`"#rrggbb"`, black if left out) over `outMs`. The view cuts to the new camera once the colour covers the screen, and a path's clock starts there. The colour holds for `holdMs` (0 if left out), then fades back in over `inMs`. Each fade takes 200 to 5000 ms, and the hold up to 5000 ms. To spare players flashing, a fade turns between going out and coming in at most once every 333 ms; until then it goes on as it was. A fade already showing keeps its colour until the screen clears. The colour covers the world and the HUD, including chat history and the chat button on touch screens. It doesn't cover menus, the chat being typed in, dialogue, the respawn and sleeping screens, QTEs, UI requests, touch controls or the settings button on touch screens. The HUD under the colour can still be clicked unless `hideHud` hides it. Until the cut, the camera on screen stays. Setting that camera again cancels the transition, even with a different `transition`, `letterbox` or `hideHud`. A change to the camera on its way in must repeat `transition`, or it cuts in at once.

 - `letterbox: true`: black bars across the top and bottom of the screen, for cutscenes. They slide in and out as it changes, or switch under the colour of a transition. A `"frame"` camera fits its targets between them. Presses on the bars do nothing in the world, and dragging on them doesn't turn the camera.

 - `hideHud: true`: hides the HUD while the camera is set, from the cut of a transition. What the player still needs stays: nametags, dialogue, the chat while they type, the respawn and sleeping screens, QTEs, UI requests, touch controls, menus, and the settings button on touch screens.

 The other modes also take `fov` in degrees, and `playerLook: { maxYaw, maxPitch }` to let the mouse look that many degrees either side of where the camera aims. Leave one out to lock that axis, as in `{ maxYaw: 180 }`.

 `playerFacing: "movement"` (the default) turns the player to face where they walk, `"camera"` to face where the camera looks, and `"cursor"` to face what is under the mouse cursor (or the last tap), which they mine, build, hit and shoot at, for top-down and isometric games. Walking is always relative to the camera.

 Setting the camera the player already has does nothing, so to replay a path from the start, set another camera first (in the same tick is fine).

 The player only sees the world and other entities near them, so keep cameras and their targets within their view distance.

 ```js
 // Top-down camera following the player, who aims with the mouse cursor
 api.setClientOption(playerId, "gameCamera", { mode: "follow", offset: [0, 20, 5], playerFacing: "cursor" })
 // Fly over the map for 8 seconds, looking at its centre
 api.setClientOption(playerId, "gameCamera", {
     mode: "path",
     keyframes: [
         { timeMs: 0, position: [0, 80, 0], lookAt: [50, 60, 50] },
         { timeMs: 8000, position: [100, 80, 0], lookAt: [50, 60, 50] },
     ],
 })
 // Spectate another player from behind
 api.setClientOption(playerId, "gameCamera", { mode: "follow", target: otherPlayerId, offset: [0, 3, -6], offsetSpace: "target", avoidTerrain: true })
 // ...or through their eyes
 api.setClientOption(playerId, "gameCamera", { mode: "follow", target: otherPlayerId, anchor: "eye" })
 // Keep every player in view from above, easing out as they spread apart (up to 64 targets)
 api.setClientOption(playerId, "gameCamera", { mode: "frame", targets: api.getPlayerIds().slice(0, 64), viewElevation: 60 })
 // Back to the player's own camera, gliding there over half a second
 api.setClientOption(playerId, "gameCamera", { mode: "default", blendInMs: 500 })
 // A cutscene: fade through black into a path, with letterbox bars and no HUD
 const transition = { outMs: 500, holdMs: 250, inMs: 600 }
 api.setClientOption(playerId, "gameCamera", { mode: "path", keyframes, transition, letterbox: true, hideHud: true })
 // ...and when it ends, fade back to the player's own camera
 api.setClientOption(playerId, "gameCamera", { mode: "default", transition })
 ```

 



## gravityMultiplier

**Type:** `number`

**Default:** `1`

Multiplier applied to gravity during normal movement.

 Set to 1 for default gravity.

 



## groundArrowPath

**Type:** ` { target: [number, number, number]; colour?: string; } `

**Default:** `null`

Renders a terrain-following strip of animated chevron arrows on the ground from this player to the target position.

 The arrow path is not visible to other players.

 Configure a target position with `target: [x, y, z]` to show, or null to hide.

 Optional `colour` is any CSS colour string (e.g. "red", "#ffaa00", "rgb(255,0,0)"), or null for default white.

 



## groundFrictionScale

**Type:** `number`

**Default:** `1`

Amount of friction to apply to grounded players.

 Only change if absolutely necessary i.e. Rocket Obby uses 3.

 Players are used to the default bloxd movement behaviour and speed,

 and may be put off from your game if different muscle memory is required.

 We suggest applying speed or slowness effects instead, using api.applyEffect.

 



## gunshotOrigin

**Type:** `GunshotOrigin`

**Default:** `"default"`

Where gunshots originate from.

 -"default" preserves classic bloxd behavior (casts originate from the camera in third person).

 -"head" always spawns raycasts from the player's head. Useful for certain camera perspectives.

 



## headerChips

**Type:** `HeaderChip[]`

**Default:** `[]`

A row of compact chips shown in the top-left HUD strip, concatenated immediately after the FPS counter,

 coordinates and room name. Each chip is bare text or a TextWithDisplayOptions wrapper to toggle its

 background panel.

 



## healthRegenAmount

**Type:** `number`

**Default:** `0.05`

Fraction of max health that regens each regen tick

 



## healthRegenInterval

**Type:** `number`

**Default:** `4000`

How often health regen is ticked

 



## healthRegenStartAfter

**Type:** `number`

**Default:** `5000`

How long after a player receives damage to start regen again

 



## heldLightColourOverride

**Type:** `string`

**Default:** `null`

Held item light colour override - hex colour string e.g. #ffffff. Applied regardless of any held item.

 



## heldLightConeAngleOverride

**Type:** `number`

**Default:** `null`

Held item light cone angle override. Angle is measured in degrees. Larger number = wider beam.

 



## heldLightRangeOverride

**Type:** `number`

**Default:** `null`

Held item light range override. Distance is measured in blocks.

 



## hideCoordinates

**Type:** `boolean`

**Default:** `false`

When true, hides world and chunk coordinates regardless of the player's setting.

 



## highlightedHotbarSlots

**Type:** `number[]`

**Default:** `[]`

Hotbar slots (0-based) that pulse to draw the player's eye, e.g. to the item a tutorial wants them to use.

 [] for none.

 



## horizontalKnockbackMultiplier

**Type:** `number`

**Default:** `1`

Multiplier for horizontal knockback when dealing damage

 



## initialHealth

**Type:** `number`

**Default:** `100`

Health upon joining or respawning. Can be null for the player to not have health

 



## initialShield

**Type:** `number`

**Default:** `0`

Shield upon joining or respawning

 



## inventoryColourOverride

**Type:** `string`

**Default:** `null`

Background colour of the hotbar, inventory and crafting panels, as a hex string e.g. "#682323".

 Slot colours are derived from it. Chests and crafting stations keep their own colours.

 null uses the default colours.

 



## inventoryItemsMoveable

**Type:** `boolean`

**Default:** `true`

Whether the player can move items in their inventory, only applicable if useInventory is true.

 With this off, they can still drop their own items, but can't take items from the creative menu, not even by dropping them.

 



## invincible

**Type:** `boolean`

**Default:** `false`

Whether the player is invincible

 



## isReceivingDamageCooldownGlobal

**Type:** `boolean`

**Default:** `true`

When the player is attacked, a short cooldown prevents further damage from the same attack type. If true, all attackers share that cooldown. If false, each attacker has their own.

 



## jumpAmount

**Type:** `number`

**Default:** `8`

Amount of jump power the player has

 



## jumpHoldThrust

**Type:** ` { maxUpSpeed: number; force: number; } `

**Default:** `null`

Jetpack-style lift while the player holds jump in the air: `{ maxUpSpeed, force }`, or null for off.

 Pushes up with `force` (blocks/s per second, 0 to 45; gravity is 20 times `gravityMultiplier`) until the player's vertical speed nears `maxUpSpeed` (blocks/s, -20 to 20).

 With `force` above gravity the player climbs at about `maxUpSpeed - gravity / force`, e.g. `{ maxUpSpeed: 8, force: 36 }` climbs at about 7.4 blocks/s.

 A negative `maxUpSpeed` slows a fall instead, e.g. `{ maxUpSpeed: -3, force: 36 }` glides down at about 3.6 blocks/s.

 With `force` at or below gravity it only weakens gravity by `force`: the player never reaches `maxUpSpeed` and a fall keeps speeding up.

 No effect on the ground, in water, on ladders or climbable walls, in cobwebs, while flying, in vehicles, or with a glider or other held vehicle selected.

 Separate from the jump itself: a `jumpAmount` or jump multiplier of 0 doesn't turn it off.

 It still pushes while the player is knocked back, so a held jump can soften or extend a hit.

 



## killstreakDuration

**Type:** `number`

**Default:** `200000000`

Duration before a killstreak expires. (defaults to never expiring)

 



## lightingOverride

**Type:** `boolean`

**Default:** `null`

When null, just use the player's graphics setting. When set, forces lighting on (true) or off (false).

 



## lobbyLeaderboardInfo

**Type:** `LobbyLeaderboardInfo`

**Default:** 
```ts
{
name: {
	displayName: "Name",
	sortPriority: 0,
},
	}
```

Columns of the lobby leaderboard

 



## maxAuraLevel

**Type:** `number`

**Default:** `0`

The maximum Aura Level attainable - Set to 0 to disable Aura XP

 



## maxHealth

**Type:** `number`

**Default:** `100`

Maximum health the player can have

 



## maxPlayerZoom

**Type:** `number`

**Default:** `15`

Maximum camera zoom level for the player

 



## maxShield

**Type:** `number`

**Default:** `100`

Maximum shield the player can have

 



## middleTextLower

**Type:** `string | CustomTextStyling | TextWithDisplayOptions`

**Default:** `""`

Small text to display in the middle of the screen

 



## middleTextTop

**Type:** `string | CustomTextStyling | TextWithDisplayOptions`

**Default:** `""`

Text to display centred at the very top of the screen, in line with the FPS counter, coordinates and room name.

 Drops to immediately below that strip when a centred placement would not fit without overlapping it.

 



## middleTextUpper

**Type:** `string | CustomTextStyling | TextWithDisplayOptions`

**Default:** `""`

Large text to display in the middle of the screen

 



## minChunkAddDist

**Type:** `[number, number]`

**Default:** `[2, 2]`

Minimum size of region around player where chunks are loaded.

 Format [horizontalMinChunkRadius, verticalMinChunkRadius].

 Each value should be between 2 and 4.

 

 We recommend leaving this at the default of [2, 2] unless you have a specific reason to change it.

 (e.g. you need players to see the bottom of a dropper)

 This is because higher values can be laggier on low-end devices.

 



## movementBasedFovScale

**Type:** `number`

**Default:** `1`

Amount that player camera is affected by movement based fov

 



## music

**Type:** `Song`

**Default:** `null`

The music track to play in the background

 



## musicVolumeLevel

**Type:** `number`

**Default:** `0.6`

Volume level for the music

 



## numClosestPlayersVisible

**Type:** `number`

**Default:** `null`

If set, clients will only be able to see the closest x players (good for client perf in games with many players)

 



## playerZoom

**Type:** `number`

**Default:** `0`

Default camera zoom level for the player

 



## potionEffectDuration

**Type:** `number`

**Default:** `12000`

Duration of potion effects

 



## predictDroppedItems

**Type:** `boolean`

**Default:** `false`

Whether an item the player drops, and the item a block they break drops, shows at once on their screen, moving as the

 server will move it, rather than a round trip later. Only for games whose onPlayerDropItem and onPlayerChangeBlock

 leave drops alone: a drop the game prevents or replaces shows for a moment.

 



## preserveProtectedFluidSources

**Type:** `boolean`

**Default:** `false`

Whether empty buckets can collect protected water/lava without removing the source block.

 



## proximityFadeDistance

**Type:** `number`

**Default:** `0.625`

Distance in blocks over which we reduce the opacity of entities as they approach the camera.

 



## proximityFadeMinOpacity

**Type:** `number`

**Default:** `0.5`

Minimum opacity multiplier reachable when fading entities based on camera proximity.

 The player's own model is always able to fade to 0, and entities being ridden stay fully opaque (as if this value was 1).

 



## receivingDamageMultiplier

**Type:** `number`

**Default:** `1`

Damage multiplier for all types of incoming damage

 



## respawnButtonText

**Type:** `string`

**Default:** `"general:respawn"`

Text to show on respawn button. (E.g. "Spectate")

 



## RightInfoText

**Type:** `string | CustomTextStyling | TextWithDisplayOptions`

**Default:** `""`

Text to display in the right info box

 



## runningSpeed

**Type:** `number`

**Default:** `7`

Running speed for the player.

 STRONGLY recommend using `speedMultiplier` unless you have a specific use case for this, runningSpeed doesn't make UX sense on mobile.

 (Walking speed is ignored for mobile players, mobile player speed is determined by joystick input and the max of runningSpeed & walkingSpeed).

 

 Players are used to the default bloxd movement behaviour and speed,

 and may be put off from your game if different muscle memory is required.

 We suggest applying speed or slowness effects instead, using api.applyEffect.

 

 The only use case for walkingSpeed/runningSpeed over speedMultiplier or speed effects is to disable running or to inverse walking/running (so you run by default and e.g. hold shift to go slower).

 



## secsToRespawn

**Type:** `number`

**Default:** `5`

After dying the player can respawn after this many seconds

 



## showBasicMovementControls

**Type:** `boolean`

**Default:** `true`

Whether to show basic movement controls

 



## showChatBubbles

**Type:** `boolean`

**Default:** `false`

Whether the viewer renders speech bubbles above other players when they send chat messages. Off by default.

 



## showKillfeed

**Type:** `boolean`

**Default:** `true`

Whether to show the killfeed

 



## showPlayersInUnloadedChunks

**Type:** `boolean`

**Default:** `false`

Whether to show the player in unloaded chunks

 



## showProgressBar

**Type:** `boolean`

**Default:** `false`

Whether to show the progress bar

 



## skyBox

**Type:** `string | EarthSkyBox`

**Default:** `"default"`

Not recommended to use anything other than "default" as client FPS can drop while loading the skybox

 



## skyLightColourOverride

**Type:** `string`

**Default:** `null`

Sky light colour override - hex string e.g. #ffffff.

 



## spectatingPlayer

**Type:** `string`

**Default:** `null`

Spectates another player: the camera follows them from behind, and the HUD shows theirs (health, effects, hits,

 objective arrows, middle-screen bar, progress bar, game text, and their hotbar and inventory as a view only) under a

 "Spectating" banner. While spectating, the player can't use, place, craft with or drop items. Set it back to null to

 give the player their own HUD and camera back (the camera only if you haven't set `gameCamera` since). For another

 view, set `gameCamera` with it (in the same `setClientOptions` call) or after it, each time it changes:

 `{ mode: "follow", target: otherPlayerId, anchor: "eye" }` watches through their eyes. It goes back to null by itself

 when the spectated player leaves. The player's own id, or any id while a session game's spectator camera has the

 player, leaves it as it was, without `onClientOptionUpdated`. The player only sees what is near their own body, so

 keep them near the player they spectate (the spectated player is always shown).

 ```js
 // Watch the player who is winning; null to stop
 api.setClientOption(playerId, "spectatingPlayer", leaderId)
 ```

 



## speedMultiplier

**Type:** `number`

**Default:** `1`

Speed multiplier for the player.

 Players are used to the default bloxd movement behaviour and speed,

 and may be put off from your game if different muscle memory is required.

 We suggest applying speed or slowness effects instead, using api.applyEffect.

 



## splashPotionEffectDuration

**Type:** `number`

**Default:** `8000`

Duration of splash potion effects

 



## stompDamageMultiplier

**Type:** `number`

**Default:** `0`

Mult for the damage done by "stomping" on a lifeform, i.e.: falling on them wearing Spiked Boots.

 



## stompDamageRadius

**Type:** `number`

**Default:** `0`

Radius around the player that will be affected by the stomp damage.

 



## strictFluidBuckets

**Type:** `boolean`

**Default:** `true`

Whether a player can place fluid when canChange is false

 



## touchscreenActionButton

**Type:** `string | CustomTextStyling`

**Default:** `null`

The contents of the action button. Supports custom text styling. onTouchscreenActionButton will be called when button pressed.

 



## ttbMultiplier

**Type:** `number`

**Default:** `1`

Multiplier for the time to break any block

 



## useCreativeInventory

**Type:** `boolean`

**Default:** `false`

Whether the player gets the creative menu without the rest of creative mode: they can take any item from it, free and

 as often as they like, and pick blocks (see `canPickBlocks`). Blocks they place are used up and breaking takes the

 normal time. They can drop, trade and store what they take. The menu replaces crafting by hand in their inventory, as

 it does in creative; crafting tables still work. It never swaps away an item they hold: they take into an empty slot.

 Placing an item of their own on the menu deletes it, as in creative. Needs `useInventory`, `useFullInventory` and `inventoryItemsMoveable`.

 

 `creative: true` gives the player the creative menu too, whatever this is set to. `canFly` is separate: set both to

 give both without the rest of creative mode.

 



## useFullInventory

**Type:** `boolean`

**Default:** `true`

For now just enables the UI of the full inventory

 



## useInventory

**Type:** `boolean`

**Default:** `true`

Whether to allow the player to use the inventory

 Disabling this will also disable the hotbar

 



## usePlayAgainButton

**Type:** `boolean`

**Default:** `false`

When player is dead, also show a play again button to matchmake player into a new lobby. Mostly useful for sessionBased games

 



## useRespawnButton

**Type:** `boolean`

**Default:** `true`

Whether the player can use the respawn button. Otherwise forces either play again or exit

 



## verticalKnockbackMultiplier

**Type:** `number`

**Default:** `1`

Multiplier for vertical knockback when dealing damage

 



## visionMinLightColour

**Type:** `string`

**Default:** `null`

The dimmest light the player can see by - hex string e.g. #ffffff. Anywhere darker is lifted

 to it, e.g. caves and night, after the sky/ambient colour overrides. Used by Night Vision.

 



## walkingSpeed

**Type:** `number`

**Default:** `4`

Walking speed for the player.

 STRONGLY recommend using `speedMultiplier` unless you have a specific use case for this, walkingSpeed doesn't make UX sense on mobile.

 (Walking speed ignored for mobile players, mobile player speed is determined by joystick input and the max of runningSpeed & walkingSpeed).

 

 Players are used to the default bloxd movement behaviour and speed,

 and may be put off from your game if different muscle memory is required.

 We suggest applying speed or slowness effects instead, using api.applyEffect.

 

 The only use case for walkingSpeed/runningSpeed over speedMultiplier or speed effects is to disable running or to inverse walking/running (so you run by default and e.g. hold shift to go slower).

 



## zoomOutDistance

**Type:** `number`

**Default:** `3`

Distance to zoom the camera out to

 



