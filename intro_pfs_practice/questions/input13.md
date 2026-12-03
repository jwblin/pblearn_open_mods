---
id: intro_pfs_practice.input13
type: code
title: Converting a typed crane load from pounds to kilograms
teaches: input
requires: variables, type_conversion
---

A crane operator types a load reading, in pounds, at the keyboard.
Using `input()`, read that line and assign it to `pounds_text`.
Convert `pounds_text` to the appropriate numeric type, assigning
the result to `pounds`. One pound is `0.453592` kilograms; compute
the load in kilograms, $$\text{kg} = \text{pounds} \times
0.453592$$, assigning it to `kg`, then print `kg`.

```starter
pounds_text = input()
```

```stdin
1000
```

```expected
453.592
```

```tests
assert pounds == 1000.0
assert kg == 453.592
```

```solution
pounds_text = input()
pounds = float(pounds_text)
kg = pounds * 0.453592
print(kg)
```
