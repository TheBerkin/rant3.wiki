The `odd` function evaluates a pattern if the current repeater iteration is an odd number.

##Syntax
```
[odd: @pattern]
```
###Parameters
* **pattern**: The pattern to evaluate if the condition is met.

##Usage
The following pattern prints all odd numbers between 1 and 25.
```
[rep:25]{[odd:[repnum][notlast:\N]]}
```
```
1
3
5
7
9
11
13
15
17
19
21
23
25
```

##See also
* [[even]]
* [[rep]]