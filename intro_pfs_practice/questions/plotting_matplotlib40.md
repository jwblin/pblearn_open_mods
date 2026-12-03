---
id: intro_pfs_practice.plotting_matplotlib40
type: mc
title: Identifying the type pyplot expects for plot data
teaches: plotting_matplotlib
requires: numpy_1d_arrays
choices:
  - Only a numpy array works -- a list raises a TypeError
  - A plain Python list works fine
  - Only a numpy array works -- a list is silently ignored
  - Only a tuple works, not a list or array
answer: b
---
Does `plt.plot(x_values, y_values)` require `x_values` and `y_values` to
be numpy arrays specifically, or will a plain Python list work too?

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 4 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
