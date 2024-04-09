WIP list of all objects in GSTHD and the properties they accept.

TODO: come up with a better name for this page

## Types
List of all types that are mentioned in this document

| Name  | Description |
| ------------- | ------------- | 
| bool | either `true` or `false` |
| color | A string of ***three*** numbers between 0 and 255 representing the RGB values of a colour. Formatted as `"R, G, B"`|
| int | A whole number between -2,147,483,648 and 2,147,483,647 (inclusive) |
| MedallionLabel | See: (TODO: link to MedallionLabel section of this page) |
| string | Text |
| string[] | A list of strings. Formatted as `["string1", "string2", "etc"]` |

### KnownColor
See: [this page](http://www.flounder.com/csharp_color_table.htm) for the list of C# known colours

# AppSize

Denotes the settings for the layout

| Name  | Type | Default Value | Description |
| ------------- | ------------- | ------------- | ------------- |
| Width  | int  |   | Width of the layout window |
| Height  | int  |   | Height of the layout window |
| DefaultSongMarkerImages | string[] | `null` | The default images used as markers by **`Song`** objects (if those songs do not include their own) |
| DefaultGossipStoneImages | string[] | `null` | The default images of **`GossipStone`** objects (if those stones do not include their own) |
| DefaultPathGoalImages | string[] | `null` | The default images used as path goal images of `PanelWoth` objects (if those panels do not include their own) |
| DefaultWothGossipStoneCount | int | `null` | The default number of `GossipStone`s within a `PanelWoth` object (if those panels do not include their own) |
| DefaultPathGoalCount | int | `null` | The default number of path goal objects within a `PanelWoth` object (if those panels do not include their own)|
| WothColors | string[] | | The KnownColors for text used by `PanelWoth` and `PanelQuantity` objects (overrides `DefaultWothColors` of settings.json) |
| BarrenColors | string[] | | The KnownColors for text used by `PanelBarren` objects (overrides `DefaultBarrenColors` of settings.json) |
| DefaultWothColorIndex | int | 0 | The starting index for iterating through the list of `WothColors` (overrides `DefaultWothColorIndex` of settings.json) |
| DefaultDungeonNames | MedallionLabel | `null` | The default settings for a `Medallion` object's label (if those medallions do not include their own) |
| EnableBroadcast | bool | `"false"` | Whether or not this layout supports [Broadcast View](https://github.com/jxjacob/GSTHD/wiki/Broadcast-View-Creation) |
| BroadcastFile | string | `null` | The filepath of the broadcast view layout used (relative to this file) |
| AutotrackingGame | string | `null` | The name of the csv file that contains the autotracking data (in the Autotrackers folder) |

# Labels
TODO
# TextBoxes
TODO
# TextBoxGrids
TODO
# Items
TODO
# ItemGrids
TODO
# Songs
TODO
# DoubleItems
TODO
# CollectedItems
TODO
# Medallions
TODO
# GuaranteedHints
TODO
# GossipStones
TODO
# GossipStoneGrids
TODO
# PanelWoth
TODO
# PanelBarren
TODO
# PanelQuantity
TODO
# PanelSpoiler
TODO