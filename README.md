# RoomKit for Homebrew

Install [RoomKit Assistant](https://github.com/roomkit-live/roomkit-assistant) on an Apple silicon Mac running macOS 26 (Tahoe) or later. Uzu requires macOS 27 or later.

## Install

```sh
brew install --cask roomkit-live/tap/roomkit-assistant
```

Open **roomkit assistant** from Applications. The cask downloads the signed and notarized DMG from [GitHub Releases](https://github.com/roomkit-live/roomkit-assistant/releases) and checks its SHA-256 digest.

## Update

Quit RoomKit Assistant, then run the following commands.

```sh
brew update
brew upgrade --cask roomkit-assistant
```

## Remove

```sh
brew uninstall --cask roomkit-assistant
```

A regular uninstall keeps your settings, conversations and downloaded models. The optional `--zap` flag deletes those files.

For help, see the [installation guide](https://github.com/roomkit-live/roomkit-assistant#readme) or [report an issue](https://github.com/roomkit-live/roomkit-assistant/issues). The [cask template](https://github.com/roomkit-live/roomkit-assistant/blob/main/packaging/homebrew/roomkit-assistant.rb) lives in the app repository.
