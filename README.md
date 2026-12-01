# tla-ts-mode

Tree-sitter major mode for [TLA+](https://lamport.azurewebsites.net/tla/tla.html) and PlusCal specifications in Emacs,
with the TLA+ tools (SANY, the PlusCal translator and TLC) one key away.

## Screenshots

![Completing module names in EXTENDS](screenshots/tla-ts-mode_1.avif)
*Completion of standard modules in `EXTENDS`.*

![The TLA+ tools menu](screenshots/tla-ts-mode_2.avif)
*The tools menu (`C-c C-c`) with TLC and PlusCal options.*

![A TLC error trace](screenshots/tla-ts-mode_3.avif)
*An invariant violation in the TLC trace viewer.*

![Pretty print mode](screenshots/tla-ts-mode_4.avif)
*Unicode pretty-print mode.*

## Features

- **Syntax highlighting** via the
  [tree-sitter-tlaplus](https://github.com/tlaplus-community/tree-sitter-tlaplus)
  grammar, including PlusCal algorithms inside comments
- **Indentation** from the syntax tree: `/\` and `\/` lists, `IF`/`THEN`/`ELSE`,
  `LET`/`IN`, `CASE`, proofs and PlusCal blocks, also while typing incomplete
  code. `TAB` cycles through the possible columns.
- **Navigation & structure**: Imenu (operators, theorems, processes,
  procedures, macros), `defun` navigation and `treesit-fold` rules
- **Completion-at-point** for the names in scope, the definitions of the
  imported and standard modules, and keywords
- **Eldoc** for built-in operators and keywords (`\cup`, `ENABLED`, `WF_` …) and
  for the definitions of the standard modules
- **Xref**: `M-.` and `M-?` for definitions and references, through `EXTENDS`,
  `INSTANCE` and `M!Op`, across the `.tla` and TLC config files of the directory
- **Unicode view**: a read-only copy of the spec with the Unicode symbols of
  TLA+ (RFC 5 of [tlaplus/rfcs](https://github.com/tlaplus/rfcs)), realigned so
  `/\` lists keep their meaning, with comments drawn in boxes
- **TLA+ tools (`tla-tools-mode`)**:
  - SANY checks the spec through Flycheck, and TLC checks TLC config files
  - Transient menu (`C-c C-c`) to parse, translate PlusCal, check a model with
    one, several or all of its config files, simulate, and create a config
  - TLC output with locations linked to the source, a results table for many
    configs, and a viewer for error traces
- **TLC config files** (`tla-cfg-mode`): a `.cfg` file next to a `.tla` file it
  belongs to (`Foo.cfg` or `FooSafety.cfg` for `Foo.tla`) opens in this mode,
  with highlighting, completion and `M-.` into the spec

## Requirements

- Emacs 31.1 or newer with tree-sitter support
- `git` and a C compiler to build the grammar
- Optional: Java and [`tla2tools.jar`](https://github.com/tlaplus/tlaplus/releases) for SANY, PlusCal and TLC.
  The jar is found through `$TLA2TOOLS_JAR`, the TLA+ Toolbox on macOS, or `~/.local/share/tla/tla2tools.jar`;
  else set `tla-tools-jar`.
- Optional: [Flycheck](https://www.flycheck.org/) for checking while editing
- Optional: [treesit-fold](https://github.com/emacs-tree-sitter/treesit-fold)
  for code folding
- Optional: the Noto fonts (Noto Sans Mono, Noto Serif, Noto Sans Math) for the
  Unicode view

## Installation

After installing the package with one of the methods below,
install the [grammar](#installing-the-tree-sitter-grammar) once.

### `use-package` with `:vc` (Emacs 30+)

```elisp
(use-package tla-ts-mode
  :vc (:url "https://github.com/ghoseb/tla-ts-mode" :rev :newest)
  :mode "\\.tla\\'"
  :hook (tla-ts-mode . tla-tools-mode))
```

### `package-vc-install`

Run:

```elisp
M-x package-vc-install RET https://github.com/ghoseb/tla-ts-mode RET
```

Then configure in your init file:

```elisp
(add-hook 'tla-ts-mode-hook #'tla-tools-mode)
```

### `straight.el`

```elisp
(use-package tla-ts-mode
  :straight (:host github :repo "ghoseb/tla-ts-mode")
  :mode "\\.tla\\'"
  :hook (tla-ts-mode . tla-tools-mode))
```

### `elpaca`

```elisp
(use-package tla-ts-mode
  :ensure (:host github :repo "ghoseb/tla-ts-mode")
  :mode "\\.tla\\'"
  :hook (tla-ts-mode . tla-tools-mode))
```

### Doom Emacs

In `packages.el`:

```elisp
(package! tla-ts-mode
  :recipe (:host github :repo "ghoseb/tla-ts-mode"))
```

In `config.el`:

```elisp
(use-package! tla-ts-mode
  :mode "\\.tla\\'"
  :hook (tla-ts-mode . tla-tools-mode))
```

### Manual

Clone the repository and add it to your `load-path`:

```elisp
(add-to-list 'load-path "/path/to/tla-ts-mode")
(require 'tla-ts-mode)
(require 'tla-tools)
(add-hook 'tla-ts-mode-hook #'tla-tools-mode)
```

## Installing the Tree-sitter Grammar

The package registers the pinned `tree-sitter-tlaplus` source in `treesit-language-source-alist`.
Opening a `.tla` file offers to build the grammar when it is missing, or build it yourself:

```text
M-x treesit-install-language-grammar RET tlaplus
```

## Code Folding

The folding rules are registered when treesit-fold is loaded.
Runs of `\*` line comments fold only with `treesit-fold-line-comment-mode`:

```elisp
(add-hook 'tla-ts-mode-hook #'treesit-fold-mode)
(add-hook 'tla-ts-mode-hook #'treesit-fold-line-comment-mode)
```

## Keybindings

In `tla-ts-mode` and `tla-cfg-mode` with `tla-tools-mode`:

| Key       | Command              | Description                   |
| --------- | -------------------- | ----------------------------- |
| `C-c C-c` | `tla-tools-menu`     | Open the transient tools menu |
| `C-j`     | `newline-and-indent` | New line, indented            |

In the TLC output buffer: `g` reruns, `k` stops TLC, `t` shows the error trace and `?` opens the menu.
In the trace viewer: `n`/`p` move between states, `]`/`[` between traces, and `RET` visits the action in the spec.
In the Unicode view: `g` regenerates it and `q` quits.

## Customization

Run `M-x customize-group RET tla-ts RET` and `M-x customize-group RET tla-tools RET` for every option.
The main ones:

- `tla-ts-mode-indent-offset` (default `2`): spaces per indentation step
- `tla-tools-jar`, `tla-tools-java`: the TLA+ tools and the Java that runs them
- `tla-tools-classpath`, `tla-tools-library-path`: extra jars (such as the
  Community Modules) and directories for imported modules
- `tla-tools-default-arguments` (default `("--workers=auto" "--translate")`):
  the arguments the menu starts with; can be set per project in
  `.dir-locals.el`
- `tla-tools-flycheck`, `tla-tools-flycheck-configs` (default `t`): check specs
  with SANY and TLC config files with TLC
- `tla-tools-flycheck-check-on` (default `(save mode-enabled)`): when to check;
  each check starts a Java VM
- `tla-tools-expect-regexp`: what the first line of a config says TLC must find,
  such as `\* Expect: NotSolved is violated`
- `tla-ts-mode-pretty-symbol-fonts`, `tla-ts-mode-pretty-keep-modes`: the fonts
  and the minor modes of the Unicode view

## License

Copyright © 2026 Baishampayan Ghose <b.ghose@gnu.org>.

GNU GPL v3.
See [LICENSE](LICENSE).
