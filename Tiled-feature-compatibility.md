Tiled is a feature-rich tilemap editor. However, not all features can be supported by either Quack or GameMaker. The following attempts to list the features and their supported/non-supported status. The list may not be exhaustive.

The support status could be one of the following values:

**Yes**: This feature is supported by both Quack and GameMaker, and can be used. However there may be some subfeatures that are not supported, see other status lines for details

**No**: This feature is not supported at this time by either Quack or GameMaker, you should not use this feature as it may cause problems or unexpected behaviour

**No effect**: This feature is not supported at this time by either Quack or GameMaker, however, using this feature is likely safe and will have no effect/simply be ignored by Quack or GameMaker

**See note**: This feature may be implemented or used in a non-standard way, see notes column for more details.

**WIP**: Work is in progress to support this feature

Feature list correct as of Tiled 1.4

|Category|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Feature&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Support&nbsp;Status|Notes|
|---|---|---|---|
|**Map Properties**|Orientation|See note|Only `Orthoganal` supported|
||Tile Layer format|See note|Only `Base64 (zlib compressed)` supported|
||Tile render order|See note|Only `Right Dow` supported|
||Fixed Map size|Yes|   |
||Infinite Map size|Yes|Turning on Infinite maps will enable chunk loading mode|
||Tile size|See note|Tile size should be the same across all tilesets used. Unexpected behaviour can result otherwise|
|**Layers**|Tile Layers|Yes|   |
||Object Layers|Yes|   |
||Image Layers|No|   |
||Group Layers|Yes|   |
||Object Layers|Yes|   |
|**Layer Properties**|Layer Tinting|No effect|   |
|**Objects**|Rectangles|See note|Rectangles become instances if the `name` matches an object in GM. Origin is **top left** of rectangle|
||Point|See note|Points become instances if the `name` matches an object in GM|
||Ellipse|See note|Ellipses become instances if the `name` matches an object in GM|
||Polygon|See note|Polygons become instances if the `name` matches an object in GM|
||Polyline|See note|Polylines become instances if the `name` matches an object in GM|
||Tile|See note|Tiles become instances if the `name` matches an object in GM. The assigned tile is ignored. Origin is **bottom left** by default|
||Text|No effect|   |
|**Object Properties**|Size|No effect|  |
||Rotation|No effect/WIP|   |
||Stacking Order|No effect| |
||Flipping|No effect/WIP|   |
||Connected Objects|No effect|Quack assigns the Tiled ID to an instance variable `tiled_id`. Quack does not provide any object connecting, but it can be implemented by checking the custom property value against other objects' `tiled_id`|
|**Tilesets**|Tileset Based on Image|Yes|   |
||Tileset Based on Collection of Images|No|   |
|**Tileset Properties**|Name |See note|Quack uses the tileset's Name property to determine which GMS2 tileset resource is used, tileset name must therefore match the resource name in the GMS2 project. Quack's GMS2 project sync will create this for you|
||Object Alignment|See note|Quack will place the object at the origin specified. The assigned sprite's origin should match Object Alignment setting for alignment to be appear correct|
||Drawing Offset|No|   |
||Background Color|No effect|   |
||Orientation|No|Only `Orthogonal` supported|
||Columns|See note|Must match columns in GMS2 tileset resource|
||Image|See note|While a different image can be used to the GMS2 project, it would be a weird choice. Ideally use the same image as used in the GMS2 project. Quack's GMS2 project sync will use the sprite png from the project directly in Tiled|
|**Tile Properties**|Type|See Note|Setting Type will cause Tile Objects to have their `Type` property set, quack will set the `type` instance variable accordingly, this has no other effect; the variable is provided for you (the game dev) to use as you wish|
||Collisions|No effect/WIP||
||Animation|No effect||
|**Custom Properties**|bool|Yes||
||color|See note|Colors will translate to GMS2 BGR color values, the alpha channel will be ignored|
||file|See note|This will become a string of the file path, the file is not uploaded, no special handling is provided for files|
||float|Yes||
||int|Yes||
||object|See note|This will become an integer|
||string|Yes||
|**Infinite Maps**|Infinite Maps|Yes|Using infinite maps will turn on the chunk loading mode in Quack|
|**Worlds**|Worlds|No||