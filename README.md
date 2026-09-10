# MarkyDowner downloads

This repository holds the installers for **MarkyDowner**, a free markdown
editor that runs entirely on your own computer.

**[Download it from markydowner.com](https://markydowner.com/download)**

Or grab an installer straight from [Releases](../../releases/latest):

| Platform | File |
| --- | --- |
| Windows 10/11 | `MarkyDowner-Setup-<version>.exe` |
| macOS 11+ (Intel and Apple Silicon) | `MarkyDowner-<version>-universal.dmg` |

The `latest.yml` and `latest-mac.yml` files in each release are update
manifests. The app reads them to check for new versions; you can ignore them.

## The installers are not code-signed

Signing certificates cost money that a free app doesn't make, so both
platforms will warn you the first time you run the installer.

**Windows** shows a blue "Windows protected your PC" screen. Click
**More info**, then **Run anyway**.

**macOS** says MarkyDowner "cannot be opened because the developer cannot be
verified". Open **System Settings → Privacy & Security**, scroll to the
message about MarkyDowner, and click **Open Anyway**.

## Source code

MarkyDowner is free to download but is not open source. This repository
contains released binaries only.

## Reporting a problem

Open an [issue](../../issues) and include your operating system, the app
version from **Settings → About**, and what you were doing at the time.
