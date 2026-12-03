---
id: intro_pfs_practice.lists_code26
type: code
title: Slicing the first rows from a grid of pollutant concentrations
teaches: lists
requires: variables
---
Assign `concentrations` the list of lists `[[43.3, 3.7], [33.0, 32.7], [4.0, 36.7], [40.2, 6.4]]`. Print the first `2` rows using slicing.

```starter
# your code here
```

```expected
[[43.3, 3.7], [33.0, 32.7]]
```

```tests
assert concentrations == [[43.3, 3.7], [33.0, 32.7], [4.0, 36.7], [40.2, 6.4]]
```

```solution
concentrations = [[43.3, 3.7], [33.0, 32.7], [4.0, 36.7], [40.2, 6.4]]
print(concentrations[:2])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
