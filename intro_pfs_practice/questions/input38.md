---
id: intro_pfs_practice.input38
type: code
title: Scaling a typed ice core segment count across a drill run
teaches: input
requires: variables, type_conversion
---

A glaciologist types how many segments came from one drill run.
Using `input()`, read that line and assign it to `count_text`.
Convert `count_text` to the appropriate numeric type, assigning
the result to `count`. The expedition completed `5` identical
runs; compute the total number of segments, $$\text{total} =
\text{count} \times 5$$, assigning it to `total`, then print
`total`.

```starter
count_text = input()
```

```stdin
14
```

```expected
70
```

```tests
assert count == 14
assert total == 70
```

```solution
count_text = input()
count = int(count_text)
total = count * 5
print(total)
```
