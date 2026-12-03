---
id: intro_pfs_practice.debugging29
type: mc
title: Knowing print is required to see a computed trajectory speed
teaches: debugging
requires: functions_intermed
choices:
  - print(speed)
  - speed
  - return speed
  - display(speed)
answer: a
---
A physics script computes a projectile's speed and you want to check it right after it's computed, before looking anywhere else.

```
def launch_speed(distance, time):
    speed = distance / time
    # <-- insert something here to check speed
    adjusted = speed * 0.9
    return adjusted
```

Which of the following, inserted at that point, will actually display the value of `speed` when this file is run as a script (not typed interactively at a Python prompt)?
