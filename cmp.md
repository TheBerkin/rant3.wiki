The `cmp` function compares two values and executes a code body in which the comparison result can be accessed and used to control pattern flow. See the documentation on the [`is`](is) function for information on how to use the comparison result.

##Syntax
```
[cmp: value-a; value-b; @body]
```
###Parameters
* **value-a**: The first value.
* **value-b**: The second value.
* **body**: The body in which the comparison result is to be used.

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
* [[is]]