# DCYC 2027 stage previz

A browser preview of the DCYC 2027 "Beyond the Now" stage. It draws the center LED board (2498 × 1026), the two banners (one 512 × 1026 file, left half / right half) and the two IMAG projection screens (1920 × 1080). For each screen you can pick:

- **Built-in previews**: the nine animation ideas, three banner loops, and the IMAG holding loop or camera + lower third.
- **Media folder**: your renders in `media/`.
- **Upload**: drag a video or image onto a screen's card. It plays only in your browser and is never uploaded anywhere.

You can save combinations as **Looks** (stored in that browser). Space bar plays and pauses. **Full screen** is good for showing the team.

## Setup (once)

1. Create a GitHub repo and push this folder to `main`.
2. In the repo, go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
3. The workflow in `.github/workflows/pages.yml` runs on every push. It rebuilds `media/manifest.json` and deploys the site.

## Adding media

```
media/
  center/    2498 × 1026 renders
  banners/   512 × 1026 renders (left banner = left half)
  imag/      1920 × 1080 renders
```

- Use **H.264 MP4** (or WebM) for video. Browsers can't play ProRes or HAP, so keep those for the show machine. The After Effects build script adds an H.264 output module that writes to `web/center`, `web/banners` and `web/imag`; copy those into `media/`.
- Stills work too (PNG/JPG/WebP).
- The file name becomes the label: `01_Assembly.mp4` shows as "01 Assembly".
- Each file has to be **under 100 MB** (GitHub's limit). Around 8–12 Mbps is plenty for a preview. If you need bigger files, track `media/**` with Git LFS; the workflow already checks LFS files out.
- To test locally, run `python3 tools/make_manifest.py`, then `python3 -m http.server` and open http://localhost:8000. Opening the HTML file directly blocks the manifest fetch, though uploads still work.

## Files

- `index.html`: the whole app (no build step).
- `tools/make_manifest.py`: lists media for the pickers.
- `.github/workflows/pages.yml`: builds the manifest and deploys to Pages.
