This page contains sample Rant patterns that demonstrate how different tasks may be performed using the language.

##FizzBuzz
The classic FizzBuzz program. 

* Prints numbers 1-100 on separate lines.
* Prints `Fizz` if a number is divisible by 3.
* Prints `Buzz` if a number is divisible by 5.
* Prints `FizzBuzz` if a number is divisible by 15.
```
[rep:100][sep:\N]
{
    [alt:
        [nth:3;Fizz][nth:5;Buzz];
        [repnum]
    ]
}
```