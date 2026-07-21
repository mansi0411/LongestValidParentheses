# Longest Valid Parentheses

## Problem

Given a string containing only '(' and ')', return the length of the longest valid parentheses substring.

### Example 1

Input

```
(()
```

Output

```
2
```

### Example 2

Input

```
)()())
```

Output

```
4
```

### Example 3

Input

```
""
```

Output

```
0
```

## Approach

We use a stack to store the indices of opening parentheses.

- Push -1 initially.
- Push index of every '('.
- Pop for every ')'.
- If stack becomes empty, push current index.
- Otherwise calculate current valid length.

## Time Complexity

O(n)

## Space Complexity

O(n)