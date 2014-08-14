The `rs` tag assigns a repeater and a separator to the next block. It is a combined version of the [[rep]] and [[sep]] tags, particularly useful in situations where the two are often used in conjunction.

##Syntax
```
[rs <cycles>/<separator>]
```
* `cycles` *(Interpreted)*: The number of cycles to run the next block. Can be either a number *(i.e. 16)*, or a range *(i.e. 8-24)*.
* `separator` *(Constant)*: The separator pattern to run between repetitions.

##Usage
Here is a simple example of `rs` usage where a repeater prints the numbers 1 to 10, separated by commas:

**Code (rs)**
```
[rs 10/,\s]{[#]}
```

**Code (rep + sep)**
```
[rep 10][sep ,\s]{[#]}
```

**Output**
```
1, 2, 3, 4, 5, 6, 7, 8, 9, 10
```

##See also
* [[rep]]
* [[sep]]