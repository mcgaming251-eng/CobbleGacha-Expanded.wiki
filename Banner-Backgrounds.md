# Banner Backgrounds and Custom Images

Open **Edit/Create Banner → Backgrounds / Preview**.

![Preset library and separate UI previews](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/alpha59/backgrounds.gif)

## Choose and frame artwork

**Presets** offers Celestial, Moonlight, Solar, Verdant, Rose and Glacial variants. **Banner Art** retains the bundled banner artworks. **Custom** lists saved uploads and your local preview.

Choose **New UI** or **Legacy UI** before editing. They save independent artwork, fit, crop, zoom and ambient-effects settings: modern art uses a large 16:9 preview; the legacy screen uses a wide strip.

- **Cover:** fill the frame without stretching; crop the excess.
- **Contain:** show the whole image with margins where needed.
- **Stretch:** change aspect ratio to fill the frame.
- Arrows move the selected preview at its current zoom. Thumbnails keep neutral framing.
- Cover zoom ranges from 100% to 200%; **Reset** centers the image at 100%.

**Apply to Banner Draft** returns to the builder; **Save Banner** publishes it. Cancel discards appearance edits in the picker.

## Upload your own image

1. Select **Add Image**, or paste an absolute file path and use **Load Path**.
2. Open Custom and select **Local Preview**.
3. Use **Upload Preview to Server** and wait for confirmation.
4. Frame each UI scope, apply to draft and save the banner.

Requires OP level 2. PNG/JPEG only; maximum **2 MiB** and **2048×2048**. JPEGs are converted to PNG. The per-world library allows 128 images / 128 MiB of stored PNGs; identical image content is reused.

Uploads persist in the library even if you cancel the banner draft. Back up the library with the world.

## Server exports

Under the active world:

```text
data/cobblegacha-backgrounds/library.json
data/cobblegacha-backgrounds/images/<sha256>.png
data/cobblegacha-backgrounds/exports/cobblegacha-backgrounds-resourcepack.zip
datapacks/cobblegacha-background-library.zip
```

Each successful upload regenerates exports from the whole saved library. Image textures belong to the resource pack; the companion datapack alone cannot provide textures. Matching modded clients receive the library through the mod's transfer/cache system.
