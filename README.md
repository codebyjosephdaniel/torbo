<div align="center">

<img src=".github/assets/icon.svg" width="112" height="112" alt="Torbo icon">

# Torbo

BitTorrent client for Android with a built-in player, a media library and direct transfer between phones.

[![Release](https://img.shields.io/github/v/release/codebyjosephdaniel/torbo?style=flat-square&label=release&color=5b7f1a)](https://github.com/codebyjosephdaniel/torbo/releases/latest)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3d4248?style=flat-square)](#requirements)
[![Architecture](https://img.shields.io/badge/arch-arm64--v8a-3d4248?style=flat-square)](#requirements)

[Website](https://torbo.org) · [User guides](https://torbo.org/guides/) · [Changelog](CHANGELOG.md) · [Issues](https://github.com/codebyjosephdaniel/torbo/issues)

</div>

<p align="center">
  <img src=".github/assets/torrents.webp" width="24%" alt="List of torrents">
  <img src=".github/assets/details.webp" width="24%" alt="Details of a download">
  <img src=".github/assets/library.webp" width="24%" alt="Library">
  <img src=".github/assets/search.webp" width="24%" alt="Search results">
</p>

## About

Torbo is a BitTorrent client for phones and tablets. The transfer engine is [libtorrent](https://www.libtorrent.org) 2, the interface is written in Kotlin with Jetpack Compose. It is free of charge and works without an account.

This repository provides the release builds with their checksums, the changelog and the issue tracker. The source code is not part of it.

## Features

#### Transfers

- Magnet links, `.torrent` files, RSS feeds with filters and a watch folder
- BitTorrent v1, v2 and hybrid torrents, DHT, PeX, local peer discovery, µTP, UPnP and NAT-PMP
- File selection and priorities, sequential download, tags, limits for each download
- Rules for Wi-Fi, mobile data per day, charging, battery level and hours of the day
- Storage on the phone, on SD cards or in any folder
- Creation of torrents, backup and restore of the whole list

#### Playback

- Video and audio start while the download is still running
- Two subtitle tracks at the same time, adjustable size and timing
- Chromecast and DLNA, picture-in-picture, playback speed, sleep timer
- Detection of the opening sequence of a series

#### Library and search

- Films, series, music, books and pictures in one library, with a reader for EPUB, PDF, CBZ and text
- Search across the Internet Archive, Academic Torrents, Kiwix, FOSS Torrents and LinuxTracker, and in search pages added by the user
- Web pages open inside the app, with the torrents on them as one list

#### Local sharing

- Transfer between two phones over Wi-Fi or a hotspot, without an internet connection
- Transfer by QR code to any device with a browser
- Browser page for televisions and computers in the home network, protected by a PIN
- Synchronised playback on several phones

#### Privacy and security

- Inspection of the file list before a download starts, with a stop for disguised programs
- VPN-only mode, SOCKS5 and HTTP proxies, enforced encryption, anonymous mode
- Private folder behind fingerprint or screen lock

## Requirements

| | |
|---|---|
| Android | 8.0 (API level 26) or newer |
| Processor | 64-bit ARM (`arm64-v8a`) |
| Package name | `org.torbo.app` |

## Installation

1. Download the APK from the [latest release](https://github.com/codebyjosephdaniel/torbo/releases/latest) or from [torbo.org](https://torbo.org).
2. Open the file on the phone. Android asks once whether the browser may install apps.

Torbo looks for new versions on torbo.org and lists the changes. An update is downloaded in the app, compared with its published checksum, and installed after Android has asked for confirmation.

### Verifying a download

Every release contains a `SHA256SUMS.txt`. All versions are signed with the same certificate:

```
SHA-256  74:64:08:39:59:CB:DF:A9:50:74:66:C7:06:26:B0:C8:39:80:25:04:C7:70:1B:99:7E:69:5F:72:0E:55:2D:35
```

```sh
apksigner verify --print-certs Torbo-<version>.apk
```

## Permissions

| Permission | Used for | Requested |
|---|---|---|
| Notifications | Progress and finished downloads; also keeps transfers running in the background | At the first start |
| Storage | Saving to `Download/Torbo` on Android 10 and older | On these versions only |
| All files access | Folders outside `Download` and `Documents` | When such a folder is chosen |
| Install unknown apps | Installing updates of Torbo | Before the first update |
| Battery optimisation | Transfers while the screen is off | Optional |
| Nearby Wi-Fi devices | Opening a local network for a transfer. Never used for the location | When that function is used |

Contacts, location, camera and microphone are not accessed.

## Documentation

- [Getting started](https://torbo.org/guides/getting-started)
- [All guides](https://torbo.org/guides/)
- [Troubleshooting](https://torbo.org/guides/troubleshooting)

## Support

- Problems and suggestions: [issue tracker](https://github.com/codebyjosephdaniel/torbo/issues)
- Security: see [SECURITY.md](SECURITY.md)
- E-mail: [support@torbo.org](mailto:support@torbo.org)

## Legal

Torbo does not host, index or distribute content. Users are responsible for having the right to download and share what they choose.

[Terms of use](https://torbo.org/terms) · [Privacy policy](https://torbo.org/privacy) · [Third-party notices](THIRD_PARTY_NOTICES.md)

© 2026 Torbo
