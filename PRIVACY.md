# StackDock Privacy Policy

_Effective date: November 28, 2026_

StackDock is a macOS app made by an independent developer (Tai Pham). This policy explains
what the app does with your data. In short: **everything stays on your Mac, except the
few network requests listed below — and none of them go to us.**

## Data stored on your Mac

App groups, saved workspaces, sidebar layout and all preferences are stored locally in the
app's preferences on your Mac. We have no server and never receive this data. Uninstalling
StackDock and deleting its preferences removes it.

## System permissions

StackDock only asks for a permission when you request it in **Settings → App Permissions**.

| Permission | Used for | Leaves your Mac? |
|---|---|---|
| Accessibility | Focusing, raising and arranging app windows | No |
| Screen Recording | Live thumbnails of windows when you hover an app | No — images are kept in memory only, never saved or sent |
| Automation (Apple Events) | Dock management and media controls (e.g. Music) | No |

CPU, memory, disk, GPU and per-app network statistics are read from macOS on your Mac and
are never transmitted.

## Network requests

StackDock makes network requests only in these cases:

1. **Update checks (downloaded version only).** About once a day, and when you choose
   *Check for Updates*, the app downloads the update feed from GitHub
   (`raw.githubusercontent.com`), and downloads updates from `github.com`. GitHub receives
   your IP address and the app version, as with any web request. No other information
   about you or your Mac is sent. Automatic checks can be turned off in *Settings → About*.
2. **AI usage widget (optional, off until you set it up).**
   - *Claude:* if you enable it, StackDock reads the Claude Code sign-in token already stored
     on your Mac and sends it **only to Anthropic** (`api.anthropic.com`,
     `platform.claude.com`) to fetch your own usage limits.
   - *Cursor:* if you enable it, StackDock sends your Cursor session token **only to Cursor**
     (`cursor.com`) to fetch your own plan usage.
   These tokens stay on your Mac and are never sent anywhere else. The responses are shown
   in the sidebar and not stored or shared.

## What we don't do

- No analytics, telemetry or crash reporting
- No advertising or tracking SDKs
- No account, and no collection of names, emails or contacts
- We never sell or share data — we don't have any

## Mac App Store version

If you got StackDock from the Mac App Store, it does not contact GitHub for updates;
Apple delivers them. Apple may provide us aggregated, anonymized App Store statistics
(installs, crash rates) under Apple's privacy policy.

## Children

StackDock is not directed at children under 13 and collects no personal information.

## Changes

If this policy changes, the new version will be published here with a new effective date.
The history of every change is visible in this repository's commit log.

## Contact

Questions: taipham1803@gmail.com
