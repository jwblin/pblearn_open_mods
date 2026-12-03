---
id: intro_pfs_practice.plot_customization7
type: code
title: Plotting two wells' water levels on one plot with a legend
teaches: plot_customization
requires: plotting_matplotlib
---
Two monitoring wells recorded water levels over the same `4` weeks:
`well_a = [10, 9, 8, 7]` and `well_b = [12, 12, 11, 10]`, both at weeks
`0` through `3`. Import `matplotlib.pyplot` under its conventional alias
`plt`. Assign `weeks`, `well_a`, and `well_b` those lists. Create line
plots of both `well_a` and `well_b` (each on the *y*-axis) against
`weeks` (on the *x*-axis) on the same plot, labeling the first series
`"Well A"` and the second `"Well B"`, then add a legend so the two can
be told apart. There is no need to display the plot (no `plt.show()`
needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 2
assert list(ax.lines[0].get_xdata()) == [0, 1, 2, 3]
assert list(ax.lines[0].get_ydata()) == [10, 9, 8, 7]
assert list(ax.lines[1].get_xdata()) == [0, 1, 2, 3]
assert list(ax.lines[1].get_ydata()) == [12, 12, 11, 10]
legend = ax.get_legend()
assert legend is not None
labels = [text.get_text() for text in legend.get_texts()]
assert labels == ["Well A", "Well B"]
```

```solution
import matplotlib.pyplot as plt

weeks = [0, 1, 2, 3]
well_a = [10, 9, 8, 7]
well_b = [12, 12, 11, 10]
plt.plot(weeks, well_a, label="Well A")
plt.plot(weeks, well_b, label="Well B")
plt.legend()
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
