---
id: intro_pfs_practice.plot_customization26
type: code
title: Enlarging scatter points on a weld-strength plot
teaches: plot_customization
requires: plotting_matplotlib
---
Four weld-strength measurements are `[210, 245, 268, 290]` at test
numbers `0` through `3`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `tests_` the list `[0, 1, 2, 3]` and
`strength` the list `[210, 245, 268, 290]`. Create a plot showing
`strength` (on the *y*-axis) against `tests_` (on the *x*-axis) as
individual points, without connecting them, with each point drawn at
size `150` so they're easier to see than the default. There is no need
to display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.collections) == 1
coll = ax.collections[0]
offsets = coll.get_offsets().tolist()
assert offsets == [[0.0, 210.0], [1.0, 245.0], [2.0, 268.0], [3.0, 290.0]]
assert list(coll.get_sizes()) == [150]
```

```solution
import matplotlib.pyplot as plt

tests_ = [0, 1, 2, 3]
strength = [210, 245, 268, 290]
plt.scatter(tests_, strength, s=150)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
