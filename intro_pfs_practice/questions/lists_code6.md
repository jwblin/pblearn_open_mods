---
id: intro_pfs_practice.lists_code6
type: code
title: Correcting a miscalibrated reading in a list of seismic amplitudes
teaches: lists
requires: variables
---
A seismic amplitude at index `2` in `[44.4, 18.7, 10.4, 4.4, 33.4]` was miscalibrated. Assign `amplitudes` that list, then replace the reading at index `2` with `49.3`. Print `amplitudes`.

```starter
# your code here
```

```expected
[44.4, 18.7, 49.3, 4.4, 33.4]
```

```tests
assert amplitudes == [44.4, 18.7, 49.3, 4.4, 33.4]
```

```solution
amplitudes = [44.4, 18.7, 10.4, 4.4, 33.4]
amplitudes[2] = 49.3
print(amplitudes)
```

```learn_more
For more information on lists, see Sections 4.2.2 and 9.2.3 in
Lin et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
