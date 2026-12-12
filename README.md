<h1 align="center">Damascus Studio</h1>
<p align="center">Design fluid wallpapers with shifting metallic color, then render a still or a seamless loop.</p>

[![Green contours with a moving band of foil that shifts from blue to deep orange](previews/flow.webp)](https://colemundus.github.io/damascus-studio/#preset=acid)

<p align="center"><a href="https://colemundus.github.io/damascus-studio/"><strong>Open the editor ↗</strong></a>　·　<a href="https://colemundus.github.io/damascus-studio/?clean">View animation</a></p>

## Pick a starting point

Click a preview to open its preset.

| Acid | Warzone |
| :-- | :-- |
| [![Green foil on black](previews/acid.webp)](https://colemundus.github.io/damascus-studio/#preset=acid) | [![Red contours on cobalt blue](previews/warzone.webp)](https://colemundus.github.io/damascus-studio/#preset=warzone) |
| **Obsidian** | **Holo White** |
| [![Black lines on smoky iridescent metal](previews/obsidian.webp)](https://colemundus.github.io/damascus-studio/#preset=obsidian) | [![Pastel reflections on pearl](previews/holo-white.webp)](https://colemundus.github.io/damascus-studio/#preset=holo-white) |
| **Lagoon** | **Ember** |
| [![Turquoise on deep blue](previews/lagoon.webp)](https://colemundus.github.io/damascus-studio/#preset=lagoon) | [![Amber on warm black](previews/ember.webp)](https://colemundus.github.io/damascus-studio/#preset=ember) |
| **Orchid** | **Porcelain** |
| [![Orchid and pink on plum](previews/orchid.webp)](https://colemundus.github.io/damascus-studio/#preset=orchid) | [![Blue lines on ivory](previews/porcelain.webp)](https://colemundus.github.io/damascus-studio/#preset=porcelain) |

## Make it yours

- **Image** · Choose a photo and pick a lead color. Try the original tones, a dark background, or a light one. Images stay on your device.
- **Colors** · Choose a solid color for the lines and another for the background. Each layer has its own optional foil gradient. **Reverse foil** flips the reflection on that layer and keeps both base colors intact.
- **Gradient stops** · Drag an end stop inward to show more of its color. At 0% or 100%, the color starts fading immediately. Move the neighboring stop closer for a narrower blend.
- **Foil** · Set the strip’s width and length independently. Offset slides the colors along the strip, and end fade blends both tips into the base color. Length and offset are percentages of the canvas height.
- **Motion** · Change the pattern, line weight, and flow. Set flow speed to zero to let the light move over a still design.
- **Export** · Save a PNG or render an MP4. For a seamless loop at the default speeds, choose 52 seconds.

**Copy link** shares a built-in preset or your custom settings. Custom links include the theme name, colors and settings in the URL.

Saved themes stay in your browser. Save a copy before switching presets, or export a JSON file to use on another device.

## Run locally

Open `index.html` in a WebGL 2 browser. Everything runs on your device. MP4 export needs WebCodecs and an H.264 encoder. If unavailable, try a recent version of Chrome over HTTPS or localhost.

**Shortcuts**　`A` Editor　·　`H` Hide or show controls　·　`F` Fullscreen　·　`Space` Pause　·　`S` Export

---

An independent project inspired by [dbrand’s Damascus collection](https://dbrand.com/shop/limited-edition/damascus). All patterns and previews are generated in code. Palette extraction uses [Material Color Utilities](https://github.com/material-foundation/material-color-utilities) under Apache 2.0. Video export uses [mp4-muxer](https://github.com/Vanilagy/mp4-muxer) under the MIT license.
