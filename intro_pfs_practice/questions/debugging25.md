---
id: intro_pfs_practice.debugging25
type: mc
title: Finding the real failure through several levels of calls in a dictionary lookup
teaches: debugging
requires: functions_intermed
choices:
  - line 10, print(main())
  - line 8, return summarize({...})
  - line 2, return table[key]
  - line 5, return lookup(table, "turbidity")
answer: c
---
Running the program below (line numbers added for reference) produces the traceback shown underneath it.

```
1   def lookup(table, key):
2       return table[key]
3
4   def summarize(table):
5       return lookup(table, "turbidity")
6
7   def main():
8       return summarize({"ph": 7.0})
9
10  print(main())
```

```
Traceback (most recent call last):
  File "program.py", line 10, in <module>
    print(main())
  File "program.py", line 8, in main
    return summarize({"ph": 7.0})
  File "program.py", line 5, in summarize
    return lookup(table, "turbidity")
  File "program.py", line 2, in lookup
    return table[key]
KeyError: 'turbidity'
```

Even though the traceback lists four different lines across four different calls, which one actually performed the operation that failed?
