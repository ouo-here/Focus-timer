# Focus 1.2.1

[简体中文](README.zh-CN.md)

Focus is a resizable, always-on-top Pomodoro timer for Windows. The app supports English and Simplified Chinese.

## Install

1. Download `Focus-1.2.1-win-x64-Setup.exe` and `SHA256SUMS.txt` from [GitHub Releases](https://github.com/ouo-here/Focus-timer/releases/tag/v1.2.1).
2. Open PowerShell in the download folder. Run `Get-FileHash .\Focus-1.2.1-win-x64-Setup.exe -Algorithm SHA256` and compare the result with `SHA256SUMS.txt`. Letter case does not matter.
3. Run the installer, then open **Focus** from the Windows Start menu. This release targets Windows 11 x64. Administrator rights and Developer Mode are unnecessary.

The installer is unsigned, so Windows SmartScreen may warn about an unknown publisher. SHA-256 verifies the downloaded file. If it does not match, stop and download it again from the original release page.

## Use

- The timer shows the current round and the upcoming break. The first three rounds start a short break, and the fourth starts a long break.
- Drag the bottom-right corner to resize. In compact mode, drag the ring, timer digits, or blank space to move the window.
- Select the quote button to draw from 40 bilingual philosophy excerpts. Hover to hold a card. Focus and break completions alternate quotes and movement reminders. Your custom text can replace the automatic quotes.
- Select Solid Gradient or Static Glass under **Main Window Material**. The share build contains no screen capture feature.
- Use Settings to adjust Focus volume or enable startup after Windows sign-in. Uninstalling keeps your local statistics and preferences.

- Open Focus Statistics to browse the calendar and see your current and longest focus streaks.
