Welcome to the homepage of the Prime programming language!

1. [[Introduction]]
2. [[Basics of Syntax]]
3. [[Module System]]
4. [[I/O Module]]
5. [[Math Module]]
6. [[Web Module]]
7. [[Advanced]]
8. [[Implementation]]

# Vs Prolog

```
euler1(multiple|rest, sum) :-
  multiple-of-three;
  multiple-of-five,
  sum = multiple + euler1(rest).
```

```
sum’ = euler1 [multiple’ *rest] :
  multiple’ % 3 = 0;
  multiple’ % 5 = 0,
  sum’ = multiple’ + (euler1 rest’).
