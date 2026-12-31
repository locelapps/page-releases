# Page downloads

This page holds the official installers for **Page**, the private PDF reader and editor for Windows 11 and Mac by [locel](https://locel.in).

**Get Page from [locel.in/downloads](https://locel.in/downloads/#page).** Read more about it on [locel.in/page](https://locel.in/page/).

| File | For |
|---|---|
| `locel-page_setup.exe` | Windows 11, 64-bit |
| `locel-page_apple-silicon.dmg` | Macs with an M chip, macOS 14 or newer. **In beta testing** |
| `locel-page_intel.dmg` | Macs with an Intel processor, macOS 14 or newer |

The Apple silicon version is a beta: it has had less testing than the others. Please tell us what you find at support@locel.in.

Not sure which Mac you have? Open the Apple menu and choose About This Mac.

## Opening Page the first time
Page isn't signed with a certificate yet, so your computer asks you to confirm once. Check the file first (below).

- **Windows:** choose **More info**, then **Run anyway**.
- **Mac:** drag Page onto Applications and open it. When macOS says it was not opened, choose **Done**. Then open **System Settings > Privacy & Security**, scroll down to Security, and choose **Open Anyway** next to Page.

## Check a download
Compare the result with the checksum in the release.

- **Windows,** in PowerShell, in the folder you saved it to:
  ```powershell
  (Get-FileHash .\locel-page_setup.exe -Algorithm SHA256).Hash
  ```
- **Mac,** in Terminal, in the folder you saved it to:
  ```sh
  shasum -a 256 locel-page_apple-silicon.dmg
  ```

What changed in each version is in the [changelog](CHANGELOG.md). Page's source code isn't published here. This repository only holds release files.

Help and bug reports: [locel.in/support](https://locel.in/support/) or support@locel.in.

© 2026 locel
