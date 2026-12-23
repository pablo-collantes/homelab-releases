# Homelab Terminal for Android: downloads

Signed builds of the Homelab Terminal app. The app finds new ones here and
updates itself.

## Install

1. On your phone or tablet, open the [latest release](https://github.com/pablo-collantes/homelab-releases/releases/latest)
   and download `homelab-….apk`.
2. Open it, and allow your browser to install apps if Android asks.
3. Open Homelab and add your hub.

**"App not installed"?** You have an older copy signed with a different key.
Uninstall it, install this one, and add your hub again. Later updates keep your data.

**On a Samsung and the install is blocked?** Turn off Auto Blocker in
Settings > Security and privacy.

## Update

Tap **Update** when the app says there's a new version, or go to
**Settings > App** in the app. The app closes to finish; open it again. Google Play
Protect may offer to scan it first.

## What's in a release

- `homelab-<version>.apk`: the app
- `update.json`: its version, size, SHA-256 and signing certificate
- `update.json.sig`: signature of `update.json`. The app checks both before
  installing, and ignores a release that doesn't match.
