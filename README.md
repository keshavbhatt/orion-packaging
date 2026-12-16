<p align="center"><img src="icon.png" alt="Orion" width="128"></p>

# Orion: watch torrents while they download, on Linux

Orion is a BitTorrent client with a video player inside. Open a magnet link or a torrent file, or
search many sites at once, and press play: Orion fetches the part you are watching first, so there
is no need to wait for the download to end.

<p align="center">
  <a href="https://snapcraft.io/orion-desktop"><img src="screenshots/badges/snap-store.png" alt="Get it from the Snap Store" height="56"></a>
  <a href="https://flathub.org/apps/com.ktechpit.orion"><img src="screenshots/badges/flathub.png" alt="Get it on Flathub" height="56"></a>
  <a href="https://github.com/keshavbhatt/orion-packaging/releases/latest"><img src="screenshots/badges/appimage.png" alt="Download as an AppImage" height="56"></a>
</p>

<!-- screenshots:lead:begin -->
![Watch torrents while they download](screenshots/store/01-home.png)

<p align="center">Home: go on at the same second where you stopped, with the next episode ready.</p>
<!-- screenshots:lead:end -->

## Install

### Snap Store

```sh
sudo snap install orion-desktop
```

Then start Orion from the applications menu, or run `orion-desktop`. The snap updates by itself.

### Flathub

```sh
flatpak install flathub com.ktechpit.orion
```

### AppImage

For a distribution without snap or Flatpak, download `orion-<version>-x86_64.AppImage` from the
[latest release](https://github.com/keshavbhatt/orion-packaging/releases/latest), then:

```sh
chmod +x orion-*-x86_64.AppImage
./orion-*-x86_64.AppImage
```

It needs nothing installed and runs on distributions from 2022 on (x86_64). It does not update
itself: download the new file when a release appears.

## Features

- **Play while it downloads:** video and music start in seconds, and a jump to any place in the
  film fetches that place next. The timeline shows what is already here.
- **A full player:** subtitles from the torrent, the film, a file or found online, fitted to the
  voices with one press; sound tracks, speed, chapters, zoom, brightness and colour; a small
  floating player; and a shortcut for everything, which you can change.
- **Play on a TV** with Chromecast or DLNA, with Orion as the remote.
- **Go on where you stopped,** at the same second, with the next episode made ready.
- **Search many sites at once,** with the number of people who really share each result checked
  for you, fakes hidden, and the best one to watch now pointed out. NSFW results are left out
  unless you ask for them.
- **Feeds and rules:** Orion checks the feeds you add, marks what is new, and downloads by itself
  what your rules ask for, such as each new episode of a show in 1080p.
- **Downloads your way:** choose the files before a download starts, set speed limits, also for
  certain hours, and let Orion stop before the disk is full. Each download says in words what it
  is doing, and why one is slow.
- **Share your own files** with a link or a torrent file.
- **Private when you want:** use one connection only, such as a VPN, or a proxy; a private mode
  that keeps no history; and a lock with a passcode.
- **Light and dark,** following your desktop, with larger text and controls when you want them.

<!-- screenshots:begin -->
| | |
|---|---|
| ![A full player for every film](screenshots/store/02-player.png)<br>A film playing while it downloads, with subtitles, sound tracks, chapters and speed. | ![A whole season, episode by episode](screenshots/store/03-torrent.png)<br>A season in one torrent: what you watched, what is here and what plays next. |
| ![Downloads that say what they do](screenshots/store/04-downloads.png)<br>Downloads, each in one line of words, and finished ones shared back. | ![New episodes download themselves](screenshots/store/05-feeds.png)<br>Feeds bring new items in, and your rules download them. |
| ![Light or dark, as your desktop is](screenshots/store/06-light.png)<br>Light and dark follow your desktop, with larger text when you want it. | |
<!-- screenshots:end -->

Please download and share only what you are allowed to. Some films that anyone may watch and
share are on the first page.

## Help and bugs

- [Guide](GUIDE.md): opening torrents, the player, downloads, search, feeds, settings and
  shortcuts.
- [Changes](CHANGELOG.md)
- Found a bug or miss something? [Open an issue](https://github.com/keshavbhatt/orion-packaging/issues).
  Report a problem, in the app's menu, opens one for you.

## Licence

Orion is free to download. It is proprietary software: see [LICENSE](LICENSE). It is built on
open-source components, listed in the app under About, Open-source notices.
