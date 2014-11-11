Query carriers can be used to make the outputs from a group of queries share a common characteristic. A carrier is added to a query by adding a double colon (`::`) at the end, followed by one of several types of carrier arguments. 

Here is an example of two queries that print the same word:

```
<name::=a>, <name::=a>
```

##Types
There are several different carrier argument types for creating different kinds of cross-query behavior:

###Match carriers
Match carriers cause multiple queries to select the same dictionary entry, given they have the exact same search criteria. A match carrier is represented by an equals sign (`=`) followed by the match identifier. The identifier tells Rant to match the query's output with other queries using the same match identifier, for example:

```
<noun.plural::=thing>, <noun.plural::=thing> and more <noun.plural::=thing>
```

Matched queries can also use different subtypes of the selected entry.

```
One <noun-dog::=pet> is enough, but two <noun.plural-dog::=pet> is too many.
```

###Unique carriers
Unique carriers select a different dictionary entry for each query sharing the same identifier. This ensures a unique output for every time the identifier is used (until you run out of words). Unique carriers are denoted by an exclamation mark (`!`) followed by an identifier:

```
<verb.ing::!x> and <verb.ing::!x> are not the same.
```

###Rhyme carriers
Rant also has the ability to rhyme words that have pronunciation information bound to them. Rhyme carriers are denoted by an ampersand (`&`) followed by an identifier:

```
The <noun-person::&rhyme1> is <adj::&rhyme1>.
```
This will output something like "The dude is rude."