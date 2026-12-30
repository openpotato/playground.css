[![GitHub release](https://img.shields.io/github/v/release/openpotato/playground.css)](https://github.com/openpotato/playground.css/releases)
[![GitHub license](https://img.shields.io/github/license/openpotato/playground.css)](https://github.com/openpotato/playground.css/blob/main/LICENSE)

# Playground.css

A lightweight, open-source, dependency-free CSS foundation for developer playgrounds and standalone web tools, with a focus on semantic HTML, modern browser capabilities and simplicity.

+ Supports modern browsers with progressive enhancement of newer CSS features.
+ Organizes styles into four native cascade layers for foundations, components, layouts and utilities.
+ Styles semantic HTML and native form controls without requiring a JavaScript framework.
+ Supports automatic light and dark themes, explicit theme selection and independently themed subtrees.
+ Provides panels, previews, buttons, nested menus, description lists, tables, tabs, disclosures, dialogs and popovers.
+ Provides responsive layout primitives based on Flexbox, CSS Grid, intrinsic sizing and container queries.
+ Supports content-sized textareas, customizable native selects and anchored popovers where available.
+ Includes utility classes for layout, spacing, alignment, typography, surfaces and visibility.
+ Supports logical CSS properties for right-to-left layouts and different writing modes.
+ Provides visible keyboard focus and respects increased contrast, forced colors and reduced motion preferences.
+ Supports customization through CSS custom properties.
+ Has no runtime dependencies, requires no JavaScript and uses no external fonts or assets.
+ Ships both readable and minified stylesheets under the MIT license.

## Installation

Download `playground.css` or `playground.min.css` from [GitHub Releases](https://github.com/openpotato/playground.css/releases) and include it in the document head:

``` html
<link rel="stylesheet" href="playground.min.css">
```

Alternatively, load a versioned stylesheet directly from [jsDelivr](https://www.jsdelivr.com/):

``` html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/openpotato/playground.css@v0.0.5/playground.min.css">
```

Replace the version tag with the desired published release. No package manager or build step is required to use Playground.css.

## Getting started

See the [GitHub Wiki](https://github.com/openpotato/playground.css/wiki). Explore the [interactive showcase](https://openpotato.github.io/playground.css/) to see the four cascade layers and their features directly in your browser.

## Development and testing

### Prerequisites

+ [Node.js](https://nodejs.org/) 24 (the version used in the CI workflow).
+ npm.

Install the locked development dependencies:

``` sh
npm ci
```

### Development commands

Command | Description
------- | -----------
`npm run build` | Generate `playground.min.css` using [Lightning CSS](https://lightningcss.dev/).

Open `index.html` in a browser to explore the local showcase and manually verify the appearance and behavior of the stylesheet.

GitHub Actions builds the stylesheet on pushes to `main` and manual workflow runs. The publication jobs run on the default branch, deploy the showcase to GitHub Pages and create immutable versioned GitHub releases for use with jsDelivr.

## Can I help?

Yes, contributions are welcome! Report bugs, suggest improvements or ask questions via the [Issue Tracker](https://github.com/openpotato/playground.css/issues), or submit a [Pull Request](https://github.com/openpotato/playground.css/pulls).
