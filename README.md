# mp4 → gif

A small video-to-GIF converter that runs entirely in the browser. Nothing is uploaded and there is no server: the page decodes the video with the browser's own `<video>` element and encodes the GIF in plain JavaScript.

It's one HTML file with no dependencies, no build step and no tracking. It was made for posting GIFs to Are.na but works for anything.

## Use

Open `index.html` in a browser, or host it anywhere that serves static files (GitHub Pages, Netlify, a USB stick). Drop a video, adjust the settings and click **Make GIF**. Every render appears as a block below, so you can compare settings and download the one you like.

## Options

| Group | Options |
|---|---|
| Trim | start and end time, with buttons to set them from the playhead |
| Size & crop | width and height (height can be automatic); crop to fill, fit inside with bars, or stretch; zoom and focus point for crops (you can drag on the video); bar color; scaling quality |
| Timing | frame rate (1–50), speed, forward / reverse / ping-pong, loop forever / once / n times |
| Color | 2–256 colors; palette shared across frames, per frame, grayscale or web-safe; dithering: none, Bayer 2×2 / 4×4 / 8×8, Floyd–Steinberg, Atkinson, Sierra Lite, Stucki; dithering strength; serpentine scanning |
| Compression | reuse pixels (only the parts that change are redrawn), tolerance for near-identical pixels, size target warning |

Settings are remembered in `localStorage`.

### Tips for small files

- Length, frame rate and pixel count matter most. A 3 s clip at 12 fps is far smaller than 5 s at 30 fps.
- Keep **reuse pixels** on, and use ordered (Bayer) dithering or none. Error diffusion dithering (Floyd–Steinberg and the others) changes pixels in every frame, so very little can be reused.
- Raising **tolerance** to 4–12 often saves a lot with little visible change.
- Fewer colors help less than you'd expect, but they do help.

## How it works

1. **Frames.** The page seeks a hidden `<video>` to the middle of each output frame's time slot and draws it to a canvas with the crop and scaling applied.
2. **Palette.** It builds a median-cut palette from a 5-bit-per-channel histogram, sampled from up to 32 frames (or one palette per frame).
3. **Dithering.** It uses ordered Bayer matrices, or error diffusion with optional serpentine scanning. Nearest-color lookups are cached at 6 bits per channel.
4. **Frame differencing.** Pixels that match what's already on screen become transparent, and each frame is cropped to the rectangle that changed. Frames with no changes are merged into the previous one's delay.
5. **Encoding.** It writes GIF89a with LZW compression, a Netscape loop block and centisecond delays (rounding is spread across frames so the total length stays accurate).

## Browser support

The browser has to decode the video itself, so H.264 MP4 works everywhere. WebM works in Chrome and Firefox. HEVC/H.265 `.mov` files from iPhones may only work in Safari; convert them first if needed.

## License

MIT, see `LICENSE`.
