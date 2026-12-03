---
id: intro_pfs_practice.input5
type: code
title: Converting a typed well depth from feet to meters
teaches: input
requires: variables, type_conversion
---

A hydrologist types a well's depth, in feet, at the keyboard. Using
`input()`, read that line and assign it to `feet_text`. Convert
`feet_text` to the appropriate numeric type, assigning the result
to `feet`. One foot is `0.3048` meters; compute the depth in
meters, $$\text{meters} = \text{feet} \times 0.3048$$, assigning it
to `meters`, then print `meters`.

```starter
feet_text = input()
```

```stdin
200
```

```expected
60.96
```

```tests
assert feet == 200.0
assert meters == 60.96
```

```solution
feet_text = input()
feet = float(feet_text)
meters = feet * 0.3048
print(meters)
```
