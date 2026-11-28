# Maintaining releases

Releases are produced by `scripts/release-direct.sh` in the (private) app repository.
It builds the **StackDock Direct** target (Developer ID, no sandbox, Sparkle), notarizes it,
creates a GitHub release here and prepends an entry to `appcast.xml`.

## One-time setup (per Mac)

1. **Notarization credentials** — create an app-specific password at
   <https://account.apple.com> → Sign-In and Security → App-Specific Passwords, then:

   ```sh
   xcrun notarytool store-credentials stackdock-notary \
     --apple-id <your-apple-id> --team-id 3WSK38FPS3
   ```

2. **Sparkle signing key** — the private key lives in the login Keychain (Sparkle account
   `stackdock`). Back it up somewhere safe (password manager), **never** commit it:

   ```sh
   <DerivedData>/SourcePackages/artifacts/sparkle/Sparkle/bin/generate_keys --account stackdock -x stackdock-sparkle-private.key
   ```

   Losing it means existing users can no longer receive updates.
   Public key (in the app's Info.plist): `O8rLBow3m0sDbGtc8AXgMFJOvUCIwSz8sS6vAjmrP5w=`

3. This repo must be cloned next to the app repo as `stackdock_releases/`
   (or set `RELEASES_DIR`).

## Each release

1. In the app repo, bump `MARKETING_VERSION` (e.g. `1.1.0`) **and**
   `CURRENT_PROJECT_VERSION` (integer, must increase) in `project.yml`.
2. Write `release-notes/<version>.md` here (Markdown; shown in the update dialog and on the
   GitHub release).
3. Run `scripts/release-direct.sh` from the app repo
   (`DRY_RUN=1` first to build/notarize without publishing).

## Layout

| Path | Purpose |
|---|---|
| `appcast.xml` | Sparkle feed, read by the app at `raw.githubusercontent.com/.../main/appcast.xml` |
| `release-notes/` | Notes per version |
| `PRIVACY.md` | Privacy policy (linked from the app's About tab) |
| Releases | `StackDock-<version>.dmg` + `StackDock.dmg` (stable "latest" download link) |
