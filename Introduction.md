# 1. Introduction

Perhaps the most paramount, but too little considered problem of computer programming is the esoteric character of programming language syntax[1]. Programming language are complex, very difficult to comprehend -- even seasoned programmers returning their own code months after originally can find it difficult to understand ...

Prime is a very simple language.

If you have any understanding of Prolog, you are going get Prime almost immediately. If you don't understand Prolog, don't worry, it's not that hard --and just bare with us when we contrast Prime to Prolog.

Prime programs are written as a set of facts, rules, queries and actions. Each of these is a simple list of words -- technically called *atoms*.

For instance lets use a classic example to write a simple fact to which we all would agree.

    Socrates is a man.

Would you be surprised to learn that is a perfectly acceptable Prime program? Okay, maybe not so useful yet, but lets add a bit more.

    x' is mortal : x' is a man.

Now this is a more interesting statement, because it doesn't just specify a static thing but relates two other facts together. It says that, if someone is a man, then they are also mortal. Guess what? We already told our program that Socrates is a man. So given our *rule*, it would not be unreasonable to expect it to infer the mortality of Socrates. Let's ask:

    _ is mortal?
    => Socrates

Awesome. Good job computer! Notice we simply asked a question by changing the period to a question mark. Sound like any other language you know?

If you know Prolog, you know the above code is the same as the classic Prolog example:

    mortal(X) :- man(X).
    man(socrates).
    ?- mortal(P).
    => P = socrates
    => yes

The syntax differences between Prime and Prolog a fairly obvious. Prime's syntax is less structured. It doesn't require all the parenthesis and commas between parameters. Technically speaking, Prolog is a *predicate* language. Prime on the other hand has no such special words, all atoms are equally significant.

Now let's take it up notch.

```text
  Tom likes Mary.
  Tom likes trains.
  Peter likes fast-cars.

  p1' likes p2' :
      p1' has hobby h',
      p2' has hobby h'.

  John has hobby trainspotting.
  Tim has hobby sailing.
  Helen has hobby trainspotting.
  Simon has hobby sailing.
```

Notice what we have done here. Instead of using the underscore `_`, we have used named *variable slots*, these are similar to variables of other programming language. To designate a variable slot we simply append the name with an a prime mark, i.e. an apostrophe since our keyboards don't have a *real* prime mark. Using named variables we can make rules with much more complex relationships. The `_` is generally reserved for slots that don't matter --they can be anything and what they are has no baring to what we are saying.

**TODO: Should we use `*` instead of `_` for ignored slots?**

Now let's ask some questions.

    John like trains?
    => true.

Yep, because it matches with the second fact in the database.

    Helen likes John?
    => true.

Using the `likes` rule we can see that Helen`s hobby is trainspotting and John's hobby is trainspotting, hence Helen likes John.

    Tim likes Helen?
    => false.

There are no simple facts to match this and when we try to use the rule we can not find a hobby which Tim shares with Helen, so it fails.

    John likes Helen? 
    => true.

Similar to proving that Helen likes John, we use the rule for likes and find that they both have the same hobby. This time, however `person1'` is bound to John and `person2'` is bound to Helen. This was the other way round when we proved that Helen likes John. 

Now let's ask a really open-ended question. Who likes who?

    _ likes _?
    => Tom likes Mary.
       Tom likes trains,
       Peter likes fast-cars,
       John likes Helen,
       Helen likes John,
       Tim likes Simon,
       Simon likes Tim.

Awesome.


## Strings

Instead of words, called *atoms* in technical lingo, we can also use strings in our rules.

    customer 1 is "John James".

Not only does this allow us to use spaces with our atoms, it also allows us to utilize character encodings, the default being UTF-8.


## Lists
## Maps

Now here is something that Prime has that Prolog does not, *maps*. Maps are like lists but instead of being filled with simple values they are filled with key-value pairs, like so:

    [a:1, b:2, c:3].

We can treat maps in much the same way as we treat lists. The only difference is that we can make special queries of them based on their keys.

    TODO


## Trees/Graphs

Prime can work with trees and graphs just as easily as it can work with lists...

    TODO


## Tables and Matrices

TODO: Are lists of lists enough to represent tables and matrices?


## Sub-facts

Sub-facts are facts within facts. Sub-facts allow us built more complex facts. For example:

    a red candle.
    a silver axe.
    (a red candle) is located in the kitchen.
    (a silver axe) is located in the garage.

We can also use sub-queries to write more concise rules.

    player' score is score' :
        score' = (player' hit _ bad guys) * (player' level is _).

## Math

Prime has built-in math logic. You might be a little surprised by how math is applied, because it works via logical statement, like everything else in the language, and not via immediate procedure.

    player' score is score' :
        player' hit hits' bad guys,
        player' level is level',
        score' = level' * hits'.


# I/O

Because Prime in inherently parallel, all interaction with the "outside world" must be tamed such that results occur in predictable order. 

    TODO



