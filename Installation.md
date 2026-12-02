# Installation

Prebuilt files are on the [releases page](https://github.com/Istarlabs/istar-devtools/releases).

## Windows

Download `istar-devtools-<version>-windows-x86_64.exe` and run it. It is one file and needs no extra libraries, only
the system DLLs Windows ships. An OpenGL 2+ capable graphics driver is needed for the window.

The file is not code-signed. Windows SmartScreen warns about it on the first start ("More info", then "Run anyway"),
and a company antivirus or a managed Edge may block it outright; in that case the file has to be allowed by whoever
manages the machine.

From a shell, with the URL of the release asset:

```
curl.exe -L -O <asset-url>
```

`curl.exe` is part of Windows 10 and 11; in PowerShell `curl` alone is an alias of something else.

## Fedora and other RPM systems

Install the `.rpm` of the release:

```
sudo dnf install ./istar-devtools-<version>.x86_64.rpm
```

It needs a Wayland session; the package depends on the Wayland, xkbcommon, EGL and D-Bus libraries and pulls them in.

The RPM repository the packages are published to is private, so it is of no use to anyone else; the `.rpm` on the
releases page is the way to get the package. How such packages are built and published is described in
[RPM Packages](https://github.com/Istarlabs/devscripts/wiki/RPM-Packages) in the devscripts wiki.

To build the RPM yourself, which also works without the release:

```
sudo dnf install rpm-build
git clone --recursive https://github.com/Istarlabs/istar-devtools
cd istar-devtools
python3 Scripts/rpm.py build
sudo dnf install ~/.cache/devscripts/rpm/istar-devtools-*.rpm
```

Clone with `--recursive` (it brings the Scripts submodule) and without `--depth 1`, since the package version counts
the commits. Rust and the build libraries are needed as for [building from source](#from-source).

## From source

A current stable Rust toolchain is required.

```
git clone --recurse-submodules https://github.com/Istarlabs/istar-devtools
cd istar-devtools
cargo run --release
```

The Scripts directory is a submodule of [devscripts](https://github.com/Istarlabs/devscripts); `--recurse-submodules`
fetches it.

### Cross-building the Windows executable on Linux

With the MinGW compiler installed (on Fedora `mingw64-gcc`):

```
rustup target add x86_64-pc-windows-gnu
cargo build --release --target x86_64-pc-windows-gnu
```

The result is `target/x86_64-pc-windows-gnu/release/istar-devtools.exe`.
