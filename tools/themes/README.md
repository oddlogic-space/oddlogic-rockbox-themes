# Theme build scripts

Every theme is generated from code, and `tools/verify-rebuild.sh` proves the scripts still reproduce the shipped zips file for file.

| Theme | Folder | Rebuild status |
|---|---|---|
| Studio Console | `studio-console/` | identical to the 1.1 zip on Pillow 12.3.0; on the pinned Pillow 13.0.0 three files differ by rounding only (see below) |
| Waveform Bot HUD | `waveform-bot-hud/` | identical to the 1.1 zip |
| Teal Vocaldroid | `teal-vocaldroid/` | identical to the 1.1 zip |
| In Love, Pretty Sad | `in-love-pretty-sad/` (one generator draws both) | both identical to their 1.1 zips |
| Drift Mountain | not yet in the repo | pending a decision on its artwork |

## Check everything
```sh
export DSEG_DIR=~/fonts/fonts-DSEG_v046      # only Studio Console needs this (DSEG7 digit font, see studio-console/README.md)
tools/verify-rebuild.sh                      # all themes, about 1.5 minutes
tools/verify-rebuild.sh in-love pretty-sad   # selected themes
```
It rebuilds each theme into a scratch folder, unzips the zip from `themes/<slug>/download/` and compares the two `.rockbox` trees. PASS means identical.

## Layout
- `common/rbfont.py`: the one shared font module for every theme: character sets (JIS X 0208, JIS level 1), the four rasterisers (Noto, supersampled Noto, Unifont pixel, DSEG7 digits), the RB12 writer and a reader for previews.
- `common/make_fonts.py`: command-line front end for the Noto rasteriser (`make_fonts.py <font.ttc> <outdir> <name> [sizes]`). Sans themes use Noto Sans CJK Medium at 28, 32 and 40 px; In Love and Pretty Sad add Noto Serif CJK SemiBold at 40 px for titles.
- `<theme>/package.py <outdir>`: builds the full `.rockbox/` tree for the theme (Studio Console uses `build.py`).
- Generated: fonts, backdrops, sprites, and (where the skins are drawn by code) the `.wps`/`.sbs`/`.cfg` text.
- Authored text kept as files: Teal Vocaldroid's skin files and cfg (`teal-vocaldroid/static/`), and the font licence files (`licence/`).

## Releasing a new version
1. Change the scripts, then bump the version and date in the cfg header (in the script, or in `static/` for Teal Vocaldroid).
2. Build, zip with `cd <outdir> && zip -rqDX9 ../<slug>.zip .rockbox`, and copy the zip to `themes/<slug>/download/`.
3. Run `tools/verify-rebuild.sh <slug>`: it should PASS against the new zip.
4. Run the simulator check (`tools/simulator/test-theme.sh`) and a device test before publishing.

## Requirements
Python 3 with Pillow 13.0.0, numpy and fontTools, pinned with hashes in `requirements.txt` (`python3 -m pip install --require-hashes -r tools/themes/requirements.txt`); Noto Sans CJK and Noto Serif CJK in `/usr/share/fonts/opentype/noto/`.

The fonts must be these exact releases, or the rendered `.fnt` files differ from the shipped zips. Noto Serif CJK 2.003 changes 47 glyphs in the 40 px title fonts of In Love and Pretty Sad.

| File in `/usr/share/fonts/opentype/noto/` | Version | Download |
|---|---|---|
| `NotoSansCJK-Medium.ttc` | 2.004 | https://raw.githubusercontent.com/notofonts/noto-cjk/Sans2.004/Sans/OTC/NotoSansCJK-Medium.ttc |
| `NotoSansCJK-Bold.ttc` (Studio Console) | 2.004 | https://raw.githubusercontent.com/notofonts/noto-cjk/Sans2.004/Sans/OTC/NotoSansCJK-Bold.ttc |
| `NotoSerifCJK-SemiBold.ttc` (In Love, Pretty Sad) | 2.002 | https://raw.githubusercontent.com/notofonts/noto-cjk/Serif2.002/Serif/OTC/NotoSerifCJK-SemiBold.ttc |

Check a version with `fc-query -f '%{fontversion}\n' <file>`: 2.004 prints 131334 and 2.002 prints 131203.

## Pillow 13.0.0 and Studio Console
Pillow 13.0.0 replaces 12.3.0, which has known vulnerabilities (pip-audit in Checks fails on it). Waveform Bot HUD, Teal Vocaldroid, In Love and Pretty Sad rebuild identically on 13.0.0. Studio Console needed one fix in `common/rbfont.py`: Pillow 13's Raqm layout engine fails on U+2029 in the Unifont face, so `pixel_font` falls back to the BASIC engine for such a character (same width and pixels on 12.3.0, which rebuilds identical to the 1.1 zip with this fix).

On 13.0.0 the Studio Console rebuild differs from the 1.1 zip in three files, from slightly different antialiasing: `studioconsole-32.fnt` (1 byte of 730,578), `wps/studioconsole/ml.bmp` (1,768 of 10,584 pixels, by at most 6 levels in the summed RGB difference) and `wps/studioconsole/thumb.bmp` (131 of 896 pixels, by at most 3). The shipped 1.1 zip is unchanged and stays the reference; a future Studio Console release will be built on 13.0.0.
