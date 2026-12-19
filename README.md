<p align="center">
  <img src="https://roachnet.org/assets/readme/homebrew-roachnet.png" width="100%" alt="RoachNet Brew, the Homebrew tap: brew install --cask roachnet.">
</p>

# RoachNet Brew

This is the Homebrew tap for [RoachNet](https://roachnet.org/), the Mac app for local AI, code, maps, media and your files that works offline. The cask installs the same release as the disk image, and your data stays put when you upgrade.

**roachnet 1.1.4** · Apple Silicon, macOS 14 or later · [Homebrew guide](https://roachnet.org/docs/get-started/homebrew/)

## Install

```sh
brew tap --force RoachWares/roachnet
brew install --cask roachnet
open ~/RoachNet/app/RoachNet.app
```

## What the cask does

The cask doesn't copy an app into `/Applications`. It runs RoachNet's own installer, the same one the Setup app uses:

1. It downloads `RoachNet-Setup-macOS.dmg` from the [RoachNet release](https://github.com/RoachWares/RoachNet/releases/latest) and checks it against the SHA-256 in the cask.
2. It puts RoachNet Setup in `~/RoachNet/setup` and runs the installer without a window, with the companion bridge turned off.
3. The app goes in `~/RoachNet/app` and your data in `~/RoachNet/storage`. If you already have data there, it's kept.

You only need the companion bridge if you want to pair a phone, and you can turn it on in the app when you do.

## Upgrade and remove

```sh
brew upgrade --cask roachnet
```

An upgrade runs the installer again over your current install and leaves `~/RoachNet/storage` alone.

```sh
# removes RoachNet Setup; the app and ~/RoachNet/storage stay
brew uninstall --cask roachnet
```

> [!WARNING]
> `brew uninstall --zap --cask roachnet` also moves `~/RoachNet` to the Trash, including your data and RoachNet's settings. If you want to keep your data, copy `~/RoachNet/storage` somewhere else first.

If `brew update` shows an error for `roachwares/roachnet`, run this once:

```sh
brew update-reset "$(brew --repo roachwares/roachnet)"
```

## About this repository

It holds one file, the cask at `Casks/roachnet.rb`, and it's updated with each RoachNet release.

## Help

Email [support@roachwares.org](mailto:support@roachwares.org). If it's a security problem, please email it instead of posting it anywhere public. The full docs are at [roachnet.org/docs](https://roachnet.org/docs/).

---

<sub>RoachNet is made by RoachWares LLC.</sub>
