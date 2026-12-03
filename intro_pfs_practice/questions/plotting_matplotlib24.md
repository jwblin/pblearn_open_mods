---
id: intro_pfs_practice.plotting_matplotlib24
type: code
title: Plotting crop yield against fertilizer amount as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An agronomist tests `5` plots: `fertilizer_kg = [0, 20, 40, 60, 80]` and
`yield_bu = [30, 45, 58, 65, 62]`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `fertilizer_kg` the list `[0, 20, 40,
60, 80]` and `yield_bu` the list `[30, 45, 58, 65, 62]`. Create a plot
showing `yield_bu` (on the *y*-axis) against `fertilizer_kg` (on the
*x*-axis) as individual points, without connecting them. There is no
need to display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.collections) == 1
offsets = ax.collections[0].get_offsets().tolist()
expected = [[0.0, 30.0], [20.0, 45.0], [40.0, 58.0], [60.0, 65.0], [80.0, 62.0]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

fertilizer_kg = [0, 20, 40, 60, 80]
yield_bu = [30, 45, 58, 65, 62]
plt.scatter(fertilizer_kg, yield_bu)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
