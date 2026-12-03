---
id: intro_pfs_practice.booleans25
type: code
title: Checking a drilling rig's torque against a stall limit
teaches: booleans
requires: variables
---
A drilling rig's reading is `410.0`, checked against a value of `450.0`. Assign `torque` the value `410.0` and `stall_limit` the value `450.0`. Using a comparison operator, assign `stalling` the boolean result of whether `torque` exceeds `stall_limit`, then print `stalling`.

```starter
# your code here
```

```expected
False
```

```tests
assert torque == 410.0
assert stall_limit == 450.0
assert stalling is False
```

```solution
torque = 410.0
stall_limit = 450.0
stalling = torque > stall_limit
print(stalling)
```

```learn_more
For more information on booleans, see Section 8.2.2 in Lin et al.
(2022), *An Introduction to Python Programming for Scientists and
Engineers.*
```
