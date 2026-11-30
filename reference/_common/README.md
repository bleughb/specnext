# reference/_common: files several nexclash games or tools share

One copy of each, no duplicates, no large binaries. These are copyrighted: they are kept only here
(bleughb/specnext), never in bleughb/nexclash. nexclash finds them with `nexclash/common.py`:
an explicit override (the file's own env var or flag) first, else `<reference>/_common/<name>`,
`<reference>` = `$NEXCLASH_REFERENCE`, else `../specnext/reference` beside the nexclash checkout.
A missing file or a wrong MD5 stops the tool with a download-and-place message.

## Files here

| File | MD5 | Size | Source | Used by |
|---|---|---|---|---|
| enNextZX.rom | 8c34d957fb2cbbd0be423cea3b370fd5 | 65,536 | NextZXOS distribution SD card, `/MACHINES/NEXT/enNextZX.rom` (System/Next distribution from specnext.com, or your own Next's card) | record inputs of cookie, jetpac (rework v11), match_day (reworks v2, v21), pssst, tranz_am (selftest stages it under its canonical name); `NEXCLASH_NEXT_ROM` / `--next-rom` for the ROM model (nextboot) of knight_tyme, lunar_jetman, spellbound_magic_knight, starquake, stormbringer and the verifiers above; `selftest.py --tools` (rom paths) |

Earlier copies at `jetpac/enNextZX.rom` and `match_day/enNextZX.rom` were merged here (2026-11-30).
The records of cookie, jetpac, match_day, pssst and tranz_am name `_common/enNextZX.rom`; selftest also stages it from here for any record that still names a per-game copy.

## Never stored here: download and place

These are too large for this repository. Get them yourself and point nexclash at them.

- **NextZXOS SD card image** (about 2 GB, e.g. `cspect-next-2gb.img`): used by the JNext checks
  (`nexclash/jnext.py`, opened read-only) and as the source of enNextZX.rom. Download the CSpect /
  NextZXOS 2 GB card image from the System/Next distribution (specnext.com), place it anywhere
  outside both repositories, and set `NEXCLASH_JNEXT_CARD=/path/to/cspect-next-2gb.img` (or pass
  `--card`). One JNext process at a time: the image locks while in use.
- **JNext emulator**: used by the JNext checks (`nexclash/jnext.py`). Download the release for your
  platform from its project page, unpack it outside both repositories, and set
  `NEXCLASH_JNEXT=/path/to/jnext` (or put `jnext` on PATH).

Not common files: Sinclair's 48K ROM and the 128K ROM 0 come from the SkoolKit package
(`pip install -r requirements.txt` in nexclash), so nothing is stored for them.
