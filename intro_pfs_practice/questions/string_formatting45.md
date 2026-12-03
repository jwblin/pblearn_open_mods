---
id: intro_pfs_practice.string_formatting45
type: code
title: Combining a converted rack number with a formatted humidity reading
teaches: string_formatting
requires: strings, arithmetic, type_conversion
---

A rack has number `4` and a humidity reading of `55.3817` percent.
Assign `humidity` that value. Convert the number to a string
first, assigning the result to `number_str`. Then, using the
`.format()` method, inserting `number_str` and showing `humidity`
rounded to `2` decimal places, print the message
`Rack 4: humidity 55.38%`.

```starter
# your code here
```

```expected
Rack 4: humidity 55.38%
```

```tests
assert number_str == "4"
assert humidity == 55.3817
```

```solution
humidity = 55.3817
number_str = str(4)
print("Rack {}: humidity {:.2f}%".format(number_str, humidity))
```
