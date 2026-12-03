---
id: intro_pfs_practice.debugging47
type: code
title: Verifying a function against a hand-worked simple interest
teaches: debugging
requires: functions_intermed
---
Simple interest on a loan is $$I = P \times r \times t$$. Define a function named `simple_interest` that takes 3 parameters, `principal`, `rate`, `time`, and returns that formula's result. Before trusting it, verify it against a hand-worked example: for a `principal` of `1000`, a `rate` of `0.05`, a `time` of `2`, the result worked out by hand is `100.0`. Using an `assert` statement, confirm `simple_interest(1000, 0.05, 2)` equals `100.0` exactly; then print `"verified"`.

```starter
# your code here
```

```expected
verified
```

```solution
def simple_interest(principal, rate, time):
    return principal * rate * time


assert simple_interest(1000, 0.05, 2) == 100.0
print("verified")
```
