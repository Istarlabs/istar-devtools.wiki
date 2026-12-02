# Platforms

## Linux

Wayland only: Slint is built with its Wayland backend. Clipboard access uses the Wayland data-control protocol and
the file dialogs use the XDG desktop portal, so a Wayland session with a portal is needed. Links and the Markdown
preview are opened with `xdg-open`. The GPU is read from `lspci`, and every graphics adapter is listed.

## Windows

Slint runs on the winit backend, the clipboard and the file dialogs are the native ones, and links and the preview
open through `explorer`. The graphics adapters, integrated and dedicated, are read through PowerShell
(`Win32_VideoController`) without a console window.

The **Systemd** page is hidden: it drives `systemctl` and only makes sense on Linux.

## What differs at a glance

| | Linux | Windows |
| --- | --- | --- |
| Slint backend | `backend-winit-wayland` | `backend-winit` |
| Open link or file | `xdg-open` | `explorer` |
| GPU names | `lspci` | PowerShell `Win32_VideoController` |
| Systemd page | shown | hidden |
| Console window | the terminal it was started from | none in release builds |

## WSL

Not tried. In WSL2 with WSLg the window should work, because WSLg provides a Wayland compositor. Expect trouble in
the places that talk to the system: the Wayland data-control clipboard protocol may not be offered by the compositor,
the file dialogs need an XDG portal installed in the distribution, and links need a browser opener. Behind a company
firewall that inspects TLS, `dnf` in WSL needs the company root certificate in `/etc/pki/ca-trust/source/anchors/`
followed by `update-ca-trust`. The Windows executable avoids all of this.
