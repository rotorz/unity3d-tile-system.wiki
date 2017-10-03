<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Tile Systems]] | [[Tile System Optimization]]</sup>

Often vertices around tile joins are supposed to occupy the exact same position but often
don't due to small inaccuracies.

Inaccurate vertex alignment can lead to visual artifacts such as the glitter-like effect
shown in the illustration below. This undesirable effect can be eliminated by snapping the
positions of vertices that are supposed to occupy the same space (provided that the design
of the tiles allows for this).

Vertices within a given threshold (by default 0.001) will be snapped to occupy the same
space. The threshold can be adjusted if necessary using the **Inspector** panel by
selecting the tile system in question and altering the property **Vertex Snap Threshold**.

[[img/build/vertex-glitter.jpg|Glitter-like effect caused by minor gaps between tiles.]]

>
> **Note** - Background texture was removed from above illustration to make the glitter-like
> issue easier to see.
>


<br/>[[&lt; Previous Page|Tile System Optimization]] | [[Next Page &gt;|Smoothing]]


<sub>Source: [topics/Vertex-Snapping.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Vertex-Snapping.md)</sub>
