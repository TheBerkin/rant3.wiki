The `xpin` function suspends iteration logic on a synchronizer to allow for manual iteration. This allows the current index of the synchronizer to be used multiple times. The synchronizer does not need to be defined before it can be pinned.

##Syntax
```
[xpin: synchronizer-id]
```
###Parameters
* **synchronizer-id**: The ID of the synchronizer to pin.

##Usage
The following example demonstrates the behavior arising from pinning a cyclic deck (cdeck) synchronizer. Iteration is performed using `step`.

```
[xpin:example]
[rep:8][sep:\N]
{
    [rep:3][sep:\s]
    {
        [x:example;ordered]{A|B|C|D|E|F|G|H}
    }
    [xstep:example]
}
```
```
A A A
B B B
C C C
D D D
E E E
F F F
G G G
H H H
```

##See also
* [[xunpin]]
* [[xstep]]