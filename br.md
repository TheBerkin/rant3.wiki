The `br` tag is used to branch the interpreter's random number generator. Branching has several applications in synchronization, as it allows the user to create reusable generation chains.

When the RNG is branched, it creates an entirely new random number generator based off of the previous one and the provided seed. Unbranching with [`ub`](ub) will resume usage of the previous RNG.

##Syntax
```
[br <seed>]
```
* `seed` *(Interpreted)*: The seed value to create a branch with.