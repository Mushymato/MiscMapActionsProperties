# Actions

Each action will note what they can be used as:
- `Action`: map tile action, i.e. set the tile property `Action` on layer `Buildings`.
- `TouchAction`: map touch action, i.e. set the tile property `TouchAction` on layer `Back`.
- `TriggerAction`: trigger action action, which can be used in `Data/TriggerActions` and many other places.

### mushymato.MMAP_ShowConstruct \<builder\> [restrict]

- Can be used as either `Action` or `TouchAction` or `TriggerAction`.
- Opens the construction menu for specified builder (`Robin` or `Wizard` in vanilla)
- If restrict is given, prevent multiple buildings from being constructed at the same time.

### mushymato.MMAP_ShowConstructForCurrent \<builder\> [restrict]

- Can be used as either `Action` or `TouchAction` or `TriggerAction`.
- Opens the construction menu for the current area.
- Does nothing if the current area is not buildable.
- If restrict is given, prevent multiple buildings from being constructed at the same time.

### mushymato.MMAP_ShowShipping

- Can be used as either `Action` or `TouchAction` or `TriggerAction`.
- Opens the farm shipping bin, as in the one on the actual farm.
- Will fail if player does not have a shipping bin building on the farm.

### mushymato.MMAP_ShowBag \<bagInventoryId\> [bagKind]

- Can be used as either `Action` or `TouchAction` or `TriggerAction`.
- Opens a global inventory with the given inventory id. This id is always prefixed with `mushymato.MMAP#`, but it is recommended to prefix it with your own mod id too.
- This can be used to create junimo chest like containers, though automate will not work with it since they are not true "Chest" entities.
- Using `BigChest` as bag kind will make this chest a big chest with 70 slots, but it is up to the mod to consistently use `BigChest` for all places where this bag is accessible.
- Related GSQ: `mushymato.MMAP_BAG_HAS_ITEM [bagInvId] [itemId] [minCount] [maxCount]`: check that bag has some amount of an item.

### mushymato.MMAP_AddItemToBag \<bagInventoryId\> \<qualifiedItemId\> [amount] [quality]

- Can be used as either `Action` or `TouchAction` or `TriggerAction`.
- Adds an item to a specific MMAP global inventory bag.

## mushymato.MMAP_RemoveItemFromBag \<bagInventoryId\> \<qualifiedItemId\> [amount]

- Can be used as either `Action` or `TouchAction` or `TriggerAction`.
- Removes an item from a specific MMAP global inventory bag.

### mushymato.MMAP_ScaledOverlay \<fadeDuration\> \<texture\> [scalingMode[:scale]] [color] <a name="mushymato.MMAP_ScaledOverlay"></a>

- Can be used as either `Action` or `TouchAction` or `TriggerAction`.
- Works just like [the map property of same name](map-properties.md#mushymato.MMAP_ScaledOverlay), except this is activated and deactivated by actions.
- `fadeDuration` controls whether this performs a linear fade in. If there is another overlay active, fade it out at the same rate.
- If this action is used with only one argument, then the currently displayed scaled overlay is faded out at the given duration.
- `texture` is the texture asset, if not given then the current overlay is simply removed.
- `scalingMode` can be one of these values:
    - `Stretch`: stretch the texture over the screen without regard to aspect ratio.
    - `Fit`: Ensure the texture fits on the screen with aspect ratio preserved.
    - `LetterBox`: Like `Fit`, but draws black color over any place the texture does not cover.
    - `Cover`: Ensure the texture covers entire screen with aspect ratio preserved, with cropping done as needed.
    - `Absolute:[scale]`: Use a particular scale, e.g. `Absolute:4` to use 4x scale.
- `color` is the texture draw color.

### mushymato.MMAP_TAS \<X\> \<Y\> \<tasId\>+ <a name="mushymato.MMAP_TAS"></a>

- Can be used as either `Action` or `TouchAction` or `TriggerAction`.
- Spawns [TAS](temporary-animated-sprites.md) on the specified tile.
- Works nearly identical to the tile data version but does not respond to tile data changes.
- If you use -1000 -1000 as X and Y and this is a map or touch action, the TAS will spawn at the tile of the action.

### mushymato.MMAP_ToggleTAS \<spawnKey\> \<X\> \<Y\> \<tasId\>+

- Can be used as either `Action` or `TriggerAction`.
- Spawns [TAS](temporary-animated-sprites.md) on the specified tile, associated with a specific key.
- When activated again, remove the spawnned TAS.

### mushymato.MMAP_ContactTAS \<tasId\>+

- Can be used as `TouchAction`.
- Spawns the TAS while player is standing on the tile, removed if player moves off the tile.

### mushymato.MMAP_Critter [\<critterType\> [type dependent args]]+ <a name="mushymato.MMAP_Critter"></a>

- Can be used as `Action` or `TouchAction`.
- Does not take any coordinates, i.e. accept same arguments as the tile property version.
- Spawns critter on this tile on interaction.
- See [tile property mushymato.MMAP_Critter](tile-properties.md#mushymato.MMAP_Critter) for details.

### mushymato.MMAP_Critter \<X\> \<Y\> [\<critterType\> [type dependent args]]+

- Can be used as `TriggerAction`.
- Requires an X Y coordinate.
- Spawns critter on specific tile on use.
- See [tile property mushymato.MMAP_Critter](tile-properties.md#mushymato.MMAP_Critter) for details.

### mushymato.MMAP_CritterRandom \<chance\> [\<critterType\> [type dependent args]]+

- Can be used as `TriggerAction`.
- Requires a float chance for the critter to appear at any random tile in current location.
- Spawns critter at any tile in the map, randomly.
- See [tile property mushymato.MMAP_Critter](tile-properties.md#mushymato.MMAP_Critter) for details.

### mushymato.MMAP_HoleWrp \<location\> \<X\> \<Y\> [mailflag]

- Can be used as either `Action` or `TouchAction`.
- Arguments are identical to vanilla warp tile actions.
- When used with Action, the warp requires interaction, while TouchAction just sends the player directly down the hole.

### mushymato.MMAP_WrpBuilding [X Y]

Also available as: `mushymato.MMAP_MagicWrpBuilding [X Y]` (does the biiiiu and teleport effect), `mushymato.MMAP_HoleWrpBuilding [X Y]` (does the hole warp).

- Can be used as either `Action` or `TouchAction`, mainly for usage in building `ActionTiles` or `TileProperties`.
- Warps the player into the building that is occupying this tile.
- The building must have an interior, and ideally still define a `HumanDoor` which will serve as the exit tile.
- You can override the default behaviour of the warp point from 1 tile north of the first warp to by using the optional X Y arguments, to put the player anywhere inside the building.
- The original human door tile will still work.

_See [[CP] MMAP Examples/building_warp.json](../[CP]%20MMAP%20Examples/building_warp.json) for examples of adding this to building tile data_

### mushymato.MMAP_WrpBuildingOut [X Y]

Also available as: `mushymato.MMAP_MagicWrpBuildingOut [X Y]` (does the biiiiu and teleport effect), `mushymato.MMAP_HoleWrpBuildingOut [X Y]` (does the hole warp).

- Can be used as either `Action` or `TouchAction`, only valid in a building interior map.
- Warps the player out of a building, optionally to a position other than the default 1 tile below HumanDoor.
- X and Y arguments are relative to the building's top left tile, it can be negative.
- There's **no guarentee** that the warp out tile is not occupied, it's recommended to use `AdditionalPlacementTiles` to enforce a cleared tile.

### mushymato.MMAP_WrpHere [X Y] [facingDirection] [fadeToBlack] [relative] [audioCue]

- Can be used as either `Action`, `TouchAction`, or `TriggerAction`.
- Warps the player within the current map. This warp will not actually trigger any player warped events, it simply repositions the player within same map.
- This is primarily used to solve issues with warps within an instanced location, as a replacement to writing `X Y CurrentLocation X Y` warps.
- `facingDirection` controls the player's facing direction after the warp
    - 0: Up
    - 1: Right
    - 2: Down
    - 3: Left
    - -1: Keep original direction
- `fadeToBlack` accepts either true/false or a float number value
    - true: do the default fade to black. Equivalent to 0.02.
    - false: teleport the player without doing normal warp fade to black, this also does not trigger any on warp effects. Equivalent to 0.
    - number: accepts value between 0 and 1, controls speed of fade to black and then back to clear effect.
- If `relative` is true, move the player relative to the originating position. For map `Action` and `TouchAction`, this is the tile that supplied the action, for `TriggerAction`, this is the player's tile.
- If `audioCue` is given, play that sound on warp.

### mushymato.MMAP_PoolEntry [facingDirection] [velocity] [soundcue]

- Can be used as either `Action` or `TouchAction`.
- Combines `ChangeIntoSwimsuit`/`ChangeOutOfSwimsuit`/`PoolEntrance` into one action so that a single tile is enough for entering a pool.
- Use `facingDirection` to control which direction the player can enter from, it depends on the player's facing direction
    - 0: Can enter pool while facing up
    - 1: Can enter pool while facing right
    - 2: Can enter pool while facing down
    - 3: Can enter pool while facing left
    - -1: Any direction is valid
- Use `velocity` to increase how far the player shoots into/out of the pool, default 8
- Use `soundcue` to change the sound of entering/exiting the pool, by default it is `pullItemFromWater`

### mushymato.MMAP_FarmHouseUpgrade [upgradeDays]

- Can be used as `TriggerAction`.
- Makes the farmhouse upgrade overnight, as if robin finished constructing it today.
- Upgrade days will set number of days required

### mushymato.MMAP_SetFlooring [flooringId] [floorId]

- Can be used as `TriggerAction`.
- Sets the flooring of farmhouse

### mushymato.MMAP_SetWallpaper [wallpaperId] [floorId]

- Can be used as `TriggerAction`.
- Sets the wallpaper of farmhouse

### mushymato.MMAP_If \<GSQ\> ## \<if-case\> [## \<else-case\>]

- Can be used as either `Action` or `TouchAction`.
- Works like Trigger Action `If`, blocks the `if-case` Action behind a GSQ.
- Optionally allows a `else-case` Action.
- The action provided must match the usescase, e.g. if this If is on a TileAction, both the if-case and else-case actions should also be tile actions.

### mushymato.MMAP_QuestionDialogue \<question_dialog_id\> [included responses]+

- Can be used as either `Action`, `TouchAction`, or `TriggerAction`.
- See [question dialogue](question-dialogue.md) for more info.

### mushymato.MMAP_SetPanorama \<panoramaId\>

- Can be used as either `Action`, `TouchAction`, or `TriggerAction`.
- The `panoramaId` arguments refer to an entry in the `mushymato.MMAP/Panorama` custom asset, see [panorama docs](panorama.md) for details.
- You can use `CLEAR` as the panoramaId to clear the current panorama.
- There are some some panoramas provided by MMAP that can be used out of the box.
    - `MMAP_MountainView`: shows seasonal sky with some animated clouds, mountains, sunset, and stars at night.
    - `MMAP_ClearSky`: like `MMAP_MountainView` but without mountains and clouds.
    - `MMAP_IslandHorizon`: shows the island ocean horizon with clouds background.

### mushymato.MMAP_LaunchFireworks [type] [launchTx[:x:y:width:height]]

- Can be used as either `Action` or `TouchAction`.
- Can be used as `TriggerAction` with this format: `mushymato.MMAP_LaunchFireworks [X] [Y] [type] [launchTx[:x:y:width:height]]`
- Launch fireworks, which are visually just like the firework items.
- There are 3 values for `type`: 0/1/2 for Red/Purple/Green, and -1 gives a random one.
- You can define what is the "object" sprite being launched into the air with `launchTx`, and optionally the source rect, e.g. `TileSheets/Objects_2:16:16:16:16`.

### mushymato.MMAP_*DrawLayerToggle

Has 2 variants:
- `mushymato.MMAP_BuildingDrawLayerToggle <buildingId> <drawLayerIdPrefix>`
- `mushymato.MMAP_FurnitureDrawLayerToggle <furnitureId> <drawLayerIdPrefix>`

- Can be used as `Action` or `TouchAction`.
- `buildingId` is the building id as defined in asset, and `drawLayerIdPrefix` defines the group of draw layers to toggle.
- These are used in conjunction with [draw layer openAnim](draw-layers.md#openAnim) in `"Manual"`, see that page for more details.
- For buildings, you must supply the exact building ID, and it is possible to affect multiple draw layers with 1 action if the draw layers share a prefix for ID.
- For furniture, you must supply the exact unqualified furniture ID, and it is possible to affect multiple draw layers with 1 action if the draw layers share a prefix for ID.

## mushymato.MMAP_UpdateMapOverride \<location\> [[mode] [mapOverrideId]]

- Can be used as one of `Action`, `TouchAction`, or `TriggerAction`.
- Applies the given map overrides, see [map overrides docs](map-overrides.md) for details.
- `location`: Either `Here` or a location name.
- `mode`: Either `+` for adding an override, or `-` for removing an override.
- `mapOverrideId`: The map override id set in the data asset.

## mushymato.MMAP_ShowRenovations \<location\>

- Can be used as one of `Action`, `TouchAction`, or `TriggerAction`.
- Displays MMAP renovations available for the given location (either `Here` or a location name), see [map overrides docs](map-overrides.md) for details.

## mushymato.MMAP_PlaySound \<audioName\> [pitches] [isGlobal]

- Can be used as one of `Action`, `TouchAction`, or `TriggerAction`.
- Plays a given sound, optionally with pitch.
- You can give a `|` separated list of pitches, e.g. `600|800|1000|1200`.
- When `isGlobal` is true, the sound will be heard by all players, default `false`.
- Pitch does not work on all sounds but they definitely work on these:
    - `clam_tone`
    - `telephone_buttonPush`
    - `miniharp_note`
    - `pig`
    - `crystal`
    - `Duck`
    - `toyPiano`
    - `dustMeep`
    - `flute`

## mushymato.MMAP_SetTilesheet \<location\> \<tilesetName\> \<tilesheetAsset\>

- Can be used as one of `Action`, `TouchAction`, or `TriggerAction`.
- Changes the tilesheetAsset of a given tileset in the location's loaded map.
- This is similar to the logic used to alter the mine's tilesheet asset.

## Farmhouse Upgrade Relocation Solution

The following features combined make it possible for content mod authors to relocate things when farmhouse is upgrade, see `[CP] MMAP Examples/cr_rustic_relocate.json` for a full example.

### Map Property mushymato.MMAP_SkipMoveObjectsForHouseUpgrade

This map property disables the vanilla farmhouse object relocation logic, set it to any non empty value (e.g. `"T"`) on at least the first 2 farmhouse maps.
Special case: if you set this to `"F"`, the beds will not be automatically upgraded.

### Trigger mushymato.MMAP_MoveObjectsForHouseUpgrade

This trigger is raised when house is upgraded and game attempts to move farmhouse objects. It lets you perform the following action at the same timing as vanilla game.

### TriggerAction mushymato.MMAP_ShiftContents: \<SourceX\> \<SourceY\> \<TargetX\> \<TargetY\> \<AreaWidth\> \<AreaHeight\> [locationName]

This trigger action shifts things on map from one area to another area of the same shape, this is the same thing used by game for house upgrades, but it is more targeted. To properly relocate everything, slice up the farmhouse into matching rectangles and call this action as many time as needed in the trigger action.

- `SourceX`, `SourceY`: This is the top left corner of the area to move, on the previous level
- `TargetY`, `TargetX`: This is the top left corner of the area to move to, on the new level
- `AreaWidth`, `AreaHeight`: This is the size of the area to move.
- `locationName`: This is the (optional) location name. It defaults to the player's farmhouse and only need to be provided if you want to use this action on a different location. There are 2 special values:
    - `Here`: use current location
    - `Cellar`: use assigned cellar (though this seems oddly unreliable)

## Explode Actions

You can have a explosion from a bomb activate tile (Buildings layer) or touch (Back layer) actions, but to do this you must first enable it.

### Action mushymato.MMAP_EnableExplodeAction \<layer\>

- Can be used as one of `Action`, `TouchAction`, or `TriggerAction`.
- This action will make MMAP begin checking for potential tile/touch actions to activate on explosions.
- Once an explode action triggers or if the player leaves the map, the explode action is disabled until this enabling action is used.
- Only one layer can be active at a time, either `Back` or `Buildings`

### TileData mushymato.MMAP_ExplodeAction

- This is a tile data field that can hold an action.
- When used on the `Back` layer, the allowed actions is the same as `TouchAction`.
- when used on the `Buildings` layer, the allowed actions is the same as `Action`.
- As mentioned, you must enable exploding actions with `mushymato.MMAP_EnableExplodeAction` before these can be used.
