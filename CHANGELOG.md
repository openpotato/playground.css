# Changelog

All notable changes to this project will be documented in this file.

## [0.0.4] - 2026-12-23

### Fixed

+ Fixed an accessibility issue caused by clipped text in the unfocused skip link.

## [0.0.3] - 2026-12-23

### Added

+ Added theme-aware success, error, warning and information styles for notes, badges and text.
+ Added bounded code editors and code output areas (`pg-code-editor`, `pg-code-output`).
+ Added whitespace-preserving, non-wrapping text (`pg-text-pre`).
+ Added responsive master–detail layouts (`pg-master-detail`).
+ Added selectable lists (`pg-selection-list`) supporting native radio buttons, checkboxes and application-managed buttons.
+ Added optional secondary descriptions for native choice labels (`pg-choice-content`, `pg-choice-description`), including selection list rows.
+ Added media previews with optional checkerboard backgrounds (`pg-preview-media`, `pg-checkerboard`).
+ Added responsive statistics grids (`pg-stat-grid`).
+ Added auto-height code output (`pg-code-output-auto`).
+ Added individual item alignment utilities (`pg-self-start`, `pg-self-center`, `pg-self-end`, `pg-self-stretch`).

### Changed

+ Designed selection lists as compact, marker-free rows with visible native radio and checkbox indicators and theme-aware selected backgrounds.
+ Made `pg-muted` and `pg-mono` single-purpose utilities; combine them with explicit text-size utilities when needed.
+ Regrouped and simplified the interactive showcase, separated media previews from selection lists, and replaced scripted interactions with native HTML and CSS.

### Fixed

+ Fixed disappearing horizontal dividers inside flex and grid layouts.
+ Fixed overflowing date and time inputs on iOS Safari while retaining native pickers.
+ Improved keyboard focus visibility on radio-based theme switches and tabs; native choices use `:focus-visible` without extra focus rings after pointer selection.
+ Preserved native dialog and popover positioning inside layout containers.
+ Improved disabled choice styling, validation selector compatibility and wrapping of longer choice labels and preview placeholders.

## [0.0.2] - 2026-12-17

Initial public release.
