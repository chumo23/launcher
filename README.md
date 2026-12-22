# Dev Launcher

A desktop launcher for Windows that keeps development apps and AI tools in one anime-inspired window.

![Dev Launcher showing tools in a rainy studio window](preview.png)

## Features

- Opens installed apps, websites, terminal commands, files and folders
- Finds supported apps on first run and sorts them into sections
- Your own sections: drag tools between them, and add, rename, reorder or remove them
- Search as you type, with keyboard control
- City view that changes between day, evening and night
- Optional background picture of your own
- Settings for motion, text size, lighting and background art
- Desktop shortcut with a Ctrl+Alt+D hotkey

## Run it

You need Windows and Python 3. There is nothing else to install.

```
py DevLauncher.pyw
```

Your tools and settings are saved in the `.devlauncher` folder in your home folder.

## Keyboard

| Key | Action |
|---|---|
| Type | Search |
| Arrow keys | Move between tools |
| Enter | Open the selected tool |
| Tab | Reach the buttons |
| Ctrl+N | Add a tool |
| Esc | Clear the search or leave settings |

## Built with

Python and Tkinter, with PowerShell for the app list, app icons and picture resizing.

The code and artwork were made with help from Claude.

The bundled typeface is Zen Kaku Gothic New, used under the SIL Open Font License 1.1. See `OFL.txt`.
