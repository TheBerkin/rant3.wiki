The `reseed` function assigns a new seed to a previously created synchronizer. This is mainly useful in cases where a particular synchronizer needs to be used to produce several different outputs in the same pattern.

##Syntax
```
[reseed: synchronizer-id; seed]
```
###Parameters
* **synchronizer-id**: The synchronizer to assign the seed to.
* **seed**: A string from which to generate the new seed.

##See also
* [[reset]]