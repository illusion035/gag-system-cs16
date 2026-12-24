# CS 1.6 Gag System – AMXX Plugin with MySQL

**English** | [Български](README.bg.md)

Gag players in **chat, voice or both** on your Counter-Strike 1.6 server. Gags are stored in MySQL and matched by SteamID and IP, so reconnecting or changing name doesn't help.

**Free, with the source code (`.sma`) included.**

<p align="center">
  <a href="https://codestrike.store/resource/amxx-gag-system-for-counter-strike-16"><img src="https://img.shields.io/badge/Download-Free%20on%20CodeStrike.STORE-2563EB?style=for-the-badge" alt="Download for free on CodeStrike.STORE"></a>
  <img src="https://img.shields.io/badge/AMX%20Mod%20X-1.9%2B-22C55E?style=for-the-badge" alt="AMX Mod X 1.9 or newer">
  <img src="https://img.shields.io/badge/Version-1.2.1-8B5CF6?style=for-the-badge" alt="Version 1.2.1">
</p>

<p align="center">
  <a href="https://codestrike.store/resource/amxx-gag-system-for-counter-strike-16"><img src="https://codestrike.store/uploads/resources/amxx-gag-system-for-counter-strike-16_1765328059.png" alt="GAG System Plugin for Counter-Strike" width="640"></a>
</p>

> This repository holds the documentation only. The plugin files are on the [product page](https://codestrike.store/resource/amxx-gag-system-for-counter-strike-16); the download is free and needs a free account.

---

## ✨ Features

- **Gag types** – chat, voice or both
- **Temporary or permanent gags**, with your own reasons and durations
- **Bad word filter** – automatic gag for forbidden words, with a bypass flag for admins
- **Progressive punishment** – repeat offenders get longer gags
- **Safe for non-Steam servers** – players with shared LAN IDs never share one gag
- **Admin immunity** by flag
- **HUD timer** that shows gagged players the time left
- **Works with your website** – changes in the database apply on the next round
- **No server freezes** – gagging and checks run in the background
- **Logs, sounds and coloured menus**
- **Cyrillic / UTF-8** names and reasons

## 📸 Screenshots

| Choose a player | Choose a duration | Choose the type |
|:---:|:---:|:---:|
| ![Player menu](https://codestrike.store/uploads/resources/amxx-gag-system-for-counter-strike-16_gallery_4_1765577962.png) | ![Duration menu](https://codestrike.store/uploads/resources/amxx-gag-system-for-counter-strike-16_gallery_5_1765577962.png) | ![Gag type menu](https://codestrike.store/uploads/resources/amxx-gag-system-for-counter-strike-16_gallery_7_1765577962.png) |

![Chat messages after a gag](https://codestrike.store/uploads/resources/amxx-gag-system-for-counter-strike-16_gallery_3_1765577962.png)

## 📋 Requirements

- AMX Mod X **1.9 or newer** with the **MySQL** module enabled
- **ReAPI**
- **CromChat**
- MySQL or MariaDB database

## 🚀 Installation

1. [Download the plugin](https://codestrike.store/resource/amxx-gag-system-for-counter-strike-16)
2. Upload `ILLUSION_GagSystem.amxx` to `addons/amxmodx/plugins/` and add it to `plugins.ini`
3. Upload the sound files to `sound/gagsystem/`
4. Start the server once, so `configs/gagsystem.ini` is created
5. Fill in your database settings there and restart the server

The database tables are created automatically.

## 🎮 Commands

| Command | What it does |
|---|---|
| `amx_gagmenu` | Opens the gag menu |
| `amx_gag <user> [minutes] [reason] [type]` | Gags a player; only the name is required |
| `amx_ungag <player>` | Removes a gag |
| `amx_gaginfo <player>` | Shows the details of a gag |
| `amx_gaglist` | Lists all active gags |
| `amx_cleangags` | Removes all gags |
| `/gagstatus` or `/mygag` | Shows players their own gag and the time left |

Except for the menu, admin commands also work from the server console and rcon.

```
amx_gag John
amx_gag John 60 spamming in chat
amx_gag John 0 advertising 2
```

`0` minutes is permanent. The type is the last number: `0` chat, `1` voice, `2` both.

## 🔗 Links

- [Download, full documentation and changelog](https://codestrike.store/resource/amxx-gag-system-for-counter-strike-16)
- [More CS 1.6 plugins](https://codestrike.store/resources/cs16-amxx-plugins)

Made by **illusion @ [CodeStrike.STORE](https://codestrike.store)**
