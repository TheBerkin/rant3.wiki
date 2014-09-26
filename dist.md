The `dist` function prints the distance, in characters, between two [[markers]] established in the current channel.

##Syntax
```
[dist: marker-a; marker-b]
```
###Parameters
* **marker-a**: The name of the marker being measured from.
* **marker-b**: The name of the marker being measured to.

##Remarks
The ordering of the markers doesn't matter. If `marker-b` occurs before `marker-a`, the distance will still be positive.