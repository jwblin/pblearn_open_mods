---
id: intro_pfs_practice.plot_customization27
type: code
title: Enlarging scatter points on a servo-error plot
teaches: plot_customization
requires: plotting_matplotlib
---
Four servo-error measurements are `[0.1, 0.3, 0.5, 0.4]` at command
numbers `0` through `3`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `commands` the list `[0, 1, 2, 3]` and
`error_deg` the list `[0.1, 0.3, 0.5, 0.4]`. Create a plot showing
`error_deg` (on the *y*-axis) against `commands` (on the *x*-axis) as
individual points, without connecting them, with each point drawn at
size `120` so they're easier to see than the default. There is no need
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
assert offsets == [[0.0, 0.1], [1.0, 0.3], [2.0, 0.5], [3.0, 0.4]]
assert list(coll.get_sizes()) == [120]
```

```solution
import matplotlib.pyplot as plt

commands = [0, 1, 2, 3]
error_deg = [0.1, 0.3, 0.5, 0.4]
plt.scatter(commands, error_deg, s=120)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
