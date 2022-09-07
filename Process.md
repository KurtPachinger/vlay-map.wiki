```mermaid
flowchart LR;
CSG((CSG))
 r3f-->init-->gui
 r3f-->CSG<-->v

 vlay --uid:reset--> 
 gcut <--> morph --> segs --geo,pos,neg--> v
 gcut-->matgen

```