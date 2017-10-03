<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Tilesets]]</sup>

Tilesets are created using the **Create Brush / Tileset** window which can then be managed
using the tileset designer. Tileset brushes can then be created using the tileset designer.

You may find it beneficial to place fully opaque tiles into a separate tileset from those
that contain transparency to avoid alpha blending where possible. Alpha blending can be a
costly process, especially for mobile platforms.

>
> **Tip** - Do not create tiles that are fully transparent to produce artificial spaces
> within oriented brushes. When empty tiles are needed consider using the provided
> "Empty Variation" master brush instead.
>


<br/>[[&lt; Previous Page|Default Tileset Procedural Setting]] | [[Next Page &gt;|Creating a Tileset]]


---

#### Related Topics:

- **[[Lookup Tileset Brush]]**<br/>
  The brush creator tab includes a handy shortcut for quickly navigating to a specific brush
instance for any available tile.

- **[[Tileset Designer]]**<br/>
  Tilesets can be modified using the designer window which can be accessed via the brush
palette. Tileset brushes can be created using this interface.

- **[[Working with Autotile Tilesets]]**<br/>
  Autotile tilesets are created using the **Create Brush / Tileset** window which can be
managed using the tileset designer. Both autotile and regular tileset brushes can then be
created from the tileset using the brush creator interface.


---

#### Child Topics:

- **[[Creating a Tileset]]**<br/>
  A new tileset can be created by selecting the atlas texture and specifying the tile size
and edge correction method. Tilesets are created using the **Tileset** section the
**Create Brush / Tileset** window.

- **[[Locating Atlas Material]]**<br/>
  The atlas material that is automatically created for a tileset can be located easily using
the tileset designer. This is useful when you would like to change shader or customize the
material.

- **[[Changing Atlas Texture]]**<br/>
  Atlas texture of a tileset can be changed using the tileset designer. It is recommended to
change the atlas texture using the designer interface since tileset metrics often need to
be recalculated.

- **[[Cleanup Unused Meshes]]**<br/>
  Each non-procedural tileset brush is accompanied by a pre-generated mesh asset. These mesh
assets can be removed using the cleanup command when they are not referenced by any
tileset brushes.

- **[[Deleting a Tileset]]**<br/>
  A tileset and all contained brushes can be deleted via the brush palette or alternatively
using the tileset designer interface. Tiles that have been painted using a deleted tileset
will become damaged.


<sub>Source: [topics/Working-with-Tilesets.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Working-with-Tilesets.md)</sub>
