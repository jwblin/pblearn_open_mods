---
id: intro_pfs_practice.string_formatting2
type: code
title: Reporting a humidity reading to two decimal places with an f-string
teaches: string_formatting
requires: strings, arithmetic
---

A sensor reads a humidity of `58.37291` percent. Assign `humidity`
that value. Using an f-string, print the message
`Humidity: 58.37%`, inserting `humidity` rounded to `2` decimal
places.

```starter
# your code here
```

```expected
Humidity: 58.37%
```

```tests
assert humidity == 58.37291
```

```solution
humidity = 58.37291
print(f"Humidity: {humidity:.2f}%")
```
