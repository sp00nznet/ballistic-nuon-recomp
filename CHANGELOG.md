# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added
- NOTICE, CONTRIBUTING and CONTRIBUTORS; a status table and a documentation
  index in the README.
- The toolkit submodule tracks nuonrecomp's `main`, now that #1-#12 are
  merged (no change to how Ballistic plays).

### Fixed
- `Setup.cmd` was 2.6 MB: its tail had been duplicated thousands of times.
  It is the one short script again, with the game's name set at the top.

### Added
- The game builds and runs: `nuon_recomp()` with Ballistic's MPE 1/2 code
  (`BLOBS`, `BLOBTABS`), keyboard input. Setup.cmd recompiles and starts it.
  Needs nuonrecomp#5-#7.

## [0.1.0] - 2026-12-12

### Added
- Repo skeleton on the nuonrecomp submodule; `Setup.cmd` quick start that
  builds the toolkit and extracts the program from the user's disc.
