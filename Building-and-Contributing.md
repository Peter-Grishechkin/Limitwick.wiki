## Requirements

- A Mac with Apple Silicon and macOS 13 or later (14 or later to run the widget).
- Xcode Command Line Tools (`xcode-select --install`). Full Xcode is not needed: the build calls `swiftc` directly, there is no Xcode project.
- Network access on the first build: `build.sh` downloads Sparkle 2.10.1 and Lottie 4.5.2 from their GitHub releases and checks their SHA-256.

## Build and run

```sh
git clone https://github.com/Peter-Grishechkin/Limitwick.git
cd Limitwick
./build.sh
open build/Limitwick-Development.app
```

### Development and release builds

| | Development (default) | Release |
| --- | --- | --- |
| Command | `./build.sh` | `LIMITWICK_BUILD_CONFIGURATION=release ./build.sh` |
| Output | `build/Limitwick-Development.app` | `build/Limitwick.app` |
| Bundle ID | `local.limitwick.development` | `local.limitwick.app` |
| Widget data | `Application Support/Limitwick/Widget-Development/` | `Application Support/Limitwick/Widget/` |
| Sessions file | `sessions-development.json` | `sessions.json` |
| Optimised | No | Yes (`-O`) |

The development build runs next to the installed app without touching its settings, widgets or sessions. The release build shares identifiers with the installed app; `build.sh` unregisters it after building so WidgetKit keeps using the installed copy. Do not publish a development build.

`LIMITWICK_BUILD_NUMBER=<n> ./build.sh` sets a distinct build number, which makes WidgetKit reload a changed widget.

Both builds are signed ad hoc (`codesign --sign -`).

## Tests

```sh
./Tests/run.sh
```

There is no XCTest target. Each test file in `Tests/` is compiled with `swiftc` together with the sources it covers and run as a small executable:

| Test | Covers |
| --- | --- |
| `ClaudeTests.swift` | Parsing the Claude Code `/usage` JSON and screen, against the fake CLI in `Tests/fake-claude` |
| `QuotaTests.swift` | Codex app-server protocol, CLI lookup and reset texts, against `Tests/fake-codex` |
| `RefreshCoordinatorTests.swift` | Refresh scheduling and back-off |
| `NoticeServiceTests.swift` | Low-quota and reset alerts |
| `SessionTests.swift` | Session store, history parsing, what each tile shows (`SessionLook`) |
| `SessionMascotTests.swift` | Every outfit in every pose stays inside the frame and keeps the face visible |
| `CardTests.swift` | The shared quota card |
| `WidgetSnapshotTests.swift` | Widget snapshot files, release and development paths |
| `ActivityTests.swift` | Hook event handling and the menu bar indicator |
| `activity-hooks-tests.py` | The Python hook and setup scripts |

`run.sh` runs `build.sh` first if the development app with Lottie is missing. GitHub Actions runs the same script on every push to `main` and on pull requests (`.github/workflows/tests.yml`, runner `macos-26`).

## README images

```sh
./scripts/render-screenshots.sh
```

All images in `docs/images` are rendered from the app's own SwiftUI views with fixed demo data by `scripts/ReadmeScreenshots.swift`, not taken as screenshots. The animated `sessions.png` and `office.png` are APNGs assembled with `ffmpeg`; other PNGs are compressed with `oxipng` when it is installed. Without `ffmpeg` the existing `sessions.png` and `office.png` are kept. The wiki links to the same images.

## App icon

The source is `Resources/icon/AppIcon.svg`. `scripts/make-icon.sh` renders it to `Resources/AppIcon.icns` (needs macOS 14 or later).

## Contributing

1. Open an [issue](https://github.com/Peter-Grishechkin/Limitwick/issues) first for anything larger than a small fix, so the approach can be agreed on.
2. Branch from `main`: `feat/<short-name>` or `fix/<short-name>`.
3. Keep the change focused. The panel, Picture-in-Picture window and widgets share one SwiftUI card (`Sources/QuotaCard.swift`); change it there, not in three places.
4. Run `./Tests/run.sh` and `./build.sh`, and try the development build.
5. If the change is visible, re-render the README images.
6. Open a pull request against `main` describing what changed and how you checked it.

Issues and pull requests are in English. Do not include tokens, account IDs or personal paths in logs and screenshots.

Merging to `main` does not ship anything to users. Users get a change only with a release; see [Releasing](Releasing).
