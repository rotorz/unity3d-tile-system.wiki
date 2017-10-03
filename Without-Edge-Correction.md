<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Tilesets]] | [[Edge Correction]]</sup>

Specifies that edge correction should be disabled. This can be useful when blocky
"pixel-like" graphics are desired when using point filtering, though edge correction is
generally more effective.

[[img/edge-correction/edge-correction-none-example.png|Example of tiles without edge correction using point filtering.]]

The following points may be helpful when using this option:

- Disable mip-mapping for texture.

- Use true color format (i.e. disable compression).

- Ensure that both tile system and camera positions are round numbers.

- Some people suggest adding 0.5 to rounded positions.

>
> **Tip** - It is usually better to utilize one of the edge correction options to reduce
> the effects of bleeding at edges.
>


<br/>[[&lt; Previous Page|Edge Correction]] | [[Next Page &gt;|Edge Correction with Borders]]


<sub>Source: [topics/Without-Edge-Correction.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Without-Edge-Correction.md)</sub>
