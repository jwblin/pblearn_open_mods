---
id: intro_pfs_practice.error_handling34
type: code
title: Telling apart a bad flow-rate string and a zero channel width
teaches: error_handling
requires: functions_intermed, type_conversion
---
A hydrology tool divides a flow-rate reading by a channel's
width, but the flow-rate text might not be a valid number, or
the width might be zero -- and the two problems deserve two
different messages. Assign `flow_text` the string `"80"` and
`width` the value `0`. Using a `try`/`except` block with two
separate `except` clauses, attempt to convert `flow_text` to a
`float` and divide it by `width`: if a `ValueError` occurs,
print `"invalid flow reading"`; if a `ZeroDivisionError` occurs,
print `"width cannot be zero"`.

```starter
flow_text = "80"
width = 0
# your code here
```

```expected
width cannot be zero
```

```solution
flow_text = "80"
width = 0

try:
    result = float(flow_text) / width
except ValueError:
    print("invalid flow reading")
except ZeroDivisionError:
    print("width cannot be zero")
```
