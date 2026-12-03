---
id: intro_pfs_practice.plotting_matplotlib11
type: code
title: Plotting a rocket's altitude during ascent as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
An aerospace engineer logs a test rocket's altitude (in km) during
ascent: `[0.0, 2.1, 5.8, 10.2, 16.0]` at seconds `0`, `5`, `10`, `15`,
`20`. Import `matplotlib.pyplot` under its conventional alias `plt`.
Assign `seconds` the list `[0, 5, 10, 15, 20]` and `altitude_km` the
list `[0.0, 2.1, 5.8, 10.2, 16.0]`. Create a line plot of `altitude_km`
(on the *y*-axis) against `seconds` (on the *x*-axis). There is no need
to display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 5, 10, 15, 20]
assert list(line.get_ydata()) == [0.0, 2.1, 5.8, 10.2, 16.0]
```

```solution
import matplotlib.pyplot as plt

seconds = [0, 5, 10, 15, 20]
altitude_km = [0.0, 2.1, 5.8, 10.2, 16.0]
plt.plot(seconds, altitude_km)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
