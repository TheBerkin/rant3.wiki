**Rant** is a language for adding rich variations to text.

##Overview
A program written in Rant is known as a **pattern**.

Plaintext containing no reserved characters is printed exactly as written. For example, this sentence is a valid Rant pattern.

###[Tags](Tags)
Tags are special instructions that can be placed anywhere inside a pattern. They change various aspects of how the pattern is interpreted past that point. Tags are defined inside of square brackets (`[ ]`). There are several types of tags: [[functions]], [[metapatterns]], [[replacers]], and [[subroutines]].

Here is an example using the [[caps]] function tag, which changes the capitalization of printed text:
```
[caps:word]the quick brown fox jumps over the lazy dog.
```
Running this code produces the following:
```
The Quick Brown Fox Jumps Over The Lazy Dog.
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
###[Blocks](Blocks)

Blocks are used to identify sections of a pattern and apply specialized behavior to them. They can also be used to introduce branching options. Blocks are defined by surrounding the desired code with braces (`{ }`) and sectioning off branching options with vertical bars (`|`). Here are a couple of examples:
```
{This is a single-option block.}
```
This will output the text: `This is a single-option block.`

Now look at this example with three options:
```
{Option A|Option B|Option C}
```
If you run this several times, you'll see these outputs, randomly selected from the block:

* `Option A`
* `Option B`
* `Option C`

You can also place block options on different lines and indent them. Here's the same code above, indented and with the options separated by line:
```
{
    Option A
    |
    Option B
    |
    Option C
}
```
###[Queries](Queries)
Queries are used to search dictionary files provided to the Rant API for specific entries. A random entry from the results is chosen and inserted into the output. Queries are defined using triangular brackets (`< >`) with the search parameters inside.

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
<verb.ing-violent>
<noun.plural>
<adj-appearance?!/\-/>
<noun.plural
    -long
    -weapon
    ?/(gun|rifle|pistol)/
>
```

###[[Arithmetic]]
Rant supports basic arithmetic functionality, which can be used to provide extra dynamics to tag arguments and the output itself. Arithmetic operations are enclosed in parentheses `( ... )`. They may include inlined tags and blocks, which are interpreted before evaluation.

Arithmetic is separated into two types:

* **Statements**: Useful for defining variables. These don't write to the output, and they can contain multiple expressions, separated by semicolons `;`. Statements are denoted by an `@` symbol at the beginning of the expression. Example: `(@a = 42)`
* **Expressions**: When these are evaluated, the results are inserted into the output. For example, `(2 + 2)` will print `4`.