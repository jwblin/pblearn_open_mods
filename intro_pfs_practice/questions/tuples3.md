---
id: intro_pfs_practice.tuples3
type: code
title: Creating a coordinate tuple for a seismic station's location
teaches: tuples
requires: lists
---
A seismic station's location is recorded as an `(easting, northing)` coordinate pair: `10.6` m east, `12.2` m north. Assign `location` the tuple `(10.6, 12.2)`. Print `location`.

```starter
# your code here
```

```expected
(10.6, 12.2)
```

```tests
assert location == (10.6, 12.2)
```

```solution
location = (10.6, 12.2)
print(location)
```

```learn_more
For more information on tuples, see Section 4.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
