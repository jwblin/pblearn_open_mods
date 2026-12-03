---
id: intro_pfs_practice.plot_customization39
type: mc
title: Predicting the legend order from plotting order
teaches: plot_customization
requires: plotting_matplotlib
choices:
  - C, B, A -- the most recently plotted line first
  - A, B, C -- the order the lines were plotted in
  - Alphabetical order, regardless of plotting order
  - A random order, since legend order isn't guaranteed
answer: b
---
Three lines are plotted in this order: `plt.plot(x, a, label="A")`, then
`plt.plot(x, b, label="B")`, then `plt.plot(x, c, label="C")`, followed
by `plt.legend()`. In what order do the labels appear in the legend by
default?

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
