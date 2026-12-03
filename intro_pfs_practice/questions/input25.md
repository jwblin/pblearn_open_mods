---
id: intro_pfs_practice.input25
type: code
title: Converting a typed aquifer drawdown from feet to meters
teaches: input
requires: variables, type_conversion
---

A hydrologist types an aquifer drawdown reading, in feet, at the
keyboard. Using `input()`, read that line and assign it to
`feet_text`. Convert `feet_text` to the appropriate numeric type,
assigning the result to `feet`. One foot is `0.3048` meters;
compute the drawdown in meters, $$\text{meters} = \text{feet}
\times 0.3048$$, assigning it to `meters`, then print `meters`.

```starter
feet_text = input()
```

```stdin
10
```

```expected
3.048
```

```tests
assert feet == 10.0
assert meters == 3.048
```

```solution
feet_text = input()
feet = float(feet_text)
meters = feet * 0.3048
print(meters)
```
