---
id: intro_pfs_practice.plotting_matplotlib15
type: code
title: Plotting a greenhouse's internal temperature overnight as a line
teaches: plotting_matplotlib
requires: numpy_1d_arrays
---
A horticulturist records a greenhouse's internal temperature (in
Celsius) overnight: `[22.0, 19.5, 17.0, 15.5, 18.0]` at hours `18`,
`21`, `0`, `3`, `6`. Import `matplotlib.pyplot` under its conventional
alias `plt`. Assign `hour` the list `[18, 21, 0, 3, 6]` and `temp_c` the
list `[22.0, 19.5, 17.0, 15.5, 18.0]`. Create a line plot of `temp_c`
(on the *y*-axis) against `hour` (on the *x*-axis). There is no need to
display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [18, 21, 0, 3, 6]
assert list(line.get_ydata()) == [22.0, 19.5, 17.0, 15.5, 18.0]
```

```solution
import matplotlib.pyplot as plt

hour = [18, 21, 0, 3, 6]
temp_c = [22.0, 19.5, 17.0, 15.5, 18.0]
plt.plot(hour, temp_c)
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
