<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Tilesets]] | [[Working with Tilesets]]</sup>

Each non-procedural tileset brush is accompanied by a pre-generated mesh asset. These mesh
assets can be removed using the cleanup command when they are not referenced by any
tileset brushes.


## Prerequisite

If you have switched tileset brushes from non-procedural to procedural then any tiles that
were painted prior will be affected when the 'unused' mesh assets are removed. Such tiles
should be refreshed so that they are replaced with procedural tiles instead.



## Steps

1. Select tileset using **Brush** palette and select menu command
   **[[img/context-button.png|tileset context menu]] | Show in Designer...**.
		

2. Select menu command **[[img/gear-button.png|tileset menu]] | Cleanup Meshes...**.

   [[img/tileset/cleanup-tileset-meshes-1.png|Cleanup tileset meshes menu item.]]

   The following confirmation window should appear:

   [[img/tileset/cleanup-tileset-meshes-2.png|Cleanup tileset mesh assets confirmation window.]]


3. Click **Cleanup**.


<br/>[[&lt; Previous Page|Changing Atlas Texture]] | [[Next Page &gt;|Deleting a Tileset]]


<sub>Source: [topics/Cleanup-Unused-Meshes.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Cleanup-Unused-Meshes.md)</sub>
