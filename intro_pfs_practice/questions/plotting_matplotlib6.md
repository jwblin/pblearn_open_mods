---
id: intro_pfs_practice.plotting_matplotlib6
type: code
title: Plotting an alloy's hardness across tempering times as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A metallurgist measures alloy hardness (in HRC) after different
tempering times (in minutes): hardness `[62, 58, 55, 53, 52]` at times
`0`, `15`, `30`, `45`, `60`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `tempering_min` the list `[0, 15, 30,
45, 60]` and `hardness_hrc` the list `[62, 58, 55, 53, 52]`. Create a
line plot of `hardness_hrc` (on the *y*-axis) against `tempering_min`
(on the *x*-axis). There is no need to display the plot (no `plt.show()`
needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 15, 30, 45, 60]
assert list(line.get_ydata()) == [62, 58, 55, 53, 52]
```

```solution
import matplotlib.pyplot as plt

tempering_min = [0, 15, 30, 45, 60]
hardness_hrc = [62, 58, 55, 53, 52]
plt.plot(tempering_min, hardness_hrc)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
