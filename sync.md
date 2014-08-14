The `sync` tag is used to set the synchronizer for the next block. Block synchronization is an important and highly versatile feature of Manhood that allows different parts of a pattern to communicate in complex ways.

##Syntax
```
[sync <id>/<type>]
```
* `id` *(Interpreted)*: The ID of the synchronizer. Cannot contain spaces or any special characters other than `-` and `_`.
* `type` *(Interpreted)*: The sync type to assign to the synchronizer.
    * `uniform`: Always picks the same block item, assuming all blocks with this ID have the same number of items.
    * `deck`: Picks a different index each time. After all indices are consumed, they are shuffled.
    * `cdeck` (short for "cyclic deck"): Similar to `deck`, but the index order repeats every cycle.
    * `ordered`: Pick items from left to right.

##Usage

###Uniform
An example of uniform selection. This pattern has two possible outputs, both of which are shown:

**Code**
```
[sync gender/uniform]{Stanley|Linda} is a [sync gender/uniform]{man|woman}.
```

**Output**
```
Output A: Stanley is a man.
Output B: Linda is a woman.
```

###Deck
An example of deck selection. Notice how none of the letters appear more than once on each row:

**Code**
```
[rep 4][sep \n]
{
    [rep 8][sep \s][sync letters/deck]{A|B|C|D|E|F|G|H}
}
```

**Output**
```
F H E B C A D G
B A H D C F G E
A H G D C E F B
C E H A B F G D
```

###Cyclic deck (cdeck)
This code is the same as the deck selection code, except we use `cdeck` instead of `deck` as the sync type. Notice how each row now has the same order of letters:

**Code**
```
[rep 4][sep \n]
{
    [rep 8][sep \s][sync letters/cdeck]{A|B|C|D|E|F|G|H}
}

```

**Output**
```
A G D E H F C B
A G D E H F C B
A G D E H F C B
A G D E H F C B
```