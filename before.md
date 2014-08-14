The `before` tag is a block attribute tag that specifies a pattern that will be evaluated before each repetition of the next block.

##Syntax
```
[before <pattern>]
```
* `pattern` *(Constant)*: The pattern to evaluate before the content of the block element.

##Usage
The following example shows a simple pattern that places a hyphen before each letter in the block.

**Code**
```
[rep each][sync _/ordered][sep \n][before -\s]{A|B|C|D|E|F|G|H|I|J|K|L|M|N|O|P|Q|R|S|T|U|V|W|X|Y|Z}
```

**Output**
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