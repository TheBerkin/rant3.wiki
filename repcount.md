The `repcount` tag outputs the total number of iterations of the current repeater.

##Syntax
```
[repcount]
[rc]
```

##Usage
This example shows how `repcount` can be useful for showing total progress throughout a repeater's life.
######Code
```
[rep 10][sep \n]{Iteration [repnum] of [repcount]...}
```
######Output
```
Iteration 1 of 10...
Iteration 2 of 10...
Iteration 3 of 10...
Iteration 4 of 10...
Iteration 5 of 10...
Iteration 6 of 10...
Iteration 7 of 10...
Iteration 8 of 10...
Iteration 9 of 10...
Iteration 10 of 10...
```

##Notes
You may use the [`up`](up) tag to change the repeater that `repcount` refers to.

##See also
* [[rep]]
* [[repnum]]
* [[repindex]]
* [[reprem]]
* [[repdepth]]