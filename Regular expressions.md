Rant uses regular expressions for searching strings in some of its language features, specifically [query](Queries) filters and [[replacers]]. Rant's regular expression syntax closely resembles [Javascript's RegExp literal notation](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp), but uses two slashes `//` rather than one `/` to avoid conflicting with the division operator used by [[arithmetic]] expressions.

##Syntax
```
//pattern//flags
```
###Parameters
* **pattern**: The regular expression string.
* **flags**: Optional flags.
    * `i`: Ignore case.