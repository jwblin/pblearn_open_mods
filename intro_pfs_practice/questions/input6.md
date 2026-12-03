---
id: intro_pfs_practice.input6
type: code
title: Scaling a typed seedling tray count across greenhouse rows
teaches: input
requires: variables, type_conversion
---

A greenhouse worker types how many seedlings are in one tray. Using
`input()`, read that line and assign it to `count_text`. Convert
`count_text` to the appropriate numeric type, assigning the result
to `count`. A row holds `5` identical trays; compute the total
number of seedlings in one row, $$\text{total} = \text{count}
\times 5$$, assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
18
```

```expected
90
```

```tests
assert count == 18
assert total == 90
```

```solution
count_text = input()
count = int(count_text)
total = count * 5
print(total)
```
