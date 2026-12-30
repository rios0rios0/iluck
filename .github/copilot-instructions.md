# Copilot Instructions for iLuck

## Project Overview

iLuck is a discontinued iOS slot machine game originally developed in **April 2012**. Players tap a **Play** button to spin a three-column `UIPickerView`, each column showing one of six tech company logos (Apple, Mac, Microsoft, Windows, Google, Android). The game detects a win when all three columns land on the same logo and plays audio feedback for both spins and wins.

**Development was discontinued on 2012-04-12.** The repository is preserved as a historical reference. No new features or bug fixes are expected; the primary use case is archival and retrospective exploration.

## Repository Structure

```
iluck/
├── .changes/unreleased/          # chlog changelog fragments
├── .github/
│   ├── CODEOWNERS                # @rios0rios0 owns every path
│   ├── copilot-instructions.md   # This file
│   ├── skills/code-review/       # Code-review skill
│   └── workflows/                # Claude review/mention and checks (rebase + changelog gate)
├── Build/
│   ├── iLuck.app/                # Pre-built application bundle (binary + assets)
│   └── iLuck.ipa                 # Packaged iOS application (sideloadable)
├── Imgs/
│   ├── Backgrounds/              # Background and splash screen PSD/PNG sources
│   ├── Buttons/                  # Button state images (normal / selected)
│   ├── Icons/                    # App icons in multiple sizes + PSD sources
│   └── PickerView/               # Tech company logo PNGs used in the slot columns
├── Project/
│   ├── {Default,Default@2x,Icon,Icon@2x}.png  # Launch images and app icons (referenced as ../ from the target)
│   ├── iLuck.xcodeproj/          # Xcode project file
│   └── iLuck/
│       ├── AppDelegate.{h,m}     # App entry point and window setup
│       ├── MasterViewController.{h,m}  # Core game logic (picker, win detection, audio)
│       ├── MainWindow.xib        # Interface Builder layout (picker + play button)
│       ├── main.m                # UIApplicationMain entry
│       ├── Play.wav              # Spin sound effect
│       ├── Winner.wav            # Win sound effect
│       └── *.png                 # Runtime image assets copied into the bundle
├── AGENTS.md                     # Shared agent instructions
├── CHANGELOG.md                  # Generated from .changes/ by chlog — do not edit
├── CLAUDE.md                     # Imports AGENTS.md
├── CONTRIBUTING.md               # Historical build notes
├── LICENSE
└── README.md
```

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Language | Objective-C (manual reference counting / MRC — **no ARC**) |
| Platform | iOS (iPhone), targeting iOS SDK 5.x |
| UI Framework | UIKit (`UIPickerView`, `UIButton`, `UIActionSheet`, `UIAlertView`) |
| Audio | AudioToolbox (`AudioServicesCreateSystemSoundID`, `AudioServicesPlaySystemSound`) |
| IDE / Build | Xcode 4.x with Interface Builder (XIB files) |
| RNG | `srandom(time(NULL))` + `random()` |

## Architecture and Design Patterns

- **MVC** — standard iOS MVC: `AppDelegate` bootstraps the window; `MasterViewController` owns all game state, UI outlets, and delegate callbacks.
- **Single-screen app** — one `UIViewController` subclass (`MasterViewController`) handles everything.
- **Manual Reference Counting (MRC)** — `retain`/`release`/`autorelease` used throughout; the only `@autoreleasepool` is the template one in `main.m`. The project file does not enable ARC; if a modern Xcode reports ARC errors, add `-fno-objc-arc` for this target.
- **Delegate-based UI** — `UIPickerViewDelegate` and `UIPickerViewDataSource` are both implemented on `MasterViewController`.
- **Delayed selectors** — `performSelector:withObject:afterDelay:` drives button re-enable and sound sequencing instead of timers or blocks.

## Key Source Files

### `Project/iLuck/MasterViewController.{h,m}`

The entire game loop lives here:

- `-Play:` — increments the attempt counter, disables the button, plays the spin sound, randomly selects a row for each of the three picker components, checks for a three-of-a-kind win, and schedules either `-PlaySoundWinner` or `-EnableButton` via `performSelector:afterDelay:`.
- `-PlaySoundWinner` — plays the winner sound, shows a `UIAlertView` with the attempt count, then schedules `-EnableButton`.
- `-EnableButton` — re-enables the Play button.
- `pickerView:viewForRow:forComponent:reusingView:` — returns a `UIImageView` populated from the column's `NSArray` of images (each column shares the same image set).
- `-More:` / `actionSheet:didDismissWithButtonIndex:` — "More Apps" / "About" action sheet.

### `Project/iLuck/AppDelegate.{h,m}`

App delegate whose `window` and `masterViewController` outlets are instantiated by `MainWindow.xib`; it only adds the controller's view to the window and makes it key.

## Build Instructions (Historical)

> **Note:** This project no longer builds with modern Xcode out of the box. The steps below reflect the original development environment.

1. Install **Xcode 4.x** (or a modern Xcode with legacy SDK support).
2. Open `Project/iLuck.xcodeproj`.
3. Set the active scheme to an **iOS Simulator** target.
4. If a modern Xcode reports ARC errors, add `-fno-objc-arc` to *Build Settings → Other C Flags* for the `iLuck` target.
5. Press **Cmd+R** to build and run.

A pre-built `.ipa` and `.app` bundle are available in `Build/` and can be used directly without compiling.

## CI/CD

There is no build or deployment pipeline configured for this repository. The project is archived and no automated builds or tests exist. Three workflows call reusable workflows in `rios0rios0/pipelines`: `.github/workflows/claude-review.yaml` (on pull requests) and `.github/workflows/claude-mention.yaml` (on comments, reviews, and issues) — the shared Claude review and `@claude` mention flows, needing the `CLAUDE_CODE_OAUTH_TOKEN` secret — and `.github/workflows/checks.yaml` (the shared rebase and changelog gate, on pull requests).

## Development Workflow

Since the project is archived, typical workflow is read-only exploration. If modifications are needed for historical research:

1. Open `Project/iLuck.xcodeproj` in Xcode.
2. Make source changes in `Project/iLuck/`.
3. Build with **Cmd+B**; run with **Cmd+R** against an iOS Simulator.
4. There are no unit tests — all verification is manual via the Simulator.

## Coding Conventions

- **MRC everywhere** — always balance `retain`/`release`; no `__strong` or `__weak`, and no `@autoreleasepool` beyond the existing one in `main.m`.
- **IBOutlet / IBAction** — UI connections are declared with `IBOutlet` and `IBAction` keywords and wired in Interface Builder (XIB).
- **`@synthesize`** — property accessors are generated with `@synthesize` (pre-`@property` auto-synthesis era).
- **Naming** — variables are prefixed with their type abbreviation (e.g., `int_attempts`, `NSArrayColum1`, `UIButtonGo`) — this is the existing convention in the codebase.
- **No ARC, no blocks, no modern Objective-C literals** — the codebase predates these features; keep changes consistent with the 2012 style.

## Common Tasks

| Task | How |
|------|-----|
| Run the app | Open `Project/iLuck.xcodeproj` → select a Simulator → Cmd+R |
| Inspect compiled binary | `Build/iLuck.app/iLuck` (ARM slice) |
| Install on a device (historical) | Sideload `Build/iLuck.ipa` with Xcode Organizer or a third-party tool |
| Change picker images | Replace PNGs in `Project/iLuck/` (and `Imgs/PickerView/` for source assets) |
| Add a new tech logo | Add the PNG to `Project/iLuck/` and to *Copy Bundle Resources*; in `-viewDidLoad` load it with `imageNamed:`, then create (and release) a `UIImageView` for it inside the loop and add it to the single `initWithObjects:` list — one loop builds all three columns, and win detection compares row indices so it needs no change |

## Troubleshooting

- **"ARC forbids explicit message send of 'release'"** — Add `-fno-objc-arc` to the compiler flags for the target (the project uses MRC intentionally).
- **Picker shows blank rows** — Verify that all image files are included in the *Copy Bundle Resources* build phase.
- **No sound on Simulator** — AudioToolbox system sounds are muted on some Simulator configurations; test on a physical device or check the Simulator's audio settings.
- **Build fails on modern Xcode** — The project was created with Xcode 4; open the project and let Xcode migrate the project format, then address any deprecation errors (most `UIAlertView`/`UIActionSheet` APIs were deprecated in iOS 8).

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
