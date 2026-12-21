# TypeRight for Mac

[한국어 사용 설명서](README.ko.md) · [Download TypeRight 0.3.1](https://github.com/roypark0520/typeright/releases/download/v0.3.1/TypeRight-0.3.1-macOS-arm64.zip) · [Release notes](https://github.com/roypark0520/typeright/releases/tag/v0.3.1)

**App updates** · Install this version manually once. Then go to Settings → Updates to check for and install signed updates. The app checks GitHub daily while running. Automatic installation is off by default.

**Choose the keyboard each app opens with.** Start a chat in Korean, switch to English in a spreadsheet, and return to the keyboard you last used in Mail. If you switch languages yourself, TypeRight respects your choice until you leave the app.

**Apple Silicon · macOS 26 or later · English and Korean interface**

## TypeRight in action

[![Animation of the input badge switching from Korean to English as you move from chat to a spreadsheet](media/type-en.gif)](https://github.com/roypark0520/typeright/raw/refs/heads/main/media/type-en.mp4)

[Download the 28-second tour · MP4](https://github.com/roypark0520/typeright/raw/refs/heads/main/media/type-en.mp4)

| Pick your input sources | See the active keyboard |
|---|---|
| ![General settings with three menu bar icons and two input sources](images/settings-en.png) | ![Language badge preview, location, duration and colors](images/badge-en.png) |

## Install

1. Download **[TypeRight-0.3.1-macOS-arm64.zip](https://github.com/roypark0520/typeright/releases/download/v0.3.1/TypeRight-0.3.1-macOS-arm64.zip)**. The archives GitHub labels “Source code” contain the guides and screenshots only.
2. Unzip the file and move **TypeRight.app** to Applications. If you are updating, quit the previous copy first.
3. Open TypeRight. Look for the language icon in the menu bar. Settings opens on first launch.

> **First launch** · TypeRight 0.3.1 is signed with Developer ID and notarized by Apple. The notarization ticket is attached to the app. Quit the previous copy before replacing it in Applications.

To check the archive, run `shasum -a 256 ~/Downloads/TypeRight-0.3.1-macOS-arm64.zip` in Terminal and compare the result with [SHA256SUMS.txt](https://github.com/roypark0520/typeright/releases/download/v0.3.1/SHA256SUMS.txt).

## Set up your first rule

1. In **Settings → General**, choose two different macOS input sources for **Native language** and **English**. If a keyboard is missing, use **Open Keyboard Settings → Text Input → Edit** to add it, then click **Check Again**.
2. Switch to the app you want to configure. Click the TypeRight menu icon and choose **On App Switch**, or go to **Settings → App Rules → Add App**.
3. Leave the app and return to test the rule. Switching windows within the same app keeps your manual choice.

| Rule | When you enter the app |
|---|---|
| Your native language | Selects your chosen native keyboard. Changing it in General updates all rules of this kind. |
| English | Selects your English keyboard. |
| Last used | Restores the last confirmed input source for this app. On the first visit it keeps the current keyboard. |
| Ignore | Skips automatic switching and hides the badge. |
| No rule | Keeps the current keyboard and follows the general badge preference. |

## Customize the indicators

- **General** offers Keycap, Globe and Switch arrows. **◇** means another input source is active. **?** means the current source could not be read.
- **Language Badge** places a short indicator beside the text cursor, near the pointer or at screen center. Choose a duration from 0.2 to 3 seconds, keep it visible or turn it off. Adjust size, opacity and colors separately from the menu icon.
- **Hidden icon** · Reopen TypeRight from Finder or Spotlight to return to General. You can restore the icon, pause switching or quit there. Hiding the icon keeps app rules active.
- **Pause** suspends automatic changes and the badge. Rules resume the next time you enter an app. Open at login is optional and off by default.

## Privacy and compatibility

**macOS 27.3 compatibility** · Per-app switching works without full Mac control. If you want a badge beside the text cursor, review [Apple’s app control guide](https://support.apple.com/en-us/149699). Two dedicated test apps confirmed switching between ABC and 2-Set Korean, remembering the last input source, pausing and resuming. In a focus-change test with Luma 1.7.6, the new app kept its selected keyboard. Existing 0.3.1 users do not need to reinstall.

App switching works without Accessibility permission. Optional Accessibility access lets TypeRight query cursor geometry and identify secure fields where supported. The badge falls back to the pointer if the cursor is unavailable. It hides when secure input is detected.

Settings, app identifiers and last-used keyboard IDs stay on your Mac in `~/Library/Application Support/TypeRight/settings.json`. TypeRight does not read or edit typed text, record keystrokes, access the clipboard or upload activity. It switches keyboards and does not correct existing text.

Tested on macOS 27.2.1 and 27.3 with 2-Set Korean and ABC in dedicated test apps. macOS 26, other input methods and individual third-party apps have not been verified end to end. Document-specific keyboard settings can change the input source after you enter an app. TypeRight will not repeatedly force a switch.

To uninstall, turn off **Open TypeRight at login**, quit and remove the app. Keep the settings file to reuse your rules, or move it out of the folder to start fresh. To [report a problem](https://github.com/roypark0520/typeright/issues), include your macOS version, input sources and steps to reproduce. Omit private text and screenshots containing personal information.
