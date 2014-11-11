Queries allow the incorporation of dictionaries into patterns. A query is used to search a specific dictionary with specified search criteria, then pick a random entry from the results and insert it into the output. Queries are defined within a set of triangular brackets `< ... >`.

This page gives is a general overview of main query features. For more detailed information on using queries, see the following articles:

###Articles

* [[$ Modifier]]
* [[- Filter]]
* [[-! Filter]]
* [[? Filter]]
* [[?! Filter]]
* [[Carriers]]
    * [[= Carrier operator]]
    * [[& Carrier operator]]
    * [[! Carrier operator]]
* [[Query macros]]

##Syntax
```
<name[.subtype] [$]
    [- [!] class [| class2 | ...]]
    [? //whitelist//]
    [?! //blacklist//]
    [:: carrier]
>
```

Optional parameters are outlined in square brackets.

###Operators

|Operator|Description|Example|
|--------|-----------|-------|
|`$`|Class exclusivity operator|`<noun$-animal>`|
|`-`|Inside of class|`<noun-vehicle>`|
|`-!`|Outside of class|`<noun-!body>`|
|<code>&#124;</code>|OR class operator|<code>&lt;noun-tool&#124;weapon&gt;</code>|
|`?`|Whitelist regex|`<verb?/ize$/>`|
|`?!`|Blacklist regex|`<adj?!/ish$/>`|
|`::`|[Carrier](Carriers)|`<name-male::=a>`|

##Subtypes

Subtypes represent different versions of a dictionary entry, such as verb tenses or pronoun variations. To specify a particular subtype to retrieve, indicate its name directly after the dictionary name separated by a dot `.`. If no subtype is specified, it defaults to the first one defined in the dictionary file.

To demonstrate how subtypes work, suppose we have a dictionary named `noun` with two subtypes, `singular` and `plural`. To insert a plural noun into the output, the following query could be used:
```
<noun.plural>
```
If you would rather not type the whole subtype name, you can simply type the first or last few letters followed by an wildcard `*`. Rant will select the first matching subtype.
```
# Matches "plural"
<noun.p*>
```
Choosing `plural` will pick a random entry in the dictionary and insert its `plural` version into the output. In a sentence, it can be used in a manner similar to the following:
```
Bob has [num:2;5] <noun.plural>.
```

Some possible outputs from this pattern:
```
Bob has 2 leaves.
Bob has 2 testicles.
Bob has 5 monsters.
Bob has 4 dollar bills.
Bob has 5 tabletops.
Bob has 2 ventricles.
Bob has 2 landlords.
Bob has 5 drills.
Bob has 2 blueberries.
Bob has 5 coffee tables.
```

##Class filtering

Sometimes the context words are used in requires that only specific categories of words are used, such as adjectives pertaining to appearance (i.e. shiny, bloated, hairy) or nouns for animals (i.e. dog, horse, unicorn). A number of operators are available to allow creation of very elaborate filters.

Consider the following pattern, which generates a sentence describing a man named Stan is going to visit his friend Vince. Suppose we want to randomize the verb used to describe his movement, but we need to make sure we exclude all verbs that don't describe movement.

For example, this pattern results in hilariously incorrect output:

**Code**
```
Stan <verb.ed> down the street on his way to Vince's house. 
```

**Possible Outputs**
```
Stan exploded down the street on his way to Vince's house.
Stan vomited down the street on his way to Vince's house.
Stan cremated down the street on his way to Vince's house.
Stan twitched down the street on his way to Vince's house.
```

The *correct* way to do this would be to use the `-` operator in the query to restrict the results to only "walking" verbs. So we will modify the query to only use entries in the `walk` class:

**Code**
```
Stan <verb.ed-walk> down the street on his way to Vince's house.
```

**Possible Outputs**
```
Stan walked down the street on his way to Vince's house.
Stan ran down the street on his way to Vince's house.
Stan sprinted down the street on his way to Vince's house.
Stan crawled down the street on his way to Vince's house.
```

This results in more accurate (albeit occasionally silly) output.

##Carriers

Quite often, words need to be reused or share some characteristic. A good example of this is reusing a person's name, especially in a story. In queries, this can be done using a carrier (denoted by `::`). Simply pick a name to identify the word you want to carry over. It can then be accessed in multiple queries using the same carrier name (given they have *exactly* the same search criteria).

**Note:** The carrier must be the last argument in a query.

Carrier behavior can be easily demonstrated with a repeating block:

**Code**
```
[rep:6][sep:\s]{<name::=example>!}
```

**Output**
```
Billy! Billy! Billy! Billy! Billy! Billy!
```

***

Carriers can do more than just match words; they can rhyme and make unique selections, too. (See [[Carriers]])