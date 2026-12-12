# Project instructions

## Repository purpose

* This repository packages `pkm85`, a Bash utility that reports Git files changed by an author in a date range.
* The executable source of truth is `pkm85/bin/pkm85`; the `pkm85/` tree mirrors the files included in the Debian package.
* Documentation is maintained in `pkm85.1`; generated/compressed package documentation is under `pkm85/usr/share/man/` and `pkm85/usr/share/doc/`.

## Code and shell conventions

* Keep changes compatible with Debian Linux Bash and the existing `#!/bin/bash` script.
* Preserve the Portuguese (pt-BR) CLI text and existing exit behavior unless the task explicitly changes the interface.
* Use existing functions and shell variables when extending `pkm85/bin/pkm85`; avoid introducing a second implementation or duplicating the TUI/terminal branches.
* Prefer explicit quoting and array-safe handling when touching file names or shell variables.
* Keep the three report outputs intact: raw Git log, latest-file report, and duplicate/previous-version report.
* Preserve `--no-merges`, author filtering, inclusive date handling, and rename/deletion/added-and-modified warnings unless the behavior is intentionally changed.

## Debian package conventions

* Update package metadata in `pkm85/DEBIAN/control` when package version or package information changes.
* Keep `/etc/pkm85.conf` and `pkm85/DEBIAN/conffiles` consistent.
* Update `changelog.Debian` and `changelog.Debian.gz` together for user-visible releases.
* Update `pkm85.1` and the packaged gzip man page together.
* Versioned `.deb` artifacts are release outputs; do not rebuild or replace them unless the task explicitly requests a release build.

## Validation

* Before finishing, run `bash -n pkm85/bin/pkm85`.
* Run `pkm85/bin/pkm85 --version` and `pkm85/bin/pkm85 --help` from the repository root.
* For behavior changes, test both `-t/--terminal` and, when available, `-d` or `-w` in a disposable Git repository.
* Verify the date validation, author handling, report file paths under `/tmp/pkm85`, and absence of merge commits.
* For package changes, build with `dpkg-deb --build pkm85 pkm85-build-test.deb` and inspect the result with `dpkg-deb --contents pkm85-build-test.deb`.
* Remove only the temporary `pkm85-build-test.deb` after validation unless the task explicitly requires retaining a package artifact.
