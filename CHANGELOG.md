# Changelog

All notable changes to Torbo are listed here. The last digit of a version is its Android version code.

## [1.0.8] - 2026-12-26

### Library and search

- The open films in Discover are part of the app and no longer depend on a website
- Pictures that could not be loaded are requested again

## [1.0.7] - 2026-12-26

### Library and search

- Web search inside the app. The torrents on an open page are shown as one list with size and seeds
- A site can be added to the search from its own page
- Support for sites that list names only: the torrent is read from the page behind the name
- Sites that turn apps away open with the search words filled in
- A web address can be typed into the search box or shared to Torbo
- Pop-up windows are blocked, and cookies are deleted when a page is closed

## [1.0.6] - 2026-12-26

First public release.

### Transfers

- Downloads can be saved to an SD card or to any folder. If the card is removed, they wait and continue once it is back
- "Ready by" gives one download the speed it needs to be complete at a chosen time and reports early if that is not possible
- "Find out why" looks for the cause of a slow or stuck download and offers a fix
- Selection of one copy when a torrent contains the same film in several versions
- Warning before the storage is full, with a list of what can be removed
- Backup and restore of the whole list in one file
- Home screen widget and quick settings tile

### Library and search

- One search across the Internet Archive, Academic Torrents, Kiwix, FOSS Torrents and LinuxTracker
- Search pages can be added as sources of their own
- RSS feeds with filters that load new entries automatically
- Library with pictures taken from the films, series by season, and a list of started films
- Reader for EPUB, PDF, CBZ and text files

### Playback

- Playback while a download is still running
- Two subtitle tracks at the same time, and the meaning of a word from Wiktionary
- Detection of the opening sequence of a series
- Sound modes for quiet hours, voices and bass
- Repetition and export of a scene, and pictures of a frame
- Chromecast and DLNA

### Local sharing

- Transfer between two phones without an internet connection
- Transfer by QR code to any device with a browser
- Browser page for televisions and computers, protected by a PIN
- Synchronised playback on two or more phones

### Privacy

- Private folder behind fingerprint or screen lock
- Anonymous usage counts without any identifier. They can be switched off under Settings → Privacy & network

### Installation

- Updates are downloaded inside the app, compared with their published checksum, and installed after Android has asked for confirmation

[1.0.8]: https://github.com/codebyjosephdaniel/torbo/releases/tag/v1.0.8
[1.0.7]: https://github.com/codebyjosephdaniel/torbo/releases/tag/v1.0.7
[1.0.6]: https://github.com/codebyjosephdaniel/torbo/releases/tag/v1.0.6
