The `capsinfer` function analyzes an input string and sets the current capitalization mode to match how it is capitalized.

This function supports all capitalization modes that the [`caps`](caps) function supports, excluding `lower`. The analyzer follows these criteria, in descending order, to select the appropriate format:

* If all alphabetical characters in the input string are uppercase, choose `upper`.
* If the first character of every word in the input string is uppercase, choose `word`.
* If the first letter is uppercase, choose `first`.
* If none of the above, choose `none`.

##Syntax
```
[capsinfer: infer-text]
```
###Parameters
* **infer-text**: The sample text to analyze.

##Example
```
[$[lorem_ipsum] : 
    lorem ipsum dolor sit amet, consectetur adipisicing elit...\N
]

[capsinfer:some random text]
[$lorem_ipsum]

[capsinfer:The first letter is capitalized]
[$lorem_ipsum]

[capsinfer:Every Word Is Capitalized]
[$lorem_ipsum]

[capsinfer:YELL VERY LOUDLY!]
[$lorem_ipsum]
```
```
lorem ipsum dolor sit amet, consectetur adipisicing elit...
Lorem ipsum dolor sit amet, consectetur adipisicing elit...
Lorem Ipsum Dolor Sit Amet, Consectetur Adipisicing Elit...
LOREM IPSUM DOLOR SIT AMET, CONSECTETUR ADIPISICING ELIT...
```