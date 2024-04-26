## Overview

This project uses [Markdown](https://en.wikipedia.org/wiki/Markdown) and [LaTeX](https://en.wikipedia.org/wiki/LaTeX)
extensively, such as for the katas and the Q# standard library documentation.

There are various 'flavors' of these syntaxes, as well as different libraries used in different environments in which
content is rendered. For example, VS Code's rendering libraries are different to those used on <https://quantum.microsoft.com/>.
In order to ensure consistency a common subset and some content guidelines should be adhered to, which is the goal of this document.

## Libraries

The markdown package [marked](https://marked.js.org/) and the LaTeX package [MathJax](https://www.mathjax.org/) are two
of the most popular libraries. However, VS Code uses the [markdown-it](https://github.com/markdown-it/markdown-it)
package for Markdown, and the [KaTeX](https://katex.org/) package for LaTeX (via its `markdown-it` plugin 
[@vscode/markdown-it-katex](https://github.com/microsoft/vscode-markdown-it-katex). These are known for being fast,
lightweight, and adhering closely to the documented standards.

## Flavors

The syntax supported by the `CommonMark` markdown spec can be seen at <https://spec.commonmark.org/0.31.2/>
The `GitHub flavored Markdown` spec (which extends CommonMark) can be seen at <https://github.github.com/gfm/>
The list of LaTeX functions that KaTeX supports can be seen at <https://katex.org/docs/supported>.

As `CommonMark` is a subset set of GitHub Flavored Markdown, and `KaTeX` supports a smaller set of functions
that `MathJax`, sticking to those subsets will ensure maximum compatibility.

## Validation

To verify content will render correctly in those libraries, the below online tools can be used:

 - Render Markdown via `markdown-it` at <https://markdown-it.github.io/>
 - Render LaTeX via `katex` at <https://katex.org/#demo>

Alternatively, author and build your content, then view it locally in the Q# Playground. (See the [README](https://github.com/microsoft/qsharp/tree/main/playground#building-the-playground-locally) for more details).

## Guidance

### Wrap words in text macro

Without using the `\text` macro, spacing can be odd. For example, `SWAP = [ \dots ]` renders as:

<img width="190" alt="image" src="https://github.com/microsoft/qsharp/assets/993909/24fd34e0-fb66-4697-ac81-ca3211da3141">

Whereas `\text{SWAP} = [ \dots ]` renders as:

<img width="190" alt="image" src="https://github.com/microsoft/qsharp/assets/993909/d3ce4f88-1745-4a4c-9aa9-c48c5290782b">

### Avoid trailing breaks

Trailing breaks in matrices can add an empty row in some libraries, for example `\frac{1}{2}\begin{bmatrix} 1\\\ 1\\\ 1\\\ \end{bmatrix}` renders as:

<img width="190" alt="image" src="https://github.com/microsoft/qsharp/assets/993909/350e13bf-20f7-41f5-8dca-c3c5382b72e8">

Whereas `\frac{1}{2} \begin{bmatrix} 1 \\ 1 \\ 1 \end{bmatrix}` renders as:

<img width="190" alt="image" src="https://github.com/microsoft/qsharp/assets/993909/fc8dcd12-998d-468b-82b9-2088fc93523b">

### Use only double slashes to start a new line

See prior example, where `\\\` adds padding to the start of the next row, versus just using `\\`

### Avoid using the mid macro in braket notation

Using `\mid` often causes unwanted spacing. For example, see the difference in the below equation when it
is used compared to just using the `|` character.

`\ket{\psi} = \mid \phi \rangle \implies \braket{\phi | \pi} = \braket{\pi \mid \phi } `

<img width="321" alt="image" src="https://github.com/microsoft/qsharp/assets/993909/f23721ca-bb84-4e11-8e9f-c0a4aeba2df0">

### Use the braket macros

See the prior example. The `\ket`, `\bra`, and `\braket` macros are well supported and should be preferred over
"hand authoring" via `\rangle` etc.

### Transpose, Adjoint, and Conjugate symbols

Use a superscript sans-serif `T` for transpose, superscript dagger for adjoint, and superscript asterisk for conjugate. For example with using a bold font for a matrix:

`\mathbf{M}^\mathsf{T} \otimes \mathbf{M}^\dagger \otimes \mathbf{M}^*`

<img width="321" alt="image" src="https://github.com/microsoft/qsharp/assets/993909/a63b8385-7243-4d1a-8d5b-834b40765702">
