---
id: intro_pfs_practice.plot_customization29
type: code
title: Plotting three fields' crop yields on one plot with a legend
teaches: plot_customization
requires: plotting_matplotlib
---
Three fields recorded crop yield over the same `4` seasons: `field_a =
[40, 45, 50, 55]`, `field_b = [38, 40, 42, 44]`, and `field_c = [50, 55,
58, 60]`, all at seasons `0` through `3`. Import `matplotlib.pyplot`
under its conventional alias `plt`. Assign `seasons`, `field_a`,
`field_b`, and `field_c` those lists. Create line plots of all three
(each on the *y*-axis) against `seasons` (on the *x*-axis) on the same
plot, labeling them `"Field A"`, `"Field B"`, and `"Field C"`
respectively, then add a legend so the three can be told apart. There is
no need to display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 3
assert list(ax.lines[0].get_ydata()) == [40, 45, 50, 55]
assert list(ax.lines[1].get_ydata()) == [38, 40, 42, 44]
assert list(ax.lines[2].get_ydata()) == [50, 55, 58, 60]
for line in ax.lines:
    assert list(line.get_xdata()) == [0, 1, 2, 3]
legend = ax.get_legend()
assert legend is not None
labels = [text.get_text() for text in legend.get_texts()]
assert labels == ["Field A", "Field B", "Field C"]
```

```solution
import matplotlib.pyplot as plt

seasons = [0, 1, 2, 3]
field_a = [40, 45, 50, 55]
field_b = [38, 40, 42, 44]
field_c = [50, 55, 58, 60]
plt.plot(seasons, field_a, label="Field A")
plt.plot(seasons, field_b, label="Field B")
plt.plot(seasons, field_c, label="Field C")
plt.legend()
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
