# DDON NPC editdata presets

Ready-to-load **character editor** `.dat` slots converted from Dragon’s Dogma Online NPC looks (Arrowgene `NpcId` names).

Generated with **[edt2dat](https://github.com/IsPherz/edt2dat)**.

| | |
|--|--|
| Presets | `presets/<NpcIdName>.dat` |
| Index | `index.csv` / `index.json` |
| Skipped | `failures.csv` (arcs with no `.edt`, e.g. monsters) |
| Author (in-game list) | `yokaisparda` |
| Comment (in-game list) | NPC enum name (e.g. `Leo0`, `Mysial0`) |

---

## Install (in-game load slot)

1. Pick a preset, e.g. `presets/Mysial0.dat`.
2. Copy it over an empty (or spare) slot:

   `%LOCALAPPDATA%\CAPCOM\Dragon's Dogma Online\edit\editdataN.dat`

   Use `N` from `0`–`20` that you are willing to overwrite.
3. In the character editor, open **Load** and select that slot.

---

## Notes / limits

- Hair / beard / makeup **styles** stay on the edt2dat template (colors and body/face morphs transfer).
- Stance is left on the template.
- Some catalog NPCs have no rCharacterEdit (`.edt`) in their arc — those are listed in `failures.csv`, not in `presets/`.
- Capcom owns Dragon’s Dogma Online. These files are fan conversions of appearance data for private / community-server use. Do not redistribute Capcom game clients.

---

## Regenerate

Needs a PC DDON install, [ARCtool](https://residentevilmodding.boards.net/thread/481/arc-unpacker-repacker-v0-428), and [edt2dat](https://github.com/IsPherz/edt2dat).

```bat
python -m edt2dat convert --game "C:\Path\To\Dragon's Dogma Online" --npc Mysial0 -o Mysial0.dat
```

Batch regeneration for this pack was done with the edt2dat pipeline against a local vanilla `nativePC\rom\npc` tree.
