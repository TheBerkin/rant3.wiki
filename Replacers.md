Replacers are tags that use [[regular expressions]] to replace parts of a string before printing it.

##Syntax
Replacers are syntactically similar to [[functions]] in that they start with a identifier followed by a colon `:`. However, in the case of replacers, the function identifier is a regular expression. Replacers have two parameters: the string to search, and a pattern that specifies what to replace matches with. The replacement pattern is run once for every match.

```
[//regex//: input; @replacement]
```

##Accessing matches and groups
The [`match`](match) and [`group`](group) functions may be used in the replacement pattern of a replacer to access the current match string and capturing group values.

##Examples
**Replace all vowels in a sentence with a random vowel**
```
[//[aeiou]//i: The quick brown fox jumps over the lazy dog.; {a|e|i|o|u}]
```

Output:
```
Thu quock briwn fex jimps aver thi lizy dog.
```

---

**Extend 'ss' and 'th' for "snake" effect**
```
[//(?<a>(s|\b)(?<b>s)|t(?<b>h)|(?<b>s\b))//i:
    The slimy snake silently slithers through the leaves.;
    [group:a][rep:2]{[group:b]}
]
```

Output:
```
Thhhe ssslimy sssnake sssilently ssslithhhersss thhhrough thhhe leavesss.
```

---

**Capitalize every other letter of each word**
```
[//(?<=\b(\w\w)*)\w(?=\w*)//:
    Isn't it a lovely afternoon?;
    [caps:first][match]
]
```

Output:
```
IsN'T It A LoVeLy AfTeRnOoN?
```