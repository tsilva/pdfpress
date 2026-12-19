<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/pdfpress/main/logo.png" alt="pdfpress" width="420" />
  <br />
  <!-- repo-tagline:start -->
  <strong>🔧 Compress, merge, split, and unlock PDF files with one tool ⚡</strong>
  <!-- repo-tagline:end -->
</p>

<p align="center">
  <a href="https://github.com/tsilva/pdfpress/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/tsilva/pdfpress/ci.yml?branch=main&amp;label=CI" alt="CI workflow status on main" /></a>
  <a href="https://pypi.org/project/pdfpress/"><img src="https://img.shields.io/pypi/v/pdfpress?label=PyPI" alt="Latest pdfpress version on PyPI" /></a>
  <a href="https://github.com/tsilva/pdfpress/blob/main/pyproject.toml"><img src="https://img.shields.io/badge/Python-%E2%89%A53.11-blue" alt="Python 3.11 or newer" /></a>
  <a href="https://github.com/tsilva/pdfpress/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license" /></a>
</p>

Use pdfpress to shrink a PDF, combine documents, extract pages or unlock a file you can open.

## Compress a PDF

Install Python 3.11 or later, uv and Ghostscript. Make sure the `gs` command is available.
From a folder containing `document.pdf`, run

```sh
uv tool install pdfpress
pdfpress compress document.pdf
```

Check the file list and type `y` to proceed. Look for `document.compressed.pdf` beside the original. If the tool reports “no reduction,” the output is a copy of the input.
The optional `--in-place` flag replaces the original when compression succeeds and the output is smaller.

Run `pdfpress --help` to see the other commands.

[Batch compression, merging, splitting and unlocking](https://github.com/tsilva/pdfpress/blob/main/docs/guide.md)

## License

[MIT License](https://github.com/tsilva/pdfpress/blob/main/LICENSE).
