---
id: intro_pfs_practice.tuples5
type: code
title: Creating a coordinate tuple for a telescope's pointing
teaches: tuples
requires: lists
---
A telescope's pointing is recorded as an `(az, el)` coordinate pair: `13.0` deg azimuth, `16.1` deg elevation. Assign `pointing` the tuple `(13.0, 16.1)`. Print `pointing`.

```starter
# your code here
```

```expected
(13.0, 16.1)
```

```tests
assert pointing == (13.0, 16.1)
```

```solution
pointing = (13.0, 16.1)
print(pointing)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
