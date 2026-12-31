<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/page-dark.svg">
  <img src="pictures/page.svg" width="96" alt="">
</picture>

# Page for Windows

**Every page. Yours.**<br>
A private app to read, comment, sign, edit and redact PDFs. It opens books too.

<a href="https://github.com/locelapps/page-win-releases/releases/latest/download/locel-page_setup.exe"><img src="pictures/download-windows.svg" width="300" alt="Download Page for Windows"></a>

This button always gives you the newest version. Page needs Windows 11, 64-bit.<br>
Free for 30 days, with no account. [See what's new](CHANGELOG.md) · [About Page](https://locel.in/page/) · [Get help](https://locel.in/support/)

<img src="pictures/page-reading.png" width="820" alt="Page with a report open, page pictures on the left and the tools below">

</div>

## Install
1. Open **locel-page_setup.exe** and choose **Install Page**. It installs just for you, with no administrator prompt.
2. If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway**.

Windows can say this because Page isn't signed with a certificate yet.

<details>
<summary><b>Check your download first</b> (recommended)</summary>

In PowerShell, in the folder you saved it to, run this. The result must be the same as the checksum in [the newest release](https://github.com/locelapps/page-win-releases/releases/latest).

```powershell
(Get-FileHash .\locel-page_setup.exe -Algorithm SHA256).Hash
```
</details>

## About this place
This page is only for official installers. Page's source code is not public. GitHub adds two "Source code" files to every release by itself. They hold only this front page, not the app, so you don't need them.

**On a Mac?** [Get Page for Mac](https://github.com/locelapps/page-mac-release).

Help and bug reports: [locel.in/support](https://locel.in/support/) or support@locel.in.

© 2026 locel
