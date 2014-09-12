The `sync` function configures and queues a synchronizer for the next block. Block synchronization is an important and highly versatile feature of Manhood that allows different parts of a pattern to communicate in complex ways.

##Syntax
```
[sync: synchronizer-id; synchronizer-type]
```
###Parameters
* **synchronizer-id**: The ID of the synchronizer.
* **synchronizer-type**: The synchronization type to assign to the synchronizer.
    * `locked`: Always pick the same block item, assuming all blocks with this ID have the same number of items.
    * `deck`: Pick a different index each time. After all indices are consumed, shuffle them and start over.
    * `cdeck` (short for "cyclic deck"): Similar to `deck`, but repeats the same index order every cycle.
    * `ordered`: Pick items from left to right.
    * `reverse`: Pick items from right to left.

##Examples

**Locked synchronization**
```
[sync:gender;locked]{Stanley|Linda} is a [sync:gender;locked]{man|woman}.
```

**Outcome A**
```
Stanley is a man.
```

**Outcome B**
```
Linda is a woman.
```
***
**Deck synchronization**
```
[rep:4][sep:\n]
{
    [rep:8][sep:\s][sync:letters;deck]{A|B|C|D|E|F|G|H}
}
```
```
F H E B C A D G
B A H D C F G E
A H G D C E F B
C E H A B F G D
```
***
**Cyclic deck (cdeck) synchronization**
```
[rep:4][sep:\n]
{
    [rep:8][sep:\s][sync:letters;cdeck]{A|B|C|D|E|F|G|H}
}

```
```
A G D E H F C B
A G D E H F C B
A G D E H F C B
A G D E H F C B
```