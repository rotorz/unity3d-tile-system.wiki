<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Troubleshooting]]</sup>

By default tileset brushes use a material with a very simple opaque shader for improved
performance. A different shader can be selected when alpha transparency is desired.


## Symptoms

Transparency is not working for 2D tileset or autotile brushes.



## Causes

Atlas material is using a fully opaque shader.



## Resolve

1. Navigate to atlas material (see [Locating Atlas Material]).

2. Select a shader that supports transparency using **Inspector**.

   i.e. **Unlit | Transparent**.



[Locating Atlas Material]: ./Locating-Atlas-Material

<br/>[[&lt; Previous Page|Poor texture alignment in tileset brushes]] | [[Next Page &gt;|Updated tileset not reflected]]


<sub>Source: [topics/Transparency-not-working-with-tileset-brushes.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Transparency-not-working-with-tileset-brushes.md)</sub>
