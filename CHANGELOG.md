# Changelog

All notable changes to this project will be documented in this file.

## [0.0.5] - 2026-12-30

### Added

+ Native popover menus with `pg-menu` and `pg-menu-trigger`. Wrap each nested trigger and menu in `pg-submenu` for hover, click, touch and keyboard access. The Download example supports keyboard navigation and focuses the first enabled item.
+ Responsive term and value pairs with `pg-description-list`. Use `pg-description-list-bordered` for row separators and `pg-description-list-compact` for tighter spacing, separately or together.
+ Table options for wrapping, fixed columns, sticky headers and row highlighting with `pg-table-wrap`, `pg-table-fixed`, `pg-table-sticky-head` and `pg-table-hover`.
+ Layout utilities `pg-min-h-0`, `pg-max-w-full`, `pg-shrink`, `pg-grow-0`, `pg-align-baseline` and `pg-self-baseline`, plus `pg-text-break`, `pg-text-nowrap` and `pg-truncate` for text.
+ Code editor and output settings `--pg-code-tab-size`, `--pg-code-padding` and `--pg-code-editor-min-size`.
+ Styles for native highlights, insertions, deletions, output, abbreviations and contact information.

### Changed

+ Text, notes and badges now share four status classes. Use `pg-success`, `pg-error`, `pg-warning` or `pg-info` in place of the previous text, note and badge variants.
+ Badge corners now scale with the root font size. Set `--pg-badge-radius` to adjust the default of 0.75rem.
+ Renamed `pg-form-grid` to `pg-grid-compact` and `--pg-form-grid-min` to `--pg-grid-compact-min`. The preferred column width remains 12rem.
+ Extended `pg-stack-narrow` to grids. Below 24rem of query container width, grids use one column and reset direct child spans. Flex rows still stack at the same breakpoint.
+ Shared grid and field layout rules, consolidated select styles and shortened spacing declarations. All 112 spacing utilities retain their values and precedence.
+ Aligned editor and output text, styled table footers and preserved separators between row groups.
+ Made `--pg-link`, `--pg-invalid` and `--pg-space` optional. CSS that reads them directly should supply fallbacks to `--pg-text`, `--pg-error` and `--pg-space-4`, respectively.
+ Simplified the showcase markup and added topic navigation, keyboard examples and reduced motion examples. The page uses the distributed stylesheet without inline styles or JavaScript.
+ Restricted release publishing to `main`. Retrying an interrupted release verifies the tag and downloads, completes missing uploads and publishes the verified draft.

### Removed

+ Replaced `pg-hidden` with the native `hidden` attribute and `pg-preview-placeholder` with a direct child paragraph inside `pg-preview-media`. Use `pg-visually-hidden` for accessible supplementary text.
+ Replaced `pg-actions` and `pg-toolbar` with `pg-inline pg-gap-3`. Add `pg-justify-between` for distributed controls. The default gap between wrapped rows increases from 0.6rem to 0.75rem.
+ Removed the dedicated pane layouts and their sizing properties. Replace `pg-split` with `pg-grid`. Use [responsive column spans](README.md#responsive-grids) for former `pg-master-detail` and `pg-split-asymmetric` layouts.

### Fixed

+ Tabs and the theme switch now use `:focus-visible`. Clicking or tapping a label shows the selection without a focus ring.
+ Disabled menu commands, submenu triggers and link placeholders have legible labels and a barred circle. Keyboard navigation skips them, and their text cannot be selected.
+ Preserved the two-column layout of `pg-description-list` at widths of 24rem and above when the list also uses `pg-query-container`.
+ Menus now stay by their triggers on short screens. Submenus open beside the triggering row, switch sides or stack when space is limited. Long menus scroll.
+ Kept anchored popovers within reach on short screens and improved keyboard focus contrast on the selected theme.
+ Prevented long labels, validation messages, statistics and enlarged text from widening narrow layouts. Hidden media placeholders no longer reserve a row.
+ Fixed local showcase navigation and improved the readability of previews at large text sizes.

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
