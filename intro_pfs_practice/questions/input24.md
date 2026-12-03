---
id: intro_pfs_practice.input24
type: code
title: Scaling a typed wind turbine blade count across a farm
teaches: input
requires: variables, type_conversion
---

A technician types how many turbines are in the farm. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. Each turbine has `3` blades; compute the total number
of blades, $$\text{total} = \text{count} \times 3$$, assigning it
to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
40
```

```expected
120
```

```tests
assert count == 40
assert total == 120
```

```solution
count_text = input()
count = int(count_text)
total = count * 3
print(total)
```
