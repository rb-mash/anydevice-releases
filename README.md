# AnyDevice releases

Installers and update feeds for AnyDevice. This repo holds binaries only; there is no source code here.

## Download the latest version

| Platform | Download | First run |
| --- | --- | --- |
| Windows 10 / 11 | [AnyDevice-win-Setup.exe](https://github.com/rb-mash/anydevice-releases/releases/latest/download/AnyDevice-win-Setup.exe) | If SmartScreen warns, choose **More info → Run anyway**. It updates itself after that. |
| macOS (Apple silicon) | [AnyDevice-macOS.dmg](https://github.com/rb-mash/anydevice-releases/releases/latest/download/AnyDevice-macOS.dmg) | Drag AnyDevice to Applications, then right-click it and choose **Open** the first time. |
| Android | [AnyDevice-Android.apk](https://github.com/rb-mash/anydevice-releases/releases/latest/download/AnyDevice-Android.apk) | Open it on the phone and allow installs from your browser. |

Release notes and earlier versions are under [Releases](https://github.com/rb-mash/anydevice-releases/releases).

The builds aren't code-signed or notarized yet, so Windows and macOS show one warning on first install.

## For maintainers

Releases are made by the scripts in `scripts/release/` in the source repo (see `docs/releasing.md` there). Each
release carries fixed asset names, so the links above always serve the newest stable version:

- `AnyDevice-win-Setup.exe`, the `*-full.nupkg` / delta packages and `releases.win.json`: the Windows installer and the
  Velopack feed that installed copies update from
- `AnyDevice-macOS.dmg`, `AnyDevice-Android.apk`
- `latest.json`: the version, plus each platform's URL and sha256, read by the apps' update checks

Don't rename or delete assets on a published release: installed copies depend on them.
