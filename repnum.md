The `repnum` tag outputs the current 1-based iteration of the current repeater.

##Syntax
```
[repnum]
[rn]
[#]
```
##Usage
This example will print numbers through 1 to 10 to the output.

**Code** ([Run](http://berkin.me/manbox/#39A0CE4133DF9CE9EA54679A0DF4CEF9E7D9C5B2))
```
[rep 10][sep ,\s]{[repnum]}
```

**Output**
```
1, 2, 3, 4, 5, 6, 7, 8, 9, 10
```

##Notes
You may use the [`up`](up) tag to change the repeater that `repnum` refers to.

##See also
* **[rep](rep)**
* **[repindex](repindex)**
* **[reprem](reprem)**
* **[repcount](repcount)**
* **[repdepth](repdepth)**
