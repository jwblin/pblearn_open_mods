---
id: intro_pfs_practice.input27
type: code
title: Converting a typed bridge span from feet to meters
teaches: input
requires: variables, type_conversion
---

An engineer types a bridge span, in feet, at the keyboard. Using
`input()`, read that line and assign it to `feet_text`. Convert
`feet_text` to the appropriate numeric type, assigning the result
to `feet`. One foot is `0.3048` meters; compute the span in
meters, $$\text{meters} = \text{feet} \times 0.3048$$, assigning
it to `meters`, then print `meters`.

```starter
feet_text = input()
```

```stdin
150
```

```expected
45.72
```

```tests
assert feet == 150.0
assert meters == 45.72
```

```solution
feet_text = input()
feet = float(feet_text)
meters = feet * 0.3048
print(meters)
```
