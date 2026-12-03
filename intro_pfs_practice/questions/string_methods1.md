---
id: intro_pfs_practice.string_methods1
type: code
title: Removing leading and trailing whitespace from a logged reading
teaches: string_methods
requires: strings
---

A data logger writes each reading padded with extra spaces. Assign
`raw` the string `"  18.3  "`, then use `.strip()` to remove the
leading and trailing whitespace, and print the result.

```starter
# your code here
```

```expected
18.3
```

```solution
raw = "  18.3  "
print(raw.strip())
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
