---
id: intro_pfs_practice.input34
type: code
title: Scaling a typed pipeline joint count across a route segment
teaches: input
requires: variables, type_conversion
---

An engineer types how many joints are in one pipeline section.
Using `input()`, read that line and assign it to `count_text`.
Convert `count_text` to the appropriate numeric type, assigning
the result to `count`. The route has `11` identical sections;
compute the total number of joints, $$\text{total} = \text{count}
\times 11$$, assigning it to `total`, then print `total`.

```starter
count_text = input()
```

```stdin
6
```

```expected
66
```

```tests
assert count == 6
assert total == 66
```

```solution
count_text = input()
count = int(count_text)
total = count * 11
print(total)
```
