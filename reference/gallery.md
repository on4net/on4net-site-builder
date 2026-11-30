# Galleries: `[gl-gallery]`

A gallery is **the pictures of one media-library folder**, each with a title (required), a description and a date (both optional).
It is made once, and then follows its folder: the owner (or you) adds or removes files in the folder and **syncs**, and the gallery
changes with it. A page shows it with one built-in, in whichever layout suits the page.

```
[gl-gallery name="summer-2026"]                              the gallery's own layout (chosen when it was made)
[gl-gallery name="summer-2026" model="globe"]                a layout for this page only
[gl-gallery name="summer-2026" model="orbit" height="90vh" title="Summer"]
[gl-gallery name="summer-2026" model="scroll" anim="flip"]    pictures fly in as the page scrolls; anim = how one opens large
[gl-gallery name="summer-2026" model="scroll" anim="particles" when="load" hover="wave"]   each picture assembles from particles as it appears; ripples under the mouse
[gl-gallery name="summer-2026" model="scroll" fx="puzzle"]   what scrolling does to a picture: fly (default) / particles / puzzle / mosaic / blinds / focus / unfold
[gl-gallery name="summer-2026" model="json"]                 draws nothing: the data, for a layout of your own
[gl-gallery name="summer-2026" model="scroll" columns="4" columns_tablet="3" columns_mobile="1"]   pictures per row: computer / tablet (<=900px) / phone (<=700px), 1-6 each
[gl-gallery name="summer-2026" model="orbit" mobile_model="scroll"]   another layout on a phone (<=700px)
```

These settings (`columns`, `columns_tablet`, `columns_mobile`, `mobile_model`, `fx`, `when`, `hover`, `fill`) can also be set on the gallery itself (Admin > Galleries, or `create_gallery` / `update_gallery` with `columns`, `columnsTablet`, `columnsMobile`, `mobileModel`, `fx`, `when`, `hover`, `fill`); a shortcode that names one wins, and one left empty uses the gallery's.

`columns` applies to `grid` and `scroll` (and to the plain fallback of the 3D layouts). `columns_tablet` / `columns_mobile` are optional; without them a tablet fits as many as it can and a phone shows two. With `mobile_model` both drawings are in the HTML, and a small script keeps only the one the screen needs (turning the phone reloads the page once).

## Make one, keep it current

1. **Put the pictures in a folder of the media library** - `upload_media` with a `folder` (or the owner uploads a zip into one).
   Only pictures **directly** in the folder are used, not its sub-folders: jpg, png, webp, gif, avif, svg.
2. `preview_gallery_folder` shows what a gallery from that folder would hold.
   **The whole folder, or only some of it:** by default a gallery is every picture of the folder and follows it. To show only chosen
   pictures, make it with `allFolder: false` and list just those in `items`; such a gallery never takes in what is new in the folder
   (sync only drops files that are gone). `update_gallery` with `pictures: [urls]` changes the choice later; `allFolder: true` takes the whole folder back.
3. `create_gallery` with a `name`, the `folder`, a `model`, and `items` for the pictures you can describe (`url` from the preview, `title`,
   optional `description`, `takenOn` as `YYYY-MM-DD`, and `link`). Every other picture starts titled after its file name. It answers the `slug`.
4. `set_gallery_items` writes titles, descriptions, dates **and the order** (the order you send is the order on the page), all or nothing.
5. Put `[gl-gallery name="<slug>"]` on a page; `render_page` to check.
6. Files were added or removed later: **`sync_gallery`**. New pictures join (titled after their file - then name them with `set_gallery_items`),
   pictures whose file is gone leave, and what was written for the rest is kept. `update_gallery` with a new `folder` syncs at once.

A **title is required** for every picture: it is the caption and the alt text. Never leave a file name like `IMG_2041` as the title of
something you publish - write what the picture shows. The description and the date can stay empty.

## Where it sits, and its look

No layout paints a background of its own and none is wider than where you put it: the section takes **100% of the width of its container**,
its text colour is the page's, and the page's own background shows through. The layouts that fill a stage - `waves`, `orbit`, `sphere`,
`globe` - are **100vh** (a full screen) tall by default; `height="80vh"` on the shortcode changes it. `grid`, `scroll` and `json` are
ordinary flowing content and are as tall as their pictures. `globe` pins itself to the screen while the page scrolls, and its section is
taller than `height` to give the scroll room.

## The layouts (`model`)

| `model` | What the visitor sees | Notes |
|---|---|---|
| `grid` | Captioned pictures in columns; a click opens the picture large. | The default. `columns` 1-6. |
| `waves` | A strip of small pictures that blooms around the pointer; a click opens one. | Drawn with three.js loaded from a CDN **only on pages that use it**; falls back to the grid. `height`. |
| `orbit` | The pictures on a ring turning in 3D space; drag to turn it, a click brings one forward, large. | CSS 3D, real `<img>`. **At most 30 pictures** are used. `height`. |
| `globe` | A turning globe of square blocks. Scrolling pins the section and **opens it into a flat wall**, which is then panned through; a click on a block enlarges its picture. | **42 blocks, or 82 when the gallery has more than 42 pictures** (at most 82 are used). Spare blocks repeat pictures (`fill="repeat"`, the default; hidden from readers and search engines) or are plain colour blocks (`fill="tone"`). The section makes itself taller than `height` to give the scroll room; do not put it inside an element with `overflow: hidden`. |
| `scroll` | Pictures come in from outside the screen as the page scrolls - left and right edges from their side, the middle from below - and settle in a grid. A click opens one large. | `anim` chooses how it opens: `zoom` (default, grows out of the picture's place), `fade`, `slide`, `flip` (3D turn), `spin`, `blur` (comes into focus), `particles` (the picture assembles from flying tiles). `when` = when it plays: `open` (default; the pictures fly in on scroll and `anim` plays on opening), `load` (each picture plays `anim` as it appears on the page, in place of the fly-in) or `both`. `fx` chooses what the **scrolling itself** does to a picture: `fly` (default, from the sides) or one that builds the picture as it scrolls into view and takes it apart again on the way back - `particles` (flying specks assemble it), `puzzle` (pieces turn and fit together), `mosaic` (tiles pop in), `blinds` (strips slide in), `focus` (blur to sharp), `unfold` (a card unfolding in 3D); it applies with the default `when="open"`. `hover="wave"` ripples a picture under the mouse. Arrow keys step, Esc closes. Plain CSS/JS, real `<img>`; a reader who asked for reduced motion gets the grid with no flying. `columns` 1-6. |
| `sphere` | The viewer stands **inside** a sphere whose wall is tiled with the pictures, each tilted to face the centre (small and calm in the middle, swelling at the edges). Drag to look around, it drifts slowly and the page's scroll nudges it; a click opens one large over a blurred backdrop (arrows, Esc). | CSS 3D, real `<img>`, no WebGL, so no CORS needs. **At most 120 pictures**; a gallery with fewer is repeated to fill the wall (repeats are hidden from readers and search engines). `height`. |
| `json` | **Nothing.** | For when you design the gallery yourself. See below. |

`model` and `anim` on the shortcode win; without them the gallery's own (set with `create_gallery` / `update_gallery`, or by the owner in
Admin > Galleries) applies. Only the look changes with `model`: the data, the titles and the sync are the same in every layout.

## A link on each picture, where the words sit, likes and ratings

These apply to the **`grid`** and **`scroll`** layouts (the card layouts). The stage layouts (`waves`, `orbit`, `globe`, `sphere`) draw the
picture alone; `json` carries `link` and the totals in its data.

- **Link:** every picture may have a `link` (`https://...`, `/path`, `mailto:`, `tel:` - never `javascript:`), set in `create_gallery` `items`
  or `set_gallery_items`. It is optional; a picture without one shows no button. The **words on the button are one text for the whole
  gallery** (`linkText`, default "Open"). The grid's full-size view shows the button too.
- **Where things sit** - set on the gallery (`create_gallery` / `update_gallery`), and the **caption** (title, date, description) and the
  **link button** each have their own place:
  `capPlace` / `linkPlace` = `outside` (beside the picture, the default) or `inside` (over it, on a soft shade), and
  `capSide` / `linkSide` = `top`, `bottom` (default), `left` or `right`. Both blocks may share an edge or take different ones.
- **Likes, dislikes and stars:** `likes: true` adds like / dislike buttons, `rating: true` adds 1-5 stars with the average and the
  number of raters; they appear under each picture. **`reactAuth` says who may react:**
  - `login` (default) - a signed-in member of the site (the visitor's member account); anyone else is told to sign in;
  - `phone` - the visitor gives a first name, last name and phone number once (kept in their browser). **No code is sent**, so this keeps an
    honest visitor to one answer per picture, not a determined one. The number is what identifies them;
  - `anyone` - nothing is asked; each browser counts once.
  A visitor's second click replaces their first answer (clicking the same like again takes it back). The counts are drawn into the page when it
  is rendered (a page served from a cache can show older numbers) and the page updates them as soon as the visitor reacts. Reactions need the site to be published.
  Tell the owner: with `phone`, the names and numbers are stored (privacy law may apply).

## `model="json"`: the data, for your own layout

The shortcode draws no picture and loads none. It leaves one `<script type="application/json" data-on4-gallery-data>` and publishes the
same object as `window.on4Galleries["<slug>"]`, and fires an `on4:gallery` event on `document` with it as `detail`:

```json
{ "name": "Summer 2026", "slug": "summer-2026",
  "items": [ { "id": "…", "src": "/uploads/…/a.jpg", "title": "Harbour at dusk", "description": "…",
               "date": "2026-03-09", "dateText": "Mar 9, 2026", "year": "2026",
               "link": "https://…", "stats": { "likes": 3, "dislikes": 0, "average": 4.5, "raters": 2 } } ] }
```

`link` is empty when a picture has none; `stats` is present only when the gallery takes likes or ratings.

Build the layout in the page's own markup, CSS and script, reading `window.on4Galleries[slug]` (or listen for `on4:gallery` if your script may
run first). Create the `<img>` elements from `items[].src`, so a picture is only fetched when your layout asks for it. `dateText` is the date in the
page's language; `date` is the ISO form.

## Things to tell the owner

- Adding or removing files in the folder does **not** change the gallery until it is synced (Admin > Galleries > Sync, or `sync_gallery`).
- Moving or renaming a file counts as a removal and an addition: its title, description and date are lost on sync. Rename in the gallery, not in the library.
- Deleting a gallery (`delete_gallery`) leaves the pictures in the library, but a page that still shows it says "This gallery could not be found."
- `particles` and `hover="wave"` need no CORS headers on the picture host (they draw the pictures, never read them back), unlike `waves`. `anim`, `when`, `hover` and `fill` can also be set on the gallery; `hover="off"` in a shortcode switches off a ripple the gallery turned on.
- `waves` reads pictures with WebGL, which needs the picture host to send CORS headers. When the pictures live on another host (a CDN) that does not, the
  page asks this site for them instead (`/api/v1/galleries/image`, only this site's own library pictures), so the effect still works; only if that fails too
  does `waves` show the plain grid.
- `waves` and `globe` are heavy on a phone; they idle off screen and fall back to a plain grid for a reader who cannot run them, but
  prefer `grid` or `orbit` when most visitors are on slow phones.
