# Maidware Project Homebrew tap

Homebrew formulae for Maidware Project tools.

## Maid Runner

```sh
brew tap Maidware-Project/tap
brew trust Maidware-Project/tap   # Homebrew 7+ requires trust for third-party taps
brew install maid-runner
```

Or in one step (Homebrew asks to trust the formula interactively on 7+):

```sh
brew install Maidware-Project/tap/maid-runner
```

Maid Runner is a Qt launcher/search interface for Linux and macOS. The formula
depends on Homebrew's `python@3.15` and `pyqt` (PyQt6) and installs the app,
`maid-runner`, `maid-scroll`, `maid-suite-update`, the six palettes, and the
Linux desktop entries.

The formula pins the `v1.1.11` tag tarball. The sha256 is filled in after the
tag is pushed; until then use `brew install --HEAD Maidware-Project/tap/maid-runner`
to build from `main`. macOS support is implemented in Maid Runner but has not
been tested on Mac hardware; see the project README for platform notes and
shortcut setup.

The source formula is maintained in
[Maid-Runner `packaging/homebrew/maid-runner.rb`](https://github.com/Maidware-Project/Maid-Runner/blob/main/packaging/homebrew/maid-runner.rb).
