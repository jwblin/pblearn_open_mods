---
id: intro_pfs_practice.input37
type: code
title: Converting a typed quarry block mass from tons to kilograms
teaches: input
requires: variables, type_conversion
---

A quarry worker types a stone block's mass, in tons, at the
keyboard. Using `input()`, read that line and assign it to
`tons_text`. Convert `tons_text` to the appropriate numeric type,
assigning the result to `tons`. One ton is `907.185` kilograms;
compute the mass in kilograms, $$\text{kg} = \text{tons} \times
907.185$$, assigning it to `kg`, then print `kg`.

```starter
tons_text = input()
```

```stdin
2
```

```expected
1814.37
```

```tests
assert tons == 2.0
assert kg == 1814.37
```

```solution
tons_text = input()
tons = float(tons_text)
kg = tons * 907.185
print(kg)
```
