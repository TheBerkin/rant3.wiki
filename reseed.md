The `reseed` tag is used to reassign the seed on a previously created block synchronizer. This is mainly useful in cases where a particular synchronizer ID needs to be used for more than one purpose, or in cases where one pattern must generate several sets of data with different seeds.

##Syntax
```
[reseed <id>/<seed>]
```
* `id` *(Interpreted)*: The ID of the synchronizer to be reseeded.
* `seed` *(Interpreted)*: The seed to assign to the synchronizer.

##See also
* [[reset]]