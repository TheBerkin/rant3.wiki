The `nth` function evaluates a pattern if the current repeater iteration aligns with the specified interval, offset by the specified amount.

##Syntax
```
[nth: interval; offset; @pattern]
```
###Parameters
* **interval**: The interval between iterations that will satisfy the condition.
* **offset**: The number of iterations to shift the interval by. The value should satisfy `-interval < offset < interval`.
* **pattern**: The pattern to evaluate if the current repeater iteration aligns with the offset interval.