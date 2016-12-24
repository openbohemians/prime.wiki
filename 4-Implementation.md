# Implementation

Under the hood Prime works just like Prolog. It use a solution search algorithm call backtracking ...

## Knowledge Tree

Prime uses a *knoweldge tree* to record all facts. Using a tree structure
makes fact searching very fast. In addition each branch can be searched
concurrently, taking advantage of any number of available processors.

## Concurrency

Prime's unification algorithm is inherently concurrent, and massively concurrent at that. Prime can take advantage of as many processors as a system has available. When the algorithm reaches a choice point it splits the search up into separate light-weight concurrent routines. It creates as many concurrent routines as the system architecture and optional runtime settings allow. As these routines return their results, new routines are made available for other choice points.

TODO: Explain backtracking a bit here to make this clearer.

## Lists & Maps

In Prolog (and just about every functional language), lists are implemented as *linked lists*. A linked list consist of nodes with a value and a pointer (the link), which we can represent as:

    a -> b -> c -> d -> e

Linked lists are great if we only need to process nodes in sequence from beginning to end, and add or remove nodes along the way. But to do anything beyond this, such as locate a node by it's position, or search a list from back to front, then we are either out of luck or we are going to be wasting a lot of compute cycles.

To overcome these limitations, Prime implements lists as special binary trees. This allows them to be manipulated in more arbitrary ways very efficiently. Each node in the tree has a *value* and a *count* along with two links. The left link is always considered prior-to, and the right link anterior-to, the current node. Hence we can represent a list `[a,b,c,d,e]` as: 

           d,5
          /   \
        b,3    e,1
       /   \
     a,1   c,1

While linked lists are generally sufficient for most problems, since many solutions are found by sequential searching, there are data structures that would be difficult to model without this additional flexibility.

Prime also supports *maps*, in addition to lists. Where lists can be thought of as *linear arrays*, maps can be thought of as *associative arrays*. Prime implements maps in the same way as it implements lists, so order is retained and can be utilized. ... for quick access to nodes by name. Take for example a map `[x:a, y:b, z:c]`.

<b>TODO</b>

        b,3     <--- y
       /   \
     a,1   c,1  <--- z


## OPEN QUESTIONS

* Have there been any advance in the area of backtracking? Are there alternative search mechanisms to backtracking?

* Is there some fundamental way we can apply probability to the system? For example It would be awesome to be able to very easily apply Bayesian logic.
