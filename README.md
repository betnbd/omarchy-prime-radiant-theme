# Prime Radiant

Deep navy, warm ivory, and radiant gold. A dark Omarchy theme inspired by *Foundation*, with four faceted-glass Prime Radiant wallpapers.

![Prime Radiant desktop preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/betnbd/omarchy-prime-radiant-theme
```

Switch backgrounds with `omarchy theme bg next`.

## Four 4K backgrounds

- **The Artifact** — a glass Radiant suspended above obsidian, illuminated by its golden lattice.
- **Seldon's Plan** — sweeping probability fields orbit the device in navy space.
- **Silent Axiom** — a quiet, minimal composition with a small Radiant in deep shadow.
- **Seldon's Vigil** — Hari Seldon contemplating the Radiant in a futuristic study.

Every wallpaper is **3840 × 2160**, packaged as lossless WebP. Omarchy automatically fills each desktop while preserving aspect ratio; other screen proportions crop the edges instead of stretching the image.

The artwork was generated at 1672 × 941, enhanced with Real-ESRGAN x4plus, and downsampled to exact 4K. These are enhanced 4K exports, not native 4K generations. See [prompts and provenance](PROMPTS.md).

## Palette

| Role | Color |
| --- | --- |
| Deep navy | `#101a2b` |
| Raised surface | `#1b2b42` |
| Warm ivory text | `#e8e0cf` |
| Primary gold | `#dfba72` |
| Champagne highlight | `#f5d797` |
| Error coral | `#de8275` |
| Supporting blue | `#89a4e0` |
| Supporting violet | `#b9a0d2` |

No cyan accent: the ANSI slot named `cyan` uses cool silver for compatibility. Active borders blend gold into champagne. Supporting colors keep errors, success, and syntax distinguishable.

## Theme coverage

Built for current Omarchy's `colors.toml` and Quickshell theme system. Includes shell and lock-screen styling, an unlock mark, btop, Chromium, Helix, keyboard lighting, and bundled Yaru-blue icon selection. Omarchy generates terminal and executable editor/window-manager configurations from the palette during installation. The keyboard override uses the primary gold accent in six-digit RGB format (`dfba72`). The Obsidian and VS Code color snapshots are available in the repository for manual use. The marketplace installer skips those two files.

The theme switcher uses a real 16:9 desktop screenshot in the familiar four-pane layout.

## Inspiration and credits

The glass device draws on the television interpretation; supporting colors draw on the novels' equation system. Gold is an artistic choice. Read the [design notes](DESIGN.md) and [credits](CREDITS.md).

Created by **ben**, with Codex assistance. Unofficial Foundation fan work. [MIT license](LICENSE).
