The `g` (alt. `generation`) function  gets or sets the current generation of the interpreter's internal RNG. This can be useful for synchronization and debugging purposes.

##Syntax 1
```
[g]
```
###Description
Prints the current RNG generation index.

##Syntax 2
```
[g: new-generation]
```
###Description
Sets the current RNG generation index.

###Parameters
* **new-generation**: The generation index to set the RNG to.

##Examples
To demonstrate how `[g]` works, consider this code:
```
Before query: g = [g]
\N<noun>\N
After query: g = [g]
```
This will produce an output similar to:
```
Before query: g = 0
ogre
After query: g = 1
```
This reveals that the generational cost of a simple query is 1.

***

Now consider this code:
```
[r:10][s:,\s]{\d|\c}\N
g = [g]
```
This will produce a list of ten random decimals and letters, with a 50% chance of each. The output will look like this:
```
z, b, h, 7, p, 5, 3, 9, r, u
g = 20
```
We see that the generational cost of the repeater is 20. This is due to the following factors:
* The repeater is 10 iterations long.
    * Each repeater iteration uses 1 generation to pick a random block element.
    * Each block element uses 1 generation to pick a random letter or digit.
    * This gives each iteration a total generational cost of 2.