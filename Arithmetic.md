Manhood supports evaluation of basic mathematical expressions and statements. All arithmetic operations are enclosed in parentheses `( ... )`. Elements such as tags or blocks may be included in arithmetic statements and expressions; they will be interpreted down to their outputs before any mathematical operations are performed.

##Types
There are two kinds of arithmetic in Manhood:

* **Expressions**: Expressions, when evaluated, print their result to the output. An expression such as `(2 + 2)` will print 4, while something like `(2 * [num 0/10])` will print any even number between 0 and 20.
* **Statements**: These do not affect the output, and can contain more than one statement. Each statement must  end with a semicolon `;`, though this is optional on the last one in the set. Their non-returning property makes them idea for defining variables. An expression can be marked as a statement by placing an `@` symbol right after the first opening parenthesis. Example: `(@myVar = 20; myOtherVar = 42;)`

##Operations

Available operations in order of descending precedence:

|Symbol|Description|Example|
|:--------:|--------------------------------------------|---------------------|
|`( ... )`|Group. Treats the contents as a single value in the parent expression.|`2 * (a + b)`|
|`++` *(postfix)*|Post-Increment. Returns a variable's value, then adds 1 to the variable.|`a = x++`|
|`--` *(postfix)*|Post-Decrement. Returns a variable's value, then subtracts 1 from the variable.|`b = y--`|
|`++` *(prefix)*|Pre-Increment. Adds 1 to a variable, then returns it.|`c = 2 * ++d`|
|`--` *(prefix)*|Pre-Decrement. Subtracts 1 from a variable, then returns it.|`--a + 4`|
|`^`|Exponent. Raises a value to the specified power.|`x ^ 2`|
|`*`|Calculates the product of two values.|`10 * a`|
|`%`|Calculates the modulus (remainder) of two values.|`10 % 3`|
|`/`|Calculates the quotient of two values.|`a / 10`|
|`-`|Subtracts one value from another.|`c - 2`|
|`+`|Adds two values together.|`d + 3`|
|`=`|Assignment. Sets the value of a variable to the expression on the right.|`y = 3`|

##Variables
Variables can be created inside statements and expressions in order to store values for multiple uses, inside and outside the scope of the expression or statement. Variables can contain letters, numbers, and underscores. A variable cannot start with a number, and must contain at least one letter or underscore in order to be recognized as a variable by Manhood.

Assigning a variable is easy. Simply write the name, followed by an equals sign `=`, and then the expression to evaluate and store in it. This example assigns the value `10` to the variable `a`:
```
(@ a = 10 )
```

To print the value, you can simply write the name of the variable in an expression:
```
(a)
```
```
10
```

A more practical example of variable usage can be seen in the Fibonacci sequence:
```
(@
	a = c = 0;
	b = 1;
)

[rep 24][sep ,\s]
{
	(@ c = a; a = b; b = c + b;)
	(a)
}
```
```
1, 1, 2, 3, 5, 8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987, 1597, 2584, 4181, 6765, 10946, 17711, 28657, 46368
```

##Manhood inside arithmetic
Before an expression is evaluated, it is interpreted as a pattern. This means that any regular Manhood code can be used in an expression to generate numbers or operators. To demonstrate how this works, consider the following example:

```
[rep 10][sep ,\s]
{
	(2 * [repnum])
}
```
The expression inside the repeater multiplies value of `[repnum]` by two, then prints the result. This generates the following output:
```
2, 4, 6, 8, 10, 12, 14, 16, 18, 20
```