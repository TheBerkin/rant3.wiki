The `capsinfer` function analyzes an input string and sets the current capitalization mode to match how it is capitalized.

`capsinfer` supports all capitalization modes that the [`caps`](caps) function supports, excluding `lower`.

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