---
title: Editor Support
description: Set up the official C3 language server and formatter in your editor
---

# Editor Support

[c3_ls](https://github.com/ManuLinares/c3_ls) is the official C3 language server and code formatter.

It provides diagnostics, completion, hover, goto definition, references, rename, signature help, symbols, semantic highlighting, inlay hints, folding and formatting.

## Automatic setup

These plugins download and update `c3_ls` for you. If `c3_ls` is already on your `PATH`, they use it instead.

### VS Code

Install the [C3 extension](https://marketplace.visualstudio.com/items?itemName=c3.vscode-c3) from the Visual Studio Marketplace.

Settings and commands: [vscode-c3](https://github.com/c3lang/vscode-c3).

### Neovim

Install [nvim-c3](https://github.com/ManuLinares/nvim-c3). With [lazy.nvim](https://github.com/folke/lazy.nvim):

```lua
{
  "ManuLinares/nvim-c3",
  ft = { "c3", "c3i", "c3t" },
  build = function() require("c3").update() end,
  config = true,
}
```

Requires `c3c`, `git`, a C compiler (for the Tree-sitter parser), `curl` and `tar` or `unzip`.

Other package managers and options: [nvim-c3](https://github.com/ManuLinares/nvim-c3).

### Zed

Install [c3-zed](https://github.com/ManuLinares/c3-zed) as a dev extension:

1. Clone the repository.
2. Run `zed: install dev extension` from the command palette.
3. Select the cloned directory.

To use a custom binary, set it in `settings.json`:

```json
"lsp": {
  "c3_ls": {
    "binary": {
      "path": "/path/to/c3_ls"
    }
  }
}
```

## Manual setup

These editors need `c3_ls` on your `PATH`. See [Installing c3_ls](#installing-c3_ls).

### Helix

Helix's built-in C3 configuration starts a different language server. Point it at `c3_ls` in `~/.config/helix/languages.toml`:

```toml
[language-server.c3-lsp]
command = "c3_ls"
```

Check with `hx --health c3`.

### Kate

Install the [Kate syntax file](https://github.com/c3lang/editor-plugins/tree/main/kate), then add to *Settings → LSP Client → User Server Settings* (`~/.config/kate/lspclient/settings.json`):

```json
{
    "servers": {
        "c3": {
            "command": ["c3_ls", "--stdio"],
            "highlightingModeRegex": "^C3$",
            "rootIndicationFileNames": ["project.json", ".git"]
        }
    }
}
```

### Micro

Install the [Micro syntax file](https://github.com/c3lang/editor-plugins/tree/main/micro) and the [mlsp](https://github.com/Andriamanitra/mlsp) plugin. In mlsp's `config.lua`, add to `languageServer`:

```lua
c3 = {
    cmd = "c3_ls",
    filetypes = {"c3", "c3i"},
},
```

and to `settings.autostart`:

```lua
c3 = { languageServer.c3 },
```

### Vim

Using [yegappan/lsp](https://github.com/yegappan/lsp) (Vim 9):

```vim
packadd lsp
call LspAddServer([#{
      \ name: 'c3_ls',
      \ filetype: ['c3'],
      \ path: 'c3_ls',
      \ args: [],
      \ }])
```

Syntax highlighting and filetype detection: [vim plugin](https://github.com/c3lang/editor-plugins/tree/main/vim).

### Pragtical

See the [Pragtical guide](https://github.com/c3lang/editor-plugins/tree/main/pragtical).

### Other editors

Any editor with an LSP client works: run `c3_ls` over stdio for `.c3` and `.c3i` files.

## Syntax highlighting only

Plugins without language server support:

| Editor | Plugin |
|---|---|
| Emacs 29+ | [c3-ts-mode](https://github.com/c3lang/c3-ts-mode) |
| Emacs ≤ 28 | [emacs-simple](https://github.com/c3lang/editor-plugins/tree/main/emacs-simple) |
| Sublime Text | [sublime-text](https://github.com/c3lang/editor-plugins/tree/main/sublime-text) |
| Kakoune | [kakoune](https://github.com/c3lang/editor-plugins/tree/main/kakoune) |
| Nano | [nano](https://github.com/c3lang/editor-plugins/tree/main/nano) |
| Notepad++ | [notepad++](https://github.com/c3lang/editor-plugins/tree/main/notepad++) |
| Lite XL | [lite-xl](https://github.com/c3lang/editor-plugins/tree/main/lite-xl) |
| vis | [vis](https://github.com/c3lang/editor-plugins/tree/main/vis) |
| dte | [dte](https://github.com/c3lang/editor-plugins/tree/main/dte) |

The Tree-sitter grammar is at [tree-sitter-c3](https://github.com/c3lang/tree-sitter-c3).

## Installing c3_ls

Download the archive for your platform, extract it and put `c3_ls` on your `PATH`:

| Platform | Download |
|---|---|
| Linux x86_64 | [c3_ls-linux-x86_64.tar.gz](https://github.com/ManuLinares/c3_ls/releases/latest/download/c3_ls-linux-x86_64.tar.gz) |
| Linux aarch64 | [c3_ls-linux-aarch64.tar.gz](https://github.com/ManuLinares/c3_ls/releases/latest/download/c3_ls-linux-aarch64.tar.gz) |
| macOS arm64 | [c3_ls-macos-aarch64.tar.gz](https://github.com/ManuLinares/c3_ls/releases/latest/download/c3_ls-macos-aarch64.tar.gz) |
| macOS x86_64 | [c3_ls-macos-x86_64.tar.gz](https://github.com/ManuLinares/c3_ls/releases/latest/download/c3_ls-macos-x86_64.tar.gz) |
| Windows x86_64 | [c3_ls-windows-x86_64.zip](https://github.com/ManuLinares/c3_ls/releases/latest/download/c3_ls-windows-x86_64.zip) |
| Windows arm64 | [c3_ls-windows-aarch64.zip](https://github.com/ManuLinares/c3_ls/releases/latest/download/c3_ls-windows-aarch64.zip) |

## Formatter

`c3_ls` includes the C3 code formatter. Editors use it through their format command; no separate tool is needed.

### Command line

```sh
c3_ls --format main.c3        # print formatted output
c3_ls --format -i src/        # format files and folders in place
c3_ls --format --check src/   # show a diff and fail if unformatted
```

`--check` exits with an error when a file is not formatted, which makes it usable in CI.

### Configuration

Style is set by the nearest `.c3fmt` file in the file's folder or above:

```
use_tabs: false
indent_width: 4
brace_style: K&R
max_line_length: 120
```

Without one, editors use their own indentation settings. All options: [c3_ls README](https://github.com/ManuLinares/c3_ls#formatter-flags).

Code between `// c3fmt off` and `// c3fmt on` is left as written.
