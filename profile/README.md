<p align="center">
  <img src="https://raw.githubusercontent.com/viai-editor/viai/master/runtime/viai_logo.svg" alt="ViAI" width="160">
</p>

# ViAI - Vim Advanced Integrated

ViAI (pronounced "vee-eye") is a fork of [Vim](https://github.com/vim/vim),
being developed by Hirohito Higashi (h-east), a former Vim maintainer.

ViAI has no generative AI built in.  What it offers is checking a Vim9
script for errors before running it.

* ViAI **comes with** [lsp.vim](https://github.com/h-east/lsp.vim) and
  [vim9ls](https://github.com/h-east/vim9ls), and its main aim is that they
  work well.
* ViAI is the only editor that can show the errors that Vim gives when
  sourcing a Vim9 script as diagnostics, without running the script.
* Your Vim configuration and plugins work in ViAI as they are, except for
  those that use a language interface other than Python 3.

## Getting ViAI

* MS-Windows: download the installer from the
  [releases](https://github.com/viai-editor/viai-win32-installer/releases).
* Unix: build it from the source, see the
  [README](https://github.com/viai-editor/viai#building-and-installing).

## Online documentation

* [ViAI help (English)](https://viai-editor.github.io/viai-doc-en/)
* [ViAI help (Japanese)](https://viai-editor.github.io/viai-doc-ja/)

## Repositories

* [viai](https://github.com/viai-editor/viai): the source code of ViAI
* [viai.mcp](https://github.com/viai-editor/viai.mcp): a Model Context
  Protocol server for ViAI help and Vim script, run by ViAI itself
* [viai-win32-installer](https://github.com/viai-editor/viai-win32-installer):
  the installer of ViAI for MS-Windows
* [viai-doc-en](https://github.com/viai-editor/viai-doc-en): the HTML version
  of the ViAI help
* [viai-doc-ja](https://github.com/viai-editor/viai-doc-ja): the Japanese
  translation of the ViAI help, as help files and as HTML
* [viai-doc-ja-working](https://github.com/viai-editor/viai-doc-ja-working):
  the working repository for translating the ViAI help into Japanese

Bug reports and feature requests are welcome in the
[issues of viai](https://github.com/viai-editor/viai/issues).
Mistakes in the Japanese translation can be reported in the
[issues of viai-doc-ja-working](https://github.com/viai-editor/viai-doc-ja-working/issues).
