# ⚡ Command Forge

A single-page tool that builds a Windows CMD command to open your browser, your web pages and your terminal processes in one go. It can also save that setup as a `.bat` file.

## Features

- Brave, Chrome and Edge, with an editable executable path
- Incognito or normal browsing, with an optional new window
- Multiple destination URLs
- Extra CMD processes, each in its own window, with an on/off switch
- Copy to clipboard or download `command-forge.bat`
- Character counter with a warning above CMD's 8191-character limit
- Light and dim themes
- Settings saved in your browser (`localStorage`)

## Requirements

- Windows
- Brave, Google Chrome or Microsoft Edge
- Any tool used in your commands, such as [ngrok](https://ngrok.com/) for the default one

There is nothing to install or build. An internet connection is only needed to load the fonts.

## Usage

1. Open `command-forge.html` in your browser.
2. Choose a browser and check the executable path.
3. Add your destinations and CMD commands.
4. The command updates as you type.
5. Click **Copy command** and paste it into CMD, or click **Download BAT file** and run it.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `Ctrl + Enter` | Copy the command |
| `Enter` in a command or URL field | Add a new row (once all fields are filled) |

## Default setup

| Setting | Value |
| --- | --- |
| Browser | Brave |
| Mode | Incognito, new window |
| CMD process | `ngrok http 5500` |
| Destinations | `https://claude.ai`, `https://chatgpt.com`, `https://sharinginfo.onrender.com/`, `http://127.0.0.1:5500/` |

**Reset to defaults** restores these values. Your theme choice is kept.

## Notes

- Check a command before running it. Command Forge puts your text into CMD and does not check whether it is safe.
- If your browser is installed somewhere else, edit the executable path. Changing the browser in the dropdown replaces the path with that browser's default.
- A `.bat` file is a snapshot. Download it again after changing your settings.