Blocks are an essential feature of Rant used for branching, synchronization, exclusion, self-modifying code, and much more. On the surface, they are simply a block of code surrounded in braces `{ ... }`. They can include any number of options, separated by pipes `|`.

##Usage
Text placed within a block will come out exactly the same as text outside of a block, assuming no tags affect it.

**Code**
```
Without block: Hello, world!\n
With block: {Hello, world!}
```

**Output**
```
Without block: Hello, world!
With block: Hello, world!
```

###Multiple options

When more options are added to a block, Rant will randomly choose one to add to the output.

**Code**
```
The weather outside is {butty|sunny|stormy}.
```

**Possible Outputs**
```
The weather outside is butty.
The weather outside is sunny.
The weather outside is stormy.
```

###Nesting

Blocks can also be nested to add further branching behavior.

**Code**
```
{
    {HTML|XML|Markdown} is a markup language
    |{C|C++|Python|Java} is a programming language
}.
```

**Possible Outputs**
```
HTML is a markup language.
XML is a markup language.
Markdown is a markup language.
C is a programming language.
C++ is a programming language.
Python is a programming language.
Java is a programming language.
```

###Block attributes

Various tags have the ability to change how blocks behave, namely [rep](rep), [sep](sep), [chance](chance) and [sync](sync). These kinds of tags are called "block attribute tags". When one is placed in a pattern, it affects the next block it comes across, as demonstrated below.

**Code**
```
[rep 10]{Hello} {World}\n
[rep 10][sep \s]{Hello} {World}\n
```

**Output**
```
HelloHelloHelloHelloHelloHelloHelloHelloHelloHello World
Hello Hello Hello Hello Hello Hello Hello Hello Hello Hello World
```

As with regular blocks, nesting works with block attributes as well:

**Code**
```
[rep:10][sep:\n]
{
    [rep:10][sep:\s]{[num:0;9]}
}
```

**Output**
```
7 8 6 1 1 5 8 1 7 9
4 0 3 4 2 1 1 3 7 6
9 1 2 7 6 5 8 7 3 7
3 3 1 4 3 6 9 6 2 6
7 5 6 6 1 8 4 3 7 6
3 1 2 2 3 1 1 4 5 4
1 5 8 4 5 5 1 6 3 3
8 0 0 7 2 2 5 1 7 3
9 3 1 6 7 2 7 4 3 5
8 5 5 9 4 9 6 5 0 4
```

###Weighting
Weight values can be added to block elements to make them appear more or less frequently than others. Weights only work with random selection, and do not affect synchronizer behavior.

To add a weight to a block element, prepend its contents with the weight value inside two asterisks, like this:
```
{
    Normal|
    *0.1* Rare|  # 1/10 as likely to occur as "Normal"
    *10* Common  # 10 times more likely to occur than "Normal"
}
```