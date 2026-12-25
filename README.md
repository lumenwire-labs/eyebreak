<img src="images/icon.png" width="96" alt="">

# EyeBreak

A Mac menu bar app that reminds you to rest your eyes, and waits until your call is over.

**[Download the latest version](https://github.com/lumenwire-labs/eyebreak/releases/latest)** · macOS 13 or later, Apple silicon and Intel · Free beta

![The break screen: "Rest your eyes" with a countdown ring](images/break.png)

## What it does

- Reminds you to look away every 10 to 60 minutes, for 20 seconds to 5 minutes. The default is the 20-20-20 rule: every 20 minutes, look at something 20 feet away for 20 seconds.
- Holds breaks while your mic or camera is in use.
- Covers all your displays during a break. You can skip or snooze any break.
- Restarts the timer if you've been away from the Mac for 5 minutes.

<img src="images/settings.png" width="460" alt="EyeBreak settings">

## Install

1. Open `EyeBreak.dmg` and drag EyeBreak to Applications.
2. Open EyeBreak. macOS will block it the first time, because this beta isn't notarized by Apple.
3. Go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway**.

EyeBreak lives in the menu bar and has no Dock icon. Look for the eye. Later versions install from inside the app.

## Privacy

There's no account and no tracking. EyeBreak asks macOS whether the mic or camera is in use, but never opens them. It goes online only to check for and download updates, which are hosted on GitHub. You can turn off automatic checks in Settings.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/lumenwire-labs/eyebreak/issues).

EyeBreak is free during the beta. A later version will probably be a one-time purchase of about $4.99, with no subscription.

This repo hosts downloads and feedback. The app's source code isn't public. EyeBreak uses [Sparkle](https://sparkle-project.org) for updates.
