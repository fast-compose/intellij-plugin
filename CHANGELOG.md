# Changelog

Each version's section is the plugin's change notes on the JetBrains Marketplace: one `- ` line per change.

## 0.4.0

- Fast Compose 0.4.1: Kotlin 2.5 (name-based destructuring, value classes, companion blocks), Compose 1.13 and Material 3 1.13 (Expressive components, carousels, time and date range pickers, `SwipeToDismissBox`, `FlexBox`, `Grid`), focus, drag and drop and marquee modifiers, SVG images, Google Fonts, sounds with `rememberSound` (WAV and MP3), and many fixes from real projects.
- Built with Kotlin 2.5, Compose Multiplatform 1.13, Material 3 1.13 and Coil 3.7.
- Errors while listing previews, e.g. a failing `@PreviewParameter` provider or an invalid `@Preview` argument, show in the logs instead of the preview silently disappearing.
- Fast Compose and plugin versions shown in the Report Issue menus and when no file is open.

## 0.3.0

- Fast Compose 0.3.0: more Kotlin (typealias, secondary constructors, labeled lambdas, enum entries) and Compose APIs (shared transitions, text styles, composed modifiers, `rememberSaveable` with a `Saver`), and many fixes from real projects.
- Multi-preview annotations: `@PreviewLightDark`, `@PreviewScreenSizes`, `@PreviewFontScale`, `@PreviewDynamicColors` and your own annotation classes, each `@Preview` in its own frame.
- `@PreviewParameter`: one preview per value of the provider, up to its `limit`.
- A name declared in two files of a package, e.g. a class and a function, loads both.
- Library code is found once the IDE has loaded a module's libraries, without restarting the IDE.
- Compact bar below the previews, as in the VS Code extension: Device, Logs (with its line count, red on errors), Refresh, Report Issue and Zoom; in a narrow panel the device's size is left out.
- The logs pane opens and closes only with the Logs or Hide button, so previews don't move as errors come and go; a crash opens it. Saved per project.
- Wide previews start at the panel's left edge instead of pushing the others aside.

## 0.2.1

- Each preview gets its own frame at a device size (Phone by default), scaled to fit the panel, so screens with `Scaffold`, tabs and bottom bars look as they do on a device. Previews are centered, with larger names.
- One window button: Open Preview in Window; the window's own Dock button moves it back.
- Device and Zoom bar below the previews: Phone, Foldable, Tablet or Desktop size; Fit, 50 %, 75 %, 100 % or 150 %, − and +, and Ctrl + mouse wheel. Saved per project.

## 0.2.0

- First release: renders `@Preview` functions of the open Kotlin file as you type, with Fast Compose 0.2.0.
- Tool window next to Running Devices; Open Preview in Window to move it to its own window, e.g. on a second display.
- Android and Kotlin Multiplatform projects: code from other files and modules, `expect` declarations from their JVM or Android `actual`, images and strings from `R` and `Res` across modules.
- Logs pane with parse errors, runtime errors and `println` output; other files' problems behind a toggle.
- Refresh and Report Issue buttons; crashes show in the logs instead of an empty panel.
- Runs only while visible, and only for files with a `@Preview`.
