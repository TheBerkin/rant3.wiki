The `pin` tag is used to suspend iteration logic on a block synchronizer to allow for manual iteration. This allows the current index of the synchronizer to be used multiple times. The synchronizer does not need to be defined before it can be pinned.

##Syntax
```
[pin <id>]
```
* `id` *(Interpreted)*: The ID of the synchronizer to pin.

##Usage
The following example demonstrates the behavior arising from pinning a cyclic deck synchronizer. Iteration is performed using the `step` tag.

**Code**
```
[pin example]
[rep 8][sep \n]
{
    [rep 3][sep \s]
    {
        [sync example/ordered]{A|B|C|D|E|F|G|H}
    }
    [step example]
}
```

**Output**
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
* [[unpin]]
* [[step]]