---
id: intro_pfs_practice.plotting_matplotlib19
type: code
title: Plotting patient age against recovery time as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A physician records `5` patients' data: `age = [25, 40, 55, 65, 72]` and
`recovery_days = [3, 5, 8, 12, 15]`. Import `matplotlib.pyplot` under
its conventional alias `plt`. Assign `age` the list `[25, 40, 55, 65,
72]` and `recovery_days` the list `[3, 5, 8, 12, 15]`. Create a plot
showing `recovery_days` (on the *y*-axis) against `age` (on the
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
expected = [[25.0, 3.0], [40.0, 5.0], [55.0, 8.0], [65.0, 12.0], [72.0, 15.0]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

age = [25, 40, 55, 65, 72]
recovery_days = [3, 5, 8, 12, 15]
plt.scatter(age, recovery_days)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
