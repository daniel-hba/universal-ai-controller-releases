# Universal AI Controller — releases

Installers for **Universal AI Controller**, the macOS app that turns a MIDI pad
(SMC-PAD Pocket, Launchkey Mini) into a status light and remote for AI coding
agents. This repository holds only the published builds; the source code is
private.

**[Download the latest version](https://github.com/daniel-hba/universal-ai-controller-releases/releases/latest)**:
the universal `.dmg` runs on Apple Silicon and Intel Macs.

## First launch

The app is signed ad-hoc, without an Apple certificate, so macOS blocks the
first open:

1. Open the `.dmg` and drag the app to **Applications**.
2. **Right-click the app → Open → Open anyway.**
   If you only see "unable to verify", go to _System Settings → Privacy &
   Security_ and click **Open Anyway**.
3. Grant the permissions macOS asks for: **Accessibility** (to focus agent
   windows) and **Bluetooth** (for the SMC-PAD Pocket without a cable).

Alternative in Terminal:

```bash
xattr -dr com.apple.quarantine "/Applications/Universal AI Controller.app"
```

## Updates

From version 0.8.1 on, the app checks this repository when it opens and once
a day, and offers **Install and restart**. Your settings in `~/.config/uaic`
are kept. macOS may ask for the Accessibility permission again after an
update. Versions 0.8.0 and earlier need one manual install of a newer `.dmg`.
