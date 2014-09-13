Tags provide the majority of functionality in Processus. There are several different kinds of tags that each perform a different job. All tag types are surrounded by square brackets `[ ]`.

##Types
There are several different kinds of tags:

###Functions
[Function](Functions) tags are predefined by the engine and perform various tasks.

All function tags use one of the following formats:
```
[tagname]

[tagname:arg1]

[tagname:arg1;arg2;...]
```

###Metapatterns
[[Metapatterns]] are patterns that generate patterns. The generated pattern is then executed by the engine and provides the final output.

Metapatterns begin with a question mark `?` followed by the desired code.

```
[?...]
```

These have many interesting uses, including but not limited to code generation, deferred code, dynamic query filters, and self-modification.

Below is an example of a metapattern that generates a query for a noun. The query has a 50% chance of choosing the `plural` subtype, and a 50% chance of not including any subtype at all.
```
[?\<noun{|.plural}\>]
```
This metapattern will generate either `<noun>` or `<noun.plural>`.

##Replacers
[[Replacers]] allow patterns to use [[regular expressions]] to replace parts of a string with other text before printing it to the output.

Replacer tags take on the following syntax:
```
[/regex/:input;replacement]
```
##Subroutines
[[Subroutines]] allow patterns to define and run custom functions. As such, two types of subroutine tags exist: definitions and calls.

###Definition syntax

    [$[name]:
        code
    ]

    [$[name:param1]:
        code
    ]

    [$[name:param1;param2...]:
        code
    ]

###Call syntax
```
[$name]
[$name:arg1]
[$name:arg1;arg2;...]
```