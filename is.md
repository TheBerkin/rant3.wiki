The `is` function may be used inside the body of a comparison (created using the [`cmp`](cmp) function) to acccess the comparison result, check if a condition is true, and execute specific code if the condition is satisfied.

##Syntax
```
[is: results; @body]
```
###Parameters
* **results**: A list of comparison results to check against the current comparison. Multiple result names must be separated with spaces. The following names may be used:
    * `different` or `not-equal`: The values do not match.
    * `equal`: The values match.
    * `less`: Both values are numeric and `value-a` is less than `value-b`.
    * `greater`: Both values are numeric and `value-a` is greater than `value-b`.
    * `none`: Both values evaluate to false.
    * `one`: One value evaluates to true.
    * `all`: Both values evaluate to true.
    * `any`: At least one value evaluates to true.
* **body**: The code to execute if any of the listed conditions are met.