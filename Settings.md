# Settings

## Language

The interface is available in English, German, Spanish and Japanese. The choice is on the Settings page and applies
at once. The translations are bundled into the program, from `ui/lang/`.

## What is remembered

Two values are written to a config file:

| Field | Meaning |
| --- | --- |
| `language` | The selected language |
| `last_page` | The tool that was open when the program closed, shown again at the next start |

The sidebar itself is not remembered: it always starts on the category list.

## Where the file is

`config.json` in `istar-devtools` inside the user's config directory: `~/.config/istar-devtools/config.json` on Linux,
`%APPDATA%\istar-devtools\config.json` on Windows. A file from when the program was still called `dev_tools` is read
once if the new one does not exist yet. Unknown fields in an old file are ignored.
