# TAR to TAPE

**Writes a folder to LTO tape as a single standard TAR file, checks the tape by reading it back and produces the reading sheet.**

*Linux (Ubuntu 24.04 or newer) · LTO tape drive (tested on LTO-9, IBM ULTRIUM-HH9, SAS)*

TAR to TAPE was made for deliveries on LTO tape, such as the Legal Deposit of the
Cinemateca Brasileira: the tape holds a single POSIX-standard TAR, with no compression and
no encryption, readable on any Linux with just `mt` and `tar`.

Before writing, it checks the folder, the drive and the tape. After writing, it reads the
whole tape back and compares the SHA-256 of every file with the source. At the end it
gives you the reading specification sheet, the report and a full dossier for your archive.

---

## Install

1. Download `tar-to-tape-<version>.tar.gz` from the releases page and extract it.
2. In a terminal, inside the extracted folder:

```bash
bash instalar.sh
```

The installer asks for the administrator password to install the system packages (`tar`,
`mt-st`, `sg3-utils`, `lsscsi`, `stenc`, `mediainfo`), adds your user to the `tape` group, downloads
PySide6 (the graphical interface) into an environment of its own and copies the program to
`~/.local/share/tartotape`. It does not touch the drive or any tape.

If the installer says it added you to the `tape` group, log out and back in before using
the drive.

To open it: **TARtoTAPE** in the applications menu, or `tartotape` in a terminal.

## Updates

The program does not update itself. When it opens, at most once a day, it checks the
releases page on GitHub and, if there is a newer version, shows a notice at the top of the
window with the link; it never downloads or installs anything, and without internet it
shows nothing. You can turn this check off in **Settings**. From the Terminal:
`tartotape versao --verificar`.

To update, download the new version and run `bash instalar.sh` again: it replaces the
previous installation. Jobs already written and your settings stay as they are. The
installed version is shown in the **Settings** tab and by `tartotape --version`.

---

## How to use

### Writing a tape

1. Load the tape and open the program.
2. In the **Write** tab, choose the **master folder** (the folder that goes on the tape)
   and type the **tape ID** (for example `lto_001`).
3. **Check drive and tape** shows the drive, the cartridge and whether the tape is blank,
   has data or is invalidated. It also shows the tape usage (useful life remaining, number
   of loads and the total written and read so far) and the drive's own alerts (TapeAlert),
   such as a cleaning request or a media problem.
4. **1. Check folder** examines names, structure, links and size (limit: 80% of the tape).
   Blocking issues prevent writing; warnings do not. The expected structure is the
   delivery one: `<title>_preservacao`, `<title>_exibicao`, `legendas` and
   `recursos_de_acessibilidade` (with `audiodescricao`, `legendas_descritivas` and
   `libras`). The check also measures the source read speed (it warns if the disk is on a
   USB 2 port or too slow for the drive) and shows the estimated hashing, writing and
   verification time, with the finish time. System files and folders (`.DS_Store`, `._*`,
   `Thumbs.db`, `.Trashes` and the like) are left off the tape and the manifest; the check
   lists what was left out. The list can be edited or turned off in **Settings**.
5. **2. Write and verify** asks you to type the tape ID to confirm. If the tape already
   has data, it asks again before overwriting. If the drive has a critical alert, the write
   does not start without your confirmation.
6. The program computes the SHA-256 of every file, writes, rewinds, reads the whole tape
   and compares. The result is **PASS** or **FAIL**. If any file in the folder changes or
   disappears during the write, the program warns at once and the result is FAIL, with the
   list of files. When a long operation ends, the
   program shows a system notification and plays a sound (both can be turned off in
   **Settings**).

Only deliver a tape with **PASS**. If a write is cancelled or fails, the tape is left with
an incomplete TAR: use **Invalidate tape** so it cannot be mistaken for a good one. To
invalidate, the program asks you to type the word INVALIDATE.

Every long operation shows percentage, speed, time left and finish time (write, verify,
list, restore and the folder check); rewind, eject and invalidate show the elapsed time.

**Memory buffer** (in **Settings**, off by default): keeps 1, 2 or 4 GiB between tar and
the drive, so the tape does not stop and back up when the source reads in bursts (many
small files, slow disk). Use it if the slow-source warning appears. The report says how
many times the buffer ran empty.

**Extra formats** (in **Settings**, off by default): besides the SHA-256 manifest, which
remains the basis of verification, the program can write `manifesto_md5.txt` (in `md5sum`
format) and the technical metadata `metadados_tecnicos.txt` and `.json` (codec, resolution,
frame rate, duration and audio channels of each video and audio file, from `mediainfo`).
They go at the root of the master folder, next to the manifest, and the reading sheet
includes a summary of the metadata.

The manifest `manifesto_sha256.txt` is written inside the master folder and goes on the
tape with it (this can be turned off). Other than that, the program only reads the source
folder.

### What the program checks

- drive ready, tape not write-protected, of the expected type (LTO-9) and with a single
  partition (a tape used with LTFS must be reformatted);
- drive compression off;
- encryption: the drive is not encrypting and the tape has no encrypted blocks;
- drive alerts (TapeAlert): a critical alert asks for confirmation before writing;
- on read-back: every file in the manifest is on the tape, with the same SHA-256, and
  nothing is extra or missing.

### Reading, listing and restoring

In the **Read / Restore** tab: verify a tape against a manifest, list contents, restore to
an empty folder (and check against the manifest), rewind, eject, save drive diagnostics
(read-only) and export a job's dossier again.

To read the tape without the program, the commands on the reading sheet are enough:

```
mt -f /dev/nst0 rewind
mt -f /dev/nst0 setblk 0
tar -b 512 -xvf /dev/nst0
```

### Library

The **Library** tab lists every write kept in the jobs folder: project, tape, date, status,
size, cartridge number, tape useful life and where it was delivered. The status tells
whether the tape is good: **valid**, **rewritten later** (the same cartridge was written
again), **invalidated**, **FAIL** or **incomplete**. From there you can open the folder, the
reading sheet, the report and the dossier, see each cartridge's history and record the
delivery (destination, date and note, kept in the job itself). The search answers “which
tape holds this file?”: type part of the name or path (`*` and `?` are wildcards). The
Library does not use the drive.

### Documents of each job

- `folha_de_leitura.txt` and `.pdf`: specifications for whoever reads the tape;
- `relatorio.txt` and `.csv`: the result, file by file, with the source read speed, the
  drive alerts and the errors corrected while writing and verifying;
- `manifesto_sha256.txt` and `indice_da_fita.txt`;
- `saude_do_drive.txt`: drive alerts and error counters before and after;
- `dossie_<job>.txt` and `.pdf` (`dossier_…` in English): everything in one document;
- `deixados_de_fora.txt` and `origem_alterada.txt`, when present: what the filter left out
  and what changed in the source during the write;
- `log.txt`: every command executed and its output.

### Languages

Portuguese and English, with two independent settings in **Settings**: the interface
language and the documents language. The sheet delivered to the Cinemateca Brasileira
should stay in Portuguese.

### No-tape mode

In **Settings**, any path that is not a tape drive is treated as a regular file. Useful to
rehearse the whole flow without using the drive.

## Command line

```bash
tartotape checar /path/master_folder
```

```bash
tartotape gravar /path/master_folder --fita lto_001 --dispositivo /dev/nst0 --fita-real
```

```bash
tartotape verificar --dispositivo /dev/nst0 --manifesto /path/manifesto_sha256.txt
```

```bash
tartotape listar --dispositivo /dev/nst0
```

```bash
tartotape restaurar /path/empty_folder --dispositivo /dev/nst0
```

```bash
tartotape invalidar --dispositivo /dev/nst0 --fita-real
```

```bash
tartotape folha /path/to/job
```

```bash
tartotape biblioteca
```

```bash
tartotape buscar "file_name"
```

```bash
tartotape entrega /path/to/job --para "Cinemateca Brasileira"
```

```bash
tartotape diagnostico --dispositivo /dev/nst0
```

```bash
tartotape dossie /path/to/job --saida /path/archive --idioma-docs en
```

```bash
tartotape versao --verificar
```

Commands and options are in Portuguese: `checar` = check, `gravar` = write, `verificar` =
verify, `listar` = list, `restaurar` = restore. Writing to a real tape requires
`--fita-real`, plus `--sobrescrever` if the tape has data; with a critical drive alert, the
write only goes ahead with `--ignorar-alertas`. `--extra md5` and `--extra metadados` write the extra formats; `--memoria 1`
(or 2, 4; 0 = off, the default) turns on the memory buffer; `--sem-filtro` also writes system files and `--excluir PATTERN` leaves out more
names. `invalidar` = invalidate (asks you to type INVALIDAR); `folha` = sheet (makes the
reading sheet PDF again); `biblioteca` = library, `buscar` = search, `entrega` = delivery. During write, verify, list, restore and invalidate the computer
does not go to sleep. `diagnostico` = diagnostics, `dossie` = dossier, `versao` = version. `tartotape <command>
--help` lists every option.

## Where files are kept

- Jobs (documents of each write): `Documents/TARtoTAPE/<tape>_<date>_<time>/`
- Installed program: `~/.local/share/tartotape/` (with this guide and the licence)
- Graphical interface environment: `~/.venvs/lto-tar/`
- Settings: `~/.config/LTO-TAR/`

## Requirements

- Ubuntu 24.04 or newer (or another Linux with Python 3.10+, GNU tar, mt-st and sg3-utils; mediainfo for the technical metadata)
- LTO tape drive connected by SAS and seen by the system as `/dev/nst0`
- User in the `tape` group
- Disk space only for the job documents (verification does not extract the tape)

## Licences and privacy

The program is free software, under the GNU Affero General Public License version 3 or (at
your option) any later version: you may use, study, modify and redistribute it under that
licence. The source code of each version is published with it, on the releases page
(`tar-to-tape-<version>-source.zip` file), and the licence text is in the `LICENSE` file,
next to this guide.

The package includes no third-party software. The installer downloads PySide6 (Qt for
Python, LGPL-3.0 licence) and installs the system packages `tar`, `mt-st`, `sg3-utils`,
`lsscsi`, `stenc` and `mediainfo`, each under its own licence.

The program does not collect or send personal data or your files. Its only internet access
is the new-version check (at most once a day, on startup): a request to the public releases
page on GitHub, which reveals only the installed version. You can turn it off in
**Settings**.

## Terms of use and trademarks

The program is free and provided as is, without warranty of any kind, express or implied;
you use it at your own risk. A PASS result says that the tape, read back on this drive,
matches the source; it does not guarantee that a delivery will be accepted by third
parties, nor the conservation of the tape. Always keep another copy of the material. Use
the program only with material you have the right to use.

The company, product and format names mentioned in this guide and in the program belong to
their owners and appear only to say what the program works with. The program is an
independent project, not affiliated with, certified or endorsed by those owners or by the
Cinemateca Brasileira.

## Support

Like the program? You can support its development with a coffee:
https://buymeacoffee.com/guidelamuta (the link is also in the Settings tab). It is
optional: the program is and stays free.
