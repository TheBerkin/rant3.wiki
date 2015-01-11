###NOTE:
**The Rant documentation has been moved to [rantlang.github.io](http://rantlang.github.io). This wiki is no longer maintained, and does NOT represent the current state of the project.**
***

Welcome to the Rant Wiki! Here you can find language documentation, instructions on using the Rant library, and numerous code examples to get you started.

For a quick guide on integrating Rant into a C# application, [see here](Getting started).

##Introduction
Firstly, a program written in Rant is known as a **pattern**.

Patterns are essentially expressions, in that normal text is printed exactly as written. For example, this sentence would be a perfectly valid Rant pattern. Patterns can do much more than simply print what they say: they can introduce random variations into the output. This is especially apparent in patterns that make use of branching and other randomized elements.

There are a few different kinds of functionality available in the Rant language: Tags, blocks, queries, and arithmetic.

##Language concepts

###[[Tags]]
Tags are instructions that can be placed anywhere inside a pattern. They change various aspects of how the pattern is interpreted past that point. Tags are defined inside of square brackets (`[ ]`). There are several types of tags: [[functions]], [[metapatterns]], [[replacers]], [list functions](Lists), and [[subroutines]].

Here is an example using the [[case]] function, which changes the capitalization of printed text:
```
[case:title]the quick brown fox jumps over the lazy dog.
```
Running this code produces the following:
```
The Quick Brown Fox Jumps Over the Lazy Dog.
```
***
Here is a slightly more complicated example, where a list of ten random letters is printed, with one letter per line.
```
[rep:10][sep:\N]{\C}
```
The output will look similar to this:
```
Y
N
E
Z
I
M
K
F
Q
T
```
###[[Blocks]]

Blocks apply specialized behavior to a section of a pattern. They can also be used to introduce branching options. Blocks are defined inside curly brackets `{ }` and any branching options are separated by pipes `|`. Here are a couple of examples:
```
{This is a single-option block.}
```
This will print `This is a single-option block.`

Now look at this example with three options:
```
{Option A|Option B|Option C}
```
If you run this enough times, you'll eventually see all three outputs, which are randomly selected from the block:

* `Option A`
* `Option B`
* `Option C`

You can also place block items on different lines and indent them. The following works identically to the above example:
```
{
    Option A
    |
    Option B
    |
    Option C
}
```
###[[Queries]]
Queries search dictionary files provided to Rant for entries matching specific search criteria. A random entry from the results is chosen and printed. Queries are defined using angle brackets `< >`, with the search parameters inside.

Here's a simple noun query used in a sentence:
```
I could really use a <noun> right now.
```
When run, the `<noun>` part is replaced with a random word from the dictionary named `noun`. One such output might look like this:
```
I could really use a nuclear missile right now.
```

Queries can include filtering parameters to make searching more specific. They can also pick a certain version of a word, like the past tense of a verb or the plural of a noun. Here are a few examples:
```
<name>
```
```
<verb.ing-violent>
```
```
<noun.plural>
```
```
<adj-appearance?!//\-//>
```
```
<noun.plural
    -long
    -weapon
    ?//(gun|rifle|pistol)//
>
```

###[[Arithmetic]]
Rant supports basic arithmetic functionality, which can be used to provide extra dynamics to tag arguments and the output itself. Math operations are enclosed in single- or double-backticks``` ` ... ` ```. They may include inlined tags and blocks, which are interpreted before evaluation.

Rant's provides two types of math literals:

* **Statements**: Useful for defining variables. These don't write to the output, and they can contain multiple expressions, separated by semicolons `;`. Statements are enclosed in double-backticks (e.g. ``` ``a = 42`` ```)
* **Expressions**: Enclosed in single-backticks. When evaluated, the result is printed. For example, ``` `2 + 2` ``` will print `4`.