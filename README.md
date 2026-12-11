# Supplementary material: A Trace-Based Specification Framework for Programming Exercises

This repository holds the supplementary material of the paper *A Trace-Based Specification Framework for Programming Exercises*: a static website that runs entirely in the browser. It needs no application server, loads nothing from other sites and sends nothing anywhere.

The site is published at <https://yf-fyf.github.io/2027-pro162-trace-spec/>.

## Pages

- `index.html`: the entry page, with links to the two pages below and to the examples of the paper.
- `execution.html` (Execution viewer): runs a program of the paper's surface language with an OCaml implementation of the semantics (compiled to JavaScript) and replays its execution step by step, next to its trace τ = obs(w). Choose an example and press **Run**, then step with **Next** / **Back** or the arrow keys. Every example of the paper can be opened directly with `?ex=`:

  | Key | Example |
  | --- | --- |
  | `fig1-b` | Three circles in a row: (b) model answer |
  | `fig1-c` | Three circles in a row: (c) three drawing calls written out |
  | `fig1-d` | Three circles in a row: (d) the three calls inside `for i in range(1)` |
  | `kuku-model` | Multiplication table: model answer |
  | `kuku-while` | Multiplication table: two nested while loops |
  | `kuku-strings` | Multiplication table: nine string literals |
  | `kuku-condexpr` | Multiplication table: padding with a conditional expression |
  | `tree-model` | A function that draws a tree: model answer |
  | `tree-same-place` | A function that draws a tree: three trees at the same place |
  | `tree-leaf-outside` | A function that draws a tree: leaf drawn outside `draw_tree` |

  Example: <https://yf-fyf.github.io/2027-pro162-trace-spec/execution.html?ex=fig1-b>
- `checks.html` (Specification checks): for each example of the paper, the specification, the model answer, the submissions and the result of checking each item. The results were computed offline with the reference checker; the page displays them and does not check programs itself. Each program has a link that opens it in the execution viewer.

The pages also work when opened directly from a local copy (`file://`).

## License

The code of this site is released under the MIT License; see `LICENSE`. The bundled third-party software keeps its own licenses: CodeMirror 6 and its dependencies (MIT), and the OCaml libraries compiled into the evaluator (js_of_ocaml, the OCaml standard library, MenhirLib, sedlex, gen, Yojson). See `THIRD-PARTY-NOTICES.txt` and the full license texts in `licenses/`. The SHA-256 hashes of the published files are listed in `MANIFEST.json`.

## Submitted manuscript

The paper was submitted on 2026-12-11. SHA-256 of the submitted PDF:

    91366ed02c649bdf6a794cfa65b742209fff92a66885e4ae017da6782c27fcba
