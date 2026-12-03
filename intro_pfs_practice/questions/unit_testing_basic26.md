---
id: intro_pfs_practice.unit_testing_basic26
type: code
title: Writing an assert with a custom failure message (discounted price)
teaches: unit_testing_basic
requires: functions_intermed
---
A retail-themed tool wants to confirm a price-discount function behaves correctly before trusting it elsewhere, applying that percent discount. Define a function named `discounted_price` that takes 2 parameters, `price`, `discount_percent`, and returns `price * (1 - discount_percent / 100)`. Using `assert`, check that `discounted_price(100, 20)` equals `80.0`, a case you can verify by hand, and give the assertion the message `"discount calculation is wrong"` (shown only if the check fails). If the assertion passes, print `Test passed.`

```starter
# your code here
```

```expected
Test passed.
```

```solution
def discounted_price(price, discount_percent):
    return price * (1 - discount_percent / 100)


assert discounted_price(100, 20) == 80.0, "discount calculation is wrong"
print("Test passed.")
```

```learn_more
For more information on unit testing, see Section 23.3 in Lin
et al. (2022), *An Introduction to Python Programming for
Scientists and Engineers.*
```
