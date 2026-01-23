## Photos s0 redirect

A minimal Manifest V3 Chrome extension that redirects Google Photos `usercontent.google.com` image URLs from size constrained variants to their hi-res counterparts using `=s0-no-gm`. Useful for removing unnecessary compression artifacts and improving visual quality when viewing images on the Google Photos website.

By default, only URLs that include `-gm` and a size token (`w*`,`h*`,`s*`) are redirected to avoid forcing originals in place of thumbnails. However, if you have CPU/bandwidth/memory to burn and a high-enough res monitor, you can enable the `rules_thumbnails.json` ruleset in `manifest.json`.

### Install

1. Download or clone this repo.
2. Open `chrome://extensions`
3. Enable **Developer mode**
4. Click **Load unpacked**
5. Select the folder containing `manifest.json`