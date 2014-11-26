Rant can load dictionaries from disk using .dic files. Dictionary files use a plaintext format designed to be concise and readable. The specifics of this format are detailed here.

##Format

A dictionary is made up of a **header** and an **entry list**. The header is simply a few directives that tell Rant about the format version, what to name the dictionary, and how many subtypes to load for each entry. The entry list contains the contents of the dictionary.

Although this article uses separate lines for all directives, entries and properties, line breaks are optional. They are used here for the sake of clarity (but the standard dictionary uses them, too).

###Comments
You can insert comments anywhere in a dictionary file by adding an `@` symbol and writing your comment after it. Comments span the rest of the line after the `@`. Here is an example:

```
#version 2
#name adj
#subs normal ness

@ This is a comment

> sensible/sensibility @ Inline comment
  | pron SEN-suh-buhl/sen-suh-BIL-i-tee @ Another inline comment
```

###Header

The header must appear at the very top of the file.

A header for a `noun` dictionary might look like this:

```
#version 2
#name noun
#subs singular plural
```
What each line means:
* `#version 2`: The file uses version 2 of the Rant dictionary format.
* `#name noun`: The dictionary is to be named `noun`. This means that a query for the dictionary would look like `<noun>`.
* `#subs singular plural`: The dictionary contains two subtypes: `singular`, and `plural`. Entries must define a term for both of these, in the order they're listed.

**Every dictionary requires at least a name.** It is optional to include a version and subtype list. If omitted, Rant  will default to version 2, and create one subtype named `default`.

###Entry list

The entry list describes all the entries in the dictionary, along with their properties. Entries begin with a right angle bracket (`>`), followed by the terms for each defined subtype, separated with forward slashes (`/`). A simple entry for a noun might look like this:
```
> gorilla/gorillas
```

Most often times, however, dictionary entries will require classes, pronunciation data, or other information to make it more useful to the engine. These are added through properties. Properties begin with a pipe (`|`) followed by the property name, and then whatever information is required. Below is a list of available properties you can apply to entries:

####Properties

* `class classname1 ...`: Assigns the entry to the specified classes. Classes must be alphanumeric, and separated by spaces.
* `pron pronunciation1/...`: Applies pronunciation data to the terms. If defined, there must be pronunciations defined for every term in the entry. *(See below for pronunciation string format)*
* `weight x`: Affects how frequently the entry is selected. A higher value is selected more often. `x` must be a positive integer. If this property is omitted, the default weight is 1.

An example of an entry using all of these properties would look something like this:
```
> teapot/teapots
  | pron TEE-pot/TEE-pots
  | class little short stout
  | weight 10
```

###Special directives

The format offers some directives specifically for applying metadata to multiple entries at once:

* `#nsfw`: Mark all following entries as "Not Safe For Work," until the end of the file or a `#sfw` directive is found.
* `#sfw`: Used to close the scope of a `#nsfw` directive.
* `#class ...`: Applies classes automatically to any following entries.
    * `#class add classname1 ...`: Start applying the specified classes.
    * `#class remove classname1 ...`: Stop applying the specified classes.

Here is an example of how the `#class` directive can be used to apply classes to a list of animals:
```
#class add animal
  > leech/leeches
  > squid/squids
  > octopus/octopi
  > ogre/ogres
  > goat/goats
  > llama/llamas
  > porcupine/porcupines
  > tiger/tigers
  > lion/lions
  > wolf/wolves
  > hyena/hyenas
  > lizard/lizards
  > hedgehog/hedgehogs
  > skunk/skunks

  #class add dog
    > dog/dogs
    > bulldog/bulldogs
    > beagle/beagles
    > poodle/poodles
    > rottweiler/rottweilers
  #class remove dog

#class remove animal
```

###Pronunciation string format
Rant expects pronunciation strings to follow a few rules:
* Hyphens (`-`) denote syllable boundaries.
* Spaces may be used to break down sounds into smaller components for the rhyming system (Example: "brick" and "broomstick" may be represented as `b r ik` and `br OOM-s t ik`, respectively).
* Sounds should not contain any special characters.