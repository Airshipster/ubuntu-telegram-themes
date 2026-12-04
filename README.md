# Ubuntu Telegram Themes

An unofficial combined collection of Ubuntu-style themes for Telegram Android and Telegram Desktop. Android and Desktop themes come from separate upstream projects, which are credited below.

GitHub marks the Android theme repository as this repository's parent. The contents here are a combined Android and Desktop collection, not an Android-only package.

[README of the original Android repository](https://github.com/shensven/ubuntu-telegram-android-theme/blob/master/README.md)

## Included themes

- Android Light: [Ubuntu-Android-Complete.attheme](themes/Android/Ubuntu-Android-Complete.attheme)
- Telegram Desktop Light: [UbuntuLight1-34-Complete.tdesktop-theme](themes/Desktop/UbuntuLight1-34-Complete.tdesktop-theme)
- Telegram Desktop Dark: [UbuntuDark2-01-Complete.tdesktop-theme](themes/Desktop/UbuntuDark2-01-Complete.tdesktop-theme)

The root `background.png` is the original Android theme preview, not its wallpaper. The Android wallpaper is embedded in the `.attheme` file.

## Theme previews

The screenshots are separate preview assets, not embedded in the theme packages. The Desktop theme archives contain their wallpaper and color settings; Telegram renders its apply dialog from the theme itself.

- **Android Light** — [`previews/android-light.png`](previews/android-light.png), copied from the Android upstream's `background.png` preview.
- **Telegram Desktop Light** — [`previews/desktop-light.png`](previews/desktop-light.png), from the [upstream preview](https://github.com/michaelkisiel/ubuntu-light-telegram-theme/blob/master/UbuntuLightScreenshot.png).
- **Telegram Desktop Dark** — [`previews/desktop-dark.png`](previews/desktop-dark.png), from the [upstream preview](https://github.com/michaelkisiel/ubuntu-dark-telegram-theme/blob/master/UbuntuDarkScreenshot.png).

### Android Light

![Android Light theme preview](previews/android-light.png)

### Telegram Desktop Light

![Telegram Desktop Light theme preview](previews/desktop-light.png)

### Telegram Desktop Dark

![Telegram Desktop Dark theme preview](previews/desktop-dark.png)

## Coverage and changes

The table compares unique color assignments in each upstream source with the packaged theme. Counts are keys, not the number of values whose colors were changed.

| Theme | Upstream keys | Added keys | Packaged keys |
| --- | ---: | ---: | ---: |
| Android Light | 149 | 726 | 875 |
| Telegram Desktop Light | 398 | 179 | 577 |
| Telegram Desktop Dark | 462 | 31 | 493 |

- Android UI accents were checked against Telegram's current [ThemeColors.java](https://github.com/TelegramMessenger/Telegram-Android/blob/master/TMessagesProj/src/main/java/org/telegram/ui/ActionBar/ThemeColors.java). The earlier 45-key retuning keeps Ubuntu aubergine for file-picker tiles and Ubuntu accents for links, location and sticker actions, player controls, and active audio progress; semantic status, avatar, chart, and call colors remain distinct.
- Android's newer glass navigation tabs now use a pale apricot selected surface and saturated Ubuntu-orange text instead of the default blue. The overly dark search-section surface and dialog top surface were changed to light neutrals; dialog action labels use the stronger Ubuntu orange.
- Incoming and outgoing Android reaction chips use the same gray background and charcoal text, with white text when selected.
- Android and Desktop Light use matching near-white outgoing message bubbles, white media play icons, charcoal audio titles, Ubuntu-orange active audio, and a soft apricot inactive waveform. Android's unread voice dot also uses Ubuntu orange.
- Desktop Light shared-media tabs use a pale apricot selected background, an apricot label, and gray inactive labels to match Android. Telegram Desktop exposes these through shared theme keys, so the text-color change also affects secondary labels and light-button text elsewhere in the client.
- Desktop Light's near-white outgoing bubble color applies to outgoing text and media messages alike; Telegram Desktop does not expose a separate theme key for only audio/file bubble backgrounds.
- Both Desktop variants use Ubuntu orange for message links.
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
