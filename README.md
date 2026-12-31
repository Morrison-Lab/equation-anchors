# equation-anchors

A [Quarto](https://quarto.org/) extension that adds visual URL anchor links to
display equations in HTML output.

## Installation

```bash
quarto add d-morrison/equation-anchors
```

This installs the extension into `_extensions/d-morrison/equation-anchors/`
in your Quarto project.

## Usage

Add the extension as a filter in your document or project configuration:

```yaml
filters:
  - d-morrison/equation-anchors
```

On an HTML page, the extension adds a left-side anchor link to every
display equation so readers can copy a direct URL to that equation.
Labeled equations (those with an `{#eq-*}` identifier) use their existing id.
An unlabeled equation gets the id `eqn-` plus the first 8 hex digits of the
SHA-1 of its TeX (whitespace runs collapsed), assigned at render time, such as
`eqn-1d3c0441`.
The id depends only on the equation itself, so adding, moving or removing
other equations never changes it; editing the equation does.
A repeat of the same TeX on one page gets `-2`, `-3`, ... in page order.
Give an equation a `{#eq-*}` label when a link to it must survive edits to it.

Version 1.0.0 numbered unlabeled equations `eq-anchor-1`, `eq-anchor-2`, ...
in page order, which renumbered every later link when an equation was added.
On an HTML page, a link saved in that form still opens the Nth unlabeled equation.

Opening a link to an equation inside a collapsed callout expands the callout
and scrolls the equation into view.
A link to anything else in a collapsed callout expands it and scrolls to the target.
A link to an equation in open text puts the equation in the middle of the window.
A link to any other target scrolls as it would without this extension.

On revealjs slides, equations keep their ids but get no link icon,
since the icon makes slides taller
and reveal.js replaces the address of the equation with that of the slide.
A link to an equation's id still opens the slide that holds the equation.

## Example

See [`example.qmd`](example.qmd) for a minimal demonstration.
