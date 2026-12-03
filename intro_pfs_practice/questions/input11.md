---
id: intro_pfs_practice.input11
type: code
title: Converting a typed core sample length from inches to centimeters
teaches: input
requires: variables, type_conversion
---

A geologist types a core sample's length, in inches, at the
keyboard. Using `input()`, read that line and assign it to
`inches_text`. Convert `inches_text` to the appropriate numeric
type, assigning the result to `inches`. One inch is `2.54`
centimeters; compute the length in centimeters,
$$\text{cm} = \text{inches} \times 2.54$$, assigning it to `cm`,
then print `cm`.

```starter
inches_text = input()
```

```stdin
12
```

```expected
30.48
```

```tests
assert inches == 12.0
assert cm == 30.48
```

```solution
inches_text = input()
inches = float(inches_text)
cm = inches * 2.54
print(cm)
```
