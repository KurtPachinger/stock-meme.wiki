Welcome to the stock-meme wiki!

## Overview
Create a simple design with common options such as fonts, drawing, stencils, user media, and animation presets. Clean UI is easy to customize for special events, features layout toggles, and is mobile-friendly. Uses Interact.js for UX.

### Create
* Text - upload, font-family
* Image - upload, raster, vector, links
* Icon - Font Awesome

### Modify
* UI - density, dark scheme
* Keyboard shortcuts
* Trash
* Layer order
* Draw - erase / color
* Meta - link, onionskin animations, alt text
* Motion - Animate.css presets
* Render - gif output via DomToImage and GifShot
* HTTPRelay - Group draw via mcast

![Stock Meme](https://i.ibb.co/3m6WR6p/Stock-Meme.gif)


## `sm`
### `init`

### `interact`
* `drag` -- 
* `dropzone` -- 
* `resize` -- 
### `mcast`
* `LZW` -- 
* `add` (idx, type, opts) -- 
* `log` -- 
* `post` -- 
* `receive` (fromOldest) -- 
* `url` -- 
* `xhr` -- 
### `stage`
* `canvas` (el, x, y, col) -- 
* `click` -- 
* `draw` -- 
* `svg` (el, x, y, col, edit) -- 
* `type` -- 
### `tools`
* `color` -- colorize `.edit.sel` by type
* `file` -- input text or image files to `tools`. Images may use `tools.fileMax` to be optimized for `mcast`.
* `fileMax` (img) -- reduce image size to meet threshold: bytesize, dimensions.
* `label` -- control ux/ui, add `sm.mcast` effects
* `render` (output) -- composite `stage` animation via `domtoimg` > `gifshot`. Settings are for 1 second at 1/2 screen resolution.
* `set` (el, event, val) -- 
### `vars`
* `stage` -- DOM element
* `tools` -- DOM element
* `unit` -- grid and snap