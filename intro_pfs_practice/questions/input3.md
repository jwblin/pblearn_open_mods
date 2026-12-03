---
id: intro_pfs_practice.input3
type: code
title: Converting a typed distance from miles to kilometers
teaches: input
requires: variables, type_conversion
---

A surveyor types a distance, in miles, at the keyboard. Using
`input()`, read that line and assign it to `miles_text`. Convert
`miles_text` to the appropriate numeric type, assigning the result
to `miles`. One mile is `1.60934` kilometers; compute the distance
in kilometers, $$\text{km} = \text{miles} \times 1.60934$$,
assigning it to `km`, then print `km`.

```starter
miles_text = input()
```

```stdin
10
```

```expected
16.0934
```

```tests
assert miles == 10.0
assert km == 16.0934
```

```solution
miles_text = input()
miles = float(miles_text)
km = miles * 1.60934
print(km)
```
