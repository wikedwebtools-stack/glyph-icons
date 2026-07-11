# GLYPH — Bold Duotone Icons

<a hrefs="https://wikedwebtools-stack.github.io/glyph-icons/">https://wikedwebtools-stack.github.io/glyph-icons</a>

48 hand-drawn, duotone icons for interfaces, on a consistent 24×24 grid.
Every icon is built from two layers — a soft base shape and a bold solid
accent — both driven by a single `color`, so the whole set re-themes with
one CSS variable.

## What's in this pack

```
svg/            48 individual SVG icons (two-layer duotone, ready to inline)
fonts/          Icon font — glyph-bg + glyph-fg (woff2, woff, ttf)
css/
  glyph.css       Font-face + duotone stacking classes (for the icon font)
  glyph-svg.css   Minimal styling for the raw SVGs
codepoints.json  Name → unicode codepoint map for the font
```

## Using the SVGs (recommended for most projects)

Inline the SVG directly, or reference it with `<img>`/`background-image`.
Each icon already carries `.glyph-bg` / `.glyph-fg` group classes:

```html
<link rel="stylesheet" href="css/glyph-svg.css">

<span class="glyph-icon">
  <!-- paste contents of svg/home.svg here -->
</span>
```

Change the color anywhere up the tree:

```css
.sidebar { color: #3B82F6; } /* icons inherit via currentColor */
```

## Using the icon font

```html
<link rel="stylesheet" href="css/glyph.css">

<i class="glyph glyph-home"></i>
<i class="glyph glyph-search" style="color:#3B82F6; font-size:28px"></i>
```

Every icon name matches its SVG filename (`glyph-<name>`). The font ships
as two weights — `Glyph-BG` and `Glyph-FG` — stacked automatically via
`::before`/`::after`, which is what produces the duotone look in a
plain `<i>` tag with just one class.

## License

MIT — use it in personal or commercial projects, modify it, ship it. No
attribution required, though it's always appreciated.

## Icons included

bell, bookmark, calendar, camera, cart, clock, cloud, compass, credit-card,
download, droplet, edit, file, flag, flame, folder, gift, globe, heart, home,
image, layers, link, lock, mail, map-pin, message, mic, moon, music, pause,
phone, play, search, settings, share, shield, star, sun, tag, trash, unlock,
upload, user, video, wallet, wind, zap
