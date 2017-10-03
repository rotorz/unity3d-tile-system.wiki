<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Tile Systems]] | [[Chunks]]</sup>

The chunk size of a tile system can be changed using the inspector window which is useful
when optimizing your scenes.


## Prerequisite

Ensure that **Inspector** is shown by selecting **Window | Inspector**.



## Steps

1. Select root game object of the tile system that you would like to change.


2. Input the number of rows and columns to use per chunk using **Inspector**.

   Once changed a message should appear indicating that the tile system must be
   reconstructed using the newly specified chunk size:

   [[img/tile-system/inspector-chunk-size.png|User interface to adjust chunk size.]]

   >
   > **Caution** - Some tiles may be force refreshed whilst reconstructing tile system.
   > You can abort at this stage by clicking **Cancel**.
   >


3. Click **Rebuild**.


<br/>[[&lt; Previous Page|Chunks]] | [[Next Page &gt;|Creating a Tile System]]


---

#### Related Topics:

- **[[Chunk size too large for procedural mesh]]**<br/>
  Procedural meshes are generated on a per chunk basis but cannot be generated when the
maximum number of vertices has been exceeded.


<sub>Source: [topics/Changing-the-Chunk-Size.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Changing-the-Chunk-Size.md)</sub>
