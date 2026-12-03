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

Each file in `questions/` is named for the concept it teaches. Only
some filenames also name the question type -- `<concept>N.md` for a
`code` question, `<concept>_mcN.md` for a multiple-choice question,
and `<concept>_shortN.md` for a short-answer question (e.g.
`numpy_1d_arrays7.md`, `conditionals_mc3.md`,
`modules_imports_short8.md`), making that question's type legible
from its filename alone. Not every file follows this: a concept
whose questions are all one type has no reason to add a type suffix,
and `arithmetic` (the one concept with numbered sub-groups, e.g.
`arithmetic1`/`arithmetic1-13`) doesn't use a type suffix regardless
of a given file's own type. A question's actual `type:` is always in
its own front matter, regardless of what the filename shows.

## License

Released under the license in `LICENSE`, at the top of this
repository (one level up from this module's own directory).

This module's files were mainly written by the Claude Code AI using
prompts by Johnny Lin.
