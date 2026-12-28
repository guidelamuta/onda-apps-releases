<img src="../assets/tar-to-tape-icone.png" width="96" align="right" alt="">

# TARtoTAPE

**Writes a folder to LTO tape as a single standard TAR file, checks the tape by reading it back and produces the reading sheet.**

[Português](README.md) · [Full guide](guia/README-EN.md) · [Version history](CHANGELOG.md)

![TARtoTAPE](../assets/tar-to-tape.png)

## Features

- A single POSIX-standard TAR, with no compression and no encryption: the tape reads on any Linux with just `mt` and `tar`
- Made for deliveries on LTO tape, such as the Legal Deposit of the Cinemateca Brasileira
- Before writing, checks the folder, the drive and the tape
- After writing, reads the whole tape back and compares the SHA-256 of every file with the source
- Optional: an MD5 manifest and the technical metadata of the video and audio files (mediainfo) on the tape too; system files (`.DS_Store`, `._*`…) stay off
- Produces the reading specification sheet, the report and a full dossier (text and PDF) for each write
- A Library of every write made on the machine and a "which tape holds this file?" search
- Read, list and restore tapes; complete command line; a no-tape mode for testing
- Interface and documents in Portuguese or English, chosen separately

## Download and install

- **Download:** [version 2026.12.15 (.tar.gz)](https://github.com/guidelamuta/onda-apps-releases/releases/download/p-tar-to-tape-v2026.12.15/tar-to-tape-2026.12.15.tar.gz) · [release page](https://github.com/guidelamuta/onda-apps-releases/releases/tag/p-tar-to-tape-v2026.12.15)
- **Requirements:** Linux (Ubuntu 24.04 or newer) · LTO tape drive connected by SAS (tested on LTO-9, IBM ULTRIUM-HH9) · user in the `tape` group
- **Install:** extract the `.tar.gz` and, in a terminal inside the folder, run `bash instalar.sh`. It installs the system packages (`tar`, `mt-st`, `sg3-utils`, `lsscsi`, `stenc`, `mediainfo`), adds your user to the `tape` group and downloads PySide6. Then open **TARtoTAPE** from the applications menu, or `tartotape` in a terminal. [Step by step](guia/README-EN.md#install)
- **Updates:** the program does not update itself; when it opens, at most once a day, it tells you if there is a new version (you can turn this off in Settings). Download the new version and run `bash instalar.sh` again; jobs and settings stay as they are
- **Support:** like the program? [A coffee via Buy Me a Coffee](https://buymeacoffee.com/guidelamuta) — optional, the program stays free
- **Terms:** free and provided as is, without warranty; a PASS says the tape read back matches the source, it does not guarantee that the delivery will be accepted nor the conservation of the tape. Always keep another copy. [Terms of use and trademarks](guia/README-EN.md#terms-of-use-and-trademarks)

The `.tar.gz` contains the program, the installer (`instalar.sh`), the licence and the Portuguese (`LEIA-ME.md`) and English (`README-EN.md`) guides.

TARtoTAPE is an independent project, not affiliated with, certified or endorsed by the Cinemateca Brasileira. LTO and Ultrium are trademarks of their owners.
