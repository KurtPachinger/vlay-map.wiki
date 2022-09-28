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
## Methods
### `gcut`
### `init`
### `mat`
### `matgen`
### `morph`
### `segs`
### `util`
### `v`


