Overview
===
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

Process
===
```mermaid
flowchart LR;
CSG((CSG))
 r3f-->init-->gui
 r3f-->CSG<--geo, neg-->v

 vlay --uid:reset--> 
 gcut <--> morph --> segs --> v
 gcut-->matgen

```

Resources
===

* Paper1 	 https://www.jcgt.org/published/0007/02/01/paper.pdf

* Paper2	 https://core.ac.uk/download/pdf/228552506.pdf
* RLTBBF		https://learnopengl.com/Advanced-OpenGL/Cubemaps
* OpenGL cubemap	https://arm-software.github.io/opengl-es-sdk-for-android/tessellation.html
* raycast / spatial	https://github.com/gkjohnson/three-mesh-bvh
* BVH boolean operand	https://github.com/gkjohnson/three-bvh-csg
* mesh modifiers	https://github.com/drawcall/threejs-mesh-modifiers
* MeshSurfaceSampler	https://threejs.org/docs/#examples/en/math/MeshSurfaceSampler
* Sculpt		https://gkjohnson.github.io/three-mesh-bvh/example/bundle/sculpt.html

Terms
===
quadtree, contain, volume, relax, final, average, smoothing, hex, tile
join, remesh, nurb, metaball, blob, particle, surface, modifier