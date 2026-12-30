<div align="center">
  <img src="assets/logo.png" alt="Pawse app icon: Tux the cat on blue" width="128" />
  <h1>Pawse</h1>
  <p><strong>A cozy Pomodoro timer with pixel-art cat companions.</strong><br/>Focus with Tux, Ginger, or Void. Free for Windows, macOS, and Linux.</p>

  <!-- Add with the v1.0.0 release (before it they show "no releases"):
  <a href="https://github.com/educ-jkescritor/Pawse-Releases/releases/latest"><img alt="Latest version" src="https://img.shields.io/github/v/release/educ-jkescritor/Pawse-Releases?label=version&color=35A6F1"></a>
  <a href="https://github.com/educ-jkescritor/Pawse-Releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/educ-jkescritor/Pawse-Releases/total?color=35A6F1"></a>
  -->
  <img alt="Platforms: Windows, macOS, Linux" src="https://img.shields.io/badge/platforms-Windows%20%7C%20macOS%20%7C%20Linux-35A6F1">
  <img alt="Works offline, no account" src="https://img.shields.io/badge/works-offline%2C%20no%20account-35A6F1">

  <p>
    <a href="https://github.com/educ-jkescritor/Pawse-Releases/releases/latest"><strong>Download</strong></a> ·
    <a href="https://trypawse.vercel.app">Website</a> ·
    <a href="#faq-and-troubleshooting">FAQ</a> ·
    <a href="https://github.com/educ-jkescritor/Pawse-Releases/issues/new/choose">Report a bug</a> ·
    <a href="https://trypawse.vercel.app/privacy">Privacy</a> ·
    <a href="https://trypawse.vercel.app/terms">Terms</a>
  </p>

  <img src="assets/screenshots/timer-tuxedo.png" alt="Tux sipping coffee during a 25-minute focus session" width="230" />
  <img src="assets/screenshots/timer-orange.png" alt="Ginger asleep during a 15-minute focus session" width="230" />
  <img src="assets/screenshots/timer-black.png" alt="Void reading a book with a red aura during a 50-minute focus session" width="230" />
</div>

## What is Pawse?

Pawse is a desktop Pomodoro timer: work in focused sessions, take short breaks, and earn a long break after four sessions. A pixel-art cat keeps you company, reacts to how your sessions go, and can be petted during breaks.

| Companion | Focus / short break / long break | Style |
| :--- | :--- | :--- |
| **Tux** | 25 / 5 / 20 min | The classic Pomodoro, calm and steady |
| **Ginger** | 15 / 3 / 12 min | Short sprints for busy days |
| **Void** | 50 / 10 / 40 min | Long, deep focus |

## Features

- **A cat that talks back:** during breaks your companion cheers your progress, notices streaks, personal bests and comebacks, and says hello on holidays.
- **Crash recovery:** Pawse saves your progress every second, so after an unexpected shutdown you can usually continue where you left off.
- **Strict Mode:** lock pausing and skipping once a session starts.
- **Stats and streaks:** daily focus time, weekly activity, streaks, and personal bests.
- **Widgets:** a small floating timer, or a cat-only companion for your desk.
- **Auto-start:** start breaks and focus sessions automatically.
- **Private by design:** works offline, no account, and your sessions and stats stay on your computer.

<p align="center">
  <img src="assets/screenshots/dashboard.png" alt="The dashboard: daily focus, current streak, top companion and a weekly chart" width="560" /><br/>
  <img src="assets/screenshots/menu.png" alt="Choosing a companion: Tux, Ginger or Void" width="190" />
  <img src="assets/screenshots/widget-cat-only.png" alt="The cat-only widget" width="170" />
  <img src="assets/screenshots/widget-timer-only.png" alt="The timer-only widget" width="170" />
</p>

> [!NOTE]
> Screenshots show sample data. Some artwork is still being finished and may look different in your version.

## Download

Get the file for your computer from the **[latest release](https://github.com/educ-jkescritor/Pawse-Releases/releases/latest)** (under **Assets**):

| Your computer | Download | Notes |
| :--- | :--- | :--- |
| **Windows 10 / 11** (64-bit) | [`PawseSetup.exe`](https://github.com/educ-jkescritor/Pawse-Releases/releases/latest/download/PawseSetup.exe) | Installer |
| **Mac** (Apple Silicon and Intel) | [`Pawse.dmg`](https://github.com/educ-jkescritor/Pawse-Releases/releases/latest/download/Pawse.dmg) | Preview. One file for every Mac |
| **Linux, any distribution** (64-bit) | [`Pawse.AppImage`](https://github.com/educ-jkescritor/Pawse-Releases/releases/latest/download/Pawse.AppImage) | Preview. Runs without installing |
| **Linux: Ubuntu, Debian, Mint** (64-bit) | [`Pawse.deb`](https://github.com/educ-jkescritor/Pawse-Releases/releases/latest/download/Pawse.deb) | Preview. Installs like a normal app |

The file names never change, so these links always download the newest version. By downloading or using Pawse you agree to the [Terms of Service](https://trypawse.vercel.app/terms) and the [license](LICENSE). The other files in a release (`latest*.yml`, `.blockmap`, `.zip`) are for the in-app updater; you don't need them.

> [!IMPORTANT]
> **Preview builds:** Windows is the tested platform for this release. The macOS and Linux builds work the same way but have not yet been tested on real machines. Please [report](https://github.com/educ-jkescritor/Pawse-Releases/issues/new/choose) anything that looks wrong.

### System requirements

| | Minimum |
| :--- | :--- |
| **Windows** | Windows 10 or 11, 64-bit |
| **macOS** | macOS 13 Ventura or newer, Apple Silicon or Intel |
| **Linux** | 64-bit; the AppImage needs `libfuse2` |
| **Disk space** | About 450 MB |

## Install

### Windows

1. Run `PawseSetup.exe`.
2. Pawse opens when the installation finishes, and gets a Start menu shortcut.

> [!WARNING]
> Windows may show **"Windows protected your PC"**. The installer isn't code-signed yet; this is not a virus warning. Click **More info**, then **Run anyway**.

### macOS

1. Open `Pawse.dmg` and drag **Pawse** into **Applications**.
2. Open Pawse from Applications.

> [!WARNING]
> The first time, macOS may say **"Pawse can't be opened"** or **"Apple could not verify Pawse"**, because the app isn't signed with an Apple Developer ID yet. Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.

Closing the window keeps Pawse in the Dock, like most Mac apps. To quit, press **Cmd+Q**.

### Linux

- **`.deb` (recommended on Ubuntu, Debian, Mint):** `sudo apt install ./Pawse.deb`, then open **Pawse** from your app menu.
- **AppImage:** `chmod +x Pawse.AppImage && ./Pawse.AppImage`

> [!TIP]
> On Ubuntu 22.04 and newer the AppImage may need `libfuse2` (`sudo apt install libfuse2`, or `libfuse2t64` on 24.04). If it stops with a sandbox error on Ubuntu 24.04 or newer, use the `.deb`.

## Updates

Pawse checks for updates by itself (shortly after it opens, then every hour), and you can also check in **Settings → Check for Updates**:

- **Windows and Linux AppImage:** the update downloads in the background and installs when you close Pawse, or right away with **Restart & Update**.
- **macOS and Linux `.deb`:** Pawse shows a notification once per new version; its **Download** button opens the [Pawse website](https://trypawse.vercel.app), which offers the right installer. Install it over the old version. Your stats are kept.

See what changed in each version on the **[Releases page](https://github.com/educ-jkescritor/Pawse-Releases/releases)**.

## Your data and privacy

- Pawse needs **no account** and works **offline**.
- Your sessions and stats are stored **only on your computer**, in Pawse's app-data folder: `%APPDATA%\pawse` on Windows, `~/Library/Application Support/pawse` on macOS, `~/.config/pawse` on Linux.
- The app goes online only to check this GitHub page for a new version (automatically, shortly after it opens and then every hour) and when you open a link. Like any web request, an update check shares your IP address and which build you use with GitHub; Pawse never attaches your sessions, stats or settings. The app has no tracking or analytics.
- Pawse also keeps a small log file (`logs/pawse.log` in the same folder) to help fix problems you report. It records app events and errors and is designed to leave out your session history and personal details. It never leaves your computer unless you send it to us.
- Uninstalling doesn't delete that folder: delete it yourself if you want your stats gone.

The full details, including how our website handles visits, are in the **[Privacy Policy](https://trypawse.vercel.app/privacy)**.

## FAQ and troubleshooting

<details>
<summary><strong>Windows says "Windows protected your PC".</strong></summary>

The installer isn't code-signed yet, so Windows SmartScreen doesn't recognize it. Click **More info → Run anyway**. Only download Pawse from this page or the [Pawse website](https://trypawse.vercel.app).
</details>

<details>
<summary><strong>macOS won't open Pawse.</strong></summary>

Open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to the message about Pawse. You only need to do this once per version.
</details>

<details>
<summary><strong>The Linux AppImage doesn't start.</strong></summary>

Install `libfuse2` (`libfuse2t64` on Ubuntu 24.04). If you see a sandbox error on Ubuntu 24.04 or newer, use `Pawse.deb` instead: it sets up the permission the AppImage can't.
</details>

<details>
<summary><strong>The widgets don't stay on top on Linux.</strong></summary>

On Wayland desktops, "always on top" and window positions are controlled by the desktop, not by apps. Pawse works normally, but the widgets may go behind other windows.
</details>

<details>
<summary><strong>Pawse closed unexpectedly. Did I lose my session?</strong></summary>

Usually not. Pawse saves your progress every second. Open it again and choose the same companion within 12 hours to continue; otherwise the time you focused is still added to your stats. No recovery can cover every case (for example a damaged disk), so keep backups of your computer if your stats matter to you.
</details>

<details>
<summary><strong>How do I start over or remove all my data?</strong></summary>

Close Pawse and delete its app-data folder (see [Your data and privacy](#your-data-and-privacy)). Pawse starts fresh the next time it opens. To remove Pawse completely, uninstall it and then delete that folder.
</details>

## Help and feedback

- **Found a bug?** [Report it](https://github.com/educ-jkescritor/Pawse-Releases/issues/new/choose): the form asks for your system and Pawse version (**Settings → About**).
- **Have an idea?** [Suggest a feature](https://github.com/educ-jkescritor/Pawse-Releases/issues/new/choose).
- **Prefer not to use GitHub?** Use the [contact form](https://trypawse.vercel.app/#contact) on our website, or email us.
- **Security problem?** Please don't post it publicly; see [SECURITY.md](SECURITY.md).
- **Email:** pawseapp.team@gmail.com · **Website:** https://trypawse.vercel.app

## About this repository

This repository hosts Pawse's **releases**, license and notices. Pawse's source code is private, so pull requests can't be accepted here; bug reports and ideas are very welcome in [Issues](https://github.com/educ-jkescritor/Pawse-Releases/issues).

## License

© 2026 PAWSE · Built by meowskrrt. All rights reserved.

Pawse is free to download and use on your own devices. Its code, characters, and artwork may not be copied, modified, or redistributed without permission. See the **[LICENSE](LICENSE)** and the **[Terms of Service](https://trypawse.vercel.app/terms)**, which also cover age requirements (13 and older) and beta versions.

Pawse includes fonts, sounds, and open-source software made by others, used under their own licenses: see **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)**.
