# Banner look and custom images

Open the [Banner Editor](Banner-Editor), create or edit a banner and choose **Change look** under **Banner look**. The 1.0 editor separates two picture placements. The old interface toggle is gone.

![Full-screen scenery behind the same featured rewards](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/gacha-time/banners.gif)

## Choose and frame artwork

For the full scene, pick **Player’s choice** to respect [Display settings](Player-Settings) or choose a specific background. Check the lighting against your featured models.

![Menu background](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/menu-background.png)

Use **Banner picture** to review the smaller list and tab previews. Keep the focal point visible in both selected and unselected states.

![Banner picture](https://raw.githubusercontent.com/wiki/mcgaming251-eng/CobbleGacha-Expanded/media/release10/banner-picture.png)

| Placement | Where it appears | Choices |
| --- | --- | --- |
| Menu background | Behind the full menu | Scenery, Player’s choice or Your pictures |
| Banner picture | Banner tab and lists | Banner art or Your pictures |

Choose **Player’s choice** to let each player use their own menu scenery. For a custom scene, keep the left side clear for titles and check where the featured models stand. For the wide banner picture, keep the main subject near the centre.

- **Fill** covers the frame without stretching. For movable images, zoom from 100% to 200% with the slider or mouse wheel. Drag to reposition. If dragging does nothing, zoom in so there is room to move.
- **Whole** shows the complete image with margins. Available for the banner picture.
- **Stretch** fills the frame by changing the proportions.
- **Reset** recentres the image and returns zoom to 100%.

## Upload your own image

1. Select the target placement, then **Your pictures → Add a picture**. Choose a file or drop it on the window.
2. Select the preview. Large pictures are resized. Wait for the server transfer to finish. If the editor asks for a picture, reselect a saved image or choose another file.
3. Review both placements. Click **Use this look**, then save the banner draft. [Schedule it](Banner-Schedule) when ready.

Use an operator account or check your [upload permissions](Permissions-and-Roles). For reliable uploads, use PNG or JPEG within the server limits of **2 MiB** and **2048×2048**. JPEGs are converted to PNG. The per-world library allows 128 images / 128 MiB of stored PNGs; identical image content is reused.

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
