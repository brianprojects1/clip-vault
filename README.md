<img src="Assets/logo.png" width="96" alt="ClipVault logo">

# ClipVault 2.4

A local-first Windows clipboard history app built with WPF and .NET 10.

## Features
- Captures copied text; copying something again moves it to the top
- **Direct paste:** open with the shortcut, pick a clip, press Enter
- Search on multiple words; filters for All, Favorites and Links
- Favorites are never removed by the history limit or "Clear history"
- **Send with Paper Plane:** copies the clip and opens Paper Plane; press Ctrl + V there
- Quick paste with Ctrl + 1 to 9
- Right-click menu: paste as UPPERCASE, lowercase, single line or trimmed
- Create and edit snippets (Ctrl + N, Ctrl + E), save a clip as a text file
- Pin the window on top; optionally auto-delete old clips (favorites stay)
- Dark title bar and version number in the header
- Open links, undo the last delete, clear history
- System tray icon, optional start with Windows, single instance
- Settings: history limit (50–5000), close to tray, shortcut choice
- Skips clipboard content that apps mark as private (used by many password managers)
- Safer saving: temp file + replace, backup, and damaged files are preserved

## Keyboard
| Key | Action |
|---|---|
| Ctrl + Shift + V (or Ctrl + Alt + V) | Open ClipVault |
| Up / Down | Move through results from the search box |
| Enter / double-click | Paste into the previous app |
| Ctrl + D | Toggle favorite |
| Delete (list focused) | Delete clip |
| Ctrl + F | Search |
| Esc | Clear search, then hide |

## Build the .exe with GitHub Actions
Every push builds the app (`.github/workflows/build.yml`). Open the **Actions** tab, select the latest successful run and download an artifact:
- **ClipVault-Setup**: installer with options for start with Windows and a desktop shortcut
- **ClipVault-Portable**: a single exe that runs without installing

The exe is not code-signed, so Windows SmartScreen may warn about it.
Exit ClipVault from the tray before updating or uninstalling. Uninstalling keeps your history in `%LOCALAPPDATA%\ClipVault`.

## Quick build
Double-click `build.bat`. The result is `publish\ClipVault.exe`.

## Run and publish
Requires Windows 10/11 and the .NET 10 SDK.

```powershell
dotnet run
dotnet publish -c Release -r win-x64 --self-contained true
```

Output: `bin\Release\net10.0-windows\win-x64\publish`.
Turn on "Start with Windows" from the published copy, and again if you move it.

## Privacy and limits
- History is stored **unencrypted** in `%LOCALAPPDATA%\ClipVault` and is not uploaded.
- Not every app marks sensitive content. Pause capture before copying secrets.
  Pause resets when ClipVault restarts.
- `.damaged-*` copies are never removed automatically; delete them yourself if they hold sensitive text.
- Direct paste may not work in apps running as administrator.
- Text only (no images or files).

## Test checklist
1. Copy text in another app: it appears at the top.
2. In Notepad, press the shortcut, select a clip, press Enter: it is pasted.
3. Close the window: the tray icon stays; the shortcut reopens it; Exit quits.
4. Copy a password from your password manager and check whether it is skipped.
5. Favorite a clip, use Clear history: the favorite remains.
6. Restart: history and settings are still there.
