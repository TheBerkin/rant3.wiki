The `numfmt` function is used to change how many of Rant's functions format printed numbers.

##Syntax 1
Affects all code after the tag.
```
[numfmt: format-name]
```
###Parameters
* **format-name**: The name of the format to use.

##Syntax 2
Limits the format to a body of code.
```
[numfmt: format-name; @scope]
```
* **format-name**: The name of the format to use.
* **@scope**: The code that will be executed with the format setting.

##Formats
The `format-name` parameter supports the following formats:
* **normal**: Don't do anything to the numbers.
* **group**: Apply digit grouping according to the system's culture settings.
* **group-commas**: Group digits with commas (US).
* **group-dots**: Group digits with dots (Europe).
* **roman**: Roman numerals (uppercase).
* **roman-upper**: Same as **roman**.
* **roman-lower**: Roman numerals (lowercase).
* **verbal-en**: Spell out numbers according to US English spelling conventions.

##Affected functions
* Math expression output
* [`repnum`](repnum), [`repindex`](repindex), [`repcount`](repcount)
* [`num`](num)
* [`dist`](dist)

##Example
The following is a short example of a pattern that spells out the numbers one to ten:
```
[numfmt:verbal-en;[r:10][s:,\s]{[rn]}]
```
Outputs `one, two, three, four, five, six, seven, eight, nine, ten`.