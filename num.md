The `num` function generates a random number within a specified range and inserts it into the output according to the current formatting mode.

##Syntax
```
[num: min; max]
```
###Parameters
* **min**: The minimum value of the number.
* **max**: The maximum value of the number.

##Usage
The following code uses the `num` function to generate a series of numbers between 1 and 100:
```
[rep:36][sep:,\s]
{
    [num:1;100]
}
```
```
30, 79, 46, 26, 94, 84, 63, 20, 29, 74, 97, 19, 70, 39, 90, 47, 18, 59, 87, 72, 86, 57, 43, 15, 98, 82, 97, 27, 40, 64, 53, 89, 57, 8, 12, 23
```