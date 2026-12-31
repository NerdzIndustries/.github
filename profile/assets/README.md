# Profile assets

Images referenced by [`../README.md`](../README.md) and the canonical brand revision archive for maintainers.

| Path | Role |
| --- | --- |
| [`logo-mark.svg`](logo-mark.svg) | Live org mark (rounded Deep Slate Ink tile) |
| [`logo-glyph.svg`](logo-glyph.svg) | Isolated transparent glyph |
| [`logo-glyph-mono.svg`](logo-glyph-mono.svg) | Single-color `currentColor` badge glyph |
| [`logo-mark-500.png`](logo-mark-500.png) | 500×500 raster export |
| [`logo-mark-256.png`](logo-mark-256.png) | 256×256 avatar export (upload manually under GitHub org Settings → Organization profile → Avatar) |
| [`logo-mark.ico`](logo-mark.ico) | Multi-size Windows ICO (`256, 128, 64, 48, 32, 16`) |
| [`brand/`](brand/README.md) | Revision archive with `SOURCE.txt` provenance |

Regenerate rasters from `profile/assets/`:

```powershell
magick -background none -density 300 logo-mark.svg -resize 500x500 logo-mark-500.png
magick -background none -density 300 logo-mark.svg -resize 256x256 logo-mark-256.png
magick logo-mark-256.png -define icon:auto-resize=256,128,64,48,32,16 logo-mark.ico
```
