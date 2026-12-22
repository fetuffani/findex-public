<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
    <img src="assets/logo.png" alt="Findex" width="420">
  </picture>
</p>

Instant file search for Linux and Windows. Type, and see matching files from your whole disk on every
keystroke. Search syntax follows *Everything* (wildcards, `ext:`, `size:`, `dm:`, regex, content search,
pinyin and more).

## Download

Builds are published on **[Releases](https://github.com/fetuffani/findex-public/releases)**. Verify downloads
against `SHA256SUMS`.

| System | File |
|---|---|
| Windows x86_64 (most PCs) | `findex-<version>-windows-x86_64.zip` |
| Windows ARM64 | Planned, not available yet |
| Linux x86_64 (most PCs) | `findex-<version>-linux-x86_64.tar.gz` |
| Linux ARM64 | `findex-<version>-linux-arm64.tar.gz` |
| macOS | Planned, not available yet |

The last public build is a 0.1.0 test build. Development continues on the next version: see the
**[Changelog](https://github.com/fetuffani/findex-public/wiki/Changelog)** for everything added since. The
wiki documents the upcoming version.

### Quick start

1. Unzip anywhere (for example `C:\Program Files\findex` or `~/findex`).
2. Run `findex-gui` and start typing. It indexes your drives in the background and saves the index, so the
   next start is instant. Running the `findexd` indexer service is optional.

> Builds are not code-signed yet: Windows may warn about an unknown publisher. Click
> *More info → Run anyway*.

## Highlights

- Results on every keystroke from millions of files; low-priority background indexing; live updates.
- Search tabs, a Filters and Bookmarks sidebar, Everything-style menus, Options dialog, shortcuts editor,
  run history, tray icon and
  global hotkeys.
- Result columns for size, dates, attributes, type, owner, hashes, media and document properties;
  thumbnail layouts.
- Content search inside documents (PDF, Office, OpenDocument, EPUB and text).
- Disk usage view with treemap, growth history and scan comparison.
- Command-line search, a built-in HTTP server and remote search from the desktop app.
- English and Portuguese (Brazil) interface; more languages can be added.

## Documentation

The **[wiki](https://github.com/fetuffani/findex-public/wiki)** covers installation, search syntax, the
desktop app, command line, configuration and the HTTP server.

## Problems and suggestions

[Report a bug or suggest a feature](https://github.com/fetuffani/findex-public/issues/new/choose), in English or
Portuguese.

## About

Created by [fetuffani](https://github.com/fetuffani). findex is free to use. Its source code is not public at the
moment: this repository holds the downloads, the documentation and the issue tracker.

[About findex](https://github.com/fetuffani/findex-public/wiki/About) ·
[Support findex](https://github.com/fetuffani/findex-public/wiki/Donate) ·
[Updating](https://github.com/fetuffani/findex-public/wiki/Updating)

<a href="https://slint.dev"><img src="assets/made-with-slint.png" alt="Made with Slint" height="80"></a>
