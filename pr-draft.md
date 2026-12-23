> Draft. Title: `fix(seerr): close the empty gap above Discover on phones`

# Pull Request

## Summary
On phones, the Seerr Discover page has a large empty gap at the top, and the **Search** and **Requests** buttons hang well below the back button.

The shared row list reserves 80px at the top for a navbar whenever the navbar isn't set to Top. On phones it sits along the bottom, so that room stays empty. #2304 fixed this before, and it came back when Discover started sharing Home's rows (be03f180).

This puts the buttons back on the back button's line, with the first row right under them.

## Related Issues
Link related issues if there are any. You don't need to open one just for this PR.

- Related to #2304

## Type of Change
- [x] Bug fix
- [ ] New feature
- [ ] Refactor
- [ ] Performance improvement
- [x] UI/UX update
- [ ] Documentation update
- [ ] Build/CI change
- [ ] Other (describe):

## Changes Made
- `_rowsNavbarHeight()` no longer reserves navbar room on phones with a bottom navbar when the page has its own top bar. Only Seerr Discover has one, so Home is unchanged.
- `_updateOffsets()` uses `_rowsNavbarHeight()` instead of its own copy of the same calculation.
- Classic rows on phones start right under the top bar. TV, desktop and a top navbar keep their spacing.
- The mobile run of `preview_scenes_test.dart` now uses a bottom navbar, and checks that the buttons line up with the back button. That check fails without the fix.

## Platform
- [ ] Android
- [ ] Android TV
- [ ] iOS
- [ ] tvOS
- [ ] Web
- [ ] macOS
- [ ] Windows
- [ ] Linux
- [x] All / Shared code (only changes the phone and tablet layout)

## Server
- [ ] Jellyfin
- [ ] Emby
- [ ] Plex
- [ ] Silo
- [x] Not server-specific

## Testing
Tested on (device and OS version): iPhone 18 Pro simulator, iOS 27.3, with the sample library from the theme preview. Not tested on Android.

- [x] Tested on emulator / simulator
- [ ] Tested on physical device
- [x] Manual testing completed
- [ ] Not tested (pull requests marked this way are closed automatically)

### Test Steps
1. On a phone with the navbar at the bottom, open Seerr Discover.
2. Check that **Search** and **Requests** sit on the same line as the back button, with the first row right under them.
3. Scroll down and check that the rows go out of sight under the buttons.
4. Tap **Requests** and check that it opens the requests page.

## Screenshots (if applicable)
<img width="700" alt="Seerr Discover before and after the fix" src="https://raw.githubusercontent.com/juliancroeze/Moonfin-Core/d0953bcc66e748c30847842ed3add0bff29def7a/seerr-discover-before-after.png" />

## Checklist
- [x] Code builds successfully
- [ ] `flutter analyze` is clean and `flutter test` passes
  - `flutter analyze` reports nothing in the changed files, only existing infos and warnings elsewhere.
  - 6 tests fail on my Mac, and the same 6 fail there on `main`: 5 in `flatpak_portals_test.dart` (D-Bus) and 1 in `game_artwork_scope_sweep_test.dart`. An unused variable was removed after that full run. I reran `preview_scenes_test.dart` afterwards and it passes.
- [x] Code follows project style and conventions
- [x] No unnecessary commented-out code
- [x] New strings only go in `lib/l10n/app_en.arb`, other locales are left to Weblate (no new strings)
- [x] If an AI assistant helped, the description says so

An AI assistant helped with this change.
