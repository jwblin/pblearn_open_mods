---
id: intro_pfs_practice.plot_customization5
type: code
title: Giving an outbreak case-count plot a title
teaches: plot_customization
requires: plotting_matplotlib
---
New case counts over an outbreak were `[5, 22, 48, 60, 35]` at days `0`,
`7`, `14`, `21`, `28`. Import `matplotlib.pyplot` under its conventional
alias `plt`. Assign `days` the list `[0, 7, 14, 21, 28]` and `new_cases`
the list `[5, 22, 48, 60, 35]`. Create a line plot of `new_cases` (on
the *y*-axis) against `days` (on the *x*-axis), then give the plot the
title `"Outbreak Progression"`. There is no need to display the plot (no
`plt.show()` needed) -- just create it.

```starter
# your code here
```

```tests
import matplotlib.pyplot as plt

ax = plt.gca()
assert len(ax.lines) == 1
line = ax.lines[0]
assert list(line.get_xdata()) == [0, 7, 14, 21, 28]
assert list(line.get_ydata()) == [5, 22, 48, 60, 35]
assert ax.get_title() == "Outbreak Progression"
```

```solution
import matplotlib.pyplot as plt

days = [0, 7, 14, 21, 28]
new_cases = [5, 22, 48, 60, 35]
plt.plot(days, new_cases)
plt.title("Outbreak Progression")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
