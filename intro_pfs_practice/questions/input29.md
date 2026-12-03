---
id: intro_pfs_practice.input29
type: code
title: Converting a typed rover traverse distance from feet to meters
teaches: input
requires: variables, type_conversion
---

A mission planner types a rover's traverse distance, in feet, at
the keyboard. Using `input()`, read that line and assign it to
`feet_text`. Convert `feet_text` to the appropriate numeric type,
assigning the result to `feet`. One foot is `0.3048` meters;
compute the distance in meters, $$\text{meters} = \text{feet}
\times 0.3048$$, assigning it to `meters`, then print `meters`.

```starter
feet_text = input()
```

```stdin
500
```

```expected
152.4
```

```tests
assert feet == 500.0
assert meters == 152.4
```

```solution
feet_text = input()
feet = float(feet_text)
meters = feet * 0.3048
print(meters)
```
