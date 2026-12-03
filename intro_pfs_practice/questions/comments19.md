---
id: intro_pfs_practice.comments19
type: code
title: Disabling a false seismic trigger
teaches: comments
requires: output
---

Change the starter code by disabling the false trigger line with a
comment symbol, keeping the confirmed reading.

```starter
print("Event 1 (false trigger): mag 0.2")
print("Event 2 (confirmed): mag 3.4")
```

```expected
Event 2 (confirmed): mag 3.4
```

```solution
# print("Event 1 (false trigger): mag 0.2")
print("Event 2 (confirmed): mag 3.4")
```
