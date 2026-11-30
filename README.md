# 🎥 Scripto Prompter releases

Downloads and auto-update feed for **Scripto Prompter Helper**, the desktop app that pushes scripts from [Scripto](https://scripto.live) to a teleprompter.

## Download

Get the newest version from **[Latest release](https://github.com/showrunner/prompter-releases/releases/latest)**.

| Platform | File |
| --- | --- |
| macOS (Apple Silicon and Intel) | `Scripto-Prompter-Helper-<version>-universal.dmg` |
| Windows (64-bit) | `Scripto-Prompter-Helper-<version>-x64.exe` |

Files named `Scripto-Staging-Prompter-Helper-*` connect to Scripto's staging environment and are for internal testing only.

## Updates

The app checks this repo for a newer release when it starts, every 4 hours after that, and when you choose **Help → Check for Updates…**.

- **Windows:** the update downloads in the background. You are asked to restart, or it installs the next time you quit.
- **macOS:** you are asked to download the new version, which opens its release page. Install the new `.dmg` over the old app. Updates will install on their own once the app is signed.

Versions 1.3.0 and older have no updater. Install 1.4.0 or newer by hand once.

## What's in a release

Each release has a production build and a staging build for each platform:

| File | Used for |
| --- | --- |
| `*.dmg`, `*.exe` | Installing by hand |
| `*-universal.zip` | macOS auto-update, used once the app is signed |
| `*.blockmap` | Downloading only the changed parts during an update |
| `latest.yml`, `latest-mac.yml` | Update feed for the production app |
| `staging.yml`, `staging-mac.yml` | Update feed for the staging app |

Do not rename or delete these files. Installed apps read the `.yml` files to find their update.

## Support

Report problems to Scripto support or through [help.scripto.live](https://help.scripto.live). Issues are not tracked in this repo.
