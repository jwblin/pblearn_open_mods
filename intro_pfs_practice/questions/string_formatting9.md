---
id: intro_pfs_practice.string_formatting9
type: code
title: Reporting a wind speed to two decimal places with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

An anemometer reads a wind speed of `14.68231` meters per second.
Assign `speed` that value. Using an f-string, print the message
`Wind speed: 14.68 m/s`, inserting `speed` rounded to `2` decimal
places.

```starter
# your code here
```

```expected
Wind speed: 14.68 m/s
```

```tests
assert speed == 14.68231
```

```solution
speed = 14.68231
print(f"Wind speed: {speed:.2f} m/s")
```
