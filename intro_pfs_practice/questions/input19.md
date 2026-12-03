---
id: intro_pfs_practice.input19
type: code
title: Converting a typed dive depth from feet to meters
teaches: input
requires: variables, type_conversion
---

A diver types a dive depth, in feet, at the keyboard. Using
`input()`, read that line and assign it to `feet_text`. Convert
`feet_text` to the appropriate numeric type, assigning the result
to `feet`. One foot is `0.3048` meters; compute the depth in
meters, $$\text{meters} = \text{feet} \times 0.3048$$, assigning it
to `meters`, then print `meters`.

```starter
feet_text = input()
```

```stdin
66
```

```expected
20.1168
```

```tests
assert feet == 66.0
assert meters == 20.1168
```

```solution
feet_text = input()
feet = float(feet_text)
meters = feet * 0.3048
print(meters)
```
