The `char` function prints a random character from within a specified set of characters.

##Syntax A
```
[char: ranges]
```
###Parameters
* **ranges**: The character ranges from which to choose the output character.

##Syntax B
```
[char: ranges; count]
```
###Parameters
* **ranges**: The character ranges from which to choose the output characters.
* **count**: The number of characters to generate.

##Notes
The `ranges` parameter expects the following format:
    * A range is defined by two letters or two digits separated by a hyphen `-`. (Examples: `a-z`, `1-3`)    
    * Non-sequential sets of characters can be specified by typing them in any order with no hyphens between them. (Examples: `aeiou`, `0 2 4 6 8`, `dfgh`)
    * Whitespace is allowed between rules.

##Example
The following code uses `char` to generate several different streams of characters.
```
# Alphanumeric characters, both uppercase and lowercase
[char: a-zA-Z0-9; 32]\N

# Hexadecimal characters (equivalent of \32,x)
[char: 0-9a-f; 32]\N

# Binary digits
[char: 01; 32]\N

# Vowels
[char: aeiou; 32]
```

```
CBeH139MZpnl3pIO1I97yRHLfib59Sa6
e85da11cffbbeda79ca79d0bdc077e9d
10011001111111100110010111000101
ueauueeoeeoueeuaoeaeaooieuaiaooe
```