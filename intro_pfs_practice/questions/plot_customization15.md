---
id: intro_pfs_practice.plot_customization15
type: code
title: Drawing a healthy oxygen-saturation line in green
teaches: plot_customization
requires: plotting_matplotlib
---
A patient's blood oxygen saturation was measured as `[96, 97, 96, 98,
97]` at minutes `0` through `4`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `minutes` the list `[0, 1, 2, 3, 4]`
and `o2_sat` the list `[96, 97, 96, 98, 97]`. Create a line plot of
`o2_sat` (on the *y*-axis) against `minutes` (on the *x*-axis), drawn in
green to indicate the readings stayed healthy. There is no need to
display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4]
assert list(line.get_ydata()) == [96, 97, 96, 98, 97]
assert line.get_color() == "green"
```

```solution
import matplotlib.pyplot as plt

minutes = [0, 1, 2, 3, 4]
o2_sat = [96, 97, 96, 98, 97]
plt.plot(minutes, o2_sat, color="green")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
