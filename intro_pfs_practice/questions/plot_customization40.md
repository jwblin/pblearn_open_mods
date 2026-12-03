---
id: intro_pfs_practice.plot_customization40
type: mc
title: Identifying what happens with no label on a plotted line
teaches: plot_customization
requires: plotting_matplotlib
choices:
  - It appears labeled with its variable name, `y`
  - It appears labeled as "Line 1"
  - It doesn't appear in the legend at all
  - plt.legend() raises an error
answer: c
---
If `plt.plot(x, y)` is called with no `label=...` argument, and
`plt.legend()` is called afterward, what happens to that line in the
legend?

```learn_more
For more information on basic plotting using matplotlib's pyplot
module, see Chapter 5 in Lin et al. (2022), *An Introduction to
Python Programming for Scientists and Engineers.*
```
