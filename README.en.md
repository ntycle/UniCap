<div align="center">

<img src="icon.png" width="96" alt="UniCap icon">

# UniCap

**Capture or record your screen, mark it up, paste it into chat.**<br>
**Written in Rust: ultra-light, ultra-fast.** Free, no installation needed.

![Version](https://img.shields.io/badge/version-1.5.2-1E88E5)
![Language: Rust](https://img.shields.io/badge/Language-Rust-CE412B?logo=rust)
[![License: Freeware](https://img.shields.io/badge/License-Freeware-2E7D32)](LICENSE)
![Windows](https://img.shields.io/badge/Windows-10_%7C_11-0078D4)
![macOS](https://img.shields.io/badge/macOS-beta-555555)
![Ubuntu](https://img.shields.io/badge/Ubuntu-beta-E95420)
![Linux Mint](https://img.shields.io/badge/Linux_Mint-beta-69A84F)

[Download](#download) · [How to use](#how-to-use) · [Shortcuts](#shortcuts-while-capturing) · [FAQ](#faq) · [Tiếng Việt](README.md)

<img src="gioi-thieu.png" alt="Marking up a screenshot in UniCap">

</div>

## Ultra-light and ultra-fast, thanks to Rust

UniCap is written in **Rust**. Open it and it runs, with nothing to install.

| | |
|---|---|
| **Ultra-light** | The Windows app is a single file of about **0.4 MB**, a 0.2 MB download |
| **Ultra-fast** | Press the hotkey and the capture screen appears in about **0.06 seconds** |
| **Easy on memory** | A 4-minute recording on Linux Mint used only about **5.6 MB** of RAM |

## Download

| System | File | Size |
|---|---|---|
| **Windows** 10, 11 (64-bit) | [**UniCap.zip**](https://github.com/ntycle/UniCap/releases/latest/download/UniCap.zip) | 0.2 MB |
| **macOS** 11 or later, Apple Silicon and Intel *(beta)* | [**UniCap-macOS.dmg**](https://github.com/ntycle/UniCap/releases/latest/download/UniCap-macOS.dmg) | 1.5 MB |
| **Ubuntu** 22.04, 24.04, 26.04 *(beta)* | [**UniCap-Ubuntu.tar.gz**](https://github.com/ntycle/UniCap/releases/latest/download/UniCap-Ubuntu.tar.gz) | 1.0 MB |
| **Linux Mint** 21.3, 22, 27 *(beta)* | [**UniCap-LinuxMint.tar.gz**](https://github.com/ntycle/UniCap/releases/latest/download/UniCap-LinuxMint.tar.gz) | 1.0 MB |

The macOS and Linux versions are in beta. The macOS version has been tested on macOS 15 and 26. The Linux versions are for 64-bit Intel/AMD computers. Found a problem? Please tell us in [Issues](https://github.com/ntycle/UniCap/issues).

## How to use

1. **Open the app.** On Windows and Linux, extract the download, then open `UniCap.exe` (Windows) or double-click `UniCap` (Linux). On macOS, open the `.dmg`, drag `UniCap` to **Applications**, then see [opening it for the first time](#first-launch-on-macos).
2. **Capture.** Press `Ctrl+Shift+Z`, then drag to select an area, or click a window to capture the whole window.
3. **Mark it up.** Add arrows, boxes, text, step numbers and more.
4. **Send.** Press `Enter` to copy, then `Ctrl+V` in your chat (macOS: `Cmd+V`).

### Record a video

1. Press `Ctrl+Shift+Z`, select an area, then press `R` (or the round red button).
2. Anything you drew or blurred before pressing `R` stays in the video. To draw more while recording, click a tool on the recording bar. Use the four-way arrow button to move or edit what you have drawn. The **Blur** button hides private information right in the video. Press `Esc` to go back to using the mouse normally.
3. Press `Ctrl+Shift+Z` again or click **Stop**. The MP4 video is saved in the same folder as your images.

**Pause:** click the two-bar button or press `Alt+P` (macOS: `Option+P`), and do the same to resume. The frame turns yellow while paused. Paused time is left out of the video. In a Wayland session on Linux, use the button.

**Sound:** click the **speaker** button (computer sound) or the **microphone** button on the recording bar. You can switch them on and off while recording. Both are off by default.

**Switch tools:** while recording, press `Ctrl` plus a number (shown in the corner of each button). `Ctrl+1` goes back to the mouse.

**Mouse effects:** six effects sit under the pointer button when recording starts: pointer highlight, a big pointer (arrow or pointing hand, six colors), click highlight, a small mouse showing which button was pressed, click sounds, and a magnifier. Click the pointer button or press `Ctrl+1` to hide or show them. With the magnifier on, hold `Ctrl` to enlarge the area around the pointer, then release `Ctrl` before clicking. All effects are off by default. On Windows and macOS, the big pointer replaces your system pointer until recording ends. On Linux, the highlight, big pointer, click rings and small mouse appear only in the video, and mouse effects need an Xorg session.

**Requirements:** on macOS, recording needs version 12.3 or later, and computer sound needs version 13 or later. On Linux Mint, use the regular Cinnamon session; recording does not work in the Wayland session yet.

### Pin an image for reference

Select an area, then press `P` (or the pin button above the middle of the selection). The image floats on top of your other windows:

- Drag to move it, scroll to zoom in or out.
- Hold `Ctrl` and scroll to make it see-through.
- Double-click it or click the X button to close it.

### Capture a long page

1. Press `Ctrl+Shift+Z`, select the area that scrolls, then press `D` (or the scroll button, to the left of the round red button).
2. Scroll down the page slowly. If the bar says **Lost track**, scroll back up a little, then go slower.
3. Press `Ctrl+Shift+Z` again. The long image is ready to paste and is also saved in your image folder.

The macOS and Linux Mint requirements are the same as for recording.

### First launch on macOS

macOS blocks apps that are not registered with Apple, and asks for permission to capture the screen. You only need to do this once:

1. Open `UniCap` in the **Applications** folder. When macOS blocks it, click **Done**.
2. Open **System Settings > Privacy & Security**, scroll down and click **Open Anyway**.
3. In the UniCap window, click **Open permission page**, turn on UniCap in the list, then come back and click **Restart UniCap**.

## Features

- **Capture an area, a window** or the whole screen, with a magnifier for pixel-precise selection
- **Scrolling capture** of a whole web page, document or long chat as one image
- **Pin images on screen** to check details while you work on something else
- **Record a selected area** to MP4 at up to 60 frames per second, and draw while recording
- **Pause and resume** within the same video
- **Record computer sound and microphone**, switched on or off at any time
- **Mouse effects** in videos: pointer highlight, click rings, big pointer, left or right button display, click sounds, magnifier
- **Mark up:** arrows, lines, boxes and ellipses (outlined or filled), pen, highlighter, text
- **Arrows and boxes with text:** draw, then type your note right away
- **Dimension arrows** `<-- 1200 mm -->` for drawings and diagrams
- **Automatic numbering** 1, 2, 3 for step-by-step instructions
- **Blur** phone numbers, emails and addresses, in images and while recording
- **Change your mind:** move, duplicate, rotate, edit, delete or undo anything you have drawn
- **Save as PNG** when you need a file, or automatically each time you copy (turn on in Settings)
- **Remember the selected area** for your next capture (turn on in Settings)
- **Choose your own hotkey**; on Windows, `Win+Shift+S` can also open UniCap instead of Snipping Tool (turn on in Settings)
- **English and Vietnamese** interface, switched with one button
- **Portable:** copy the folder to another computer and your settings come along (on macOS, settings stay on each Mac)

## Shortcuts while capturing

| Key | Action |
|---|---|
| `Enter` or `Ctrl+C` | Copy the image and close |
| `Ctrl+S` | Save as PNG |
| `R` | Record the selected area |
| `D` | Scrolling capture of the selected area |
| `P` | Pin the selected area on screen |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+A` | Select the whole screen |
| `1` to `9`, `0` | Switch tools |
| Arrow keys, `Home`, `End` while typing | Move the cursor; hold `Shift` to select text |
| Hold `Ctrl` while selecting an area | Show the magnifier and full-screen guide lines; move slowly and the mouse slows down and snaps to edges; add the arrow keys to move one pixel at a time. A Wayland session on Linux has only the magnifier and guide lines |
| Hold `Ctrl` and drag a shape | Duplicate it |
| Hold `Shift` while drawing | Perfect squares and circles, straight lines |
| Mouse wheel | Change line thickness or text size |
| `Esc` | Exit |

On macOS, use `Cmd` instead of `Ctrl` in this table, except for the magnifier: hold `Ctrl` as usual, and press the arrow keys without `Ctrl`. The capture hotkey is still `Ctrl+Shift+Z`.

## FAQ

<details>
<summary><b>Windows shows a SmartScreen warning?</b></summary>
<br>

UniCap does not have a digital signature yet, so Windows may warn you the first time you open it. Only run files downloaded from this page.
</details>

<details>
<summary><b>How do I open UniCap with Win+Shift+S on Windows?</b></summary>
<br>

In Settings, tick **Win+Shift+S opens UniCap**, then sign out of Windows and back in once. While this is on, `Win+S` (search) is off; you can still search by pressing `Win` and typing. To go back, untick it and sign in again.
</details>

<details>
<summary><b>Ubuntu or Linux Mint asks for permission to capture the screen?</b></summary>
<br>

Click **Allow** the first time you capture. Ubuntu 22.04 asks you to **Share** on every capture. To avoid that, sign out, choose the **Ubuntu on Xorg** session and sign in again.

The first time you record in a Wayland session, the system asks once more: choose the screen that contains your area, then click **Share**.
</details>

<details>
<summary><b>On Linux, clicking a window does not select it?</b></summary>
<br>

Wayland sessions do not tell apps where windows are, so drag to select an area instead. Window selection works in Xorg sessions: when signing in, choose the session without "Wayland" in its name on Linux Mint, or **Ubuntu on Xorg** on Ubuntu 22.04 and 24.04. Ubuntu 26.04 only has Wayland.
</details>

<details>
<summary><b>Where are images and videos saved?</b></summary>
<br>

In the `Screenshots` folder next to the app, or in `Pictures/UniCap` on macOS. You can change this in Settings.
</details>

<details>
<summary><b>The app is in Vietnamese. How do I switch to English?</b></summary>
<br>

English is the default. If you see Vietnamese, click the **English** button in the Settings window.
</details>

<details>
<summary><b>Where can I see the version number?</b></summary>
<br>

In the title bar of the Settings window.
</details>

<details>
<summary><b>How do I remove UniCap?</b></summary>
<br>

- **Windows:** turn off **Start with Windows** and the `Win+Shift+S` option if you use them, exit the app, then delete the folder.
- **macOS:** turn off **Start at login** if you use it, quit UniCap from the menu bar, then delete the app.
- **Linux:** run `./UniCap --uninstall`, then delete the folder.
</details>

## What's new

**1.5.2** (January 1, 2027)

- **Open UniCap with `Win+Shift+S`** instead of Snipping Tool (Windows, updated January 2, 2027; turn on in Settings)
- **Duplicate a shape:** hold `Ctrl` and drag it
- **Move and edit drawings while recording**
- **More precise selection:** hold `Ctrl` to slow the mouse down, and use the arrow keys to move one pixel at a time. Updated January 2, 2027: full-screen guide lines, and snapping to the edges of boxes, table cells, buttons and images
- Easier to see that a capture has started when an app fills the screen
- Lighter, and recording uses less memory on some computers

**1.5.1** (January 1, 2027)

- Pause and resume within the same video

**1.5.0** (December 31, 2026)

- Big pointing-hand pointer 👆 for videos
- Easier-to-read text notes

Older versions are listed in the [Vietnamese README](README.md#có-gì-mới).

## License

UniCap is freeware, free for personal and commercial use. You may share it unchanged, but you may not sell, modify or rename it. See [LICENSE](LICENSE) (Vietnamese and English) and [third-party components](THIRD-PARTY.txt).

---

<div align="center">

Sponsored by [quanlytro.net](https://quanlytro.net), free rental room management (in Vietnamese)

</div>
