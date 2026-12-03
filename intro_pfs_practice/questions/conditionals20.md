---
id: intro_pfs_practice.conditionals20
type: code
title: Reporting status against a antenna array limit
teaches: conditionals
requires: booleans
---
A antenna array's signal reads `420.1` dB. The limit is `437.8` dB. Assign `signal` the value `420.1`. If `signal` exceeds the limit, print `ALERT`; otherwise print `NORMAL`.

```starter
# your code here
```

```expected
NORMAL
```

```tests
assert signal == 420.1
```

```solution
signal = 420.1
if signal > 437.8:
    print("ALERT")
else:
    print("NORMAL")
```
