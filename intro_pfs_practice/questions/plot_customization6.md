---
id: intro_pfs_practice.plot_customization6
type: code
title: Giving a rocket-altitude plot a title
teaches: plot_customization
requires: plotting_matplotlib
---
A test rocket's altitude during ascent was `[0.0, 2.1, 5.8, 10.2, 16.0]`
km at seconds `0`, `5`, `10`, `15`, `20`. Import `matplotlib.pyplot`
under its conventional alias `plt`. Assign `seconds` the list `[0, 5,
10, 15, 20]` and `altitude_km` the list `[0.0, 2.1, 5.8, 10.2, 16.0]`.
Create a line plot of `altitude_km` (on the *y*-axis) against `seconds`
(on the *x*-axis), then give the plot the title `"Ascent Profile"`.
There is no need to display the plot (no `plt.show()` needed) -- just
create it.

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
assert ax.get_title() == "Ascent Profile"
```

```solution
import matplotlib.pyplot as plt

seconds = [0, 5, 10, 15, 20]
altitude_km = [0.0, 2.1, 5.8, 10.2, 16.0]
plt.plot(seconds, altitude_km)
plt.title("Ascent Profile")
```

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
