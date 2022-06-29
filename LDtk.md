# Layers

Layers in LDtk can be of various types. Each one supports different kind of data. They can be organized from the Layer panel using simple drag and drop. 

![LDtk layer](https://ldtk.io/wp-content/uploads/2020/12/image.png)

**All current layers are supported in Cotton. (integer grid, entities, tiles, auto-layer)**

## Video tutorial

There is a couple of different layers. I personally found this tutorial to be explaining the different layers types quitte well. [Video: Tutorial](https://www.youtube.com/watch?v=ck8ohhC0XdM)

## Different types of layers

### Integer grid
These layers are grids of Integer values (ie. 1, 2, 3 etc.). Each value is associated with a color and an optional string identifier (for easier access in your code). We use this layer for determining collisions. Check the example project for collision configurations.

You can learn how to use IntGrid layers in [this tutorial](https://ldtk.io/docs/tutorials/intgrid-layers/).

### Tiles
Tile layers contain bitmap images organized in a grid. These layers must be linked to an existing Tileset to work.

You can learn how to use Tile layers in [this tutorial](https://ldtk.io/docs/tutorials/tile-layers/).

### Entities

These layers host Entity instances, which can be placed along the grid or in free mode.

You can learn more about Entities in [this article](https://ldtk.io/docs/general/editor-components/entities/).

### Auto-layer

Auto-layers are actually based on [IntGrid layers](https://ldtk.io/docs/tutorials/intgrid-layers/) with a twist: they have a Tileset linked to them and rules to paint tiles automatically.

You can learn how to use Auto-layer layers in [this tutorial](https://ldtk.io/docs/general/auto-layers/).

## Unsupported features

### Tile Stacking
Tile stacking is found under the following button in LDtk. Due to the structure of the LDtk API adapter. This is is currently not supported. Make sure you leave this feature disabled.
![Screenshot 2022-06-29 at 13 44 27](https://user-images.githubusercontent.com/3491721/176428852-1e7d6673-09cc-4abe-a976-991e6991ecef.png)

