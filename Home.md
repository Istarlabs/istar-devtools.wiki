# istar-devtools

A developer toolbox for the desktop, written in Rust with Slint: encoders, hashes, JWT, converters, formatters and
more, all offline. It runs on Linux (Wayland) and on Windows. The
[README](https://github.com/Istarlabs/istar-devtools#readme) says how to build it; these pages say what is in it.

| Page | What it covers |
| --- | --- |
| [Tools](Tools) | Every tool, grouped the way the sidebar groups them |
| [Installation](Installation) | The Windows `.exe`, the Fedora RPM, and building from source |
| [Platforms](Platforms) | What differs between Linux and Windows, and what to expect in WSL |
| [Settings](Settings) | Language, the remembered page, and where the config file lives |
| [Development](Development) | How the UI and the Rust side fit together, and how to add a tool |

## Using the window

The sidebar shows the categories first. A click on a category lists its tools, with a back row on top. The search
field above the page content looks through the names, categories and tags of all tools at once and shows a flat list
of the matches. The sidebar can be collapsed to icons.
