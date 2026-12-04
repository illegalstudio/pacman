<p align="center">
  <img src="assets/logo-mark.svg" alt="illegalstudio pacman repository logo" width="130">
</p>

<h1 align="center">illegalstudio &middot; pacman</h1>

<p align="center">
  <em>An Arch Linux repository that keeps itself up to date.</em>
</p>

<p align="center">
  <a href="https://github.com/illegalstudio/pacman/stargazers"><img src="https://img.shields.io/github/stars/illegalstudio/pacman?style=flat-square&logo=github&logoColor=white&label=stars&color=FFCC00" alt="Stars"></a>
  <a href="https://github.com/illegalstudio/pacman/commits/main"><img src="https://img.shields.io/github/last-commit/illegalstudio/pacman?style=flat-square&logo=github&logoColor=white&label=last%20sync&color=FFCC00" alt="Last sync"></a>
  <a href="https://illegalstudio.github.io/pacman/"><img src="https://img.shields.io/badge/pacman-repository-FFCC00?style=flat-square&logo=archlinux&logoColor=white" alt="Pacman repository"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/illegalstudio/pacman?style=flat-square&color=FFCC00" alt="License: MIT"></a>
  <a href="https://opensource.nahi.me"><img src="https://img.shields.io/badge/open%20source-nahi.me-FFCC00?style=flat-square&logo=firefoxbrowser&logoColor=white" alt="opensource.nahi.me"></a>
</p>

<p align="center">
  <strong>x86_64 &middot; Synced from GitHub Releases &middot; Served from GitHub Pages &middot; Zero maintenance</strong>
</p>

<p align="center">
  A binary Arch Linux repository for illegalstudio's packages, living at
  <a href="https://illegalstudio.github.io/pacman/">illegalstudio.github.io/pacman</a>.
  Nothing is added by hand: when a project publishes a release, this repository
  downloads the <code>.pkg.tar.zst</code>, rebuilds the pacman database and
  republishes Pages on its own.
</p>

<p align="center">
  <a href="https://opensource.nahi.me"><strong>More open source</strong></a>
</p>

---

## Install

Add this at the bottom of `/etc/pacman.conf`:

```ini
[illegalstudio]
SigLevel = Optional TrustAll
Server = https://illegalstudio.github.io/pacman/$arch
```

`$arch` is expanded by pacman: the repository serves **x86_64** and **aarch64**.

Then install what you need. `-Syu` refreshes the databases and upgrades the
system in the same transaction; a bare `-Sy` would leave Arch in an unsupported
partial-upgrade state.

```bash
sudo pacman -Syu <package>
```

Updates arrive like any other package, with `pacman -Syu`.

> Packages are unsigned, hence `SigLevel = Optional TrustAll`. Only the latest
> version of each package is kept here; older ones stay available in each
> project's GitHub releases.

## Packages

<!-- packages:start -->
| Package | Version | Architecture | Description |
| --- | --- | --- | --- |
| [`context`](https://github.com/illegalstudio/context) | `0.3.1-1` | `aarch64` | Deterministic, explainable context packs for coding tasks |
| [`context`](https://github.com/illegalstudio/context) | `0.3.1-1` | `x86_64` | Deterministic, explainable context packs for coding tasks |
| [`darkbox`](https://illegal.studio/en/products/darkbox) | `3.0.1-1` | `aarch64` | Offline inspection and verification of Darkbox project archives |
| [`darkbox`](https://illegal.studio/en/products/darkbox) | `3.0.1-1` | `x86_64` | Offline inspection and verification of Darkbox project archives |
| [`folia`](https://github.com/illegalstudio/folia-releases) | `0.1.1-1` | `aarch64` | A tactile digital library and reader for your own EPUB and PDF books |
| [`folia`](https://github.com/illegalstudio/folia-releases) | `0.1.1-1` | `x86_64` | A tactile digital library and reader for your own EPUB and PDF books |
| [`gleaner`](https://github.com/illegalstudio/gleaner) | `0.4.5-1` | `aarch64` | A moodboard for links, images and videos |
| [`gleaner`](https://github.com/illegalstudio/gleaner) | `0.4.5-1` | `x86_64` | A moodboard for links, images and videos |
| [`lazyagent`](https://lazyagent.dev) | `0.16.2-1` | `aarch64` | Monitor all your coding agent sessions from the desktop or terminal |
| [`lazyagent`](https://lazyagent.dev) | `0.16.2-1` | `x86_64` | Monitor all your coding agent sessions from the desktop or terminal |
| [`reelmux`](https://opensource.nahi.me) | `0.1.1-1` | `aarch64` | Edit MP4 tracks, subtitles, metadata and artwork on Linux |
| [`reelmux`](https://opensource.nahi.me) | `0.1.1-1` | `x86_64` | Edit MP4 tracks, subtitles, metadata and artwork on Linux |
<!-- packages:end -->
