---
id: intro_pfs_practice.input9
type: code
title: Converting a typed sample mass from ounces to grams
teaches: input
requires: variables, type_conversion
---

A technician types a sample's mass, in ounces, at the keyboard.
Using `input()`, read that line and assign it to `ounces_text`.
Convert `ounces_text` to the appropriate numeric type, assigning
the result to `ounces`. One ounce is `28.3495` grams; compute the
mass in grams, $$\text{grams} = \text{ounces} \times 28.3495$$,
assigning it to `grams`, then print `grams`.

```starter
ounces_text = input()
```

```stdin
2
```

```expected
56.699
```

```tests
assert ounces == 2.0
assert grams == 56.699
```

```solution
ounces_text = input()
ounces = float(ounces_text)
grams = ounces * 28.3495
print(grams)
```
