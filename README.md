# Le Mans Ultimate: Native HDR Proof of Concept

Interactive side-by-side SDR vs. HDR comparison slider for **Le Mans Ultimate** using native 16-bit BT.2020 PQ PNGs (`cICP 9/16/0/1` + HDR ICC `cicpTag`).

**Live viewer:** https://hyydro.github.io/lmu-hdr-showcase/

## Viewing in HDR

Open the link above in **Google Chrome** or **Microsoft Edge** on an HDR display with Windows HDR enabled. The slider overlays two raw `<img>` elements using CSS `clip-path` (no `<canvas>` compositing or re-encoding), so Chrome decodes both sides natively with full HDR peak luminance headroom.

## Controls

- **Drag** or use **Left / Right Arrow** keys to move the divider (`Shift` + Arrow for larger steps).
- **Double-click** the image to reset the divider to 50%.
- **Space** toggles instantly between full SDR (0%) and full HDR (100%).
- **1 to 5** switches between scenes.
- **R** toggles between **1080p (Fast)** and **4K (Original)**.
- **F** enters or exits fullscreen mode.

## Included Pairs

| # | Scene | SDR MaxCLL | HDR MaxCLL |
|---|---|---|---|
| 1 | Goodyear Bridge Battle | 203.6 nits | 990.0 nits |
| 2 | Rolex Pit Exit | 203.6 nits | 990.0 nits |
| 3 | Le Mans Kerbs | 203.4 nits | 990.0 nits |
| 4 | Twilight Rear Battle | 202.8 nits | 990.0 nits |
| 5 | Technical Proof (Lilium Analysis) | 203.6 nits | 990.0 nits |

Both **1080p (Fast)** (`images/1080p/`, downscaled in 32-bit float linear light with preserved `cICP`, `iCCP`, and `cLLI` chunks) and untouched **4K (Original)** (`images/4k/`) captures are included.

## Disclaimer

This is a proof of concept made by modifying the game's shaders in an offline environment using the RenoDX framework by ShortFuse and applying Polyphony Digital's published GT7 tonemapper. It is **not** a ReShade filter, RTX HDR, Windows Auto HDR, or any other auto-HDR solution. It was built and tested strictly offline and would never be used with EAC enabled.
