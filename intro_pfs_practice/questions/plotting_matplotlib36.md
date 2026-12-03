---
id: intro_pfs_practice.plotting_matplotlib36
type: mc
title: Identifying what a bare plt.plot(y_values) call plots
teaches: plotting_matplotlib
requires: numpy_1d_arrays
choices:
  - It raises an error -- two arguments are required
  - The index of each value in y_values (0, 1, 2, ...)
  - A copy of y_values itself
  - The same value, 0, for every point
answer: b
---
If you call `plt.plot(y_values)` with only one argument, what does
matplotlib use for the *x* coordinate of each point?

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
