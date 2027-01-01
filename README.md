# EMM200 on the HP 200LX (late 2 MB model)

EMM200 v2.00 is an EMS 4.0 driver by Hiroyuki Sekiya (1994–1995). It uses the HORNET chip's hardware memory mapping to allocate expanded memory for DOS applications from the internal C: RAM disk.

This repository provides a patched executable for the late HP 200LX with a single 2 MB RAM bank. The modified driver is published free of charge with [permission from the original author](PERMISSION.txt). The patched EMM200P.EXE has been tested on a real HP 200LX without any issues. However, as always, there is no guarantee that it is completely error-free. Use it at your own risk.
The file EMM200W.EXE is another patch that fixes incomatibility with Windows 3.0 an HP 200LX. Using this version Windows 3.0 can access EMS memory.

## Download

**[Download EMM200P.ZIP – latest release](https://github.com/mareksaw-cg/emm200-2mb/releases/latest/download/EMM200P.ZIP)**

## Why the original driver fails

The original driver assumes that RAM is arranged in separate 512 KB banks. Late 2 MB models instead use a single 2 MB RAM bank connected to **NRAS0**.

The `map_ram_page` routine in `EMMMEM.ASM` uses incorrect RAM-bank addressing on this hardware. During startup, EMM200 compares the contents of `C:\EMM200.DAT` read through DOS with the contents of the directly mapped RAM pages. The comparison fails, producing a misleading message even when the file is correctly aligned and contiguous:

```text
EMS-file contains non-contiguous blocks
```

The patch retains all three relevant high page-address bits and makes the driver select NRAS0 for all 128 RAM pages. It corrects the actual memory mapping, without disabling the driver's safety check.

## Compatibility and installation

**Back up your entire C: drive before proceeding. This patch is only for the late single-bank 2 MB HP 200LX, not the earlier 2 MB or 4 MB models or arbitrary RAM upgrades.**

At the DOS prompt, run `DEBUG`, then enter:

```text
D 40:C8 L 4
Q
```

The BIOS RAM-bank size table must show `08 00 00 00` (one 2 MB bank). If it differs, do not use the patched driver. See [LX-Restore Station](https://lx-rest.com/200lx_debug.htm) for other motherboard configurations.

1. Disable any existing EMS driver in `CONFIG.SYS` and reboot to DOS.
2. Copy [EMM200P.EXE](EMM200P.EXE) (or [EMM200W.EXE](EMM200W.EXE) if you are using Windows 3.0) and [MAKEEMS.EXE](MAKEEMS.EXE) to your installation directory, e.g. `A:\DEV`.
3. If you do not already have a valid paging file, run `MAKEEMS 8` to create `C:\EMM200.DAT` with 128 KB of EMS (eight 16 KB pages). Check its continuity using `CHKDSK C:\EMM200.DAT`. The paging file must be contiguous and aligned to a 16 KB boundary; MAKEEMS prepares it accordingly.
4. Add this line to `CONFIG.SYS`, before any drivers that require EMS:

   ```ini
   DEVICE=A:\DEV\EMM200P.EXE C:\EMM200.DAT
   ```

5. Reboot. The driver reports version `2.0p`. Use `MEM` to check the available expanded memory.

**Never move, delete, resize or defragment the EMS paging file while EMM200 is loaded.** The driver accesses physical RAM directly; incorrect mapping or file relocation can corrupt C:. If you need to recreate the paging file, disable EMM200 and reboot first. Do not bypass the driver's startup check if it fails. See [the original documentation](EMM200E.DOC) for additional precautions, options and System Manager limitations.

## Applying the patch yourself with DOS DEBUG (optional)

The included `EMM200P.EXE` already contains the patch. If you prefer to apply it yourself, extract the original `EMM200.EXE` v2.00 (7,767 bytes) from the unchanged [original archive](original/EMM200.ZIP). Its SHA-256 is:

```text
58a79d5a01f859a79c2876ec54de12655c0acf6dcd20a996d81a35bfe37ba10f
```

Make a backup and work on a copy:

```bat
COPY EMM200.EXE EMM200.BAK
COPY EMM200.EXE EMM200.BIN
DEBUG EMM200.BIN
```

The `.BIN` extension ensures DEBUG loads the file as raw bytes at offset `0100h`, including the EXE header. Inspect the original bytes at the DEBUG prompt:

```text
D A34 L 3
D A3F L 6
D 1CB8 L 1
```

The expected bytes are `80 E4 01`, `C0 EA 05 80 C2 09` and `30`, respectively. If they differ, quit without saving. Otherwise, apply [Naohiko Shimizu's original patch](https://www.ip-arch.jp/emm200/emm200_2m_patch.html):

```text
E A36 07
E A41 07
E 1CB8 70
W
Q
```

At the DOS prompt, create the patched executable:

```bat
COPY EMM200.BIN EMM200P.EXE
```

The first two edits change `AND AH,01h` to `AND AH,07h` and `SHR DL,5` to `SHR DL,7`. The latter produces zero for each valid single-bank page number (0–127), so the following `ADD DL,9` selects NRAS0. The third edit merely changes the displayed version from `2.00` to `2.0p`.

The patched EXE is also 7,767 bytes. Its SHA-256 is:

```text
d7f890f581db7a8202d7cb9f91b0fdff1df7daf9f790b9a71a949e6b0416a518
```

## Package contents

- `EMM200P.EXE` — patched EMM200, displaying version 2.0p.
- `MAKEEMS.EXE` — original, unchanged paging-file utility.
- `EMM200E.DOC`, `EMM200J.DOC`, `MAKEEMS.DOC` — original documentation, unchanged.
- `original/EMM200.ZIP` — original distribution archive, intact, including the unmodified driver and original source archive `EMMSRC.LZH`.
- `PERMISSION.txt` — original author's permission for this project.
- `SHA256SUMS.txt` — checksums for the distributed binaries and original archive.

## History and credits

- **Hiroyuki Sekiya** — original EMM200 driver, and permission to publish the modified executable.
- **Naohiko Shimizu** — original English documentation translation and patch for the newer HP 200LX, published around 2000. See his [EMM200 patch project](https://www.ip-arch.jp/emm200/index.html) and [2 MB patch procedure](https://www.ip-arch.jp/emm200/emm200_2m_patch.html).
- **Marek** — independent rediscovery, investigation, diagnostics and preparation of this release, assisted by ChatGPT.

The issue was independently rediscovered, investigated and then compared with Shimizu's historic patch after he kindly shared the link. The independently developed solution and Shimizu's simpler original patch have equivalent mapping behaviour for all 128 RAM pages. This release uses Shimizu's exact three-byte patch. The release executable has been verified byte-for-byte against the original plus the three patch edits, and its RAM-page mapping was checked computationally. 

A related modification, EMM240 v2.40 for the 4 MB model, was made by David Becher with Sekiya's permission and is listed in the [S.U.P.E.R. software archive](https://casio.ledudu.com/HPLX/super2.html) (1999).

The original software and documentation retain their copyright and distribution terms; this release has specific permission, not a general change of license. See [PERMISSION.txt](PERMISSION.txt) and the original documentation. Use at your own risk.
