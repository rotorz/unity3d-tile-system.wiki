<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Tilesets]] | [[Autotile Tilesets]] | [[Working with Autotile Tilesets]]</sup>

A new tileset can be created by providing the artwork for an autotile and specifying the
tile size and edge correction method using **Autotile** section of **Create Brush / Tileset**
window.


## Steps

1. Select menu command **[[img/menu-button.png|tool menu]] | Create Brush or Tileset...**


2. Select **Autotile** section.

   [[img/autotile/create-autotile-tileset-window.png|Create brush or tileset window with "Autotile" section selected.]]


3. Select tab for the type of autotile artwork that you have.


4. Input *unique* name for tileset.


5. Select autotile artwork and input tile size and [Edge Correction].


   - **Alpha Blending** - Select when alpha transparency is required to initialize atlas
     material with the **Unlit | Transparent** shader.

   >
   > **Note** - Borders can be automatically added for autotile brushes and is usually the
   > better choice. When specifying border size take care to reduce the area of unused
   > atlas space whilst keeping atlas as small as possible.
   >


6. Click **Create**.



## Result

Tileset should then be opened in designer window:

[[img/autotile/create-autotile-tileset-result.png|New autotile tileset shown in designer window.]]



## What to do next

You will need to create autotile brushes and/or tileset brushes before you are ready to
use your new tileset.



[Edge Correction]: ./Edge-Correction

<br/>[[&lt; Previous Page|Working with Autotile Tilesets]] | [[Next Page &gt;|Regenerate from Autotile Artwork]]


---

#### Related Topics:

- **[[Creating an Autotile Brush]]**<br/>
  Autotile brushes can be created using the brush creator interface of the tileset designer.


<sub>Source: [topics/Creating-an-Autotile-Tileset.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Creating-an-Autotile-Tileset.md)</sub>
