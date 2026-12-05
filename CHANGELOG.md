# Changelog

All notable Musik Apel changes are documented here.

## [Unreleased] — Visual milestone 2

The next update is intentionally being grouped into one larger design batch to reduce repeated cloud compilation time.

Planned work:
- Rebuild Home / Listen Now content hierarchy.
- Introduce the five-section iOS 18 navigation model.
- Add the frosted bottom surface and floating now-playing bubble.
- Replace the Speed dial tile grid with music-focused editorial rows and carousels.
- Refine mini-player layout, artwork, controls, and scroll behavior.
- Unify typography, icon weight, spacing, and corner radii.

These items are planned, not implemented yet.

## [0.1.0] — Initial UI foundation

### Added
- Unified floating bottom navigation foundation.
- Apple Music-inspired red default accent while retaining dynamic and user color schemes.
- Modern Player primary control styling and refined secondary actions.
- Slim Modern Player progress track.
- More compact mini-player surface and progress indicator.
- Refined Modern Player artwork corners on mobile.
- Player action row spacing and touch target refinements.
- Lyrics typography adjustments without changing lyric timing.
- Updated shape and motion defaults.
- Musik Apel app label and initial cloud build workflow.

### Build
- GitHub Actions run [#3](https://github.com/AvoluProject/MusikApel/actions/runs/47515840726) completed successfully.
- Debug APK artifact: `MusikApel-debug` (approximately 47.4 MB).

### Known gaps
- The current Home screen still differs significantly from Apple Music on iOS 18.
- The three-tab navigation, Speed dial grid, large promo card, and opaque mini-player are still part of the baseline screenshot.
- The iOS 18 frosted bottom dock and floating now-playing bubble are not implemented yet.

---

Progress percentages in the README are visual estimates, not automated pixel comparisons.
