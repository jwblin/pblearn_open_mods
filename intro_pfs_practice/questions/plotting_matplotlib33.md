---
id: intro_pfs_practice.plotting_matplotlib33
type: mc
title: Predicting what happens when the two lists differ in length
teaches: plotting_matplotlib
requires: numpy_1d_arrays
choices:
  - The extra x value is silently dropped
  - The last y value is repeated to match
  - A ValueError is raised
  - A line is plotted using only the shared first 4 pairs
answer: c
---
If `x_values` has `5` entries and `y_values` has only `4`, what happens
when you call `plt.plot(x_values, y_values)`?

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
