# Video: `[gl-video]` (background, banner, inline, and played by the scroll bar)

One built-in places a video anywhere (a page, a section, a theme layout, a blog post). Use it instead of writing a `<video>` tag: it
loads nothing until the block is near the screen, picks a file that suits the visitor's screen and connection, steps down to the medium file
when the connection stalls, pauses when off screen, and shows the poster to a visitor who asked for less motion.

```
[gl-video mode="scroll" src="/uploads/…/high.mp4" mid="/uploads/…/mid.mp4" poster="/uploads/…/poster.jpg" scroll="300vh"]
[gl-video mode="background" src="…" poster="…"]            put it inside a section; the section's content goes above it
[gl-video mode="scroll" src="…16x9-high.mp4" mid="…16x9-mid.mp4" portrait="…9x16-high.mp4" portraitmid="…9x16-mid.mp4" poster="…" portraitposter="…"]
[gl-video mode="banner" src="…" height="70vh" fit="cover"]
[gl-video mode="inline" src="…" controls="true" width="720px"]
[gl-video mode="scroll" alpha="true" src="…/alpha-high.mp4" poster="…"]   transparent background
```

| Parameter | Meaning |
|---|---|
| `mode` | `background` (default: fills the section it is in, behind the content), `banner` (own height, 60vh by default), `scroll` (the scroll bar plays the film), `inline` (a clip in the text) |
| `src` | The best-quality file (required). An MP4 (H.264). |
| `mid` | Optional 720p file, for tablets, phones and slow connections (Save-Data and 2g/3g get it). **There is no lower quality: a 480p file is never used**, so give `mid` for every hero. |
| `portrait`, `portraitmid`, `portraitposter` | The **9:16** set for a screen taller than it is wide (a phone held upright). `src`/`mid`/`poster` are the 16:9 set for wide screens. The block picks the set by the screen's shape, and swaps it (at the same point of the film) when the phone is turned. |
| `poster` | A picture shown until a frame is ready. Always give one: it is also what search engines, no-script and reduced-motion visitors see. |
| `alpha` | `true` when the MP4 holds the picture on the **left half** and its mask on the **right half** (see below). |
| `webm` | An alpha WebM for the browsers that play one (everything but Safari); `src` then serves Safari. |
| `height`, `width` | Box size: `60vh`, `480px`, `100%`. Defaults: scroll 100vh, banner 60vh, background the whole section, inline the clip's own. |
| `scroll` | `scroll` mode only: how much scrolling plays the whole film (default `300vh`). Longer = slower, smoother. |
| `fit`, `position` | `cover` (fills, crops) or `contain` (whole video); `position` says which part stays in view (`center`, `top`, `left bottom`). |
| `loop`, `controls` | Looping (default on; not used in `scroll`) and the player controls (`inline` only). |
| `load` | `stream` (default): the browser fetches the file as it plays. `blob`: the whole file is downloaded first and played from memory, so a scrolled video never stalls on the network (iPhone, `scroll` mode; files up to 60 MB; falls back to `stream` on failure; the speed is read from the download, and a file that would take over 8 s is dropped for the next one down (with none left, only the poster shows); a bucket/CDN file needs CORS GET). Try both on a real iPhone. |
| `label` | A description for screen readers. Leave empty when the video is decoration. |

A `background` video is positioned against its parent, so put it **inside** the section whose background it should be, and the section
gets `position: relative` automatically. Put the text in the same section; it draws above the video.

## What to tell the person to do with each video (this is what makes it smooth)

The block cannot make a heavy or badly-encoded file smooth. The browser can only jump to any frame at once when almost every frame is a
key frame, so **a clip for `mode="scroll"` must be encoded that way**. Tell the person this before they upload, and do not publish a
`scroll` block over a normal screen recording.

1. **Keep it short and silent**: 5-10 seconds, no audio, 30 fps.
2. **Make two files with ffmpeg** (`-g 2` = a key frame every second frame; `+faststart` lets it start before the download ends):

```bash
ffmpeg -i input.mov -an -vf "scale=-2:1080,fps=30" -c:v libx264 -preset slow -crf 24 -g 2 -keyint_min 1 -pix_fmt yuv420p -movflags +faststart high.mp4
ffmpeg -i input.mov -an -vf "scale=-2:720,fps=30"  -c:v libx264 -preset slow -crf 25 -g 2 -keyint_min 1 -pix_fmt yuv420p -movflags +faststart mid.mp4
```

   **Make a 9:16 set as well** for every video that is meant for phones: a wide clip cropped to a tall screen shows only its middle. Shoot or export
   the film twice (16:9 and 9:16), then run the same two commands on the vertical master with `scale=-2:…` swapped for the short side
   (`scale=1080:-2` and `720:-2` for `portrait` and `portraitmid`). Pass them as `portrait` and `portraitmid`, and give
   a `portraitposter`. With only one set, `fit="cover"` crops it to the screen.
3. **Aim for under 15-20 MB per file** (raise `-crf` or shorten the clip when it is more). Above that, phones stutter. The library takes up
   to 100 MB per video, but that is a ceiling, not a target.
4. **Upload the MP4s** (`upload_media`, or the panel's Upload files; or put them in one folder, zip it and use the panel's **Upload zip**, which unpacks it into a folder named after the zip with the file names unchanged), then use the returned `url`s as `src` and `mid`.
   Upload a poster (a JPG of the first frame, under 800 KB) and pass it as `poster`.

### A transparent background

A plain MP4 cannot be transparent, and alpha WebM / HEVC-alpha do not play everywhere. The one format that does is a **packed MP4**: left half
the picture, right half its mask (white = visible, black = see-through). The block draws it onto a canvas, in every browser, and the key frames
the scroll needs are kept. Make it from a source that has alpha (a `.mov` ProRes 4444, or a PNG sequence):

```bash
ffmpeg -i input.mov -an -filter_complex "[0:v]format=rgba,split[c][a];[a]alphaextract[m];[c][m]hstack" \
  -c:v libx264 -preset slow -crf 24 -g 2 -keyint_min 1 -pix_fmt yuv420p -movflags +faststart alpha-high.mp4
```

Make `mid` the same way with a smaller `scale` in front of `split` (`scale=-2:720,format=rgba,split…`), and pass `alpha="true"`.
The file is twice as wide as the picture, so give the picture half the width you would otherwise: a 1080p picture is a 3840x1080 file.
Keep alpha clips short; they are the heaviest.

## Safari and iPhone

MP4 (H.264, `yuv420p`, as the commands above make it) is the format Safari plays best; no other file is needed for it. What differs in Safari, and what
the block already does about it:

- iOS fetches no frame of a paused clip until it has played once, so a scroll clip is woken with a muted play-then-pause. The video is always
  `muted` and `playsinline`; without both iOS refuses to play it inside the page.
- Scrubbing seeks by key frame (`fastSeek`), which is why `-g 2` matters even more there. Low Power Mode on iPhone can still stop a video from
  decoding: the poster then stays, which is why `poster` is always given.
- A transparent (`alpha`) clip is read by WebGL, which needs the files to answer with **CORS** when they are on another address than the site
  (an R2 bucket or a CDN): allow the site's address in the bucket's CORS rules (`GET`, `HEAD`, header `Range`). Same address = nothing to do.

## Rules

- **Never** use a video for `scroll` mode that was not encoded as above, and never promise perfect smoothness on a very old phone: say that the
  `mid` file is what protects it.
- `webm`/HLS are not needed for any of this. HLS (a zip with the playlist and segments, sent with the panel's "Upload zip") is for long videos that simply play; it cannot be scrubbed
  smoothly and is not what `[gl-video]` takes.
- Without JavaScript, or with reduced motion, the poster is what is shown: the page must still make sense with it.
- One `scroll` block tall enough to scroll through is a section of its own; do not nest it inside a section that has `overflow: hidden`
  (it stops the sticky frame from sticking).
