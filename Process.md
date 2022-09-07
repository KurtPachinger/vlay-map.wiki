```mermaid
flowchart LR;
r3f((r3f))
 r3f-->init-->gui
 r3f-->CSG-->v

 vlay --uid:reset--> 
 gcut <--> morph --> segs --pos,neg--> v
 gcut-->matgen

```