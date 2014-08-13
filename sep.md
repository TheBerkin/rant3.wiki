The `sep` tag is a block attribute tag that specifies a separator string to insert between block repetitions. It is intended to be used in conjunction with the [[`rep`]] tag.

##Syntax
```
[sep <separator>]
[s <separator>]
```
* `separator` *(Constant)*: The separator string to insert between repetitions.

##Usage
The following examples demonstrate usage of the `sep` tag with repeating blocks:

**Code**
```
[rep 10][sep ,\s]
{
    Example Text
}
```

**Output**
```
Example Text, Example Text, Example Text, Example Text, Example Text, Example Text, Example Text, Example Text, Example Text, Example Text
```

**Code**
```
[rep 16][sep \n]
{
    [rep 16][sep \s]
    {
        [num 0/9]
    }
}
```

**Output**
```
7 9 9 1 6 3 3 2 3 3 8 1 3 0 3 2
2 3 2 5 7 4 2 5 2 7 3 1 4 7 9 3
8 0 7 1 0 2 9 1 2 9 8 2 8 8 7 9
8 9 8 7 5 9 5 9 7 6 8 4 6 7 0 7
7 2 3 9 4 2 8 0 0 2 7 7 2 2 7 9
1 5 8 3 0 8 6 8 8 7 1 1 6 8 6 6
5 0 6 7 8 5 5 5 7 3 8 1 1 8 9 1
5 7 4 3 3 4 5 9 8 6 1 5 5 9 5 7
1 4 6 5 2 6 9 4 6 7 2 5 3 2 1 0
5 3 9 6 3 9 4 2 7 6 5 2 1 4 2 3
7 8 2 4 9 2 0 5 3 3 4 7 7 2 7 3
6 6 4 2 8 5 7 9 9 8 1 8 4 5 4 4
5 7 5 7 5 5 2 4 3 1 8 0 5 3 4 2
3 9 7 7 3 2 2 0 1 3 7 3 2 9 4 9
1 6 8 0 0 8 7 8 1 7 8 2 4 6 7 6
6 1 4 6 0 5 4 4 8 5 8 6 6 3 7 8
```