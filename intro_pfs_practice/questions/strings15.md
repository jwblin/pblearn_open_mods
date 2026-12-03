---
id: intro_pfs_practice.strings15
type: code
title: Extracting a vineyard block prefix from a plot code
teaches: strings
requires: quoting, variables
---

Assign the variable `plot_code` the value `"B2-South-07"`. Print
the first two characters of `plot_code` using slicing.

```starter
# your code here
```

```expected
B2
```

```tests
assert plot_code == "B2-South-07"
```

```solution
plot_code = "B2-South-07"
print(plot_code[:2])
```

```learn_more
For more information on quoting and strings, see Section 4.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
