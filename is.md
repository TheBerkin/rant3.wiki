The `is` function may be used inside the body of a comparison (created using the [`cmp`](cmp) function) to acccess the comparison result, check if a condition is true, and execute specific code if the condition is satisfied.

##Syntax
```
[is: results; @body]
```
###Parameters
* **results**: A list of comparison results to check against the current comparison. Multiple result names must be separated with spaces. The following names may be used:
    * `different` or `not-equal`: The values do not match.
    * `equal`: The values match.
    * `less`: Values are numeric and `value-a` is less than `value-b`.
    * `greater`: Values are numeric and `value-a` is greater than `value-b`.
    * `none`: Both values evaluate to false.
    * `one`: One value evaluates to true.
    * `all`: Both values evaluate to true.
    * `any`: At least one value evaluates to true.
* **body**: The code to execute if any of the specified conditions are met.

##Example
The following example runs compares five pairs of random numbers and prints the comparison results for each pair.
```
[rep:5][sep:\N]
{
    A = (a=\d), B = (b=\d):\N
    [cmp:(a);(b);
        [is:equal;- Equal\N]
        [is:different;- Not Equal\N] # "not-equal" works too
        [is:less;- Less\N]
        [is:greater;- Greater\N]
        [is:none;- None\N]
        [is:one;- One\N]
        [is:all;- All\N]
        [is:any;- Any\N]
    ]
}
```
```
A = 3, B = 2:
- Not Equal
- Greater
- All

A = 0, B = 0:
- Equal
- None

A = 4, B = 7:
- Not Equal
- Less
- All

A = 8, B = 6:
- Not Equal
- Greater
- All

A = 0, B = 5:
- Not Equal
- Less
- One
- Any
```

##See also
* [[cmp]]