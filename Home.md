Overview
===
1. generate / use seed
2. generate RGBA basemap (rough normal)
   - RB: land/water (quadtree, game of life )
   - A: topo depth (centroid & contour fit line)
   - G: foliage coverage, detail pass
3. generate depth +/- detail pass
   - land: erode top, dilate bottom
   - +1: POI / focal / hotspot... rares... attractor
   - -1: geology, cave, hill, gorge/valley, boulder
      - boundary invert subtract pass ?
      - topo-progressive chrono trails

proc-gen
===
1. LOD
2. detail passes
   - mesh
3. depth passes
   - mesh
   - texture
     - cubemap... planar axis x/y/z... random tubes...
     - noise(force, child, type): directions from source, resistance/gain thresh

Resources
===
* RLTBBF		https://learnopengl.com/Advanced-OpenGL/Cubemaps
* OpenGL cubemap	https://arm-software.github.io/opengl-es-sdk-for-android/tessellation.html
* raycast / spatial	https://github.com/gkjohnson/three-mesh-bvh
* BVH boolean operand	https://github.com/gkjohnson/three-bvh-csg
* mesh modifiers	https://github.com/drawcall/threejs-mesh-modifiers
* MeshSurfaceSampler	https://threejs.org/docs/#examples/en/math/MeshSurfaceSampler



Terms
===
quadtree, contain, volume, relax, final, average, smoothing, hex, tile
join, remesh, nurb, metaball, blob, particle, surface, modifier