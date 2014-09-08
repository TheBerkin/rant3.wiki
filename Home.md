**Manhood** is a templating language designed for adding rich variations to text.

##Main articles
* Manhood .NET API
* [[Tags]]
* [[Blocks]]
* [[Queries]]
* [[Arithmetic]]
* [[Escape sequences]]
* [[Comments]]

##Overview
A program written in Manhood is henceforth known as a 'pattern'. Patterns are composed of five main components:

###Plaintext
Any regular text inserted outside of reserved Manhood tokens are printed exactly as they are written. This is a valid Manhood pattern:
```
Hello, world!
```
This simply outputs "Hello, world!" when run.

###[Tags](Tags)
Tags are functions that can be inlined and change how the pattern is interpreted. Tags are defined inside of brackets (`[ ]`). There are several kinds of tags: [[functions]], [[metapatterns]], [[replacers]], and [[subroutines]].

Here is an example of a function tag that changes capitalization.
```
[caps:proper]the quick brown fox jumps over the lazy dog.
```
Running this code produces the following:
```
The Quick Brown Fox Jumps Over The Lazy Dog.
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
Queries are used to search dictionary files provided to the Manhood API for specific entries. A random entry from the results is chosen and inserted into the output. Queries are defined using triangular brackets (`< >`) with the search parameters inside.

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
Manhood supports basic arithmetic functionality, which can be used to provide extra dynamics to tag arguments and the output itself. Arithmetic operations are enclosed in parentheses `( ... )`. They may include inlined tags and blocks, which are interpreted before evaluation.

Manhood arithmetic is separated into two types:

* **Statements**: Useful for defining variables. These don't write to the output, and they can contain multiple expressions, separated by semicolons `;`. Statements are denoted by an `@` symbol at the beginning of the expression. Example: `(@a = 42)`
* **Expressions**: When these are evaluated, the results are inserted into the output. For example, `(2 + 2)` will print `4`.