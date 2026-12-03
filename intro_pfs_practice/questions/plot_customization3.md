---
id: intro_pfs_practice.plot_customization3
type: code
title: Labeling a drug-concentration plot's axes with units
teaches: plot_customization
requires: plotting_matplotlib
---
A drug's plasma concentration was `[0.0, 8.5, 6.2, 4.5, 3.3]` mg/L at
hours `0` through `4`. Import `matplotlib.pyplot` under its conventional
alias `plt`. Assign `hours` the list `[0, 1, 2, 3, 4]` and
`concentration_mgl` the list `[0.0, 8.5, 6.2, 4.5, 3.3]`. Create a line
plot of `concentration_mgl` (on the *y*-axis) against `hours` (on the
*x*-axis), then label the *x*-axis `"Time (hours)"` and the *y*-axis
`"Concentration (mg/L)"`. There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 1, 2, 3, 4]
assert list(line.get_ydata()) == [0.0, 8.5, 6.2, 4.5, 3.3]
assert ax.get_xlabel() == "Time (hours)"
assert ax.get_ylabel() == "Concentration (mg/L)"
```

```solution
import matplotlib.pyplot as plt

hours = [0, 1, 2, 3, 4]
concentration_mgl = [0.0, 8.5, 6.2, 4.5, 3.3]
plt.plot(hours, concentration_mgl)
plt.xlabel("Time (hours)")
plt.ylabel("Concentration (mg/L)")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
