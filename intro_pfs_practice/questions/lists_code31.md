---
id: intro_pfs_practice.lists_code31
type: code
title: Reversing a list of seismic amplitudes
teaches: lists
requires: variables
---
Assign `amplitudes` the list `[39.4, 33.4, 24.8, 10.3, 11.7]`. Print the list in reverse order, without writing a loop.

```starter
# your code here
```

```expected
[11.7, 10.3, 24.8, 33.4, 39.4]
```

```tests
assert amplitudes == [39.4, 33.4, 24.8, 10.3, 11.7]
```

```solution
amplitudes = [39.4, 33.4, 24.8, 10.3, 11.7]
print(amplitudes[::-1])
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
