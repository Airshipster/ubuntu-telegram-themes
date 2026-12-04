# Ubuntu Telegram Themes

An unofficial combined collection of Ubuntu-style themes for Telegram Android and Telegram Desktop. Android and Desktop themes come from separate upstream projects, which are credited below.

GitHub marks the Android theme repository as this repository's parent. The contents here are a combined Android and Desktop collection, not an Android-only package.

[README of the original Android repository](https://github.com/shensven/ubuntu-telegram-android-theme/blob/master/README.md)

## Included themes

- Android Light: [Ubuntu-Android-Complete.attheme](themes/Android/Ubuntu-Android-Complete.attheme)
- Telegram Desktop Light: [UbuntuLight1-34-Complete.tdesktop-theme](themes/Desktop/UbuntuLight1-34-Complete.tdesktop-theme)
- Telegram Desktop Dark: [UbuntuDark2-01-Complete.tdesktop-theme](themes/Desktop/UbuntuDark2-01-Complete.tdesktop-theme)

The root `background.png` is the original Android theme preview, not its wallpaper. The Android wallpaper is embedded in the `.attheme` file.

## Coverage and changes

The table compares unique color assignments in each upstream source with the packaged theme. Counts are keys, not the number of values whose colors were changed.

| Theme | Upstream keys | Added keys | Packaged keys |
| --- | ---: | ---: | ---: |
| Android Light | 149 | 726 | 875 |
| Telegram Desktop Light | 398 | 179 | 577 |
| Telegram Desktop Dark | 462 | 31 | 493 |

- Android UI accents were checked against Telegram's current [ThemeColors.java](https://github.com/TelegramMessenger/Telegram-Android/blob/master/TMessagesProj/src/main/java/org/telegram/ui/ActionBar/ThemeColors.java). This pass retuned 45 Android color assignments: file and folder picker backgrounds now use Ubuntu aubergine instead of Telegram's default blue, yellow, and green category colors; links, location and sticker actions, player controls, and active audio progress use the Ubuntu accent; neutral icons use gray or charcoal. Semantic status, avatar, chart, and call colors remain distinct.
- Incoming and outgoing Android reaction chips use the same gray background and charcoal text, with white text when selected.
- Both Desktop variants use Ubuntu orange for message links. Desktop Light uses a dark foreground for selected shared-media tabs, keeping the label readable on the apricot highlight.
- The Android upstream publishes one light `.attheme` file. Its direct GitHub fork has the same original theme file; no separate Ubuntu Dark Android variant was found.
- The Android wallpaper bytes remain embedded in the theme. Desktop Light and Dark packages retain separate upstream attribution.

## Install

**Android:** Open `Ubuntu-Android-Complete.attheme` in Telegram, review the preview, and apply it.

**Telegram Desktop:** Open the desired `.tdesktop-theme` file in Telegram Desktop or select it from Settings > Chat Settings > Choose from file, review the preview, and apply it.

## Sources and credits

- Android Light: [shensven/ubuntu-telegram-android-theme](https://github.com/shensven/ubuntu-telegram-android-theme).
- Desktop Light: [michaelkisiel/ubuntu-light-telegram-theme](https://github.com/michaelkisiel/ubuntu-light-telegram-theme). Its README credits [MasterGroosha](https://github.com/MasterGroosha/telegram-soliddark-theme) for the original source code.
- Desktop Dark: [michaelkisiel/ubuntu-dark-telegram-theme](https://github.com/michaelkisiel/ubuntu-dark-telegram-theme).
- Telegram Desktop profile-tab colors: [info.style](https://github.com/telegramdesktop/tdesktop/blob/dev/Telegram/SourceFiles/info/info.style).

This project is not affiliated with Telegram, Ubuntu, Canonical, or the upstream authors. Upstream rights and licenses continue to apply to their respective work. This repository does not grant a new license over upstream material; consult the linked sources for their terms.
