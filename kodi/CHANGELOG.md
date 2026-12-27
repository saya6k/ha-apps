# Changelog

## [0.2.1](https://github.com/saya6k/ha-app-kodi/releases/tag/v0.2.1)

## What's Changed

## Bug Fixes

* fix(kodi): add a font with Korean characters for subtitles (#3) @saya6k

## Maintenance

* ci: autolabel on pull_request instead of pull_request_target (#2) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-kodi/compare/v0.2.0...v0.2.1

## [0.2.0](https://github.com/saya6k/ha-app-kodi/releases/tag/v0.2.0)

**Back up the app before updating.** The first start moves Kodi's settings to `/app_configs/<repository>_kodi`; going back to 0.1.0 needs a backup from before the update.

- Backups now hold the settings and the library, but not the add-ons and skins themselves: install those again after a restore.
- The settings folder holds passwords in plain text and can be opened through apps such as Samba.

## What's Changed

## New Features

* feat(kodi): keep the settings in app_config and add-ons out of the backup (#1) @saya6k

**Full Changelog**: https://github.com/saya6k/ha-app-kodi/compare/v0.1.0...v0.2.0

## [0.1.0](https://github.com/saya6k/ha-app-kodi/releases/tag/v0.1.0)

First release: Kodi 21.3 on the HDMI output of a Raspberry Pi 5 running Home Assistant OS. Experimental.

- HEVC hardware decoding up to 4K; H.264 is decoded in software, because the Pi 5 has no H.264 decoder.
- HDMI audio with AC-3 passthrough. Kodi takes the HDMI card from Home Assistant while it runs and gives it back when it stops.
- HDMI-CEC, so an add-on such as `script.cec.control` can switch the TV on and off while Kodi keeps running.
- Control from the Home Assistant Kodi integration over the password-protected web server.
- Runs with protection mode on, without full hardware access.

Known limits:

- Tested on one Pi 5 with a 1080p SDR TV. 4K and HDR output are untested.
- USB remotes and keyboards are untested. Their key presses may also reach the Home Assistant OS console, which needs no login.
- If the TV changes refresh rate slowly, a video can occasionally stay at 00:00. Stop it and play it again.

