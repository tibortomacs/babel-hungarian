# babel-hungarian

Hungarian language support for the babel multilingual package in LaTeX.

The current maintainers of this work are
  - primary maintainer: Tibor Tómács
  - secondary maintainer: Péter Szabó

The babel-hungarian on the CTAN website:
[https://ctan.org/pkg/babel-hungarian](https://ctan.org/pkg/babel-hungarian)

There is a user manual in Hungarian:
[https://tibortomacs.github.io/babel-hungarian/babel-hungarian-manual.pdf](https://tibortomacs.github.io/babel-hungarian/babel-hungarian-manual.pdf)

Detailed instructions and learning materials on how to use LaTeX for Hungarian language documents can be found at the following link:
[https://tibortomacs.github.io/latex-tutorial-hu](https://tibortomacs.github.io/latex-tutorial-hu)

## Usage

To typeset text in Hungarian, please in the preamble, use
```
\usepackage[T1]{fontenc}% only needed for latex/pdflatex
\PassOptionsToPackage{defaults=hu-min}{hungarian.ldf}% or \def\hungarianOptions{defaults=hu-min}
\usepackage[hungarian]{babel}
```
or
```
\usepackage[T1]{fontenc}% only needed for latex/pdflatex
\PassOptionsToPackage{defaults=hu-min}{magyar.ldf}% or \def\magyarOptions{defaults=hu-min}
\usepackage[magyar]{babel}
```
or
```
\DocumentMetadata{lang=hu}
\documentclass{...}
\PassOptionsToPackage{defaults=hu-min}{hungarian.ldf}% or \def\hungarianOptions{defaults=hu-min}
\usepackage{babel}
```

## Changelog

### v1.6h (unreleased)

- Implemented:
issue
[#23](https://github.com/tibortomacs/babel-hungarian/issues/23)

### v1.6g (2026-12-23)

- Fixed:
issue
[#24](https://github.com/tibortomacs/babel-hungarian/issues/24)

### v1.6f (2026-11-14)

- Fixed:
issues
[#19](https://github.com/tibortomacs/babel-hungarian/issues/19),
[#20](https://github.com/tibortomacs/babel-hungarian/issues/20),
[#21](https://github.com/tibortomacs/babel-hungarian/issues/21)
- Implemented:
issue
[#22](https://github.com/tibortomacs/babel-hungarian/issues/22)

### v1.6e (2026-10-07)

- Better fix of issue
[#18](https://github.com/tibortomacs/babel-hungarian/issues/18)

### v1.6d (2026-08-08)

- Fixed:
issue
[#18](https://github.com/tibortomacs/babel-hungarian/issues/18)

### v1.6c (2026-07-04)

- Removed `hynumberline=latex`
([33a52e3](https://github.com/tibortomacs/babel-hungarian/commit/33a52e3)),
`\magyar@post@em` and `\magyar@post@empty`
([22b045a](https://github.com/tibortomacs/babel-hungarian/commit/22b045a))
- Added `\@@magyar@skiplong` to `mathmuskips=unchanged`
([df290dd](https://github.com/tibortomacs/babel-hungarian/commit/df290dd))
- Simplifying the `longcaption` option
([f016500](https://github.com/tibortomacs/babel-hungarian/commit/f016500))
- Support for `caption2` regardless of the `longcaption` option
([b23db2a](https://github.com/tibortomacs/babel-hungarian/commit/b23db2a))
- Removed deprecated options:
`varioref`
([a2a45c8](https://github.com/tibortomacs/babel-hungarian/commit/a2a45c8)),
`ntheoremfix`
([ceb5ebc](https://github.com/tibortomacs/babel-hungarian/commit/ceb5ebc))
- Removed option
`toclang`
([ceb5ebc](https://github.com/tibortomacs/babel-hungarian/commit/ceb5ebc),
[#17](https://github.com/tibortomacs/babel-hungarian/issues/17))
- Fixed:
commits
[0fda1b0](https://github.com/tibortomacs/babel-hungarian/commit/0fda1b0),
[716fcf8](https://github.com/tibortomacs/babel-hungarian/commit/716fcf8),
issues
[#14](https://github.com/tibortomacs/babel-hungarian/issues/14),
[#15](https://github.com/tibortomacs/babel-hungarian/issues/15),
[#16](https://github.com/tibortomacs/babel-hungarian/issues/16)

### v1.6b (2026-06-03)

- Fixed:
issues
[#11](https://github.com/tibortomacs/babel-hungarian/issues/11),
[#12](https://github.com/tibortomacs/babel-hungarian/issues/12),
[#13](https://github.com/tibortomacs/babel-hungarian/issues/13)
- Adaptation to `varioref` v1.6i (2026/05/04)
([7f95db6](https://github.com/tibortomacs/babel-hungarian/commit/7f95db6))
- Removed suggestion to use `inputenc`
([ccef221](https://github.com/tibortomacs/babel-hungarian/commit/ccef221))
- `\NeedsTeXFormat{LaTeX2e}[2026-06-01]`
([ff21cbe](https://github.com/tibortomacs/babel-hungarian/commit/ff21cbe))

### v1.6a (2026-02-03)

- Introduced new option handling using `\DeclareKeys`, allowing spaces before and after the `=` sign
- Removed support for `\input magyar.ldf` (poor practice; compilation should fail instead)
- Removed deprecated options; their use now emits a warning:
`accents`, `amslevelfix`, `amsuppercasefix`,
`babelmarkfix`
([65458c4](https://github.com/tibortomacs/babel-hungarian/commit/65458c4),
[837305d](https://github.com/tibortomacs/babel-hungarian/commit/837305d)), 
`captionfix`, `cjhebrewfix`, `hyphenation`, `showfix`
- Fixed:
commits
[6a5d987](https://github.com/tibortomacs/babel-hungarian/commit/6a5d987),
[add944e](https://github.com/tibortomacs/babel-hungarian/commit/add944e),
[ef82fd4](https://github.com/tibortomacs/babel-hungarian/commit/ef82fd4),
issues
[#1](https://github.com/tibortomacs/babel-hungarian/issues/1),
[#2](https://github.com/tibortomacs/babel-hungarian/issues/2),
[#3](https://github.com/tibortomacs/babel-hungarian/issues/3),
[#4](https://github.com/tibortomacs/babel-hungarian/issues/4),
[#5](https://github.com/tibortomacs/babel-hungarian/issues/5),
[#6](https://github.com/tibortomacs/babel-hungarian/issues/6),
[#7](https://github.com/tibortomacs/babel-hungarian/issues/7),
[#8](https://github.com/tibortomacs/babel-hungarian/issues/8)
- Implemented:
issues
[#9](https://github.com/tibortomacs/babel-hungarian/issues/9),
[#10](https://github.com/tibortomacs/babel-hungarian/issues/10)

## License

This work may be distributed and/or modified under the conditions of the LaTeX Project Public License, either version 1.3 of this license or (at your option) any later version.
The latest version of this license is in   [https://www.latex-project.org/lppl.txt](https://www.latex-project.org/lppl.txt) and version 1.3c or later is part of all distributions of LaTeX version 2008 or later.