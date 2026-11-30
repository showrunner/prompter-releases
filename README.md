# Scripto Prompter Helper releases

Downloads and auto-update feed for **Scripto Prompter Helper**, the desktop app that pushes scripts from [Scripto](https://scripto.live) to a teleprompter.

The source code lives in the private [`showrunner/prompter`](https://github.com/showrunner/prompter) repo. This repo holds only the built installers. CI publishes them here so the app can download them without a GitHub login.

## Download

Get the newest version from **[Latest release](https://github.com/showrunner/prompter-releases/releases/latest)**.

| Platform | File |
| --- | --- |
| macOS (Apple Silicon and Intel) | `Scripto-Prompter-Helper-<version>-universal.dmg` |
| Windows (64-bit) | `Scripto-Prompter-Helper-<version>-x64.exe` |

Files named `Scripto-Staging-Prompter-Helper-*` connect to Scripto's staging environment and are for internal testing only.

### macOS: first launch

The Mac app is not signed yet, so macOS blocks it the first time you open it. Right-click (or Control-click) the app in Applications, choose **Open**, then click **Open** again in the dialog. You only need to do this once.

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

## Publishing a release (maintainers)

Don't upload files here by hand. Releases are made from the `prompter` repo:

```sh
npm version patch   # or minor / major; creates the vX.Y.Z tag
npm run release     # pushes main and the tag
```

The `Test & Build` workflow in `prompter` builds the app on macOS and Windows and creates the release here, using the `RELEASES_TOKEN` secret. A tag with a hyphen, such as `v1.5.0-beta.1`, is published as a prerelease. Installed apps don't update to prereleases.

## Support

Report problems to Scripto support or through [help.scripto.live](https://help.scripto.live). Issues are not tracked in this repo.
