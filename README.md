# Page downloads

This page holds the official installers for **Page**, the private PDF reader and editor for Windows 11 by [locel](https://locel.in).

**Get Page from [locel.in/downloads](https://locel.in/downloads/).** Read more about it on [locel.in/page](https://locel.in/page/).

**On a Mac?** The Mac installers are in [page-mac-release](https://github.com/locelapps/page-mac-release).

- Each release has `locel-page_setup.exe` and `SHA256.txt`, its SHA-256 checksum.
- To check a download, run this in PowerShell in the folder you saved it to, and compare the result with the checksum:
  ```powershell
  (Get-FileHash .\locel-page_setup.exe -Algorithm SHA256).Hash
  ```
- Page's source code isn't published here. This repository only holds release files.

What changed in each version is in the [changelog](CHANGELOG.md).

Help and bug reports: [locel.in/support](https://locel.in/support/) or support@locel.in.

© 2026 locel
