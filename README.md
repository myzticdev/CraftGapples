# CraftGapples

![CraftGapples icon](src/pack.png)

Craft one **enchanted golden apple** (Notch apple) with one apple and eight gold blocks. CraftGapples restores the original recipe as a vanilla Minecraft Java datapack by [myzticdev](https://mc.myztic.dev/).

| | | |
| :---: | :---: | :---: |
| Gold block | Gold block | Gold block |
| Gold block | Apple | Gold block |
| Gold block | Gold block | Gold block |

Place the ingredients manually in a crafting table. The regular golden apple still uses eight gold ingots. CraftGapples adds one recipe and requires no mods or resource pack. The recipe does not automatically unlock in the recipe book.

![Crafting an enchanted golden apple with eight gold blocks and one apple](docs/CraftGapples-crafting-table.png)

## Downloads

Use [GitHub Releases](https://github.com/myzticdev/CraftGapples/releases). Development builds are available from the latest successful [Build and validate workflow](https://github.com/myzticdev/CraftGapples/actions/workflows/ci.yml).

| Minecraft Java | Datapack ZIP |
| --- | --- |
| 26.4 snapshots 1–10 | `CraftGapples-26.4-snapshot-1-10.zip` (preview) |
| 1.20.2–26.4 | `CraftGapples-1.20.2-26.4.zip` |
| 1.20–1.20.1 | `CraftGapples-1.20-1.20.1.zip` |
| 1.19.4 | `CraftGapples-1.19.4.zip` |
| 1.19–1.19.3 | `CraftGapples-1.19-1.19.3.zip` |
| 1.18.2 | `CraftGapples-1.18.2.zip` |
| 1.18–1.18.1 | `CraftGapples-1.18-1.18.1.zip` |
| 1.17–1.17.1 | `CraftGapples-1.17-1.17.1.zip` |
| 1.16.2–1.16.5 | `CraftGapples-1.16.2-1.16.5.zip` |
| 1.15–1.16.1 | `CraftGapples-1.15-1.16.1.zip` |
| 1.14–1.14.4 | `CraftGapples-1.14-1.14.4.zip` |
| 1.13–1.13.2 | `CraftGapples-1.13-1.13.2.zip` |

## Install

1. Select the ZIP for your Minecraft Java version. If you downloaded the All-Versions bundle, extract it first and select one inner ZIP.
2. Put that ZIP in your world's `datapacks/` folder. For multiplayer, install it on the server.
3. Reopen the world or run `/reload`, then confirm the pack appears in `/datapack list enabled`.

## Build

Use Python 3.11 or later.

```sh
python -m unittest discover -s scripts -p 'test_*.py'
python scripts/build.py
```

The build writes 12 installable ZIPs, an All-Versions bundle, and SHA-256 checksums to `dist/`. Tests check recipe contents, overlay selection across the modern format range, and repeatable archives.

The pack uses the [original enchanted golden apple ingredients](https://minecraft.wiki/w/Enchanted_golden_apple#History).
