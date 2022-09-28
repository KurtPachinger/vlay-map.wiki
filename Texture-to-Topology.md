## Outline
1. homography: pass map(s)
   - noise / use seed
   - boxmap
      - RB: land/water (quadtree, game of life)
      - A: topo depth (centroid & contour fit line)
      - G: foliage coverage, detail pass
2. graph cut: procedural voxels
   - topography: displace, erode top, dilate bottom
   - systems: accumulate, fit samples to threshold
      - defect, poi
      - connected, hull
   - classify: pos/neg
3. tertiary: texture, surfaces, LOD


## Process Flow
```mermaid
flowchart LR;
r3f((r3f))
vlay((vlay))

 r3f-->init
 r3f-->CSG<--geometry-->v

 vlay -- uid --> 
 gcut <--> morph --> segs --> v
 gcut --> matgen --> mat

```
## Properties
### `mat`
* `MAX`
* `box`
* `emit`
* `img`
* `map`
* `neg`
* `pos`
* `xyz`
### `v`
* `LOD`
* `R`
* `csg`
* `emit`
* `opt`
* `out`
* `state`
* `uid`

## Methods
### `gcut` (opt)
### `init` (state)
### `matgen` (opt)
### `morph` (opt)
### `segs` (opt)
### `util`
* `gen` (id, uei)
* `gui`
* `minimap`
* `num` (num, opt)
* `refit` (img, crop)
* `remap` (files)
* `reset` (sel)


## Resources
### Research
* [Cube-to-sphere projections](https://www.jcgt.org/published/0007/02/01/paper.pdf)
* [Comparison of spherical cube map projections](https://core.ac.uk/download/pdf/228552506.pdf)
* [Cubemaps](https://learnopengl.com/Advanced-OpenGL/Cubemaps)
* [Displacement mapping tesselation](https://arm-software.github.io/opengl-es-sdk-for-android/tessellation.html)
### Tools
* ThreeJS: raycast, BufferGeometryUtils, MergeVertices, ConvexGeometry, QuickHull, Tessellation, MeshSurfaceSampler 
* [gkjohnson: three-bvh-csg](https://github.com/gkjohnson/three-bvh-csg)
* [drawcall: three-mesh-modifiers](https://github.com/drawcall/threejs-mesh-modifiers)
### Terminology 
* geometry: texel, depth, voxel, point cloud, metaball, NURB, blob, tomography, homography
* texture: volume, quadtree, topology, segmentation, classifier