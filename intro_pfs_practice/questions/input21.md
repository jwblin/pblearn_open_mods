---
id: intro_pfs_practice.input21
type: code
title: Converting a typed antenna gain from a linear ratio reading
teaches: input
requires: variables, type_conversion
---

An engineer types an antenna's linear gain ratio at the keyboard.
Using `input()`, read that line and assign it to `ratio_text`.
Convert `ratio_text` to the appropriate numeric type, assigning
the result to `ratio`. Scale the ratio by a loss factor of `0.9`,
$$\text{adjusted} = \text{ratio} \times 0.9$$, assigning it to
`adjusted`, then print `adjusted`.

```starter
ratio_text = input()
```

```stdin
50
```

```expected
45.0
```

```tests
assert ratio == 50.0
assert adjusted == 45.0
```

```solution
ratio_text = input()
ratio = float(ratio_text)
adjusted = ratio * 0.9
print(adjusted)
```
