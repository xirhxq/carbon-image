---
name: carbon-image
description: Use when generating beautiful code screenshots or images from source code files. Triggers when user wants carbon-style code images, code screenshots, shareable code visuals, or pretty code pictures for presentations, documentation, social media, or blog posts.
---

# Carbon Image - Beautiful Code Screenshots

## Overview

Generate beautiful images of source code using `carbon-now-cli`, the CLI front-end for [Carbon](https://carbon.now.sh/). Supports themes, fonts, presets, selective lines, clipboard, and PNG/SVG export.

## Prerequisites

```bash
# Install globally (any package manager)
npm i -g carbon-now-cli
# Or use without installing
npx carbon-now-cli <file>
```

Requires Node >= 18.17.0. Playwright is auto-installed on first run.

## Quick Start

```bash
# Basic - generates PNG in current directory
carbon-now <file>

# Save to specific location with custom name
carbon-now <file> --save-to ~/Desktop --save-as my-code

# Select specific lines
carbon-now <file> --start 10 --end 25

# From stdin
echo 'const x = 1' | carbon-now

# From clipboard
carbon-now --from-clipboard

# Copy to clipboard instead of saving
carbon-now <file> --to-clipboard

# Open in browser for manual adjustments
carbon-now <file> --open-in-browser
```

## Presets

Presets are stored in `~/.carbon-now.json`. Create via interactive mode or manually.

```bash
# Create a preset interactively
carbon-now <file> --interactive

# Use a saved preset
carbon-now <file> --preset <preset-name>

# Use a local config file (read-only, shareable)
carbon-now <file> --config ./carbon-config.json --preset dark
```

### Default Settings

| Setting | Default |
|---------|---------|
| Theme | `seti` |
| Background | `#ADB7C1` |
| Font | `Hack` |
| Font Size | `18px` |
| Line Numbers | `false` |
| Line Height | `133%` |
| Padding | `48px` vertical, `32px` horizontal |
| Export Size | `2x` |
| Type | `png` |
| Watermark | `false` |
| Drop Shadow | `false` |

## Available Themes

`3024-night`, `a11y-dark`, `blackboard`, `base16-dark`, `base16-light`, `cobalt`, `dracula-pro`, `duotone-dark`, `hopscotch`, `lucario`, `material`, `monokai`, `night-owl`, `nord`, `oceanic-next`, `one-light`, `one-dark`, `panda-syntax`, `paraiso-dark`, `seti`, `shades-of-purple`, `solarized dark`, `solarized light`, `synthwave-84`, `twilight`, `verminal`, `vscode`, `yeti`, `zenburn`

## Available Fonts

`Anonymous Pro`, `Cascadia Code`, `Droid Sans Mono`, `Fantasque Sans Mono`, `Fira Code`, `Hack`, `IBM Plex Mono`, `Inconsolata`, `JetBrains Mono`, `Monoid`, `Source Code Pro`, `Space Mono`, `Ubuntu Mono`

## Per-Run Overrides

Override settings without creating a preset:

```bash
carbon-now <file> --settings '{"theme": "nord", "fontFamily": "Fira Code", "lineNumbers": true, "exportSize": "4x"}'
```

All settings from the preset interface can be overridden.

## Custom Theme Colors

Add a `custom` key to any preset for fine-grained syntax coloring:

```json
{
  "my-custom": {
    "theme": "monokai",
    "backgroundColor": "rgba(40, 44, 52, 1)",
    "custom": {
      "keyword": "rgba(198, 120, 221, 1)",
      "string": "rgba(152, 195, 121, 1)",
      "comment": "rgba(92, 99, 112, 1)",
      "function": "rgba(97, 175, 239, 1)"
    }
  }
}
```

Custom color keys: `background`, `text`, `variable`, `variable2`, `variable3`, `attribute`, `definition`, `keyword`, `operator`, `property`, `number`, `string`, `comment`, `meta`, `tag`

## Common Workflows

### For Presentations

```bash
carbon-now src/index.ts --preset presentation --save-to ./slides --save-as hero-code
```

### For Blog Posts

```bash
carbon-now example.py --theme one-light --fontFamily "IBM Plex Mono" --exportSize 2x --save-to ./blog/assets
```

### Batch Generate for Multiple Files

```bash
for f in src/*.ts; do carbon-now "$f" --save-to ./images --save-as "$(basename $f .ts)"; done
```

### Select a Function from a File

```bash
# Generate image of lines 15-40
carbon-now utils.ts --start 15 --end 40
```

## Full Preset Reference

```typescript
interface CarbonCLIPresetInterface {
  backgroundColor: string;
  dropShadow: boolean;
  dropShadowBlurRadius: string;     // e.g. "68px"
  dropShadowOffsetY: string;        // e.g. "20px"
  exportSize: "1x" | "2x" | "4x";
  firstLineNumber: number;
  fontFamily: CarbonFontFamilyType;
  fontSize: string;                  // e.g. "18px"
  lineHeight: string;               // e.g. "133%"
  lineNumbers: boolean;
  paddingHorizontal: string;        // e.g. "32px"
  paddingVertical: string;          // e.g. "48px"
  selectedLines: string;            // "*" for all, "3,4,5,6" for range
  squaredImage: boolean;
  theme: CarbonThemeType;
  type: "png" | "svg";
  watermark: boolean;
  widthAdjustment: boolean;
  windowControls: boolean;
  windowTheme: "none" | "sharp" | "bw";
  custom?: CarbonThemeHighlightsInterface;
  width?: string;                   // e.g. "20000px"
}
```

## Common Issues

| Issue | Fix |
|-------|-----|
| Playwright install fails | Run `npx playwright install --with-deps` |
| Linux clipboard not working | Install `xclip`: `sudo apt-get install xclip` |
| Custom colors not applied with `--open-in-browser` | Custom colors use localStorage, only work in Playwright mode (not browser) |
| `--start` > `--end` error | Ensure start line <= end line |

## Resources

- **CLI Repo**: https://github.com/mixn/carbon-now-cli
- **Carbon Web App**: https://carbon.now.sh
- **Carbon Repo**: https://github.com/carbon-app/carbon
