# Watermark Studio

A single static page that puts your own watermark on any number of photos and videos.

- Live: https://marslinoedwardassistant-bot.github.io/watermark-studio/
- Everything runs in the browser. Nothing is uploaded: photos and videos never leave the device.
- First open asks for two versions of the watermark (a white one and a black one); they are stored in the browser (IndexedDB, localStorage fallback) and reused on later visits.
- Settings: logo size (slider) and position (top-left, top-right, centre, bottom-left, bottom-right), saved with the logo.
- For every file the tool measures the brightness under the mark and picks white or black, whichever is clearer.
- Photos are stamped at full resolution. Videos keep their source resolution and frame rate and are re-encoded at a high bitrate; audio is kept at 192 kbps.
- No build step, no dependencies, no framework: one `index.html`.
