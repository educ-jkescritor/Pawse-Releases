<div align="center">
  <img src="assets/logo.png" alt="Pawse" width="140" />
  <h1>Pawse</h1>
  <p><strong>A cozy Pomodoro timer with pixel-art cat companions.</strong><br/>Focus with Tux, Ginger, or Void. Free for Windows, macOS, and Linux.</p>
  <p>
    <a href="https://github.com/educ-jkescritor/Pawse-Releases/releases/latest"><strong>Download the latest version</strong></a> •
    <a href="https://trypawse.vercel.app">Website</a>
  </p>
</div>

---

## What is Pawse?

Pawse is a desktop Pomodoro timer: work in focused sessions, take short breaks, and earn a long break after four sessions. A pixel-art cat keeps you company, reacts to how your sessions go, and can be petted during breaks.

- **Three companions, three rhythms:** Tux (25 / 5 / 20 min), Ginger (15 / 3 / 12 min), and Void (50 / 10 / 40 min): work / short break / long break.
- **A cat that talks back:** during breaks your companion cheers your progress, notices your streaks, personal bests and comebacks, and even says hello on holidays.
- **Never lose your progress:** if the app or your computer shuts down unexpectedly, your focus time is kept and you can pick up where you left off.
- **Strict Mode:** optionally lock pausing and skipping once a session starts.
- **Stats and streaks:** daily focus time, weekly activity, streaks, and personal bests.
- **Widgets:** a small floating timer or a cat-only desk companion that stays on top.
- **Auto-start:** optionally start breaks and focus sessions automatically.
- **Private by design:** works offline, no account, your data stays on your computer.

---

## Download

Get the files from the **[latest release](https://github.com/educ-jkescritor/Pawse-Releases/releases/latest)** (under **Assets**). Pick the one for your computer:

| Your computer | Download | Notes |
| :--- | :--- | :--- |
| **Windows 10 / 11** (64-bit) | [`PawseSetup.exe`](https://github.com/educ-jkescritor/Pawse-Releases/releases/latest/download/PawseSetup.exe) | Installer. Updates itself from inside the app |
| **Mac** (Apple Silicon M1, M2, M3… **and** Intel) | [`Pawse.dmg`](https://github.com/educ-jkescritor/Pawse-Releases/releases/latest/download/Pawse.dmg) | *Preview* (see below). One file for every Mac |
| **Linux, any distribution** (64-bit) | [`Pawse.AppImage`](https://github.com/educ-jkescritor/Pawse-Releases/releases/latest/download/Pawse.AppImage) | *Preview*. Runs without installing; updates itself from inside the app |
| **Linux: Ubuntu, Debian, Mint** (64-bit) | [`Pawse.deb`](https://github.com/educ-jkescritor/Pawse-Releases/releases/latest/download/Pawse.deb) | *Preview*. Installs like a normal app |

The file names never change between versions: the links above always download the newest release.

The other files in each release (`latest*.yml`, `.blockmap`, `.zip`) are used by the in-app updater; you don't need to download them.

> **Preview builds:** Windows is the tested platform for this release. The macOS and Linux builds work the same way but have not yet been tested on real machines; please report anything that looks wrong.

---

## Install

### Windows
1. Run `PawseSetup.exe`.
2. Windows may show **"Windows protected your PC"**. This appears because the installer isn't code-signed yet; it is not a virus warning. Click **More info → Run anyway**.

### macOS (13 Ventura or newer)
1. Open the `.dmg` and drag **Pawse** into **Applications**.
2. The first time you open it, macOS may say **"Pawse can't be opened"** or **"Apple could not verify Pawse"**. This is because the app isn't signed with an Apple Developer ID yet. Go to **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.
3. Closing the window keeps Pawse in the Dock; quit with **Cmd+Q**.

### Linux
- **AppImage:** make it executable and run it: `chmod +x Pawse.AppImage && ./Pawse.AppImage`. On Ubuntu 22.04 and newer you may need `libfuse2` (`sudo apt install libfuse2`, or `libfuse2t64` on 24.04). If it fails with a sandbox error on Ubuntu 24.04+, use the `.deb` instead.
- **.deb:** `sudo apt install ./Pawse.deb`, then open **Pawse** from your app menu.
- On Wayland desktops, "always on top" and the floating widgets may not stay above other windows.

---

## Updates

Pawse checks for updates by itself (shortly after it opens, then every hour), and you can also check in **Settings → Check for Updates**:
- **Windows and Linux AppImage:** the update downloads in the background and installs when you close Pawse, or right away with **Restart & Update**.
- **macOS and Linux `.deb`:** Pawse shows a notification once per new version; its **Download** button opens the [Pawse website](https://trypawse.vercel.app), which offers the right installer. Install it over the old version. Your stats are kept.

---

## Your data and privacy

- Pawse needs **no account** and works **offline**.
- Your sessions and stats are stored **only on your computer**, in Pawse's app-data folder (`%APPDATA%\pawse` on Windows, `~/Library/Application Support/pawse` on macOS, `~/.config/pawse` on Linux).
- Pawse goes online only to check this GitHub page for a new version (automatically, shortly after it opens and then every hour) and when you open a link. It sends no personal data, and there is no tracking or analytics.
- Pawse also keeps a small log file (`logs/pawse.log` in the same folder) to help fix problems you report. It contains app events and errors, never your session history or personal details, and it never leaves your computer.
- Uninstalling the app does not delete that folder; delete it yourself if you want your stats gone.

---

## Help and feedback

- Found a bug or have an idea? [Open an issue](https://github.com/educ-jkescritor/Pawse-Releases/issues) and include your operating system and Pawse version (**Settings → About**).
- Email: pawseapp.team@gmail.com
- Website: https://trypawse.vercel.app

---

## License

© 2026 Pawse. All rights reserved. Pawse is free to download and use; its code, characters, and artwork may not be copied, modified, or redistributed without permission. See **[LICENSE](LICENSE)**.

Pawse includes fonts, sounds, and open-source software made by others, used under their own licenses: see **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)**.
