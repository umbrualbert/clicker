# Clicker — Samsung TV Remote for iPhone

A remote for Samsung Smart TVs (Tizen 2016+). Talks to the TV directly over your home network — no cloud, no Samsung account, no SmartThings.

Built on [dcwfz9/clicker](https://github.com/dcwfz9/clicker).

## Install (GitHub Actions build → AltStore)

### 1. Add your Apple credentials as GitHub Secrets

Go to **Settings → Secrets and variables → Actions** in this repo and add:

| Secret | Value | Where to find it |
|--------|-------|-----------------|
| `DEVELOPMENT_TEAM` | Your 10-character Apple Team ID | [developer.apple.com/account](https://developer.apple.com/account) → Membership Details |
| `BUNDLE_ID` | A unique ID like `com.albert.clicker` | Make it up — must be unique to you |

> A free Apple ID works. No paid developer account needed for AltStore sideloading.

### 2. Trigger a build

Push any change to `main`, or go to **Actions → Build Clicker IPA → Run workflow**.

The build takes ~8 minutes on a macOS-15 runner (free GitHub tier).

### 3. Download the IPA

Once the workflow passes, go to the run → **Artifacts → Clicker-IPA** → download the zip → extract `Clicker.ipa`.

### 4. Install via AltStore

1. Install [AltStore](https://altstore.io) on your iPhone (free, no jailbreak)
   - On Mac: download AltServer, connect iPhone via USB, install AltStore from AltServer menu bar
2. In AltStore on your iPhone: tap **+** → pick `Clicker.ipa`
3. Done. AltStore re-signs the app automatically every 7 days when your phone is on the same WiFi as the AltServer Mac.

### 5. First launch

- Both your iPhone and Samsung TV must be on the same WiFi network
- The TV appears automatically via Bonjour discovery
- First connection: a prompt appears on the TV screen — accept it with your physical remote
- The TV issues a token; future connections are silent

## What it does

- D-pad, volume, channels, mute, play/pause
- Text input (send search queries from your keyboard)
- Launch Netflix, YouTube, etc. directly
- Finds the TV automatically; follows it when its IP changes
- Optional Home Assistant fallback for power-on

## Customise

Edit `Clicker/` SwiftUI sources on this machine, push to `main`, the action rebuilds the IPA automatically.
