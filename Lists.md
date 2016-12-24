## Lists

Prime terms do not have to be *scalar*. They can also be *vectors* which we simply call lists.

A list in Prime is represented much as they are in Prolog, e.g. `[a, b, c]`. And Prime, like Prolog, can do head-tail pattern matching, but to do this it uses a slightly different notation. For example, in Prolog one might write:

    in(H, [H|T]).

In Prime we would write:

    h' is in [h' t*].

Clearly this fact states that if something is the head of the list, then it *is in* the list. We can admire that the Prolog code is so concise, but it also proves more difficult to understand, especially as rules become more complex. The Prime code, while not quite as concise, reads almost like English. There is almost no barrier at all to comprehending it's meaning.

Ok, our simple fact is pretty trivial. But now watch this:

    x' is in [_ t*] :
        x' is in t'.

Now we are saying that something is in a list if we can prove that, although it isn't the head of the list, it is nonetheless the head of rest of the list. This is called a recursive rule, by the way, because it refers to itself. In Prolog, if your were curious, that would be written:

    in(X,[_,T]) :-
        in(X,T).

Given this rule we can query to see that it actually works.

    c is in [a b c]?
    => true.

Sure enough.

