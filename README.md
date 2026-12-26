# SUMIT AI VIDEO STUDIO

A video editor that runs inside Android Chrome. Rendering happens on your phone with
FFmpeg.wasm. No server, no API key, no account, and your videos are never uploaded.

## Features

- Projects saved on the phone (IndexedDB)
- Add several MP4 clips; trim, split, copy, remove, reorder
- Text overlays (English, Nepali, Hindi, emoji)
- Background audio with volume, start point, loop and waveform
- Original sound volume per clip
- Fade in, fade out, fade through black between clips
- Brightness, contrast, saturation
- 9:16, 16:9, 1:1 at 360p / 480p / 720p, 30 fps, H.264 + AAC MP4
- Real progress, cancel, download and share
- Prompt panel: rule-based commands with an editable plan you approve first
- Undo / redo

## Put it online using only your Android phone (free)

1. Create a free account at https://github.com and open it in Chrome.
2. Create a **public** repository, for example `video-studio`. Tick "Add a README".
3. In the repository: **Add file > Upload files**. Choose `sumit-ai-video-studio.zip`
   (do not unzip it). Commit.
4. **Settings > Pages > Build and deployment > Source: GitHub Actions**.
5. **Add file > Create new file**. As the file name type exactly
   `.github/workflows/deploy.yml`, paste the contents of `deploy.yml`, and commit.
6. Open the **Actions** tab and wait for the green tick (a few minutes).
7. Your app is at `https://YOUR-USERNAME.github.io/video-studio/`.

If GitHub hides a menu on the small screen, use Chrome's menu > "Desktop site".
If the workflow ran before step 4, open it in Actions and choose "Re-run all jobs".

To update later, upload a new ZIP with the same name. The workflow rebuilds the site.
The ZIP is unpacked during the build, so the repository itself only shows the ZIP and
the workflow.

## Run on a computer (optional)

Needs Node.js 22.

    npm ci
    npm run dev      # local development
    npm test         # interpreter and timeline tests
    npm run build    # production files in dist/

Browser test (needs Python, Playwright, Chrome, FFmpeg): serve `dist/` under `/my-repo/`,
then `python3 tests/e2e.py http://localhost:8765/my-repo/ MEDIA_DIR OUT_DIR`.

## API keys and server

None.

## Prompt commands (English)

| Command | Effect |
|---|---|
| `trim the first 2 seconds`, `cut the last 3s` | cut from start or end |
| `trim clip 2 from 1 to 5` | keep a range |
| `make it 15 seconds` | keep the first 15 seconds |
| `split at 4s` | split |
| `delete clip 3`, `swap clip 1 and 2`, `move clip 3 to start` | arrange |
| `add text "Sale" at the bottom from 1 to 4 in yellow` | text |
| `increase brightness 10%`, `reduce saturation`, `black and white` | color |
| `mute the original audio`, `mute clip 2`, `music volume 30%` | sound |
| `fade in and fade out`, `add transitions` | fades |
| `vertical`, `landscape`, `square`, `720p` | output |

It matches words, not meaning: negations such as "don't add fades" are not understood.
Always read the plan before approving. It lists what it will not do.

## Limits

- Phone memory is the main limit. Start under 1 minute and 100 MB, at 480p.
  Files over 500 MB are refused. 1080p and 4K export are not offered.
- Keep the screen on and the app in front while exporting.
- If an MP4 will not open, it is probably HEVC (H.265) or HDR. Set the camera to
  H.264 / "Most compatible" and turn HDR off.
- The live preview is approximate. The downloaded MP4 is the real result.
- The first export downloads the engine (about 33 MB), so it needs internet.
- Clearing Chrome's site data deletes saved projects.
- Not included yet: 3D titles, particles, motion graphics, beat sync, speed changes,
  crossfades, green screen, LUTs.

## Code map

    src/lib/exporter.ts      FFmpeg.wasm rendering
    src/lib/interpreter.ts   prompt rules and plan
    src/lib/timeline.ts      trim, split, timing
    src/lib/storage.ts       IndexedDB
    src/lib/media.ts         file reading, waveform (Web Audio)
    src/lib/overlay.ts       text drawing (preview and export)
    src/components/          screens and panels

## Licenses

React and the ffmpeg.wasm wrapper are MIT. The FFmpeg core (`@ffmpeg/core`, with x264)
is **GPL-2.0-or-later**: if you distribute this app, keep its source available
(https://github.com/ffmpegwasm/ffmpeg.wasm). Use only media you have rights to.
