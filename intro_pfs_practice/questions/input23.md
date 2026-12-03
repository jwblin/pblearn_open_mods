---
id: intro_pfs_practice.input23
type: code
title: Converting a typed glacier melt rate from inches to centimeters
teaches: input
requires: variables, type_conversion
---

A glaciologist types a melt rate, in inches per year, at the
keyboard. Using `input()`, read that line and assign it to
`inches_text`. Convert `inches_text` to the appropriate numeric
type, assigning the result to `inches`. One inch is `2.54`
centimeters; compute the rate in centimeters per year,
$$\text{cm} = \text{inches} \times 2.54$$, assigning it to `cm`,
then print `cm`.

```starter
inches_text = input()
```

```stdin
5
```

```expected
12.7
```

```tests
assert inches == 5.0
assert cm == 12.7
```

```solution
inches_text = input()
inches = float(inches_text)
cm = inches * 2.54
print(cm)
```
