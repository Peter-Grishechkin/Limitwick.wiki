This page is for maintainers. Merging into `main` ships nothing: users get a change only when a release is published **and** `appcast.xml` on `main` lists it.

## Version numbers

Tags have the form `vMAJOR.MINOR.PATCH`. The version in `Info.plist`, the tag and the release title must match.

| Bump | When | Example |
| --- | --- | --- |
| PATCH | Fixes and small improvements, no new features | `v2.7.0` → `v2.7.1` |
| MINOR | A new feature or a visible step, compatible | `v2.7.1` → `v2.8.0` |
| MAJOR | A change that breaks compatibility or changes how the app works | `v2.8.0` → `v3.0.0` |

Fetch tags first (`git fetch --tags origin`) so the next number is based on the latest release.

## Steps

1. **Check `main`.** Build and test the whole of `main`, not just the last feature: `./Tests/run.sh`.
2. **Build the release app** and test that exact app:

   ```sh
   LIMITWICK_BUILD_CONFIGURATION=release ./build.sh
   ```

   Never publish `Limitwick-Development.app`.
3. **Create the archive**, keeping the framework symlinks and leaving out extended attributes. macOS adds attributes such as `com.apple.provenance` to the built files; with `--sequesterRsrc` they would end up in the ZIP as `__MACOSX/._*` entries.

   ```sh
   ditto -c -k --norsrc --noextattr --keepParent build/Limitwick.app Limitwick-<version>-macOS-Apple-Silicon.zip
   ```

   Check that `zipinfo -1 Limitwick-<version>-macOS-Apple-Silicon.zip | grep -c '\._'` prints 0 and that `codesign --verify --deep --strict` passes on the app unpacked from the ZIP.

4. **Publish the GitHub release** with that ZIP. The notes must have a non-empty `## Changes` section in Markdown: Sparkle shows it in the update window.

   ```sh
   gh release create v<version> Limitwick-<version>-macOS-Apple-Silicon.zip --title "Limitwick <version>" --notes-file notes.md
   ```

5. **Sign the appcast entry** once the release and its archive are public:

   ```sh
   ./scripts/prepare-appcast.sh <version> Limitwick-<version>-macOS-Apple-Silicon.zip
   ```

   The script checks that the published asset matches the local ZIP, signs the archive with Sparkle's `sign_update` and the `limitwick-updates` EdDSA key from the login Keychain, turns the release's `## Changes` section into HTML (`scripts/release-changes.py`) and adds the item to `appcast.xml`.
6. **Commit and push `appcast.xml` to `main`.** From this moment installed apps see the update.
7. **Verify** the published feed and, if possible, update from a previous Sparkle-enabled version.

## Signing key

- The private key lives only in the macOS login Keychain under the account `limitwick-updates` (until 1.13.1: `codex-bar-updates`). Never commit it.
- Keep a secure backup. The app is signed ad hoc, so there is no Developer ID to fall back on if the key is lost: installed apps would stop accepting updates.

## Special cases

- **Pre-releases** (`v2.8.0-rc1`, `gh release create --prerelease`) let you test downloading and opening the archive on another Mac. `prepare-appcast.sh` accepts only `X.Y.Z`, so a pre-release never reaches the appcast and cannot test auto-update.
- **Updates from 1.x.** 2.0 changed the bundle ID. `prepare-appcast.sh` marks every 2.x item as informational for apps below 2.0.0: they show a notice with a link to the release instead of installing it.
- **1.4.2 and older** have no Sparkle; they need a manual upgrade.
- **Urgent fixes** go out as a PATCH release from a `fix/` branch without waiting for the next planned release.
