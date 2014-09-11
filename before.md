The `before` function specifies a pattern that will be evaluated before each repetition of the next block.

##Syntax
```
[before: @pattern]
```
###Parameters
* **pattern**
    The pattern to evaluate before the next block item.

##Usage
The following example shows a simple pattern that places a hyphen before each letter in the block.
```
[rep:each][sync:_;ordered][sep:\n][before:-\s]{A|B|C|D|E|F|G|H|I|J|K|L|M|N|O|P|Q|R|S|T|U|V|W|X|Y|Z}
```

Output:
```
- A
- B
- C
- D
- E
- F
- G
- H
- I
- J
- K
- L
- M
- N
- O
- P
- Q
- R
- S
- T
- U
- V
- W
- X
- Y
- Z
```

##See also
* [[after]]
* [[rep]]