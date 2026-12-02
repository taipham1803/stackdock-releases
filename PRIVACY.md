# StackDock Privacy Policy

_Effective date: December 3, 2026_

StackDock is a macOS app made by an independent developer (Tai Pham). This policy explains
what the app does with your data. In short: **StackDock works on your Mac, has no ads or tracking, sends one anonymous usage
ping a day (which you can turn off), and the only personal data we ever receive is what you
give us when you buy Pro.**

## Data stored on your Mac

App groups, saved workspaces, sidebar layout and all preferences are stored locally in the
app's preferences on your Mac. We never receive this data. Uninstalling StackDock and
deleting its preferences removes it.

If you turn on **clipboard history** (off by default), the text, links and file paths you
copy are kept in a file only your user account can read
(`~/Library/Application Support/StackDock/clipboard.json`); copied images are kept in
memory until you quit. Copies from password managers and items apps mark as private are
never kept. Clipboard history never leaves your Mac.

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
3. **Anonymous usage statistics (on by default, can be turned off).** Once a day StackDock
   sends a small request to our own server (`stackdock-telemetry.harryp.workers.dev`,
   hosted on Cloudflare) so we can count how many people use the app. It contains only:
   a random install ID created on your Mac (not tied to you, your Mac or any account),
   the StackDock version and build, your macOS version, whether you have the downloaded or
   App Store version, and whether you use the free, trial or Pro version. The server stores
   the install ID only as a salted hash, keeps no IP addresses, and deletes records after
   about 13 months. Nothing about your apps, windows, files, clipboard or usage inside the
   app is sent. Turn it off in *Settings → General → Privacy*; turning it off also deletes
   the install ID from your Mac. Development builds never send it.

## Buying StackDock Pro

- **Downloaded version (website / GitHub):** purchases are processed by
  [Polar](https://polar.sh), our merchant of record. Polar collects your name, email,
  billing country and payment details to process the payment and handle taxes, under
  Polar's own privacy policy. We receive your name, email, country, order details and
  license key — never your card details.
- **Mac App Store version:** purchases are made through Apple. We only receive anonymous
  sales reports from Apple.

## License checks

When you activate Pro with a license key, and about once a week afterwards, StackDock sends
to Polar's license server (`api.polar.sh`): your **license key**, the **activation ID**, and
your **Mac's name** as the activation label (so you can recognise and remove devices in the
Polar customer portal). Nothing else about your Mac or your usage is sent.

The 1-day free trial is tracked locally on your Mac; nothing is sent for it.

## What we don't do

- No analytics beyond the anonymous daily ping above, and no crash reporting
- No advertising or tracking SDKs
- No account to create; we only know your name and email if you buy Pro
- We never sell or share your data

## Data retention and deletion

We keep purchase records (name, email, license key) for as long as needed to provide your
license and meet tax and accounting obligations. Email us to delete or export your data at
any time; data held by Polar or Apple can also be managed directly with them.

## Mac App Store version

If you got StackDock from the Mac App Store, it does not contact GitHub for updates;
Apple delivers them. Apple may provide us aggregated, anonymized App Store statistics
(installs, crash rates) under Apple's privacy policy.

## Children

StackDock is not directed at children under 13. We do not knowingly collect personal information from children.

## Changes

If this policy changes, the new version will be published here with a new effective date.
The history of every change is visible in this repository's commit log.

## Contact

Questions: taipham1803@gmail.com
