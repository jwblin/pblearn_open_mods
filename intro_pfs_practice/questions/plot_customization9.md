---
id: intro_pfs_practice.plot_customization9
type: code
title: Plotting two patients' recovery scores on one plot with a legend
teaches: plot_customization
requires: plotting_matplotlib
---
Two patients' recovery scores were tracked over the same `4` days:
`patient_a = [40, 55, 70, 85]` and `patient_b = [35, 50, 60, 72]`, both
at days `0` through `3`. Import `matplotlib.pyplot` under its
conventional alias `plt`. Assign `days`, `patient_a`, and `patient_b`
those lists. Create line plots of both `patient_a` and `patient_b` (each
on the *y*-axis) against `days` (on the *x*-axis) on the same plot,
labeling the first series `"Patient A"` and the second `"Patient B"`,
then add a legend so the two can be told apart. There is no need to
display the plot (no `plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 2
assert list(ax.lines[0].get_xdata()) == [0, 1, 2, 3]
assert list(ax.lines[0].get_ydata()) == [40, 55, 70, 85]
assert list(ax.lines[1].get_xdata()) == [0, 1, 2, 3]
assert list(ax.lines[1].get_ydata()) == [35, 50, 60, 72]
legend = ax.get_legend()
assert legend is not None
labels = [text.get_text() for text in legend.get_texts()]
assert labels == ["Patient A", "Patient B"]
```

```solution
import matplotlib.pyplot as plt

days = [0, 1, 2, 3]
patient_a = [40, 55, 70, 85]
patient_b = [35, 50, 60, 72]
plt.plot(days, patient_a, label="Patient A")
plt.plot(days, patient_b, label="Patient B")
plt.legend()
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
