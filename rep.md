The `rep` function specifies how many times the next block should be read. A block affected by `rep` is called a **repeater**.

##Syntax
```
[rep: repetitions]
[r: repetitions]
```
###Parameters
* **repetitions**: The number of repetitions.

##Examples
**Laughter**
```
mua[rep:20]{ha}!
```
```
muahahahahahahahahahahahahahahahahahahahaha!
```
***
**Grouped hex digits**
```
[rep:16]{\x[notlast:[nth:4;0;\s]]}
```
```
7251 f28d e7aa 361f
```
***
**Bars of random length**
```
[rep:16]
{
    [rep:[num:1;16]]{\u2592}\N
}
```
```
▒▒▒▒▒▒▒▒▒▒▒▒
▒▒▒▒▒▒▒
▒▒▒▒▒▒▒▒▒▒▒▒
▒▒▒▒▒▒▒▒▒▒
▒
▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
▒▒▒▒
▒▒
▒▒▒▒▒▒▒▒▒▒▒▒▒
▒▒▒▒▒▒▒▒
▒▒▒▒▒▒▒▒▒▒▒▒▒
▒▒▒▒▒▒▒▒
▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
▒▒▒▒
▒▒▒▒▒▒▒▒
▒▒▒▒▒▒▒▒▒▒
```

##See also
* [[sep]]
* [[before]]
* [[after]]
* [[sync]]