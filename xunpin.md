The `xunpin` function unpins the specified synchronizer and allows it to automatically iterate again.

##Syntax
```
[xunpin: synchronizer-id]
```
###Parameters
* **synchronizer-id**: The ID of the synchronizer to unpin.

##Usage
This example demonstrates the difference in behavior after a pinned block is unpinned.

```
[$[letters] : {A|B|C|D|E|F|G|H}]

Pinned:\N
[xnew:example;ordered]
[xpin:example]
[rep:8][sep:\N]
{
    [rep:3][sep:\s]
    {
        [x:example][$letters]
    }
    [xstep:example]
}

[xreset:example]

\2,N
Unpinned:\N
[xunpin:example]
[rep:8][sep:\N]
{
    [rep:3][sep:\s]
    {
        [x:example][$letters]
    }
}
```
```
Pinned:
A A A
B B B
C C C
D D D
E E E
F F F
G G G
H H H

Unpinned:
A B C
D E F
G H A
B C D
E F G
H A B
C D E
F G H
```