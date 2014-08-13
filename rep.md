The `rep` tag is a block attribute tag that specifies how many times the next block should be read in succession. A block marked with a `rep` tag is called a **repeater**.

##Syntax
```
[rep <range>]
[r <range>]
```
* `range` *(Interpreted)*: The number of repetitions. Can be specified as a constant (i.e. 10), a range (i.e. 12-24), or `each` to iterate every block item.

##Usage
The following demonstrates the behavior of a few repeaters with different parameters and varying content.

**Code**
```
mua[rep 20]{ha}!

```

**Output**
```
muahahahahahahahahahahahahahahahahahahahaha!
```

**Code**
```
[rep 16]{0|1|2|3|4|5|6|7|8|9|a|b|c|d|e|f}
```

**Output**
```
6147f18966dfc80f
```

**Code**
```
[rep 16]
{
    [rep 8-16]{0|1|2|3|4|5|6|7|8|9|a|b|c|d|e|f}\n
}
```

**Output**
```
26aa4a176
ffcf65e7f07
98f1e8a0
d59b14eaf746788
4972acba33c47d
493755bea
55a0d65df9a22
25fe40874a38f2
50ed6c2a0c01684
e688b325ac0
95f8047653c2
1d69b8ddb32
0d7884386d
27fa3f68599955e
e86dba0c
8ba9a3b43de54352
```

##See also
* [[sep]]
* [[before]]
* [[after]]
* [[sync]]