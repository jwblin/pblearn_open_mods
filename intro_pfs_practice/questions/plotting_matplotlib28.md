---
id: intro_pfs_practice.plotting_matplotlib28
type: code
title: Plotting absorption against frequency as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An acoustics engineer tests `5` materials: `frequency_hz = [250, 500,
1000, 2000, 4000]` and `absorption = [0.10, 0.25, 0.45, 0.65, 0.80]`.
Import `matplotlib.pyplot` under its conventional alias `plt`. Assign
`frequency_hz` the list `[250, 500, 1000, 2000, 4000]` and `absorption`
the list `[0.1, 0.25, 0.45, 0.65, 0.8]`. Create a plot showing
`absorption` (on the *y*-axis) against `frequency_hz` (on the *x*-axis)
as individual points, without connecting them. There is no need to
display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.collections) == 1
offsets = ax.collections[0].get_offsets().tolist()
expected = [[250.0, 0.1], [500.0, 0.25], [1000.0, 0.45], [2000.0, 0.65], [4000.0, 0.8]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

frequency_hz = [250, 500, 1000, 2000, 4000]
absorption = [0.1, 0.25, 0.45, 0.65, 0.8]
plt.scatter(frequency_hz, absorption)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
