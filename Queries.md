Queries are a feature of Manhood that allow the incorporation of dictionaries into patterns. A query is used to search a specific dictionary with specified search criteria, then pick a random entry from the results and insert it into the output. Queries are defined within a set of triangular brackets `< ... >` with arguments separated with forward slashes `/`.

##Syntax
```
<name[.subtype]/
    [filter-type filter-value]/
    ...
>
```
Queries have a number of optional parameters (outlined in brackets above), but they always require at least the name of the dictionary being searched.

Appeding `-pat` to the end of any filter type causes the following value to be interpreted as a pattern before it is passed on to the filter.

###Filter types

* **[in](in%20%28query%20filter%29)**
* **[notin](notin%20%28query%20filter%29)**
* **onlyin**
* **for**
* **with**
* **without**

##Subtypes

Subtypes represent different versions of a dictionary entry, such as verb tenses or pronoun variations. To specify a particular subtype to retrieve, indicate its name directly after the dictionary name separated by a dot `.`. If no subtype is specified, it defaults to the first one defined in the dictionary file.

To demonstrate how subtypes work, suppose we have a dictionary named `noun` with two subtypes, `singular` and `plural`. To insert a plural noun into the output, the following query could be used:
```
<noun.plural>
```

This will pick a random entry in the dictionary and insert its `plural` version into the output. In a sentence, it can be used in a manner similar to the following:
```
Bob has [num 2/5] <noun.plural>.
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

##Class filtering *(in, onlyin, notin)*

Sometimes the context words are used in requires that only specific categories of words are used, such as adjectives pertaining to appearance (i.e. shiny, bloated, hairy...) or nouns for animals (i.e. dog, horse, unicorn...) Queries provide the `in`, `onlyin`, and `notin` keywords as a solution to this problem.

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

The *correct* way to do this would be to use the `in` keyword in the query to restrict the results to only "walking" verbs. So we will modify the query to only use entries in the `walk` class:

**Code**
```
Stan <verb.ed in walk> down the street on his way to Vince's house.
```

**Possible Outputs**
```
Stan walked down the street on his way to Vince's house.
Stan ran down the street on his way to Vince's house.
Stan sprinted down the street on his way to Vince's house.
Stan crawled down the street on his way to Vince's house.
```

This results in more accurate (albeit occasionally silly) output.

##Carriers *(for)*

A lot of times, we want to reuse a certain word. A good example of this is a person's name, especially in dialogue or a plot description. In queries, this can be done using the `for` keyword to create a "carrier word". All you need is a name to identify the word you want to carry over. It can then be accessed in multiple queries using the same carrier name (given they have the same search criteria).

Carrier behavior can be easily demonstrated with a repeating block:

**Code**
```
[rep 6][sep \s]{<name for example>!}
```

**Output**
```
Billy! Billy! Billy! Billy! Billy! Billy!
```

##Advanced filtering *(with, without)*

In some cases, we might want words that satisfy certain structural conditions. You might want a word that ends in a vowel, entries containing multiple words, or words that don't contain the letter 'e' (though the practicality of this restriction is quite sparse). Queries provide a number of keywords for performing such filtering operations, which make use of regular expressions to represent filters.

###Whitelisting
The `with` keyword is used to select only entries that match a certain regular expression.

The following example shows a query that uses `with` to retrieve an adjective starting with the letter 'i'.

**Code**
```
<adj with ^i>
```

**Possible Outputs**
```
intelligent
intact
indestructible
impatient
illiterate
icy
```

This example finds two words that start with the same letter:

**Code**
```
[def letter/
    [sync start-letter/uniform]
    {a|b|c|d|e|f|g|h|i|j|k|l|m|n|o|p|q|r|s|t|u|v|w|x|y|z}
]
<adj with-pat ^[sub letter]> <noun with-pat ^[sub letter]>
```

**Possible Outputs**
```
humorous hazelnut
satisfactory suitcase
organized oven
gigantic gorilla
vibrating vest
```

###Blacklisting
The `without` keyword is used to exclude entries matching a pattern from the query results.

This example demonstrates blacklisting by printing a list of five names that don't contain the letters 's', 'a', or 'e'.

**Code**
```
[rep 5][sep ,\s]{<name without [SsAaEe]>}
```

**Output**
```
Dick, Brock, Collin, Doug, Kondo
```

This example generates random character blacklists and uses them to query lists of matching words:
**Code**
```
[def letter/{a|b|c|d|e|f|g|h|i|j|k|l|m|n|o|p|q|r|s|t|u|v|w|x|y|z}]

[idef blacklist/
\\\[
	[rep 3]
	{
		[pin letter_sync]
		[sync letter_sync/deck][sub letter]
		[step letter_sync]
	}
\\\]]

Five nouns not containing [sub blacklist]:\n\n
[rep 5][sep ,\s]{<noun without-pat [sub blacklist]>}
```

**Possible Outputs**
```
Five nouns not containing [nio]:

square, meat, turkey baster, water, well
```
```
Five nouns not containing [bmv]:

snorkel, wedgie, tadpole, leaf, flask
```
```
Five nouns not containing [mik]:

avocado, teddy bear, tentacle, butler, anaconda
```