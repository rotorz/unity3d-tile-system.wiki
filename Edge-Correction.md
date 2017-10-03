<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Tilesets]]</sup>

Bleeding will usually occur at the edges of tiles due to texture filtering and/or
mip-mapping. Two popular ways to reduce the visibility of such artifacts is to either
inset UV coordinates by half a texel, or to add borders around the edges of each tile in
your atlas.

[[img/edge-correction/edge-bleed-example.png|Example of bleeding between tiles due to texture filtering.]]

As depicted above, lines appear between tiles which often flicker when movement occurs
(camera movement, zooming, tile movement, etc). The effects of edge bleeding can sometimes
be counteracted by carefully packing tiles adjacent to other similar tiles.



## Why does bleeding occur?

Edge bleeding occurs when multiple tiles are packed into an atlas texture because pixels
are incorrectly blended between adjacent tiles.

[[img/edge-correction/edge-bleed-example-cause.png|Example atlas (left) where edge bleeding occurs (right).]]

Each of the following can lead to this undesirable effect:

- Texture filtering

- Mip-mapping

- Lossy texture compression

- Use of Non-Power-Of-Two (NPOT) atlas texture

- Sub-pixel placement of tiles

>
> **Tip** - Where possible avoid using lossy texture compression when working with tileset
> atlas textures. If you switch the texture inspector into advanced mode you can pick from
> a range of texture formats on a per platform basis.
>


<br/>[[&lt; Previous Page|Tilesets]] | [[Next Page &gt;|Without Edge Correction]]


---

#### Related Topics:

- **[[Poor texture alignment in tileset brushes]]**<br/>
  Atlas tile textures do not align properly when painted onto a tile system. There are a
number of causes for such issues, this troubleshooting guide covers the most common
reported difficulties.


---

#### Child Topics:

- **[[Without Edge Correction]]**<br/>
  Specifies that edge correction should be disabled. This can be useful when blocky
"pixel-like" graphics are desired when using point filtering, though edge correction is
generally more effective.

- **[[Edge Correction with Borders]]**<br/>
  Adding borders around the edges of each tile is one of the most effective ways to reduce
artifacts that are caused by bleeding. This works because the border pixels are blended
with the tile pixels when filtering or mip-mapping is used.

- **[[Edge Correction with Delta and UV Inset]]**<br/>
  One of the most common ways to reduce bleeding at the edges of tiles is to inset tile UVs
by a small amount; half a texel tends to be quite effective.


<sub>Source: [topics/Edge-Correction.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Edge-Correction.md)</sub>
