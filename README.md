# filestash plugins (custom version)

My custom version of [Apozefilestash_plugins](https://github.com/Apoze/filestash_plugins) — trimmed down to an **icons-only theme plugin**. The original repo's theme plugin also changed the visual theme, branding, layout and touch behaviour; this version changes **folder & file icons only**.

Based on the original work by [Apoze](https://github.com/Apoze) and the [filestash](https://github.com/mickael-kerjean/filestash) project. Original icons are mostly from [iconpacks.net](https://www.iconpacks.net/?utm_source=link-attribution&utm_content=13308) (free of use).

## What this version changes (theme plugin)

- ONLY folder & file icons — no theme colors, no branding, no layout or behavior changes
- Per-extension file-type icons (office, pdf, zip, images, video, code, audio, fonts, etc.)
- The generic icon for unrecognized extensions is a **blank page** in the same style as the rest
- All icons are **text-free coloured shapes** — filestash's own extension overlay in grid view provides the label
- The **ZIP/archive icon** keeps the classic design: a yellow folder with the white file inside it
- The **yellow folder icon** is the original Inkscape-style folder, unchanged
- The **sidebar keeps filestash's original icons** (untouched)
- Works in list & grid view, big & small screens

## Icons preview

![Icon preview](Preview/icon_grid.png)

## Included

- `plugins/theme/` — the icons-only theme plugin (source: `theme.patch` + `theme.css`)
- `plugins/archive_viewer/` — unchanged archive viewer plugin from the original repo
- `dist/data/state/plugins/theme.zip` — ready-to-install build of the theme plugin

## Install

Copy `dist/data/state/plugins/theme.zip` into the plugins folder of your filestash volume (`filestash:/app/data/state/plugins/`):

```bash
# assuming your container is named "filestash"
docker cp ./dist/data/state/plugins/theme.zip filestash:/app/data/state/plugins/
docker exec -it filestash sh -lc 'ls -la /app/data/state/plugins/'
docker restart filestash
```

**Clear your browser cache to see the changes.**

## Customization

All icons are inline SVG data URIs. To change one, edit the corresponding `"data:image/svg+xml;base64,..."` value in `plugins/theme/theme.patch` (see the `ICON_OVERRIDE` / `EXT_ICON` maps for per-extension icons, and the `FILE` / `FOLDER` entries for the generic icons).

## Compatibility

Verified against the filestash docker image digest referenced in the original repo (January 2026, tag `6a80725b2116`).

## Changelog

### v1.1
- Restored the original ZIP/archive icon (yellow folder with the white file inside) — an earlier cleanup pass had emptied it
- Confirmed the folder icon is byte-identical to the original yellow folder design
- Rebuilt `theme.zip` and refreshed the icons preview

### v1.0
- Initial icons-only release: page-style per-extension icons, text-free shapes, lighter corner tints

## License

MIT License — see [LICENSE](LICENSE) (inherited from the original repository).

## AI Disclosure

AI agents were used to help build and modify this version (vibecoding), same as the original project.
