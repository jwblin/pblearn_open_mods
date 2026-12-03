---
id: intro_pfs_practice.debugging22
type: mc
title: Finding the real failure through several levels of calls in a unit conversion
teaches: debugging
requires: functions_intermed
choices:
  - line 2, return value / 0
  - line 10, print(main())
  - line 8, return process(10)
  - line 5, return convert(reading)
answer: a
---
Running the program below (line numbers added for reference) produces the traceback shown underneath it.

```
1   def convert(value):
2       return value / 0
3
4   def process(reading):
5       return convert(reading)
6
7   def main():
8       return process(10)
9
10  print(main())
```

```
Traceback (most recent call last):
  File "program.py", line 10, in <module>
    print(main())
  File "program.py", line 8, in main
    return process(10)
  File "program.py", line 5, in process
    return convert(reading)
  File "program.py", line 2, in convert
    return value / 0
ZeroDivisionError: division by zero
```

Even though the traceback lists four different lines across four different calls, which one actually performed the operation that failed?
