# intro_pfs_practice

A [pblearn](https://github.com/jwblin/pblearn) question module for
introductory Python programming, in the spirit of *An Introduction
to Python Programming for Scientists and Engineers* (ISBN-13
978-1108701129): natural-science and engineering-themed questions
throughout, covering everything from printing output and variables
through control flow, data structures, functions, NumPy/Matplotlib,
and working with data files. Every concept has 50 questions.

## `CONCEPT_TREE.md`

A curriculum map of the 54 concepts this module teaches and the
prerequisite relationships between them: a flat list grouped into ten
categories (program basics, variables and data, boolean logic and
control flow, data structures, functions, robustness, scientific
computing with NumPy/Matplotlib, working with data files, numerical
computing foundations, and optional code organization topics),
followed by a visual tree diagram of the same dependencies. It is
planning documentation, not something `pblearn` itself reads.

## Directory structure

```
intro_pfs_practice/
    CONCEPT_TREE.md     the curriculum map described above
    module.json          module name/version/license metadata
    README.md            this file
    questions/           one Markdown file per question
```

## File naming

Each file in `questions/` is named for the concept it teaches,
coupled with its question type: `<concept>N.md` for a `code`
question, `<concept>_mcN.md` for a multiple-choice question, and
`<concept>_shortN.md` for a short-answer question (e.g.
`numpy_1d_arrays7.md`, `conditionals_mc3.md`,
`modules_imports_short8.md`). This makes a question's type legible
from its filename alone.

## License

Released under the license in `LICENSE`, at the top of this
repository (one level up from this module's own directory).

This module's files were mainly written by the Claude Code AI using
prompts by Johnny Lin.
