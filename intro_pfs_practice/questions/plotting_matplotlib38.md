---
id: intro_pfs_practice.plotting_matplotlib38
type: mc
title: Predicting whether repeated x-values are allowed in a line plot
teaches: plotting_matplotlib
requires: numpy_1d_arrays
choices:
  - No -- a ValueError is raised for a duplicate x value
  - Only if y_values is also sorted
  - Only when using plt.scatter instead
  - Yes -- matplotlib just connects the points in the given order, repeats included
answer: d
---
Can `x_values` passed to `plt.plot(x_values, y_values)` contain the same
value more than once?

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
