---
id: intro_pfs_practice.unit_testing_basic30
type: code
title: Writing an assert with a custom failure message (remaining budget)
teaches: unit_testing_basic
requires: functions_intermed
---
A project-planning tool wants to confirm a budget function behaves correctly before trusting it elsewhere. Define a function named `remaining_budget` that takes 2 parameters, `total_budget`, `spent`, and returns `total_budget - spent`. Using `assert`, check that `remaining_budget(5000, 1200)` equals `3800`, a case you can verify by hand, and give the assertion the message `"remaining budget calculation is wrong"` (shown only if the check fails). If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```solution
def remaining_budget(total_budget, spent):
    return total_budget - spent


assert remaining_budget(5000, 1200) == 3800, "remaining budget calculation is wrong"
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
