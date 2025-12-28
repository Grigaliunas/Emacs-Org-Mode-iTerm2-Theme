# iTerm2 Color Preset — Emacs Org Mode

## Files
- Color preset: `iterm2/Emacs-Org-Mode.itermcolors`

## Import (facts)
- iTerm2 supports importing/exporting color presets with the `.itermcolors` extension via:
  - **Profiles > Colors > Color Presets…**
  - Source: **iterm2.com**

### Import steps (facts)
1. **Profiles > Colors**
2. **Color Presets… > Import…**
3. Select `Emacs-Org-Mode.itermcolors`
- Source: **iterm2.com**

## ANSI mapping used in the preset (facts)

### Base colors
- Background: `#1c1c1c`
- Foreground: `#d0d0d0`
- Cursor: `#8cd0d3`
- Selection: `#2f2f2f`

### ANSI 0–15
| ANSI | Hex |
|---:|:---|
| 0 | `#1c1c1c` |
| 1 | `#cc9393` |
| 2 | `#6fb86f` |
| 3 | `#f0dfaf` |
| 4 | `#7cb8bb` |
| 5 | `#8cd0d3` |
| 6 | `#93e0e3` |
| 7 | `#d0d0d0` |
| 8 | `#282828` |
| 9 | `#cc9393` |
| 10 | `#7f9f7f` |
| 11 | `#f0dfaf` |
| 12 | `#8cd0d3` |
| 13 | `#93e0e3` |
| 14 | `#7cb8bb` |
| 15 | `#dcdccc` |

## Format notes (facts)
- `.itermcolors` is an Apple **plist** file.
- It contains keys like:
  - `Ansi 0 Color`, `Ansi 1 Color`, …
  - `Background Color`, `Foreground Color`, `Cursor Color`, `Selection Color`, …
- Each color entry stores **RGB components**.
