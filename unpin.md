The `unpin` tag is used to unpin a block synchronizer and allow it to automatically iterate again.

##Syntax
```
[unpin <id>]
```
* `id` *(Interpreted)*: The ID of the synchronizer to unpin.

##Usage
This example demonstrates the difference in behavior after a pinned block is unpinned.

**Code**
```
[sub letters/{A|B|C|D|E|F|G|H}]

Pinned:\n
[pin example]
[rep 8][sep \n]
{
    [rep 3][sep \s]
    {
        [sync example/ordered][$letters]
    }
    [step example]
}

[reset example]
\n\n

Unpinned:\n
[unpin example]
[rep 8][sep \n]
{
    [rep 3][sep \s]
    {
        [sync example/ordered][$letters]
    }
}
```

**Output**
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