---
id: intro_pfs_practice.input35
type: code
title: Converting a typed telescope exposure from minutes to seconds
teaches: input
requires: variables, type_conversion
---

An astronomer types an exposure time, in minutes, at the
keyboard. Using `input()`, read that line and assign it to
`minutes_text`. Convert `minutes_text` to the appropriate numeric
type, assigning the result to `minutes`. Compute the exposure time
in seconds, $$\text{seconds} = \text{minutes} \times 60$$,
assigning it to `seconds`, then print `seconds`.

```starter
minutes_text = input()
```

```stdin
5
```

```expected
300.0
```

```tests
assert minutes == 5.0
assert seconds == 300.0
```

```solution
minutes_text = input()
minutes = float(minutes_text)
seconds = minutes * 60
print(seconds)
```
