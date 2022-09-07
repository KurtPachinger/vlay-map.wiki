```mermaid
flowchart LR;
CSG((CSG))
 r3f-->init-->gui
 r3f-->CSG<--geo, neg-->v

 vlay --uid:reset--> 
 gcut <--> morph --> segs --> v
 gcut-->matgen

```