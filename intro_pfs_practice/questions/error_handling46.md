---
id: intro_pfs_practice.error_handling46
type: code
title: Stopping a flux survey batch once too many readings are rejected
teaches: error_handling
requires: functions_intermed, for_loops_basic, for_loop_control
---
A batch of measured light-flux readings needs validating one at
a time, but inspection should stop entirely once `3` rejections
have occurred, rather than checking the rest. Assign `fluxes`
the list `[7.0, -2.0, 4.0, -3.0, 9.0, -5.0, 2.0]`. Define a
function named `validate_flux` that takes one parameter,
`flux`: if `flux` is negative, `raise` a `ValueError` with the
message `"flux cannot be negative"`; otherwise return `flux`.
Using a `for` loop over `fluxes`, use a `try`/`except` block
inside the loop body to call `validate_flux` on each entry and
append the result to a list named `valid`; if a `ValueError`
occurs, add `1` to a counter named `rejected_count`, then
`break` out of the loop entirely once `rejected_count` reaches
`3`. Print `valid`, then print `rejected_count`.

```starter
fluxes = [7.0, -2.0, 4.0, -3.0, 9.0, -5.0, 2.0]
# your code here
```

```expected
[7.0, 4.0, 9.0]
3
```

```tests
assert valid == [7.0, 4.0, 9.0]
assert rejected_count == 3
```

```solution
fluxes = [7.0, -2.0, 4.0, -3.0, 9.0, -5.0, 2.0]
valid = []
rejected_count = 0


def validate_flux(flux):
    if flux < 0:
        raise ValueError("flux cannot be negative")
    return flux


for item in fluxes:
    try:
        valid.append(validate_flux(item))
    except ValueError:
        rejected_count += 1
        if rejected_count >= 3:
            break

print(valid)
print(rejected_count)
```
