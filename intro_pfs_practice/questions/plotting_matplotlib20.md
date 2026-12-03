---
id: intro_pfs_practice.plotting_matplotlib20
type: code
title: Plotting dose against response as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A pharmacologist tests `5` doses: `dose_mg = [10, 20, 30, 40, 50]` and
`response = [0.1, 0.3, 0.6, 0.8, 0.9]`. Import `matplotlib.pyplot` under
its conventional alias `plt`. Assign `dose_mg` the list `[10, 20, 30,
40, 50]` and `response` the list `[0.1, 0.3, 0.6, 0.8, 0.9]`. Create a
plot showing `response` (on the *y*-axis) against `dose_mg` (on the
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
expected = [[10.0, 0.1], [20.0, 0.3], [30.0, 0.6], [40.0, 0.8], [50.0, 0.9]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

dose_mg = [10, 20, 30, 40, 50]
response = [0.1, 0.3, 0.6, 0.8, 0.9]
plt.scatter(dose_mg, response)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
