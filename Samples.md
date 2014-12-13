This page contains sample Rant patterns that demonstrate how different tasks may be performed using the language.

##Print numbers 1 to 10
```
[rep:10][sep:,\s]{[repnum]}
```

Output:
```
1, 2, 3, 4, 5, 6, 7, 8, 9, 10
```
##25-digit random serial key
_(a.k.a. The Easiest Keygen in the World)_
```
[rep:5][sep:-]{\5,W}
```

Example output:
```
O34KQ-9M643-F7AH6-286HG-VH9Z6
```

##Random UTF-16 character
```
[?\\u\4,x]
```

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

##Approximate Euler's number (E)
```
``e=f=1``[r:1k]{``e+=/(f*=[rn])``}`e`
```
Outputs `2.71828182845905`.

##List a series of items
```
[rep: [num:2;5]]
[sep: 
    [cmp: [repcount]; 2;
        [is: greater; ,]
    ]\s
]
[before: [notfirst: [last: and\s]]]
[caps: first]
{    
    \a {||<adj-appearance> }{<noun-person|animal>|<job>}
} walk into a bar...
```
###Plural-aware version
```
[$[if:a;cond;b;@do]:[cmp:[arg:a];[arg:b];[is:[arg:cond];[arg:do]]]]

[rep: [num:1;5]]
[sep: [$if: [repcount]; greater; 2; ,]\s]
[before: [notfirst: [last: and\s]]]
[after: [last: \swalk[$if: [repcount]; equal; 1; s] into a bar...]]
[caps: first]
{    
    \a {||<adj-appearance> }{<noun-person|animal>|<job>}
}
```

Example output:
```
An owl, a grasshopper, a snake, and a shady hippie walk into a bar...
```

##Find three words that add up to a given length
```
[$[word_accum:total]:
    Finding match with [arg:total] characters:\2,N
    
    # Define counter variables.
    ``
        remaining = [arg:total];
        length = 0
    ``
    
    [rep:3][sep:,\s]
    {
        [mark:a]
        # Generate a query that matches words within the length bounds
        [?
            "<noun?//^[a-z]{"
                # Allow any length within range for all but last word
                [notlast:1,] 
                # Calculate maximum word length
                `remaining - ([repcount] - [repnum])`
            "}$//>"
        ]
        [mark:b]
        
        # Update counters with word length
        ``remaining -= [dist:a;b]; length += [dist:a;b]``
    }\2,N
    
    # Display a message if no match was found
    [cmp:[arg:total];`length`;
        [is:different;(Couldn't find suitable match)]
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

##Randomize vowels in a list of names
```
[rep:8][sep:\N]
{
    [//[aeiou]//i:
        <name>;
        [capsinfer:[match]]{a|e|i|o|u}
    ]
}
```

Example output:
```
Moggai
Borti
Wolloum
Udmind
Umio
Stuphunao
Bildwun
Oedrac
```