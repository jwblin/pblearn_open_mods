---
id: intro_pfs_practice.numpy_2d_vectorized_indexing49
type: short
title: Naming the notation used to index into a 2-D boolean mask
teaches: numpy_2d_vectorized_indexing
requires: numpy_2d_indexing, numpy_2d_vectorized_ops
answer:
  - comma
  - mask[i, j]
  - the comma form
---
A boolean mask `mask` was built from a 2-D array comparison, e.g. `mask
= grid > 5`. What notation do you use to read a single row or column of
`mask` -- the comma form, or chaining two single brackets?

```learn_more
For more information on boolean arrays and indexing and
operations using array syntax in two-dimensional NumPy arrays,
see Sections 7.2.4 and 13.2.2-13.2.3 in Lin et al. (2022), *An
Introduction to Python Programming for Scientists and
Engineers.*
```
