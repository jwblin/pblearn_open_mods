---
id: intro_pfs_practice.string_formatting15
type: code
title: Combining a converted well number with a formatted flow rate
teaches: string_formatting
requires: strings, arithmetic, type_conversion
---

A well has number `7` and a flow rate reading of `2.8491` liters
per minute. Assign `flow_rate` that value. Convert the number to a
string first, assigning the result to `number_str`. Then, using
the `.format()` method, inserting `number_str` and showing
`flow_rate` rounded to `2` decimal places, print the message
`Well 7: flow rate 2.85 L/min`.

```starter
# your code here
```

```expected
Well 7: flow rate 2.85 L/min
```

```tests
assert number_str == "7"
assert flow_rate == 2.8491
```

```solution
flow_rate = 2.8491
number_str = str(7)
print("Well {}: flow rate {:.2f} L/min".format(number_str, flow_rate))
```
