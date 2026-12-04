# Ubuntu Telegram Themes (Android Fork)

This repository is a fork of [shensven's Ubuntu theme for Telegram Android](https://github.com/shensven/ubuntu-telegram-android-theme). The original Android files remain at the repository root. This fork adds updated theme packages and Ubuntu-style themes for Telegram Desktop from their separate upstream repositories.

[README of the original Android repository](https://github.com/shensven/ubuntu-telegram-android-theme/blob/master/README.md)

## Themes

- Android Light: [Ubuntu-Android-Complete.attheme](themes/Android/Ubuntu-Android-Complete.attheme)
- Telegram Desktop Light: [UbuntuLight1-34-Complete.tdesktop-theme](themes/Desktop/UbuntuLight1-34-Complete.tdesktop-theme)
- Telegram Desktop Dark: [UbuntuDark2-01-Complete.tdesktop-theme](themes/Desktop/UbuntuDark2-01-Complete.tdesktop-theme)

The `background.png` at the repository root is the upstream preview image, not the Android wallpaper. The original gradient wallpaper is embedded in both Android theme files.

## Changes

- The updated Android package contains 875 unique color entries. Fifty-seven newer interface colors were aligned with the Ubuntu palette, including reaction chips, active controls, and links. Incoming and outgoing reaction chips use the same gray palette; error, success, and other semantic status colors remain distinct.
- Both Desktop variants use Ubuntu orange for normal and selected message links. Desktop Light and Dark remain separate variants from their respective upstream repositories; other semantic status colors remain distinct.
- The Android source provides one light `.attheme` file. No separate Android Dark variant was found in the source repository or its direct fork, so this repository does not claim to include one.
- Theme packaging and color updates in `themes/` were prepared with Codex at the repository owner's request.

## Install

Open the `.attheme` file in Telegram on Android, review the preview, and apply it. Open a `.tdesktop-theme` file in Telegram Desktop and apply it from the theme preview.

## Sources and Credits

- Android Light: [shensven/ubuntu-telegram-android-theme](https://github.com/shensven/ubuntu-telegram-android-theme). The upstream README is linked above.
- Desktop Dark: [michaelkisiel/ubuntu-dark-telegram-theme](https://github.com/michaelkisiel/ubuntu-dark-telegram-theme).
- Desktop Light: [michaelkisiel/ubuntu-light-telegram-theme](https://github.com/michaelkisiel/ubuntu-light-telegram-theme). Its README credits [MasterGroosha](https://github.com/MasterGroosha/telegram-soliddark-theme) for the original source code.

This project is not affiliated with Telegram, Ubuntu, Canonical, or the upstream authors. Upstream rights and licenses continue to apply to their respective work. No new license over upstream material is granted by this repository.
