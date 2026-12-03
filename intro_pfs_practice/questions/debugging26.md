---
id: intro_pfs_practice.debugging26
type: mc
title: Finding the real failure through several levels of calls in a text-to-number conversion
teaches: debugging
requires: functions_intermed
choices:
  - line 10, print(main())
  - line 8, return parse_row("n/a")
  - line 5, return to_number(text)
  - line 2, return float(text)
answer: d
---
Running the program below (line numbers added for reference) produces the traceback shown underneath it.

```
1   def to_number(text):
2       return float(text)
3
4   def parse_row(text):
5       return to_number(text)
6
7   def main():
8       return parse_row("n/a")
9
10  print(main())
```

```
Traceback (most recent call last):
  File "program.py", line 10, in <module>
    print(main())
  File "program.py", line 8, in main
    return parse_row("n/a")
  File "program.py", line 5, in parse_row
    return to_number(text)
  File "program.py", line 2, in to_number
    return float(text)
ValueError: could not convert string to float: 'n/a'
```

Even though the traceback lists four different lines across four different calls, which one actually performed the operation that failed?
