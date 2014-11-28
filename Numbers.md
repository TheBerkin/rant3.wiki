Certain Rant functions require numbers for arguments, such as [`rep`](rep) and [`num`](num). To make entering larger numbers easier, Rant supports a few number suffixes for representing common powers of ten.

To demonstrate this, consider the following repeater that prints the letter "s" between 10,000 to 100,000 times:
```
[rep:[n:10000;100000]]{s}
```
This can be rather annoying to read. It can be shortened to this:
```
[rep:[n:10k;100k]]{s}
```
The two snippets are functionally identical, but the latter is much more readable.

##List of powers
* **k**: Thousand (e.g. `10k`).
* **M**: Million (e.g. `1.1M`).
* **B**: Billion (e.g. `4B`).