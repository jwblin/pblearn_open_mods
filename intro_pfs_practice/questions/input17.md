---
id: intro_pfs_practice.input17
type: code
title: Converting a typed vineyard yield from tons to kilograms
teaches: input
requires: variables, type_conversion
---

A vineyard manager types a yield reading, in tons, at the
keyboard. Using `input()`, read that line and assign it to
`tons_text`. Convert `tons_text` to the appropriate numeric type,
assigning the result to `tons`. One ton is `907.185` kilograms;
compute the yield in kilograms, $$\text{kg} = \text{tons} \times
907.185$$, assigning it to `kg`, then print `kg`.

```starter
tons_text = input()
```

```stdin
3
```

```expected
2721.555
```

```tests
assert tons == 3.0
assert kg == 2721.555
```

```solution
tons_text = input()
tons = float(tons_text)
kg = tons * 907.185
print(kg)
```
