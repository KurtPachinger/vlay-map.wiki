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
* `MAX` -- maximum texture dimension
* `box` -- BoxGeometry for cubemap
* `emit` -- PointsMaterial for median
* `img` -- Material for cubemap face
* `map` -- Material for cubemap
* `neg` -- Material for negative geometry
* `pos` -- Material for positive geometry
* `xyz` -- Array to lookup cubemap transforms
### `v`
* `LOD` -- relative unit, from display or geometry
* `R` -- relative unit, from radius
* `csg` -- updated by r3f in useFrame
* `emit` -- Points for median
* `opt` -- used by `gcut` and `gui`
* `out` -- Group of `csg` and `gcut` result
* `state` -- react-three-fiber
* `uid` -- seed result

## Methods
### `gcut` (opt)
Raycast geometry's cubemap to accumulate `morph` defects, then output `segs`.
* `init` -- initialized Group will be `reset`, then replace materials and geometries
* `i` -- iterations of recursion
* `s` -- seed to `seedmap` for `matgen`
* `uid` -- identifier for Group and seed
* `img` -- image array from `remap` for `matgen`

### `init` (state)
Initialized with r3f reference and formats ux such as `gui` and `minimap`.
### `matgen` (opt): Array
Creates a Material from `opt.img` when provided by `remap`, or from `seedmap`.
### `morph` (opt): Geometry
Raycast cubemap PYR from geometry center and face normal. Set input vertex color and accumulate transforms.

> scope: `blurs` > `positions` > `sample` > `scale` > `moment`

* `opt.accum[cornerIndex]` -- average scale and position are used to update input geometry
* `opt.contour[faceIndex]` -- defects labelled by RGBa scale (mid/pos/neg) are used by `segs`
### `segs` (opt)
Classify features and set attributes of Geometry (or Points): 

> scope:
> `contour` > `profile` > `topo` >  `align` > `wrap`
> * `c.label` -- defects (med/pos/neg) adjusted by count drift from local to overall
> * `c.scale` -- sum of cluster's normalized average scale and bias from median
> * `system` -- defect cluster's overall scale and spread determine connectedness
> * `hull` -- system's secondary union from local proximity
> * `seg.buff` -- pos/neg defects create Mesh, which CSG references
> * `seg.emit` -- med defects create Points, which augment surfaces

### `util`
* `gen` (id, uei): Number
* `gui`
* `minimap`
* `num` (num, opt): Number
* `refit` (img, crop): Canvas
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