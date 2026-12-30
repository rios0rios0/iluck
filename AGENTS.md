# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Codex, Cursor, GitHub Copilot) when working with code in this repository.

## Status

iLuck is a **discontinued** iOS slot-machine game (last worked on 2012-04-12), preserved as a historical reference. No new features or fixes are expected; work here is archival, read-only exploration. See `README.md` for gameplay and `CONTRIBUTING.md` for the historical build note. `.github/copilot-instructions.md` covers the same ground for GitHub Copilot.

## Architecture

- Single-screen UIKit app. `Project/iLuck/MasterViewController.{h,m}` is the whole game: it acts as the `UIPickerView` delegate/dataSource, owns all state, and implements win detection and audio. `MainWindow.xib` (the `NSMainNibFile`) instantiates the window and the controller and wires the picker, the Play button (`-Play:`), and the info button (`-More:`); `AppDelegate.{h,m}` only adds the controller's view to that window.
- Three picker columns each render `UIImageView`s held in `NSArrayColum1/2/3`, built once in `-viewDidLoad`. The six logos (Apple, Mac, Microsoft, Windows, Google, Android) are loaded by filename via `imageNamed:`.
- `-Play:` picks a random row per column with `random()` (seeded once via `srandom(time(NULL))`), declares a win only when all three rows match, then schedules `-PlaySoundWinner` or `-EnableButton` with `performSelector:withObject:afterDelay:`. There are no timers or blocks — delayed selectors drive all sequencing and button re-enabling.
- Sounds are AudioToolbox system sounds (`Play.wav`, `Winner.wav`) created in `-viewDidLoad` and disposed in `-viewDidUnload`/`-dealloc`.

## Conventions (easy to get wrong)

- **Manual reference counting (MRC) — no ARC.** Balance `retain`/`release`/`autorelease` by hand; do not add `__strong`/`__weak`/`@autoreleasepool` or convert to ARC. Properties are backed by `@synthesize`.
- **Type-prefixed identifiers** are the house style: `int_attempts`, `NSArrayColum1`, `UIButtonGo`, `UIPickerMachine`. Match it.
- Picker columns are reached by **KVC**: both `-viewDidLoad` and `pickerView:viewForRow:forComponent:reusingView:` build and read keys named `NSArrayColum<n>` via `setValue:forKey:` / `valueForKey:`. Renaming those ivars silently breaks the picker.
- Pre-modern Objective-C: no collection literals, no auto-synthesized properties. Keep changes in the 2012 style.

## Build

- No package manager, no tests, and no build automation. CI is limited to three reusable `rios0rios0/pipelines` workflows: the Claude review (`on: pull_request`) and `@claude` mention (comments, reviews, and issues) workflows, plus `checks.yaml` (the shared rebase and changelog gate, `on: pull_request`). Build is Xcode-only: open `Project/iLuck.xcodeproj`, select an iOS Simulator scheme, Cmd+R.
- The project file does not enable ARC. If a modern Xcode reports ARC errors (e.g. "ARC forbids explicit message send of 'release'"), add `-fno-objc-arc` to the target's *Other C Flags*.
- Prebuilt `Build/iLuck.app` and `Build/iLuck.ipa` run without compiling.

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
