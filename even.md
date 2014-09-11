The `even` function evaluates a pattern if the current repeater iteration is an even number.

##Syntax
```
[even: @pattern]
```
###Parameters
* **pattern**: The pattern to evaluate if the condition is met.

##Usage
The following pattern demonstrates the behavior of `even` by displaying whether each iteration is odd or even.
```
[rep:25][sep:\n]{[repnum] is [even:even][odd:odd].}
```
```
1 is odd.
2 is even.
3 is odd.
4 is even.
5 is odd.
6 is even.
7 is odd.
8 is even.
9 is odd.
10 is even.
11 is odd.
12 is even.
13 is odd.
14 is even.
15 is odd.
16 is even.
17 is odd.
18 is even.
19 is odd.
20 is even.
21 is odd.
22 is even.
23 is odd.
24 is even.
25 is odd.
```

##See also
* [[odd]]
* [[rep]]