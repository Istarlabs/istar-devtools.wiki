# Development

## The two halves

The UI is declarative Slint, the logic is Rust. They meet in **globals**: `ui/globals.slint` holds one `global` per
tool with `in-out` properties for the input, output and options, and `callback`s for the actions (convert, copy,
paste, open from file).

On the Rust side, each tool is `src/pages/<tool>.rs` with a single `pub fn register(app: &AppWindow)`. It takes a
weak handle to the window, attaches closures to the global's callbacks with `on_<callback>()` and reads and writes
state with `get_*()` and `set_*()`. All pages are registered in `main.rs` before the window runs. Logic that does not
depend on the UI lives in `src/units/`, with unit tests.

```
ui/
  app-window.slint   root window, page switching, the model of the sidebar
  globals.slint      one global per tool
  types.slint        shared structs and enums (AppPages, NavItem, ...)
  side-menu.slint    the two-level sidebar
  components/        PageContainer, InputOutputPanel, LabeledField, ...
  pages/             one .slint file per tool
src/
  main.rs            entry point
  pages/             callbacks, clipboard and file handling per tool
  units/             logic without UI
```

## Adding a tool

```
python3 Scripts/new_tool.py <Name> <module> <slug> "<Menu text>" <LucideIcon> "<Menu group>" ["<search tags>"]
```

This creates the page, the global, the `AppPages` entry, the menu item (at the end of its group) and the Rust module,
all as compilable skeletons. The menu text, group and search tags are what the search field looks through.

## Checks

```
python3 Scripts/rust.py verify
```

builds, runs the tests and checks formatting and licence lines. Changes go through an issue, a branch and a pull
request; the workflow is described in the repository's `CLAUDE.md` and the
[devscripts wiki](https://github.com/Istarlabs/devscripts/wiki).

## Packages

`Scripts/rpm.py build` makes the Fedora RPM, `publish` also sends it to a private RPM repository (see
[RPM Packages](https://github.com/Istarlabs/devscripts/wiki/RPM-Packages)). The version is the
`Cargo.toml` major and minor with the number of commits as the third part.
