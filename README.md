<div align="center">

<img src="Assets/logo.png" width="112" alt="ClipVault logo">

# ClipVault

**Your clipboard, organised.**
A local clipboard manager for Windows with encrypted history.

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb)
![.NET](https://img.shields.io/badge/.NET-10-7c5cff)

</div>

## ✨ Features

**Clipboard history**
- Saves copied text, links and images (including screenshots)
- Search, plus filters for Favorites, Links and Images
- Favorites and labels such as *Work* or *Code*
- Preview, edit, delete with undo, and save a clip as a file
- Create your own snippets

**Fast pasting**
- Quick paste window next to your mouse pointer
- Paste with `Enter` or `Ctrl + 1` to `9`
- Paste text as UPPERCASE, lowercase, a single line or trimmed
- Custom global shortcut

**Your data**
- Stored locally, with history and images encrypted using Windows DPAPI
- Password-protected export and import (AES-256-GCM)
- Optional auto-delete of old clips
- Pause capture at any time
- Skips content that apps mark as private

**Extras**
- Dark interface, system tray and start with Windows
- Pin the window on top
- Send a clip with [Paper Plane](https://github.com/brianprojects1/paper-plane): click the button, then press `Ctrl + V` on its page

## 🚀 Getting started

You need Windows 10 or 11 and the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0).

1. Download this repository (**Code → Download ZIP**) and extract it.
2. Exit ClipVault if it is already running (right-click the tray icon → **Exit**).
3. Double-click **`build.bat`**. The first build may need an internet connection.
4. Run **`publish\ClipVault.exe`**.

Move the exe to a permanent folder before enabling **Settings → Start with Windows**. If you move it later, enable that option again.

### Installer (optional)

After running `build.bat`, open `installer\ClipVault.iss` in [Inno Setup](https://jrsoftware.org/isinfo.php) 6.3 or newer and choose **Build → Compile**. The installer is created in `dist`.

### GitHub Actions

The included workflow builds on every push. After a successful run, open it in the **Actions** tab to download the installer or the portable exe.

The exe is not code-signed, so Windows SmartScreen may show a warning.

## ⌨️ Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Shift + V` (changeable) | Open the quick paste window |
| `↑` / `↓` | Move through results from the search box |
| `Enter` | Paste the selected clip |
| `Ctrl + 1` … `9` | Paste one of the first nine clips |
| `Esc` | Close the quick window; in the main window, clear search, then hide |

**Main window only**

| Shortcut | Action |
|---|---|
| `Ctrl + N` | New snippet |
| `Ctrl + E` | Edit a text clip |
| `Ctrl + D` | Toggle favorite |
| `Ctrl + F` | Search |
| `Delete` (list focused) | Delete clip |

If you turn off the quick window in Settings, the global shortcut opens the main window.

## 🔒 Privacy and security

ClipVault does not upload your history. Your data is in `%LOCALAPPDATA%\ClipVault`.

- Encryption is tied to your Windows account. It helps protect against other accounts and copied files.
- It does **not** protect against malware or programs running under your account, or someone using your unlocked PC.
- Not every app marks passwords as private. **Pause capture before copying secrets.** Pause resets when ClipVault restarts.
- Encrypted history may be unreadable on another PC or account, or after a forced Windows password reset. Use **Export** to move it. A lost backup password cannot be recovered.
- Settings and files made with **Save as file** are not encrypted.
- Upgrading from version 2.4 or older encrypts the old history, then deletes the old plain files. This is not a secure wipe. Any `history.json.damaged-*` copies stay unencrypted until you delete them.

## ⚠️ Limitations

- Copied files are not captured.
- Text clips are limited to 200,000 characters.
- By default, up to 500 clips are kept, including at most 50 images. Favorites and labelled clips do not count and are never removed automatically.
- Very large images are skipped.
- Each clip can have one label.
- Direct paste may not work in apps running as administrator.
- Uninstalling keeps your data in `%LOCALAPPDATA%\ClipVault`.

## 🛠️ Built with

C#, WPF and .NET 10.
