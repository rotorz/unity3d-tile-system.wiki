<!-- GENERATED OUTPUT -->

<sup>[[Home]] | [[Troubleshooting]]</sup>

Procedural meshes are generated on a per chunk basis but cannot be generated when the
maximum number of vertices has been exceeded.


## Symptoms

Procedural mesh is not updated and an error message is logged in **Console** window saying
"Chunk size of 'X' is too large for procedural mesh".



## Causes

There is a hard limit of 64K vertices per mesh which is exceeded when chunk size is too
large.



## Resolve

Reduce chunk size of affected tile system so that maximum vertex count is not exceeded.
The maximum chunk size for tile systems that contain procedural tiles has an area of
100x100 tiles (though not necessarily square).


<br/>[[&lt; Previous Page|Changes not reflected when brush is modified]] | [[Next Page &gt;|Build error when attempting to merge tile meshes]]


---

#### Related Topics:

- **[[Changing the Chunk Size]]**<br/>
  The chunk size of a tile system can be changed using the inspector window which is useful
when optimizing your scenes.


<sub>Source: [topics/Chunk-size-too-large-for-procedural-mesh.md](https://github.com/rotorz/unity3d-tile-system/blob/master/docs/topics/Chunk-size-too-large-for-procedural-mesh.md)</sub>
