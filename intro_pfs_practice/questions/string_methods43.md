---
id: intro_pfs_practice.string_methods43
type: code
title: Replacing slashes with dashes in a sample path string
teaches: string_methods
requires: strings
---

A sample's storage path is logged as `"freezer/shelf3/box2"`.
Assign `path` that value, use `.replace("/", "-")` to replace
slashes with dashes, and print the result.

```starter
# your code here
```

```expected
freezer-shelf3-box2
```

```solution
path = "freezer/shelf3/box2"
print(path.replace("/", "-"))
```

```learn_more
For more information on string methods, see Section 9.2.4 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
