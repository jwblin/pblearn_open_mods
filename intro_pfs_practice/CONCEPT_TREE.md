# intro_pfs_practice concept tree

A curriculum map of the Python concepts a scientist or engineer needs,
scoped to an introductory course in the spirit of *An Introduction to
Python Programming for Scientists and Engineers* (ISBN-13 978-1108701129).
This is planning material, not something pblearn itself reads: it lays
out the concepts `intro_pfs_practice` questions `teaches:`, and the
`requires:` dependencies between them.

Unlike `intro_pfs_mastery`, this module is designed for practice --
its question files will be publicly released.

Each concept below is listed as a slug suitable for a question's
`teaches:`/`requires:` field, with a short description and its
prerequisites. A concept with no `requires:` is a root — the first
things a student can learn with nothing else assumed. Every concept
below now has real questions written for it (see `questions/`), no
"exists yet or not" tag needed any more — each a slug matching the
concept's own name except `output`'s (`questions/print*.md`) — a
historical mismatch, unlike `quoting`'s own files, which were later
renamed from `quotes*.md` to `quoting*.md` specifically to fix the
same kind of mismatch (see `wiki/content/question-authoring-style.md`'s
"File vs. id naming" section in the `pblearn` repository for why
`print*`/`output` was left alone while `quoting` was not).

An indented outline follows the flat list, showing the same tree visually.
A concept with more than one prerequisite is shown once, under its first
(most fundamental) prerequisite, and cross-referenced elsewhere with
`(see above)`, the same convention pblearn's own `pblearn plan` uses for a
prerequisite that is shared by more than one goal.

This tree is generally correct but not authoritative for every single
question: it describes the intended backbone of dependencies between
concepts, not a guarantee of each question's exact `requires:` list.
A particular question may declare an extra, more specific dependency
of its own (e.g. one that happens to need `string_formatting` to
print its result) that isn't reflected here.

## 1. Program basics

- `output` — printing a value to the console.
- `comments` — `#` comments; no effect on the program, but needed to read
  any further example. requires: `output`
- `quoting` — building a string with single, double and triple quotes,
  including one containing the other. requires: `output`

## 2. Variables and data

- `variables` — assignment, names, re-assignment. requires:
  `output`
- `numeric_types` — `int` vs `float`: recognizing which is which, from
  a literal's own syntax or via `type()`. No arithmetic operators
  here — that's `arithmetic`, right below, which already requires
  this concept, so a question testing `numeric_types` should test
  recognizing a type, not computing with one. requires:
  `variables`
- `arithmetic` — operators, precedence, scientific notation (`1e-3`),
  the quantities-and-units framing a science problem usually starts
  from. requires: `numeric_types`
- `type_conversion` — `int()`, `float()`, `str()`, and when each silently
  loses information (e.g. truncation, not rounding).
  requires: `numeric_types`, `strings` *(see above)*
- `strings` — concatenation, length, indexing and slicing a string.
  requires: `quoting`, `variables`, `arithmetic`
  *(see above)*
- `string_formatting` — f-strings / `.format()` for mixing numbers into a
  message, including controlling decimal places for a measurement;
  also building a message out of a string produced by type
  conversion (`str()`). requires: `strings`, `arithmetic`,
  `type_conversion` *(see above)*
- `string_methods` — `.strip()`, `.split()`, `.lower()`, etc.; splitting a
  line of instrument data on whitespace or a delimiter. requires: `strings`
- `input` — reading from the keyboard, and converting it with
  `type_conversion` before doing arithmetic on it. requires:
  `variables`, `type_conversion`

## 3. Boolean logic and control flow

- `booleans` — `True`/`False`, comparison operators. No `and`/`or`/`not`
  here — that's `booleans_operators`, right below, which already
  requires this concept. requires: `variables` *(see above)*
- `booleans_operators` — combining boolean values with `and`, `or` and
  `not` (e.g. a value is in range only if it is above a lower limit
  *and* below an upper one). requires: `booleans`
- `conditionals` — `if`/`elif`/`else`; branching on a measured value (e.g.
  a threshold or tolerance check). requires: `booleans`
- `conditionals_bool_ops` — combining `and`/`or`/`not` directly inside
  an `if`/`elif`/`else` condition (e.g. one branch covering both a
  lower and upper bound, or inverting a flag to pick a path), rather
  than the single-comparison-per-branch style `conditionals` itself
  stays limited to. requires: `booleans_operators`,
  `conditionals`
- `while_loops_basic` — repeat until a condition changes, with one
  straightforward update per pass; an iterative calculation that
  runs until it converges. requires: `conditionals`,
  `incrementing`
- `while_loops_intermed` — a `while` loop whose body carries out
  several related steps per pass (e.g. updating more than one
  running quantity, or branching on an intermediate result) rather
  than the single simple update `while_loops_basic` stays limited
  to. requires: `while_loops_basic`
- `for_loops_basic` — `range()`, iterating a sequence; repeating a
  calculation over a fixed set of trials or data points, with one
  straightforward update per pass. requires: `conditionals`,
  `lists`
- `for_loops_intermed` — a `for` loop whose body carries out several
  related steps per pass, the same complexity jump
  `while_loops_intermed` makes over `while_loops_basic`.
  requires: `for_loops_basic`
- `while_loop_control` — `break`/`continue` inside a `while` loop:
  stopping early once a result is good enough, or skipping a bad
  data point without finishing the rest of the loop.
  requires: `while_loops_basic`
- `for_loop_control` — `break`/`continue` inside a `for` loop, the
  same idea applied to the fixed-iteration case. requires:
  `for_loops_basic`
- `for_nested_loops` — a loop inside a loop where every loop
  involved is a `for` loop; scanning a 2-D grid of measurements row
  by row, column by column. This is the specific shape nested loops
  typically take later on, for accessing elements of a 2-D array.
  requires: `for_loops_basic`
- `general_nested_loops` — a loop inside a loop in the fully general
  case, where the inner and outer loops aren't both necessarily
  `for` loops (e.g. a `while` loop inside a `for` loop, a `for` loop
  inside a `while` loop, or a `while` loop inside a `while` loop).
  requires: `for_loops_basic`, `while_loops_basic`

## 4. Data structures

- `lists` — creating, indexing, slicing, mutating, including a list
  of lists (indexing/slicing/mutating one, not just a flat list of
  plain values). requires: `variables`
- `list_operations` — `.append()`, `.sort()`, list comprehensions;
  building up a series of results one trial at a time, including
  inside a loop (appending once per pass rather than one call at a
  time written out by hand). requires: `lists`,
  `for_loops_basic`
- `tuples` — immutable sequences; returning a fixed-size result such as
  `(x, y)` coordinates. requires: `lists` *(see above)*
- `dictionaries` — key/value lookup; naming a set of measurements by
  sample id or sensor name. requires: `lists` *(see
  above)*, `for_loops_basic`

## 5. Functions

- `functions_basic` — `def`, parameters, `return`; a first, minimal
  function, not yet assuming any branching logic inside it. requires:
  `variables`
- `positional_arguments` — passing arguments by position, and why their
  order matters. requires: `functions_basic` *(see above)*
- `keyword_arguments` — passing arguments by name, and default parameter
  values, e.g. a constant that is usually but not always overridden.
  requires: `positional_arguments` *(see above)*
- `modules_imports` — `import`, using the standard library (`math`) and,
  later, third-party packages. requires: `variables`
- `functions_intermed` — `def`, parameters, `return`; packaging a
  formula (e.g. converting units, or F = m·a) as a reusable
  function, now also covering a parameter or return value that is a
  list or numpy array rather than a single scalar (e.g. a function
  that takes an array of readings and returns just the ones above a
  threshold). requires: `functions_basic` *(see above)*,
  `conditionals`, `numpy_1d_vectorized_indexing` *(see above)*
- `multiple_returns` — returning more than one value, e.g. both a result
  and an error estimate. requires: `functions_intermed`
  *(see above)*
- `scope` — local vs. global variables; why a function can't quietly see
  or change a variable from the calling code. requires:
  `functions_intermed` *(see above)*

## 6. Robustness

- `error_handling` — `try`/`except`, raising a clear error; what should
  happen to a calculation given bad input (e.g. a negative mass).
  requires: `functions_intermed` *(see above)*
- `input_validation` — checking a value is physically sensible before
  using it (range checks, units, not just "is it a number").
  requires: `error_handling`, `conditionals` *(see above)*
- `debugging` — reading a traceback, isolating a failure with `print`,
  verifying a calculation against a hand-worked example.
  requires: `functions_intermed` *(see above)*

## 7. Scientific computing core (NumPy / Matplotlib)

- `numpy_1d_arrays` — creating 1-D arrays, vs. plain lists, and why they
  exist (vectorized math on a whole data set at once). requires:
  `lists`, `modules_imports`, `functions_basic`,
  `positional_arguments` *(see above)*, `keyword_arguments`
  *(see above)*
- `numpy_2d_arrays` — creating 2-D arrays, a grid or matrix of values
  (e.g. one row per trial and one column per sensor). requires:
  `numpy_1d_arrays`
- `numpy_1d_vectorized_ops` — element-wise arithmetic on a 1-D array
  without an explicit loop; the performance and clarity case for arrays
  over `for_loops_basic`. requires: `numpy_1d_arrays`, `arithmetic`
  *(see above)*
- `numpy_2d_vectorized_ops` — element-wise arithmetic on a 2-D array,
  including row-wise and column-wise operations. requires:
  `numpy_2d_arrays`, `numpy_1d_vectorized_ops`
- `numpy_1d_indexing` — single-element access and slicing of a 1-D
  array (e.g. a trailing window of recent readings from a sensor
  log). requires: `numpy_1d_arrays`, `lists`, `for_loops_basic`
  *(see above)*
- `numpy_1d_vectorized_indexing` — boolean masking of a 1-D array
  using a vectorized condition, with no explicit loop (e.g. selecting
  only the valid readings from a sensor log). requires:
  `numpy_1d_indexing`, `numpy_1d_vectorized_ops` *(see above)*
- `numpy_2d_indexing` — single-element access and slicing of a 2-D
  array (e.g. one row, one column, or a sub-grid). requires:
  `numpy_2d_arrays`, `numpy_1d_indexing`, `for_nested_loops`
  *(see above)*
- `numpy_2d_vectorized_indexing` — boolean masking of a 2-D array
  using a vectorized condition (e.g. every out-of-range cell in a
  grid of readings). requires: `numpy_2d_indexing`,
  `numpy_2d_vectorized_ops` *(see above)*
- `plotting_matplotlib` — a basic line/scatter plot of one data series.
  requires: `numpy_1d_arrays` *(see above)*
- `plot_customization` — labels, units on axes, legends, multiple series
  on one plot — i.e., making a plot presentation-ready.
  requires: `plotting_matplotlib`

## 8. Working with data files

- `file_io_text` — opening, reading and writing a plain text file; a lab
  notebook or log file. requires: `strings`, `for_loops_basic`,
  `lists`, `string_methods`
- `file_io_csv` — reading tabular instrument/experiment data (CSV) into
  arrays. requires: `file_io_text`, `numpy_1d_arrays`, `numpy_2d_arrays`
  *(see above)*
- `data_cleaning` — handling missing or out-of-range values in real data
  before analyzing it. requires: `file_io_csv`, `numpy_1d_vectorized_ops`,
  `numpy_2d_vectorized_ops`

## 9. Numerical computing foundations

- `numerical_precision` — floating-point roundoff, and why
  `0.1 + 0.2 == 0.3` is `False`; significant figures in a result;
  comparing floats safely instead of with `==`, including numpy's
  `isclose`/`allclose` functions. requires: `numeric_types`,
  `arithmetic` *(see above)*, `positional_arguments`,
  `keyword_arguments`, `modules_imports`, `for_loops_basic`,
  `numpy_1d_vectorized_indexing`, `numpy_2d_vectorized_indexing`
  *(see above)*
- `incrementing` — updating a variable by a fixed amount via plain
  reassignment (`i = i + 3`) or one of Python's own augmented
  assignment operators (`i += 3`, `i -= 3`, and similar); the
  pattern a loop body repeats each pass. requires:
  `arithmetic` *(see above)*

## 10. Code organization (optional, time permitting)

- `classes_basic` — a minimal class (e.g. a `Measurement` or `Particle`)
  bundling related data and functions; optional for a first course.
  requires: `functions_intermed`, `scope` *(see above)*
- `unit_testing_basic` — writing a small check that a function's output
  matches a known, hand-computed case — good habit before trusting a
  bigger calculation. requires: `functions_intermed`
  *(see above)*

---

## Visual outline

```
output
├─ comments
├─ quoting
│  └─ strings  (+ variables, arithmetic, see above)
│     ├─ string_formatting  (+ arithmetic, type_conversion,
│     │                        see above)
│     ├─ string_methods  (↑ also feeds file_io_text)
│     └─ file_io_text  (+ for_loops_basic, lists, string_methods, see above)
│        └─ file_io_csv  (+ numpy_1d_arrays, numpy_2d_arrays)
│           └─ data_cleaning  (+ numpy_1d_vectorized_ops,
│                                numpy_2d_vectorized_ops)
└─ variables
   ├─ numeric_types
   │  ├─ arithmetic  (↑ also feeds strings, string_formatting,
   │  │                 numerical_precision, incrementing)
   │  │  ├─ numerical_precision  (+ numeric_types, positional_arguments,
   │  │  │                          keyword_arguments, modules_imports,
   │  │  │                          for_loops_basic,
   │  │  │                          numpy_1d_vectorized_indexing,
   │  │  │                          numpy_2d_vectorized_indexing, see above)
   │  │  └─ incrementing
   │  └─ type_conversion  (+ strings, see above; ↑ also feeds
   │                         string_formatting)
   │     └─ input
   ├─ booleans
   │  ├─ booleans_operators
   │  └─ conditionals
   │     ├─ conditionals_bool_ops  (+ booleans_operators, see above)
   │     ├─ while_loops_basic  (+ incrementing, see above)
   │     │  ├─ while_loop_control
   │     │  └─ while_loops_intermed
   │     ├─ for_loops_basic  (+ lists, see above; ↑ also feeds
   │     │                      numpy_1d_indexing, numerical_precision)
   │     │  ├─ for_loop_control
   │     │  ├─ for_loops_intermed
   │     │  ├─ for_nested_loops  (↑ also feeds numpy_2d_indexing)
   │     │  └─ general_nested_loops  (+ while_loops_basic, see above)
   │     └─ functions_intermed  (+ functions_basic,
   │                               numpy_1d_vectorized_indexing,
   │                               see above)
   │        ├─ multiple_returns
   │        ├─ scope
   │        │  └─ classes_basic  (+ functions_intermed)
   │        ├─ error_handling
   │        │  └─ input_validation  (+ conditionals, see above)
   │        ├─ debugging
   │        └─ unit_testing_basic
   ├─ lists  (↑ also feeds for_loops_basic, file_io_text)
   │  ├─ list_operations  (+ for_loops_basic, see above)
   │  ├─ numpy_1d_indexing  (+ numpy_1d_arrays, for_loops_basic,
   │  │                        see above)
   │  │  ├─ numpy_1d_vectorized_indexing  (+ numpy_1d_vectorized_ops, see above; ↑ also
   │  │  │                                   feeds numerical_precision,
   │  │  │                                   functions_intermed)
   │  │  │  └─ functions_intermed  (see above)
   │  │  └─ numpy_2d_indexing  (+ numpy_2d_arrays, for_nested_loops,
   │  │                           see above)
   │  │     └─ numpy_2d_vectorized_indexing  (+ numpy_2d_vectorized_ops,
   │  │                                         see above; ↑ also feeds
   │  │                                         numerical_precision)
   │  ├─ tuples
   │  └─ dictionaries  (+ for_loops_basic, see above)
   ├─ functions_basic  (↑ also feeds numpy_1d_arrays)
   │  └─ positional_arguments  (↑ also feeds numpy_1d_arrays,
   │                              numerical_precision)
   │     └─ keyword_arguments  (↑ also feeds numpy_1d_arrays,
   │                              numerical_precision)
   └─ modules_imports  (↑ also feeds numerical_precision)
      └─ numpy_1d_arrays  (+ lists, functions_basic, positional_arguments,
                             keyword_arguments, see above; ↑ also
                             feeds numpy_1d_indexing)
         ├─ numpy_2d_arrays  (↑ also feeds numpy_2d_indexing,
         │                      numpy_2d_vectorized_ops,
         │                      file_io_csv)
         ├─ numpy_1d_vectorized_ops  (+ arithmetic, see above; ↑ also
         │                              feeds numpy_1d_vectorized_indexing)
         │  ├─ data_cleaning  (see above)
         │  └─ numpy_2d_vectorized_ops  (see above; ↑ also
         │                                 feeds numpy_2d_vectorized_indexing,
         │                                 data_cleaning)
         └─ plotting_matplotlib
            └─ plot_customization
```

## Notes on scope and ordering

- This is deliberately a *first-course* map: it stops at the point where a
  student can read instrument data, clean it, compute something physical
  from it, and plot and sanity-check the result — not a general
  computer-science curriculum.
- `numerical_precision` is placed deliberately early-ish: a scientist or
  engineer should meet floating-point roundoff *before* it silently
  corrupts a numerical method, not after.
- Several leaves (`classes_basic`, `unit_testing_basic`) are marked
  optional; cut them first if the course is short.
- Matches pblearn's pool-selection idea where it naturally fits: e.g. once
  there are several small `output`-style warm-ups, a goal could require
  `"2 of output"` rather than naming one specifically (see
  `intro_pfs_practice.print1` through `intro_pfs_practice.print10`).
- `numpy_1d_arrays`/`numpy_2d_arrays`, `numpy_1d_vectorized_ops`/
  `numpy_2d_vectorized_ops`, `numpy_1d_indexing`/`numpy_2d_indexing`
  and `numpy_1d_vectorized_indexing`/`numpy_2d_vectorized_indexing`
  are each split by dimensionality rather than taught as one combined
  concept, so a question can single out just the 1-D case (plain
  measurement series) without dragging in 2-D (grid/matrix) skills a
  student may not need yet.
