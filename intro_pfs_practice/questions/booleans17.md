---
id: intro_pfs_practice.booleans17
type: code
title: Checking a seismic reading against a quiet-ground baseline
teaches: booleans
requires: variables
---
A seismic station's amplitude reads `0.05` mm, checked against a
quiet-ground baseline of `0.05` mm. Assign `amplitude` the value
`0.05` and `baseline` the value `0.05`. Using a comparison operator,
assign `matches_baseline` the boolean result of whether `amplitude`
equals `baseline`, then print `matches_baseline`.

```starter
# your code here
```

```expected
True
```

```tests
assert amplitude == 0.05
assert baseline == 0.05
assert matches_baseline is True
```

```solution
amplitude = 0.05
baseline = 0.05
matches_baseline = amplitude == baseline
print(matches_baseline)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
