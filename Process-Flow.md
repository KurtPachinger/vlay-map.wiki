## texture to topology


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