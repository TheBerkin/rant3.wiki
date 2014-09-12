The `repnum` function prints the current 1-based iteration of the current repeater.

##Syntax
```
[repnum]
[rn]
```
##Examples
**Print numbers 1-10 to the output**
```
[rep:10][sep:,\s]{[repnum]}
```
```
1, 2, 3, 4, 5, 6, 7, 8, 9, 10
```
***
**Count by twos to 20**
```
[rep:10][sep:,\s]{([repnum] * 2)}
```
```
2, 4, 6, 8, 10, 12, 14, 16, 18, 20
```

##See also
* [[rep]]
* [[repindex]]
* [[repnum]]
* [[repcount]]
* [[repdepth]]