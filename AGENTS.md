# AGENTS.md

This repository is a collection of vendor logos and icons. Each vendor has its own directory (for example `docker/`) holding SVG sources and PNG exports.

## Make an SVG a perfect square with a transparent background

Change only the canvas (`viewBox`). Never scale, move, or redraw the paths.

### 1. Read the current canvas

Find the `viewBox` on the root `<svg>` element. It has four values: `minX minY width height`.

- If there is no `viewBox`, build one from the `width` and `height` attributes: `0 0 <width> <height>`. Remove any units such as `px`.
- If the root `<svg>` has `width` and `height` attributes, set both to the same value or remove them. A mismatched pair keeps the rendered image rectangular even when the `viewBox` is square.

### 2. Square the `viewBox` and center the artwork

Let `side = max(width, height)`. Expand only the shorter dimension, and shift its origin by half the difference so the artwork stays centered:

- Wider than tall: `minX  (minY - (side - height) / 2)  side  side`
- Taller than wide: `(minX - (side - width) / 2)  minY  side  side`
- Already square: no change.

Example from `docker/moby-square.svg`: `0 0 1252 755` became `0 -248.5 1252 1252`, because (1252 − 755) / 2 = 248.5.

For padding on all sides, add `2 × pad` to `side` and subtract `pad` from both `minX` and `minY`.

### 3. Make sure the background is transparent

SVGs are transparent by default. They only get a background if the file draws one. Remove:

- A full-canvas `<rect>` (or `<path>`) that sits behind the logo, usually the first child and the same size as the old `viewBox`.
- A `background` or `background-color` declaration in a `style` attribute or `<style>` block.

Don't remove shapes that are part of the logo itself.

### 4. Keep everything else intact

Leave paths, `fill` attributes, `id`s, and `<style>` blocks unchanged. Some files contain a `prefers-color-scheme: dark` media query that switches the fill to white. Safari ignores that query when the SVG is loaded through `<img>` or a CSS background (WebKit bugs [199134](https://bugs.webkit.org/show_bug.cgi?id=199134) and [294315](https://bugs.webkit.org/show_bug.cgi?id=294315)). That is a browser limitation, not a defect to fix in the file.

### 5. Verify

```sh
grep -o 'viewBox="[^"]*"' path/to/file.svg   # last two values must be equal
grep -c '<rect' path/to/file.svg             # check any matches aren't a background
```

Then open the file in a browser and confirm the logo is centered and the background is transparent.

Write to the file the user names. If they ask for a square variant, don't overwrite the original (for example, edit `moby-square.svg` and leave `moby.svg` alone).
