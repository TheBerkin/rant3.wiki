The `num` tag generates a random number within a specified range and inserts it into the output.

##Syntax
```
[num <min>/<max>]
```
* `min` *(Interpreted)*: The minimum value of the number.
* `max` *(Interpreted)*: The maximum value of the number.

##Usage
The following code uses the `num` tag to generate a series of numbers between 1 and 100:

**Code**
```
#!text
[rep 36][sep \n]
{
    [num 1/100]
}
```

**Output**
```
36
63
38
81
38
16
13
58
81
18
48
73
55
64
53
60
50
55
2
47
43
16
52
85
64
79
70
94
39
3
34
62
85
62
94
61
```