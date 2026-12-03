---
id: intro_pfs_practice.input31
type: code
title: Converting a typed snowpack depth from inches to centimeters
teaches: input
requires: variables, type_conversion
---

A snow surveyor types a snowpack depth, in inches, at the
keyboard. Using `input()`, read that line and assign it to
`inches_text`. Convert `inches_text` to the appropriate numeric
type, assigning the result to `inches`. One inch is `2.54`
centimeters; compute the depth in centimeters, $$\text{cm} =
\text{inches} \times 2.54$$, assigning it to `cm`, then print
`cm`.

```starter
inches_text = input()
```

```stdin
40
```

```expected
101.6
```

```tests
assert inches == 40.0
assert cm == 101.6
```

```solution
inches_text = input()
inches = float(inches_text)
cm = inches * 2.54
print(cm)
```
