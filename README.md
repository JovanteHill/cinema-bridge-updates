# Cinema Bridge updates

This page holds published versions of Cinema Bridge, so the TMS can update itself from
**Settings → Updates**. Only the program files are published here, never settings or passwords.

Each release is tagged `vX.Y.Z` and has `cinemabridge.exe` with its `cinemabridge.exe.sha256` checksum
(plus the Linux build).

## How it works

`latest.json` names the newest version and, for each kind of computer, the program file and its
SHA-256. Cinema Bridge reads it, downloads the file, checks the SHA-256, makes sure the new
program starts, then swaps it in and restarts. Each version's files are in a folder named after
the version (for example `0.7.1/`).
