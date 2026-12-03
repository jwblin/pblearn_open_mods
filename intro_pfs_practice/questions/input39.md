---
id: intro_pfs_practice.input39
type: code
title: Converting a typed drone altitude from feet to meters
teaches: input
requires: variables, type_conversion
---

A drone pilot types an altitude reading, in feet, at the keyboard.
Using `input()`, read that line and assign it to `feet_text`.
Convert `feet_text` to the appropriate numeric type, assigning the
result to `feet`. One foot is `0.3048` meters; compute the
altitude in meters, $$\text{meters} = \text{feet} \times
0.3048$$, assigning it to `meters`, then print `meters`.

```starter
feet_text = input()
```

```stdin
400
```

```expected
121.92
```

```tests
assert feet == 400.0
assert meters == 121.92
```

```solution
feet_text = input()
feet = float(feet_text)
meters = feet * 0.3048
print(meters)
```
