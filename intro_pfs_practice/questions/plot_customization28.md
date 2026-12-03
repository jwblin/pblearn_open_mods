---
id: intro_pfs_practice.plot_customization28
type: code
title: Plotting three antennas' signal power on one plot with a legend
teaches: plot_customization
requires: plotting_matplotlib
---
Three antennas recorded signal power over the same `4` time slots:
`antenna_a = [10, 12, 11, 13]`, `antenna_b = [8, 9, 10, 9]`, and
`antenna_c = [14, 13, 15, 14]`, all at slots `0` through `3`. Import
`matplotlib.pyplot` under its conventional alias `plt`. Assign `slots`,
`antenna_a`, `antenna_b`, and `antenna_c` those lists. Create line plots
of all three (each on the *y*-axis) against `slots` (on the *x*-axis) on
the same plot, labeling them `"Antenna A"`, `"Antenna B"`, and `"Antenna
C"` respectively, then add a legend so the three can be told apart.
There is no need to display the plot (no `plt.show()` needed) -- just
create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 3
assert list(ax.lines[0].get_ydata()) == [10, 12, 11, 13]
assert list(ax.lines[1].get_ydata()) == [8, 9, 10, 9]
assert list(ax.lines[2].get_ydata()) == [14, 13, 15, 14]
for line in ax.lines:
    assert list(line.get_xdata()) == [0, 1, 2, 3]
legend = ax.get_legend()
assert legend is not None
labels = [text.get_text() for text in legend.get_texts()]
assert labels == ["Antenna A", "Antenna B", "Antenna C"]
```

```solution
import matplotlib.pyplot as plt

slots = [0, 1, 2, 3]
antenna_a = [10, 12, 11, 13]
antenna_b = [8, 9, 10, 9]
antenna_c = [14, 13, 15, 14]
plt.plot(slots, antenna_a, label="Antenna A")
plt.plot(slots, antenna_b, label="Antenna B")
plt.plot(slots, antenna_c, label="Antenna C")
plt.legend()
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
