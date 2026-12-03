---
id: intro_pfs_practice.plot_customization8
type: code
title: Plotting two turbines' power output on one plot with a legend
teaches: plot_customization
requires: plotting_matplotlib
---
Two wind turbines recorded power output over the same `4` hours:
`turbine_a = [800, 950, 1100, 900]` and `turbine_b = [750, 900, 1000,
870]`, both at hours `0` through `3`. Import `matplotlib.pyplot` under
its conventional alias `plt`. Assign `hours`, `turbine_a`, and
`turbine_b` those lists. Create line plots of both `turbine_a` and
`turbine_b` (each on the *y*-axis) against `hours` (on the *x*-axis) on
the same plot, labeling the first series `"Turbine A"` and the second
`"Turbine B"`, then add a legend so the two can be told apart. There is
no need to display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 2
assert list(ax.lines[0].get_xdata()) == [0, 1, 2, 3]
assert list(ax.lines[0].get_ydata()) == [800, 950, 1100, 900]
assert list(ax.lines[1].get_xdata()) == [0, 1, 2, 3]
assert list(ax.lines[1].get_ydata()) == [750, 900, 1000, 870]
legend = ax.get_legend()
assert legend is not None
labels = [text.get_text() for text in legend.get_texts()]
assert labels == ["Turbine A", "Turbine B"]
```

```solution
import matplotlib.pyplot as plt

hours = [0, 1, 2, 3]
turbine_a = [800, 950, 1100, 900]
turbine_b = [750, 900, 1000, 870]
plt.plot(hours, turbine_a, label="Turbine A")
plt.plot(hours, turbine_b, label="Turbine B")
plt.legend()
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
