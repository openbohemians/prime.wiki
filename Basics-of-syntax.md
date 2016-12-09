# 2. Basics of Syntax

## Overview

Prime has very flexible syntax. The Prime programmer more or less simply describes the
logic of a program as he or she might in natural language. This is in contrast to Prolog,
which uses a strict predicate logic with a mathematical function-like syntax.

## Expressions

Prime programs are written as a set of simple and complex *expressions*. We use
the term expression because it is left to the programmer to decide how the logic
of program will be expressed in words and symbols. 

Expressions are made up of terms, where terms are either names, numbers, data strings or a collection thereof. All terms are separated from one another by white spaces.

Prime programs are composed of *expressions*. 

The expressions comprise *facts* and *queries* which in turn are composed of names, numbers
and data strings (raw or encoded), and collections thereof. Names and numbers tend to make
up the bulk of a Prime program's logic, whereas data is used primarily for I/O. Facts and
queries have no particular structure that must be followed. They can be expressed in plain
language, or they can be very abstract --even pictorial. Because of this high degree of
expressiveness, they are called *expressions*.

Expressions are made up of terms, where terms are either names, numbers, data strings or a collection thereof, or variables that can stand-in for any of these. All terms are separated from one another by whitespace.

### Facts

Facts are bases of ... language. 

An expression that ends in a period is taken as a fact. The period must be
followed by a space or a newline in order for Prime to recognize it. For instance,

    Center weight is 1.9 lbs.

In this expression the period between the `1` and the `9` does not signify
the terminus of a fact. But the period after `lbs` does.

Facts can be as simple as stating something exists, e.g.

    tiger.

Qualifying something that exits.

    red car.

They might state some expressive truism.

    The world is round.

They can even go so far as to *depict* a concept.

*TODO: Better example.*

    // : /\ ^^

It really does not matter what the fact is. All that matters is that the 
programmer use a set of consistent expressions to represent their mental
model which can be inter-related via logical compositions.

### Queries

An expression that ends in a question mark is a query.

    Center weight is 1.9 lbs?
    -> true.

Queries are used to ask the knowledge base for information based on the facts it contains. Queries end in a question mark.

    _ like Mary?
    => Tom

Note the query is actually returning a list, as there can be more than one answer. If the variable slot was named,

    who' likes Mary?
    => who: Tom

Then the query returns a map. Queries of this form a generally used for debugging. Sub-queries are used for coding logic.

### Actions

Actions are similar to queries in that the search the knowledge base for answers, but they differ in that the answers produced invoke actions. Separating actions from facts and queries differs from other logical languages like Prolog, and keeps Prime pure.

    who' likes Mary =>
      console print who'


## Terms

### Names

Names are simply symbols having some representative meaning. They can be any alphanumeric text as long the start with a letter and contain no whitespace.

### Numbers

Prime supports the full spectrum of numerical types and represents numbers in order to minimize inaccuracy and imprecision. Numbers can take on variety of forms. All of the following are recognized by Prime as numbers.

    1  +1  -1  1.0  1.0e10  1/4  1i  1+2i  0.33(3)

### Strings

Strings represent data. Typically this data has an encoding, by default that encoding is UTF-8. But
strings can also be raw binary data. It's easy to think of strings as names that allow spaces, but strings are actually more like lists in that they can manipulated and have matching semantics.

**TODO: Do we use Regexp, PIC images or other for string matching?**

**TODO: Are string really collections? Collections of codpoints? Or does that not matter in this context?**

### Lists

Prime supports lists in similar fashion to Prolog. However, lists in Prime
are not structured as linked lists but rather as binary search trees. This makes
them more flexible, as well as a subset of the more general Tree type that
Prime supports.

In code lists are designated with square brackets, elements separated by spaces.

    [1 2 3]

Pattern matching can be used in lists to match the heat and tail of a list.

    [h' t*]

Prime's list are more flexible than lists in other funtional languages because
they are implemented as binary search trees, rather then simple linked lists.
This makes it possible to also do body/foot pattern matching.

    [b* f']

As well as more varied patterns.

    [a' b' m* y' z']

### Maps

Maps are associative lists. They map a key to a value. Keys are unique and
typically order is insignificant, although Prime perserves order which can 
be useful in some cases.

    [a:1 b:2 c:3]

Pattern matching on maps works much like it does for lists.

    [k':v']

This matches any key-value pair.

    [x:v']

This matches value of entry with key `x`. There will be only one.

    [k':x]

And this matches all keys that have value `x`. This will be a list since there
can be more than one. Querying values with given keys is much more
efficient than the converse.

It is most helpful to know that lists and maps share the same interface in Prime.
You can treat lists like maps, and the keys will just be the positional index.
This makes it much easier to work with list and maps since one doesn't have to 
learn a seprate set of expressions for working with each of them.

### Trees

<i>NOTE: The syntax for trees is still a work in progress. One question that still
needs to be considered is the order of branches --how can it be controlled?
Does it need to be?</i>

In addition to lists, Prime can work with trees, including directed graphs,
in similar fashion.

    [ root' < left' right' ]
    [ left' > root' < right' ]
    [ left' right' > root' ]

All three examples are equivalent, each pattern matching a binary tree node.
Nodes can have any number of branches.

    [ root' < a' ]
    [ root' < a' b' c' d' ]

The branches can though of as a list and matched in the same fashion.

    [ root' < h' t* ]

It is interesting to note that tree with nodes containing only single branches
are equivalent to linked lists.


## Variables

Variables create relationships between between logically composed expressions.

In Prime variables are typically designated by *named variable slots* using the apostrophe
suffix notation.

    x' is tall : x' is greater than 6 ft in height.

Traditional Prolog notation uses an underscore prefix. This notation is supported but is not
recommended (it may be deprecated in the future).

    _x is tall : _x is greater than 6 ft in height.

A trailing underscores can be added as well, which is more aesthetically pleasing to some.

    _x_ is tall : _x_ is greater than 6 ft in height.

But don't mix and match styles in the same file. The main thing is to pick the style you like
most and stick with it.

Besides named variables, Prime supports ordered variable slots by number.

    _1_ likes _2_ : _1_ is a friend of _2_.

The difference between named and numbered variables is in the result of a query. If only numbers are used, a *list* is the result. If any names are used, then a *map* is the result.

If a slot is irrelevant to the meaning of the expression, then a throw-away
slot can be used.

   x' likable : _ likes x'.

In queries, if the unnamed slots are used in conjunction with named or numbered slots then the results matching the unnamed slots will not be included. However, if unnamed slots are the only type of slot used then it will return ordered results (a list) for each.


## Logic

Expressions can be combined via logical relationships.

Expressions separated by colons are related via *logical-if*. These are
called rules and define a casual relation that Prime can use to draw
conclusions when queried. The colon is typically read as "if" or "because".

    x' is tall: height of x' is greater than 6 ft.

Expressions separated by commas are related via *logical-and*.

    x' > 0, x' < 4.

So in this example, for the whole clause to be true, each of the two expressions
much be true. This will be true, of course, for any number between 0 and 4.

Expressions separated by semicolons are related via *logical-or*.

    x' is fast; x' is tiny.

Notice that these expressions are not mutually exclusive. Something could
be both fast and tiny and the fact would be equally true.

To achieve exclusion, *logical-xor*, short for *exclusive or*, is expressed with a bar.

    x' is odd | x' is even.

These are the only rules for the logical composition of expressions. Which means that 
other than `.`, `?`, `:`, `,`, `;` and `|` are reserved and cannot be used for free 
expression if followed by whitespace or a newline.

## Sub-expressions

**TODO: Not sure sub-expressions are needed, or even a good idea.**

Expressions can be embedded in other expressions. For short expressions this
often makes for more concise, and thus easier to read code.

    red car.
    blue car.
    (red car) is fast.
    (blue car) is slow.

Sub-expressions can also be used to make sub-queries.

    (_ likes Socrates) likes Philosophy.

Which is to say, whomever likes Socrates also likes Philosophy.

<i>NOTE: How is this implemented? As a rule or as a set of facts? Should the 
programmer have some way to specify which? Maybe a `!` terminator?</i>


## Procedures

*TODO: Maybe the `::` notation is distinct enough from `:`?*

Prime expressions are naturally concurrent ... But to work within the constraints of the real world, there must be a way to reign in this concurrency and have Prime act in an orderly sequential manner. This is necessary to work with I/O --in functional languages what are generally referred to as *side effects*.

Writing a procedure is almost precisely the same as writing a rule. But instead of a `:` we use a `::`. For example, to output three numbers in order to standard output we could write:

    main ::
      write to stdout "1",
      write to stdout "2",
      write to stdout "3".

If we did not make this a procedure using `::`, and instead made it a rule with `:`, then there would be no guarantee these numbers would printed in the give order.

(Those familiar with functional language might recognize this as monadic behavior. But as of this writing, whether this is actually implemented as a monad or not remains to be determined.)



