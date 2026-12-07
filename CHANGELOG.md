# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Before 1.0.0 the
names of environments and macros may still change between minor versions;
every such change is listed below.

## [Unreleased]

### Changed

- `statement` (solutions): a problem box that fits on one page is no longer
  split across pages; it moves to the next page together with the problem
  heading. Only a box taller than 0.85 of the text height breaks, with
  「（續）」 on the continuation parts. The body is now read as an argument, so
  `\verb` cannot be used inside it.

## [0.1.0] - 2026-11-15

First public release.

### Added

- `styles/codex_notes.tex` for lecture notes: chapter header, numbered
  sections with an English subtitle, definition / theorem / derivation /
  example blocks sharing one numbering sequence, key-result, chapter-question,
  note and extension boxes.
- `styles/codex_solutions.tex` for worked solutions: problem headings in the
  table of contents, the original English problem statement in a grey serif
  box, result and note boxes.
- Two examples (`examples/`), each producing a 3-page PDF with
  TeX Live 2026, and the font setup through `\codexfontpath`.
- English and Traditional Chinese READMEs with a full reference of both
  templates, `CITATION.cff` and this changelog.

[Unreleased]: https://github.com/Celivem/latex-lecture-templates/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/Celivem/latex-lecture-templates/releases/tag/v0.1.0
