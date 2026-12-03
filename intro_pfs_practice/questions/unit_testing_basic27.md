---
id: intro_pfs_practice.unit_testing_basic27
type: code
title: Writing an assert with a custom failure message (final velocity)
teaches: unit_testing_basic
requires: functions_intermed
---
A physics tool wants to confirm a final-velocity function behaves correctly before trusting it elsewhere. Define a function named `final_velocity` that takes 3 parameters, `initial_velocity`, `acceleration`, `time`, and returns `initial_velocity + acceleration * time`. Using `assert`, check that `final_velocity(0, 10, 2)` equals `20.0`, a case you can verify by hand, and give the assertion the message `"final velocity calculation is wrong"` (shown only if the check fails). If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```solution
def final_velocity(initial_velocity, acceleration, time):
    return initial_velocity + acceleration * time


assert final_velocity(0, 10, 2) == 20.0, "final velocity calculation is wrong"
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
