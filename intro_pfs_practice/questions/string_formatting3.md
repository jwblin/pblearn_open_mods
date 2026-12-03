---
id: intro_pfs_practice.string_formatting3
type: code
title: Reporting a voltage to two decimal places with the format method
teaches: string_formatting
requires: strings, arithmetic
---

A multimeter reads a voltage of `4.91823` volts. Assign `voltage`
that value. Using the `.format()` method instead of an f-string,
print the message `Voltage: 4.92 V`, inserting `voltage` rounded
to `2` decimal places.

```starter
# your code here
```

```expected
Voltage: 4.92 V
```

```tests
assert voltage == 4.91823
```

```solution
voltage = 4.91823
print("Voltage: {:.2f} V".format(voltage))
```
