---
id: intro_pfs_practice.plotting_matplotlib22
type: code
title: Plotting wave height against wind speed as a scatter plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An oceanographer records `5` buoy readings: `wind_speed = [5.0, 10.0,
15.0, 20.0, 25.0]` and `wave_height = [0.3, 0.8, 1.5, 2.4, 3.5]`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign
`wind_speed` the list `[5.0, 10.0, 15.0, 20.0, 25.0]` and `wave_height`
the list `[0.3, 0.8, 1.5, 2.4, 3.5]`. Create a plot showing
`wave_height` (on the *y*-axis) against `wind_speed` (on the *x*-axis)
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
expected = [[5.0, 0.3], [10.0, 0.8], [15.0, 1.5], [20.0, 2.4], [25.0, 3.5]]
assert offsets == expected
```

```solution
import matplotlib.pyplot as plt

wind_speed = [5.0, 10.0, 15.0, 20.0, 25.0]
wave_height = [0.3, 0.8, 1.5, 2.4, 3.5]
plt.scatter(wind_speed, wave_height)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
