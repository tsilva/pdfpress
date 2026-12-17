<p align="center">
  <img src="https://raw.githubusercontent.com/tsilva/pdfpress/main/logo.png" alt="pdfpress" width="420" />
  <br />
  <!-- repo-tagline:start -->
  <strong>🔧 Compress, merge, split, and unlock PDF files with one tool ⚡</strong>
  <!-- repo-tagline:end -->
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
