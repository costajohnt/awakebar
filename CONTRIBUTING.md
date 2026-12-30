# Contributing to AwakeBar

AwakeBar is one Swift file (`main.swift`) and two shell scripts, and it should stay that small. Bug fixes are
always welcome. For a new feature, open an issue first.

## Setup

You need macOS 13 or later and the Xcode command line tools (`xcode-select --install`). Fork the repository,
then:

```bash
git clone https://github.com/YOUR_USERNAME/awakebar.git
cd awakebar
INSTALL_DIR="$PWD/build" SKIP_LAUNCH=1 ./install.sh
open build/AwakeBar.app
```

This builds and signs a copy in `build/`. The script quits a running AwakeBar first. If you use AwakeBar yourself
with **Open at Login** on, run `./install.sh` when you are done, so that your installed copy is the one that starts
at login again.

## Before you open a pull request

- Run `bash -n install.sh && bash -n doctor.sh` and the build above. CI does the same.
- There are no automated tests, so try your change in the menu and say in the pull request what you tried and on
  which macOS version.

## Reporting a bug

Include your macOS version and what you expected. If AwakeBar doesn't come back after a restart, add the output of
`./doctor.sh`.
