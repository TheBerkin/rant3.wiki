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

##Find three words that add up to a given length
```
[$[word_accum:total]:
    Finding match with [arg:total] characters:\2,N
    (@c = [arg:total]; length = 0)
    [rep:3][sep:,\s]
    {
        [mark:a]
        # Metapattern to find word that fits length requirement
        [?
            "<noun?/^[a-z]{"
                # Allow any length within range for all but last word
                [notlast:1,] 
                # Calculate maximum word length
                (c-([repcount]-[repnum])) 
            "}$/>"
        ]
        [mark:b]
        (@c -= [dist:a;b]; length += [dist:a;b])
    }\2,N
    [cmp:[arg:total];(length);
        [is:different;"(Couldn't find suitable match)"]
    ]
]
```

**Given `[$word_accum:18]`:**
```
Finding match with 18 characters:

blowfish, meat, sphinx
```

**Given `[$word_accum:24]`:**
```
Finding match with 24 characters:

lightbulb, bat, constitution
```

**Given `[$word_accum:32]`:**
```
Finding match with 32 characters:

pickle, eraser, NOT-FOUND

(Couldn't find suitable match)
```