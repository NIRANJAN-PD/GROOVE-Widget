# GROOVE Widget

A vinyl-style music widget for your Windows desktop. It shows what you are playing in **Spotify**, **Apple Music** or a browser as a spinning record with the real album cover on the label, and lets you control it with a tonearm.

> I drew this design on paper and built it with AI. I wanted a widget made exactly my way instead of paying for apps that never quite fit, and because the code is mine, I can change anything I like. You are welcome to use it, change it, or learn from it.

<!-- Add a screenshot or GIF here, for example: ![GROOVE Widget](docs/screenshot.png) -->

---

## Features

**Plays what you already use**
- Follows Spotify, Apple Music and any app or browser tab that shows up in Windows' media controls. No login and no API keys.
- Shows the real album cover, the title and all artists. Featured artists written in the title are added to the artist line.
- Plays your own music files too (mp3, flac, wav, m4a, ogg), with shuffle and repeat.
- When nothing is playing, pressing play reopens the last music app you used and starts it.

**Feels like a record player**
- A spinning disc with the album cover as its label.
- A tonearm you can drag: move it away to pause, drop it back to resume. Click its black cap to stop.
- Drag the disc itself to scrub through the song, with a scratch sound.
- Two layouts: **Widget 1** (a compact card that stretches to show the controls when your cursor comes near) and **Widget 2** (a wide landscape card).

**Make it yours**
- Themes: **Video** (the card colour follows the current cover) and **Mono**.
- 8 disc styles: Classic black groove, Obsidian gloss, Matte carbon, Smoked translucent, Midnight splatter, Gunmetal brushed, Shellac 78, Picture disc.
- 5 tonearm styles (Chrome, Gold, Black, S-curve, None) in 5 colours.
- Transition sounds: old-phone player, feature-phone MIDI, keypad, pop-up chime, needle lift, cassette clunk, jukebox changer, radio sweep, projector, walkman, or your own sound file.
- Resize from 60% to 120%.
- **Lock widget** so it can't be moved or resized by accident.
- Always on top, and optional start with Windows.

**Small and private**
- A 3.4 MB installer. It installs for your user only, with no administrator rights.
- No accounts, no API keys, and no network libraries in the app. Everything runs on your PC.

---

## Install

1. Open the **Releases** page of this repository and download `GROOVE.Widget_x.x.x_x64-setup.exe`.
2. Double-click it. Windows may show **"Windows protected your PC"** because the installer is not code-signed. Click **More info**, then **Run anyway**.
3. Start **GROOVE Widget** from the Start menu. The widget appears on your desktop and a disc icon appears near the clock.

### Requirements

| | |
|---|---|
| Windows | 64-bit Windows 10 (version 1809 or newer) or Windows 11 |
| WebView2 | Included. A PC that lacks it needs internet during install so it can be downloaded from Microsoft. |
| Music app | Spotify or Apple Music (desktop apps), or music playing in a browser |
| Space | Under 20 MB |

---

## User manual

### Basic use

Play something in Spotify, Apple Music or a browser. The widget follows it automatically. If nothing appears, press play once in the music app.

| Do this | What happens |
|---|---|
| Move the cursor close to Widget 1 (about 24 px) | The card stretches to show the title, seek bar and buttons |
| Click play / pause, next, previous | Controls the music app |
| Click or drag the seek bar | Jumps to that point in the song |
| Drag the **tonearm** to the right | Pauses. Drop it back on the disc to resume |
| Click the **black cap** on the tonearm | Stops and returns to 0:00 |
| Drag the **disc** clockwise or counter-clockwise | Seeks forward or backward with a scratch sound |
| Drag the card background, or hold **Alt** and drag anywhere | Moves the widget (the position is remembered) |
| Drag the **corner handle**, or hold **Ctrl** and scroll | Resizes the widget (60% to 120%) |
| Press **play** when nothing is playing | Reopens the last music app and presses play once it appears |
| Long title or artist | Scrolls so you can read all of it |

When nothing is playing, the widget turns colourless. With the Video theme, the card colour changes with every song.

### Tray icon

The disc icon near the clock (it may be inside the `^` overflow).

- **Left-click:** show or hide the widget.
- **Right-click:** open the menu with **Show / Hide widget**, **Always on top**, **Lock widget**, **Start with Windows**, **Settings…** and **Exit**.

**Exit is the only way to close the app.**

### Settings

Open the tray menu and choose **Settings…**.

- Widget 1 or Widget 2
- Theme (Video or Mono)
- Disc style and tonearm style and colour
- Size
- Transition sound, its volume, or your own sound file
- Your own music: **Add music folder…** or **Add files…**, plus shuffle and repeat
- Always on top, **Lock widget**, Start with Windows

### Lock widget

Turn it on in Settings or from the tray menu (they stay in sync, and the choice is remembered after restart). While locked, the widget can't be dragged or resized and the corner handle is replaced by a small padlock. The music controls, seek bar, tonearm and disc still work. Unlock the same way you locked it.

### Your own music

In Settings choose **Add music folder…** or **Add files…**. Your songs start playing at once. When Spotify or another app starts playing, the widget switches to it.

### Play when nothing is playing

The widget remembers the last app that played music. If you press play while nothing is playing, it reopens that app and presses play once the app shows up.

- Store apps (such as Apple Music) and desktop Spotify are reopened.
- For a browser, the browser opens, but not the exact tab.
- Some apps can't be reopened (for example Firefox). The widget tells you so.

### Where my settings are

Everything is saved in `%APPDATA%\com.groovewidget.app\`. Delete that folder to reset the widget.

---

## Troubleshooting

| Problem | Try this |
|---|---|
| The installer shows "Windows protected your PC" | Click **More info**, then **Run anyway**. It appears because the installer is not code-signed. |
| The widget shows "Nothing playing" | Press play once in Spotify or Apple Music. Check that the app's song appears in the Windows media controls. |
| I can't find the widget | Look for the disc icon near the clock, inside the `^` overflow, and choose **Show widget**. |
| I can't move or resize it | It may be locked. Untick **Lock widget** in the tray menu. |
| A cover still shows the Spotify logo | Report it with the song name and a screenshot (set the disc style to **Picture disc** to show the whole cover). |
| Install fails on a PC without internet | That PC lacks WebView2. Install the Microsoft Edge WebView2 Runtime once, then run the setup again. |
| Antivirus warns about the installer | This is common for new unsigned programs. You can build the installer yourself from this source. |

---

## Build it yourself

You need Windows 10/11, **Node.js 20+**, **Rust** (MSVC) and the **Visual Studio C++ Build Tools** ("Desktop development with C++").

**One click:** extract the project and double-click `Build-Installer.bat`. The installer appears in `src-tauri\target\release\bundle\nsis\`.

**Or with commands:**

```powershell
npm install
npm run tauri dev      # run from source
npm test               # run the automated tests
npm run tauri build    # build the installers
```

**Publish a release:** push a tag such as `v1.0.0` (`git tag v1.0.0 && git push origin v1.0.0`). The workflow in `.github/workflows/release.yml` builds the installer on GitHub and attaches it to a draft Release.

### Project layout

```
index.html, src/main.ts           the widget (modes, tonearm, scrub, resize, lock)
settings.html, src/settings-window.ts   the Settings window
src/cover.ts                      finds the real cover and removes Spotify's logo
src/disc.ts, arm.ts, palette.ts   disc styles, tonearm styles, cover colour
src/sounds.ts, player.ts, settings.ts, text.ts
src-tauri/src/lib.rs              tray, window, click-through, saved position
src-tauri/src/smtc.rs             Spotify / Apple Music bridge (Windows media controls)
src-tauri/src/launch.rs           reopens the last music app
tests/                            automated tests
```

Built with [Tauri 2](https://tauri.app/) (Rust) and TypeScript.

---

## Known limitations

- Windows only, and 64-bit only.
- The installer is not code-signed, so Windows shows a warning on first run.
- Spotify's Windows app publishes only the main artist, so featured artists are taken from the song title.
- If Spotify changes how it draws its cover picture, the logo removal may need an update.

---

## License

Add a `LICENSE` file to choose how others may use this project (the MIT License is a common, permissive choice).
