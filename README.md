# 12-Season Color Analysis Reference Palettes (Hex + CIELAB Dataset)

Open, structured JSON reference dataset for the **12-Season Personal Color Analysis System** — containing all 12 sub-seasons (`Bright Spring` through `Bright Winter`), 4-dimension reference centroids (`Undertone`, `Value`, `Chroma`, `Contrast`), **24 signature best Hex codes** and **8 avoid Hex codes** per season (384 curated swatches total), plus jewelry metal, makeup, and hair harmony notes.

## Live Free Interactive Tools (100% In-Browser · Zero Uploads)

- **Free Color Analysis Test (Photo + CIELAB + Lighting Check):** https://coloranalysistest.org/
- **ChatGPT / Gemini / Grok Color Analysis Hex & Prompt Helper:** https://coloranalysistest.org/chatgpt-color-analysis
- **Free Virtual Color Draping Studio (12-Season Wheel + Split PK + Gold vs. Silver):** https://coloranalysistest.org/color-draping
- **2-Minute 12-Season Color Analysis Quiz (No Photo Needed):** https://coloranalysistest.org/color-analysis-quiz

## Dataset Structure (`palettes.json`)

Each of the 12 season keys includes:
- `family`: Spring, Summer, Autumn, or Winter
- `sister_season`: Cross-temperature or adjacent border season for visual comparison
- `centroid`: Reference coordinates on `[undertone, value, chroma, contrast]`
- `best_colors`: 24 curated `{ hex, name }` swatches
- `avoid_colors`: 8 curated `{ hex, name }` shades likely to dull the undertone
- `metals`, `makeup`, `hair`: Actionable styling notes

## Seasons Included

| Season | Family | Sister Season | Undertone | Value | Chroma | Contrast |
|---|---|---|---|---|---|---|
| **Bright Spring** | Spring | `bright-winter` | +28 | 62 | 78 | 66 |
| **Warm Spring** | Spring | `warm-autumn` | +58 | 62 | 76 | 40 |
| **Light Spring** | Spring | `light-summer` | +32 | 80 | 62 | 26 |
| **Light Summer** | Summer | `light-spring` | -38 | 76 | 32 | 30 |
| **Cool Summer** | Summer | `cool-winter` | -62 | 60 | 34 | 48 |
| **Soft Summer** | Summer | `soft-autumn` | -30 | 58 | 22 | 38 |
| **Soft Autumn** | Autumn | `soft-summer` | +28 | 48 | 44 | 48 |
| **Warm Autumn** | Autumn | `warm-spring` | +68 | 44 | 56 | 52 |
| **Deep Autumn** | Autumn | `deep-winter` | +36 | 26 | 50 | 64 |
| **Deep Winter** | Winter | `deep-autumn` | -38 | 24 | 50 | 72 |
| **Cool Winter** | Winter | `cool-summer` | -44 | 40 | 62 | 92 |
| **Bright Winter** | Winter | `bright-spring` | -34 | 52 | 88 | 82 |

## License

MIT — free for personal styling, research, and AI assistant color-reference workflows with attribution to [Color Analysis Test](https://coloranalysistest.org/).
