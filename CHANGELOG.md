Bootstrap Pickadate
===================


Version 5.3.2 (2026-12-02, Bootstrap 5.3.x)
===========================================

### Fixed

- Fixed month and year selectors closing immediately when used inside Bootstrap modals due to focus trap interference.
- Fixed calendar dropdown positioning inside scrollable Bootstrap modals.
- Fixed calendar dropdown lifecycle when the owning modal is dismissed.

### Changed

- Calendar dropdowns are now appended to their owning modal when applicable, rather than always being appended to the document body.
- Modal-contained calendars use fixed positioning with viewport-relative coordinates.
- Modal event listeners are removed when the picker is closed.
- Updated the component version to `5.3.2`.

### Notes

- Bootstrap modal focus management remains fully enabled.
- Standalone calendar positioning and existing date selection behaviour are preserved.
- No API, stylesheet, locale, or dependency changes are required.


Version 5.3.1 (2026-08-19, Bootstrap 5.3.x)
===========================================

### Added

- Added `bsPickadate.formatInterval(start, end, options)` for compact, localised date-range presentation without creating a picker instance.
- Added the equivalent `picker.formatInterval(start, end, options)` instance method.
- Added support for ISO `yyyy-mm-dd` strings and JavaScript `Date` objects as formatter input.
- Added `dateStyle` support with `full`, `long`, `medium`, and `short` values.

### Changed

- Compact interval presentation uses the browser's locale-aware `Intl.DateTimeFormat.formatRange()` when available, so repeated month/year information is omitted according to the active language rather than English-specific rules.
- The formatter normalises reversed intervals before presentation.
- Updated the component version to `5.3.1`.

### Notes

- Existing picker selection and same-input interval display behaviour are unchanged. Compact interval formatting is an opt-in presentation API.
- Browsers without native range formatting fall back to two localised dates separated by ` – `.


Version 5.3.0 (2026-06-25, Bootstrap 5.3.x)
===========================================

### Added

- Added same-input interval mode with two side-by-side months for booking-style date interval selection.
- Added interval hover preview so users can see the range before choosing the end date.
- Added interval styling for selected start, end, and in-range days.
- Added hidden interval targets:
  - `data-bs-pickadate-hidden-target` for the combined ISO interval value.
  - `data-bs-pickadate-hidden-start-target` for the interval start date.
  - `data-bs-pickadate-hidden-end-target` for the interval end date.
- Added locale-level `monthShortFormat` for compact month selector labels.
- Added compact month selector formatting tokens:
  - `m`
  - `mm`
  - `mmm`
  - `mmmm`
- Added two-month interval layout with duplicated neighbouring-month days hidden at the month boundary.

### Changed

- Refactored the core picker logic so the dropdown, month panels, day buttons, and event bindings are created once and updated in place.
- Improved picker responsiveness by avoiding full dropdown rebuilds during ordinary clicks and navigation.
- Changed interval reset behaviour: after selecting a complete interval, clicking a new date immediately starts a new interval from that date.
- Improved dropdown positioning so the picker uses a compact component width rather than blindly following the input width.
- Improved calendar grid layout with fixed square day cells and consistent horizontal/vertical spacing.
- Improved locale month display in compact controls. For example:
  - English: `Feb 02`
  - Italian: `02 feb`

### Fixed

- Fixed the Close button reopening the picker because focus was returned to the input after closing.
- Fixed delayed click response caused by excessive DOM rebuilding.
- Fixed interval selection visual confusion caused by duplicated adjacent-month days in two-month mode.
- Fixed dropdown/container width mismatches when the input was narrower than the calendar grid.
- Fixed clipped long month names in compact month controls by using locale-configurable short month display.

### Notes

- This version keeps the component focused on date selection only. It does not introduce time picking.
- The plain JavaScript API and data-attribute initialisation remain the primary interface.
- Existing two-input range mode remains supported separately from the new same-input interval mode.
- The global `window.FORM.pickadate` registry is preserved for consistency with the Bootstrap Select component architecture.


Version 5.3.0-alpha.1 (2026-06-24, Bootstrap 5.3.x)
===================================================

- First development checkpoint.
- Single date picker.
- Start/end range support.
- Min/max dates.
- Today, clear, and close controls.
- Month/year navigation.
- Hidden ISO value support.
- Bundled locale files.
- Destroy/reinitialise support.
