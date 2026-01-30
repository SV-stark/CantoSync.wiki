# Welcome to CantoSync

**CantoSync** is a modern, beautiful audiobook player for Windows built with Flutter. It helps you organize your library, track your listening progress, and enjoy your audiobooks with a stunning glass-morphic interface.

## 🚀 Key Features
- **Modern Interface**: Glass-morphic design with ambient backgrounds that adapt to your book covers.
- **Library Management**: Automatic scanning, grouping by series, and easy search.
- **Progress Tracking**: Tracks both chapter progress and total book completion percentage.
- **Smart Controls**: Sleep timer, variable playback speed (0.5x - 2.0x), and global hotkeys.
- **System Integration**: Minimizes to system tray and supports drag-and-drop.

---

# 📚 Getting Started

### Installation
1.  Download the latest release for Windows.
2.  Extract the zip file to your preferred location.
3.  Run `canto_sync.exe`.

### First Launch
When you first open CantoSync, your library will be empty.
1.  Click the **"Add Folder"** button or simply **Drag and Drop** your audiobook folder into the window.
2.  The app will scan the directory for audio files and build your library.

---

# 🎧 Using the Player

## The Library
The library is your home base.
- **Importing**: Click `Add Folder` in the top command bar.
- **Rescan**: If you add new files to a folder, click `Rescan` (Sync icon) to update the library.
- **Views**: Toggle between **Grid View** (covers) and **List View** (details) using the view button.
- **Series Grouping**: Click the "Group" icon to organize books by their series metadata.
- **Search**: Use the search bar to filter by title or author.

## Player Controls
Click on any book to open the Player.

### Visual Interface
- **Ambient Background**: The background blurs and colors match the current book's cover art.
- **Glass Card**: The suspended control card provides access to all playback features.

### Playback Controls
- **Play/Pause**: Center button (or Spacebar).
- **Skip**:
    - **Rewind 15s**: Jump back 15 seconds.
    - **Forward 30s**: Jump forward 30 seconds.
- **Chapter Navigation**: Use Previous/Next buttons to jump between chapters (or files).

### Progress Tracking
- **Chapter Slider**: The main slider control shows your position in the *current chapter*.
- **Total Progress**: Beneath the slider, you can see your **Total Book Progress** (e.g., `15.0%`), which tracks your position across *all* files/chapters in the book.

### Extras
- **Playback Speed**: Click the number (e.g., `1.0x`) to cycle through speeds (0.5x up to 2.0x).
- **Sleep Timer**: Click the Timer icon to set a sleep timer (15m, 30m, 60m, or End of Chapter).
- **Volume**: Use the mini slider to adjust the app volume independently.

---

# ⌨️ Keyboard Shortcuts

Control playback from anywhere without focusing the window.

| Action | Shortcut |
| :--- | :--- |
| **Play / Pause** | `Alt` + `Space` |
| **Skip Forward (15s)** | `Alt` + `Right Arrow` |
| **Skip Backward (15s)** | `Alt` + `Left Arrow` |

> **Note**: These are "Global Hotkeys", meaning they work even if CantoSync is minimized or in the background.

---

# ❓ Troubleshooting

### My books aren't showing up
- **File Structure**: Ensure your audiobooks are in standard folders. CantoSync scans recursively.
- **Metadata**: The app relies on file tags. Ensure your files have proper `Title`, `Author`, and `Album` tags.
- **Rescan**: Click the "Rescan" button in the library command bar.

### No Audio is playing
- Check the **System Volume** on Windows.
- Check the **App Volume** slider in the player footer (bottom right).
- Ensure the file format is supported (MP3, M4B, FLAC, etc.).

### Determining "Series"
- "Group by Series" relies on the `Series` tag in your audio files. If files aren't grouping, you may need to edit their metadata using a tool like generic tag editors.

### App keeps running after close
- CantoSync is designed to minimize to the **System Tray** (near your clock) to keep playing background audio.
- To fully quit, right-click the Tray Icon and select **Exit**, or ensure playback is stopped.
