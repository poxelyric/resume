# Repository Instructions

## Project shape

This is a static GitHub Pages personal website based on the HTML5 UP "Hyperspace" template. The deployable source is the repository root:

- `index.html` is the one-page landing page and owns the sidebar navigation.
- `generic.html` and `elements.html` are full-page template examples with a shared header/footer shell.
- `assets/css/main.css` and `assets/css/noscript.css` are the CSS loaded by every page.
- `assets/sass/main.scss` and `assets/sass/noscript.scss` are the Sass entry points; Sass partials live in `assets/sass/base/`, `components/`, `layout/`, and `libs/`.
- `assets/js/main.js` initializes this template's breakpoints, load animation, sidebar, Scrolly scrolling, spotlight reveals, and feature reveals.
- Vendor scripts and libraries are committed under `assets/js/`; Font Awesome assets are committed under `assets/css/` and `assets/webfonts/`.
- `images/` contains the page images; `assets/css/images/intro.svg` is referenced by the Sass intro layout.

There is no package manifest, generated build pipeline, application server, test suite, or lint configuration in the repository.

## Commands

Serve the site locally from the repository root:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

There are no repository-defined build, test, or lint commands. There is also no single-test runner; validation is manual in a browser. Check the changed page at desktop and responsive widths, plus the no-JavaScript and no-Script `<noscript>` CSS behavior.

The Sass files are source files for the generated CSS, not compiled at runtime. If a Sass compiler is installed for an intentional styling change, compile the two entry points:

```sh
sass assets/sass/main.scss assets/css/main.css
sass assets/sass/noscript.scss assets/css/noscript.css
```

Do not edit vendor libraries or Font Awesome assets unless the task explicitly concerns upgrading/replacing that dependency.

## Page conventions

- Keep relative asset paths rooted at the repository level. Pages load `assets/css/main.css`, `assets/js/main.js`, and images through `images/...`.
- `index.html` uses section IDs (`#intro`, `#one`, `#two`, `#three`) that correspond to sidebar links and Scrollex targets. Changing an ID requires updating both the sidebar link and JavaScript behavior may be affected.
- The HTML5 UP structure is class-driven: primary layout blocks use `.wrapper`, `.inner`, `.style1` through `.style3`, and template components such as `.spotlights`, `.features`, `.actions`, `.split`, and `.table-wrapper`. Follow nearby markup for consistent behavior.
- The `<body class="is-preload">` class is removed after load by `assets/js/main.js`; preserve this pattern for entry animations and test it with JavaScript disabled.
- All pages include the same vendor script stack before `assets/js/main.js`. Add page-specific JavaScript after these dependencies and keep its initialization compatible with the jQuery wrapper in `main.js`.
- `generic.html` and `elements.html` share the fixed header pattern and should keep their relative navigation links working from the repository root.
- The contact form in `index.html` has a placeholder `action="#"` and is not connected to a backend. Do not present or implement it as an active delivery mechanism unless the task explicitly adds one.

## Styling conventions

- Centralize shared colors, sizes, durations, fonts, and palette values in `assets/sass/libs/_vars.scss`.
- Put responsive breakpoint behavior in the existing `_breakpoints` and component Sass partials; keep JavaScript breakpoint names aligned with the breakpoints declared in `assets/js/main.js`.
- The compiled CSS files are deployed directly. When changing Sass, update the corresponding source partial and compile it into the tracked CSS file rather than maintaining two unrelated sets of styles.
- Intro and spotlight imagery have JavaScript/Sass interactions: `#intro` uses `assets/css/images/intro.svg`, while spotlight markup relies on `assets/js/main.js` copying an `<img>` source to the `.image` background and hiding the `<img>`.
