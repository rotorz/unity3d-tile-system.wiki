<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Tilesets]] | [[Working with Tilesets]]</sup>

A new tileset can be created by selecting the atlas texture and specifying the tile size
and edge correction method. Tilesets are created using the **Tileset** section the
**Create Brush / Tileset** window.


## Steps

1. Select menu command **[[img/menu-button.png|tool menu]] | Create Brush or Tileset...**


2. Ensure that **Tileset** tab is selected.

   [[img/tileset/create-tileset-window.png|Create brush or tileset window with "Tileset" section selected.]]


3. Input *unique* name for tileset.


4. Select atlas texture and input tile size and [Edge Correction].

   - **Alpha Blending** - Select when alpha transparency is required to initialize atlas
     material with the shader **Unlit | Transparent**.

   - **Procedural** - See [Procedural and Non-Procedural Tiles] to learn more about this
     parameter.

   >
   > **Note** - Tile previews automatically update when tile size or edge correction
   > parameters are altered. This can help to highlight input errors.
   >


5. Click **Create**.



## Result

Tileset should then be shown in designer:

[[img/tileset/post-create-tileset.png|New tileset shown in designer window.]]



## What to do next

You will need to create tileset brushes before you are ready to use your new tileset.



[Edge Correction]: ./Edge-Correction
[Procedural and Non-Procedural Tiles]: ./Procedural-and-Non-Procedural-Tiles

<br/>[[&lt; Previous Page|Working with Tilesets]] | [[Next Page &gt;|Locating Atlas Material]]


---

#### Related Topics:

- **[[Creating Tileset Brushes]]**<br/>
  Multiple brushes can be created in bulk by selecting and naming each of the required
tiles. The same selection of properties will be applied to each created brush.


<sub>Source: [topics/Creating-a-Tileset.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Creating-a-Tileset.md)</sub>
