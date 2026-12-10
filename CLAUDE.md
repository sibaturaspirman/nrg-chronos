# CHRONOS 2026 – Photo NRG kiosk (30 Years Rinaldy Yunardi)

Built Dec 2026 from the "Different / Another Side of You" Brightspot kiosk (same engine: camera, MediaPipe
person mask + auto-framing, admin panel, QR upload). Portrait 4K touch-screen photobooth. A guest picks one of
3 client frames, takes **2 shots**, and gets a 4x6 print (2 strips side by side, each with the 2 photos) plus a QR.
Plain HTML/CSS/JS, no build, no npm deps. Everything lives in `index.html`. Reply to the team in Indonesian.

Run: `npx http-server chronos-kiosk -p 5710 -c-1` → http://localhost:5710 in Chrome (must be http, not file://:
the camera and the frame-window detection both need it).

## Files
- `assets/frame-copper.webp` (Art Nouveau, bronze), `frame-silver.webp` (Art Deco), `frame-gold.webp` (Victorian):
  client frames, 1200×1800 = the whole 4x6 sheet, photo windows already **transparent**.
- `assets/curtain.jpg`: black curtain = UI background on every screen AND the backdrop behind the guest (remove bg, default ON, client request; needs internet for MediaPipe).
- All text uses the IQOS font (client request, no serif).

## How it works
- `LENSES` = the 3 frames, labels ART NOUVEAU (bronze, file frame-copper), ART DECO (silver), VICTORIAN (gold). Photos: camera image on the curtain, no colour grade (`plainPhoto`).
- `prepFrame()` finds the transparent windows (alpha < 128, > 2% of the sheet) → `L.slots` = boxes as fractions;
  upper window of a strip = shot 1, lower = shot 2. Photos are cover-cropped (centre) into each box and the frame is drawn on top.
- Shots still render at the 1.2 ratio (Vision masks depend on it); the capture preview shows only the centre
  0.8 crop (`.pv` 720×900 over a 1080×900 canvas) = what lands in the portrait windows.
- `drawSheet` = full 4x6 (print, 2400×3600, admin "Download print 4x6"); `drawStrip` = left half
  (on-screen result + QR download, 1200×3600). `showResult()` prints that JPEG via `printSheet()` when `cfg.autoPrint` is on (default): hidden iframe, `@page` size 4in 6in, margin 0, `cfg.copies` pages (1–4, default 1). Settings live in the kiosk popup (tap top-left or key `1`).
- Remove bg edge: Vision mask alpha = smoothstep(.3,.7) of the confidence, live frames blended 45% with the previous mask, then `featherMask()` blurs it (`FEATHER` = px per 1000 px width).
- Tagline "CURIOSITY BEYOND TIME" (`TAGLINE`, IQOS bold, up to `TAG_PX` 34, shrinks to fit `TAG_MAXW`) is drawn in `drawSheet` above each strip, engraved (`hi` edge + `ink` per lens). To make room, each strip of the frame art + its windows is scaled by `FS` = (1800-`DROP`)/1800 (~98%, proportional) and sits on the bottom edge; the sheet stays 1200x1800 (print 2400x3600).
- Start-screen logo = `assets/logo-chronos.webp` (client file).
- No glitch FX. localStorage key `nrg_chronos_v1`. **Jarak foto** (admin button, key `2`, or Ctrl/Alt+L) stores `cfg.layout.preview` / `printL` / `printR`, each `{x,left,size,top,gap}`. `LAY_DEF` is a no-op on the detected frame windows; sliders shift and scale that strip (frame + photos together). Preview drives the on-screen strip; print L/R drive each half of the 4x6.
- QR upload matches Brightspot: `publish()` POSTs the strip JPEG (`buildDownload`, 1200×3600) to `cfg.uploadUrl` (default `https://photo-ai-iims.zirolu.id/v1/jdmfest`) with `Authorization: cfg.uploadAuth`, multipart `name`/`phone`/`file` (name `Chronos`, phone `1`, file `chronos.jpg`). Response `file` URL → QR. Fallback QR uses `cfg.qrBase` + session ID on failure/offline. Retry button `#qrRetry`.
- `window.__pd`: `go`, `chooseLens`, `capture`, `S`, `cam` (`cam.setPhoto(img)` replaces the camera), `lenses`, `buildSheet`.

