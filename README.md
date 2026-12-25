# Velora OS updates

Velora OS is its own operating system for normal PCs, written from scratch: the kernel, the
desktop and the apps. This repository holds its releases and update files. The source code is
not public.

**[Join the Discord](https://discord.gg/MFvY7f74P7)** for news, help and bug reports, or see it in
action on the [website](https://veloraosweb.vercel.app).

![The Velora desktop with widgets](images/desktop.jpg)

## Where it stands

Velora is an early beta. It has started from a USB stick on a real desktop PC (Ryzen 5 5600,
RTX 4060). Most testing still happens in an emulator, so expect rough edges.

**What's in it**

- A desktop with windows, a dock, widgets, your own wallpaper and light or dark mode
- Files, Notes, Terminal, Browser, Music, Calculator, Clock, Settings and a small app store
- Velora AI, which can open apps, use the screen and search the web with your own API key
- Velora Shield, which checks files and programs
- Some Windows programs and older games

**What doesn't work yet**

- Most Wi-Fi cards. Only the Realtek RTL8821CE works so far. With any other card, use a network cable.
- Graphics card drivers. The screen works, but 3D games that need the card don't.
- The NVIDIA test driver (Settings > Devices) only wakes the card, there is no 3D yet. It can still freeze or restart the PC, so save your work first. It needs 0.9.16 or newer.
- Newer Windows games, and online games with anti-cheat
- Some modern websites, and video in the browser

![Velora AI using the Settings app](images/velora-ai.jpg)

## Download

The first public beta is out: **[download Velora OS](https://github.com/veloralol/velora-updates/releases/latest)**.
It runs from a USB stick, so what's on your PC stays as it is. The steps are on the release page.

Velora is made with help from Claude.

## How updates work

Velora looks at `manifest.txt` in this repository, tells you when there is a new version, and
waits for you to install it in Settings > Velora Update.

The list is signed. Velora checks the signature and every file before it installs anything, and
refuses files that were changed. The version you had stays on the disk, so you can go back.

## Follow along

TikTok: [@getveloraos](https://www.tiktok.com/@getveloraos)

© Velora OS. All rights reserved.
