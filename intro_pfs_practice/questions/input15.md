---
id: intro_pfs_practice.input15
type: code
title: Converting a typed pipeline pressure from psi to kPa
teaches: input
requires: variables, type_conversion
---

A pipeline operator types a pressure reading, in psi, at the
keyboard. Using `input()`, read that line and assign it to
`psi_text`. Convert `psi_text` to the appropriate numeric type,
assigning the result to `psi`. One psi is `6.89476` kPa; compute
the pressure in kPa, $$\text{kpa} = \text{psi} \times 6.89476$$,
assigning it to `kpa`, then print `kpa`.

```starter
psi_text = input()
```

```stdin
40
```

```expected
275.7904
```

```tests
assert psi == 40.0
assert kpa == 275.7904
```

```solution
psi_text = input()
psi = float(psi_text)
kpa = psi * 6.89476
print(kpa)
```
