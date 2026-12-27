# Kernal Studio test resources

Reference files for the emulator tests of Kernal Studio, a Commodore 64 development IDE.
They are optional: the IDE works without them, and the tests that need them are skipped
when they are missing. They live in their own repository because their licenses differ from
the IDE's (MIT).

## Contents

| Path | Contents | Setting in `c64.toml` (`[tests]`) |
|---|---|---|
| `dormann/6502_functional_test.bin` | 6502 functional test, 64 KB image | `dormann` |
| `dormann/65C02_extended_opcodes_test.bin` | 65C02 test, 64 KB image (not used by the IDE: the C64 has a 6510) | |
| `dormann/*.a65`, `*.a65c`, `report.i65` | Sources of both binaries | |
| `dormann/*.lst` | Assembly listings, to find the test behind a trap address | |
| `vice-captures/vice-boot.png` | C64 startup screen | `vice_boot_screen` |
| `vice-captures/programs/*.png` | Screens of the VIC-II and CIA test programs | `vice_references` (the folder) |
| `vice-captures/open-roms/*.png` | The same programs with Open ROMs instead of the Commodore ROMs | |
| `open-roms/` | Open ROMs: free KERNAL, BASIC and character ROMs of the C64 | |
| `programs/*.prg` | The VIC-II, CIA and SID test programs, assembled | |
| `vice-drive/*/` | 1541 test programs of VICE on their disk images (G64 and D64): HLS protection, track scanner, track skew, RPM | `vice_drive` (the folder) |
| `vice-carts/*/` | Cartridge test programs of VICE (CRT files, and PRGs run with a dummy cartridge): EasyFlash, Action Replay | `vice_carts` (the folder) |
| `SHA256SUMS` | Checksums of the files above | |

`open-roms/`, `programs/` and `vice-captures/open-roms/` go together: they let everybody run the
VIC-II, CIA and snapshot tests, the CI included, without the Commodore ROMs nor Kick Assembler.
The tests find them in a clone of this repository named `test-resources` next to the one of
Kernal Studio, or in the folder named by the `C64_TEST_RESOURCES` variable.

No Commodore ROM is included, and none may be added.

## Licenses

There is no single license: each folder has its own (summary in [LICENSE.md](LICENSE.md)).

### `dormann/`: GPL-3.0-or-later

© 2012-2017 Klaus Dormann. Text: [dormann/LICENSE](dormann/LICENSE).

Unmodified files from
[Klaus2m5/6502_65C02_functional_tests](https://github.com/Klaus2m5/6502_65C02_functional_tests),
all taken at commit `fe99e5616243a1bdbceaf5907390ce4443de7db0` (2017-12-07).

That commit is the one the binaries were built from. The upstream source of the 6502 test
was changed on 2020-01-05, but its binary was not rebuilt. Do not update the source without
the matching binary.

To rebuild: AS65 1.42 by Frank A. Kingswood (`as65_142.zip` in the upstream repository),
with the switches given at the top of each source file. Among them, `-s2` writes an Intel
HEX file; leave it out to get a binary.

### `vice-captures/`: MIT

© 2026 martin-damien. Text: [vice-captures/LICENSE](vice-captures/LICENSE).

Screens of a PAL C64, 384 × 272 with normal borders, taken with VICE 3.x (`x64sc`). VICE
is GPL software, but these images contain none of its code. The captures in `programs/` show
test programs written for Kernal Studio (`tests/fixtures/asm/` in its repository).

Some captures show text in the C64 character set, and `vice-boot.png` shows the startup
message. Those come from the Commodore ROMs and belong to their rights holders; the MIT
license does not cover them.

To take them again, from the Kernal Studio repository: `cargo run -p c64-tests --bin
vice_captures` for `programs/`, and the command in
`docs/decisions/0012-comparison-with-vice.md` for `vice-boot.png`.

The captures in `open-roms/` were taken with the ROMs of the `open-roms/` folder: the letters
they show come from those. `splits` is missing on purpose: with these ROMs, its picture changes by a few
pixels from one VICE run to the next. To take them again, with the assembled programs:
`cargo run -p c64-tests --bin vice_captures -- --open-roms`.

### `open-roms/`: LGPL-3.0-or-later, some BASIC files MIT

© 2019 Paul Gardner-Stephen, © 2019-2021 Roman Standzikowski (FeralChild64); some BASIC files
© Microsoft Corporation (MIT). Texts: [open-roms/LICENSE](open-roms/LICENSE),
[COPYING.LESSER](open-roms/COPYING.LESSER) and [COPYING](open-roms/COPYING).

Unmodified files from the `bin/` folder of [MEGA65/open-roms](https://github.com/MEGA65/open-roms), all
taken at commit `ad178dbe4d48cd6a317737a8e0e7e662f7e33d32`. Their sources are in the same
repository, at the same commit:
<https://github.com/MEGA65/open-roms/tree/ad178dbe4d48cd6a317737a8e0e7e662f7e33d32>.

Changing these ROMs means taking the captures again.

### `programs/`: MIT

© 2026 martin-damien. Text: [vice-captures/LICENSE](vice-captures/LICENSE).

Test programs written for Kernal Studio, assembled with Kick Assembler from
`tests/fixtures/asm/` in its repository. A test of Kernal Studio checks that they match
their sources.

### `vice-drive/`: GPL-2.0-or-later

From the VICE repository, `testprogs/drive/` at Subversion revision 46550
(<https://svn.code.sf.net/p/vice-emu/code/testprogs/drive/>), unmodified, by the VICE team
and the authors named in the files (skew test: Krill/Plush). VICE is distributed under the
GNU GPL version 2 or later: [vice-drive/LICENSE](vice-drive/LICENSE). Each folder keeps the
sources of its program (`*.asm`, with `framework.asm` and `framework-drive.asm`), its
`readme.txt` and its `Makefile` (ACME and VICE's `c1541`); the compiled programs are on the
disk images. Each program writes its result to $D7FF, VICE's "debug cart": 0 when it passes,
$FF when it fails.

| Image | Checks |
|---|---|
| `hls-protection/hlstest.g64` | A copy protection of many commercial games: tracks written at a higher density, timing of the SO line after a sync |
| `scanner/scan35.g64`, `scan40.g64`, `scan42.g64` and the `.d64` | Every sector of 35, 40 or 42 tracks reads back with the expected content |
| `skew/skew.g64`, `skew/skew.d64` | Track skew: G64 tracks kept as they are (aligned), D64 tracks laid out like a DOS format (not aligned) |
| `rpm/rpm.g64` | Rotation speed measured by the drive: 300 rpm ± 1 % (`rpm1`, the first program) |

### `vice-carts/`: GPL-2.0-or-later

From the VICE repository, `testprogs/C64/carts/` at Subversion revision 46550
(<https://svn.code.sf.net/p/vice-emu/code/testprogs/C64/carts/>), by the VICE team and the
authors named in the files (AR+Co Acid RAM Test: Count Zero). VICE is distributed under the
GNU GPL version 2 or later: [vice-carts/LICENSE](vice-carts/LICENSE). Only three folders are
kept, unmodified except that the combined `aracidtest` program (`aracidtest.asm`,
`aracidtest.prg`, `AR+Co_AcidRamTest.d64`) and the tune it plays (`monty.sid`, a commercial
game music) were left out: its `Makefile` still names them. The separate tests are complete.
Each program writes its result to $D7FF: 0 when it passes, $FF when it fails.

| File | Checks |
|---|---|
| `ef-test/ef_test.crt` | EasyFlash: banks, modes, RAM at $DF00 |
| `nordicpower/artest.crt` | Action Replay: what each mode maps at ROML, ROMH, I/O 1 and I/O 2 |
| `nordicpower/arramwrite.crt` | Action Replay, mode $22: where writes to ROML and ROMH go |
| `aracidtest/test-*-ar.prg` | Action Replay RAM, run with `aracidtest/ardummy.crt`: RAM detection and size, RAM through I/O 2, RAM writes |

## Checking and updating

```bash
sha256sum -c SHA256SUMS
```

After changing a file:

```bash
find dormann open-roms programs vice-captures vice-drive vice-carts -type f | LC_ALL=C sort | xargs sha256sum > SHA256SUMS
```

To download the files from a program, use a tag or a commit rather than a branch, so that
they cannot change unexpectedly:
`https://raw.githubusercontent.com/<owner>/kernal-studio-tests-resources/<tag>/<path>`.
