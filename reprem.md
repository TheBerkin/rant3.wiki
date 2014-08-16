The `reprem` tag outputs the number of iterations remaining to be completed in the current repeater.

##Syntax
```
[reprem]
[rr]
```

##Usage
This example shows how the value of `reprem` changes throughout a repeater's life.
######Code
```
[rep 10][sep \n]{[reprem] left of [repcount]...}
```
######Output
```
9 left of 10...
8 left of 10...
7 left of 10...
6 left of 10...
5 left of 10...
4 left of 10...
3 left of 10...
2 left of 10...
1 left of 10...
0 left of 10...
```

##Notes
You may use the [`up`](up) tag to change the repeater that `reprem` refers to.

##See also
* [[rep]]
* [[repnum]]
* [[repindex]]
* [[repcount]]
* [[repdepth]]