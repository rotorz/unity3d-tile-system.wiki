<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Tilesets]] | [[Autotile Tilesets]] | [[Autotile Brushes]]</sup>

Colliders are often wasted on inner tiles that cannot be reached. Autotile brushes allow
you to specify whether a collider is added for inner and/or outer tiles allowing you to
avoid adding unnecessary colliders.

Outer tiles cover the perimeter of an area of tiles; inner tiles are those that are
entirely surrounded by other related tiles:

[[img/autotile/autotile-inner-outer-tiles.png|Illustration of inner and outer tiles.]]

>
> **Tip** - Colliders come at a cost and should only be added when absolutely needed. The
> solid flag will typically not incur any overhead, though this will depend upon how you
> have chosen to utilize it.
>


<br/>[[&lt; Previous Page|Autotile Brushes]] | [[Next Page &gt;|Creating an Autotile Brush]]


---

#### Related Topics:

- **[[Common Brush Properties]]**<br/>
  Some properties are common between brush types which are located at top of brush designer
interface.

- **[[Extended Properties]]**<br/>
  Some extended properties are common between brush types (like group number and flags)
whilst other specialized properties are specific to certain brush types.

- **[[Tileset Brush Properties]]**<br/>
  Tileset brushes have special properties which allow you to attach game objects and define
whether they are procedural.


<sub>Source: [topics/Autotile-Brush-Properties.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Autotile-Brush-Properties.md)</sub>
