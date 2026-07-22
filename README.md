# Longest Valid Parentheses

## Problem

Given a string containing only the characters `(` and `)`, find the length of the longest valid (well-formed) parentheses substring.

### Example

**Input**

```
(() 
```

**Output**

```
2
```

---

## Approach

This solution uses a stack to keep track of indices while traversing the string. A sentinel value (`-1`) is initially pushed onto the stack to handle edge cases. Whenever a matching pair of parentheses is found, the current valid substring length is calculated and the maximum length is updated.

---

## Time Complexity

**O(n)**

## Space Complexity

**O(n)**

## Language

Java

## File

* `Main.java` – Java implementation of the solution.