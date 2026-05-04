## Photos s0 redirect

A minimal Manifest V2 extension that redirects Google Photos `usercontent.google.com` image URLs from size constrained variants to their hi-res counterparts using `=s0-no-gm`. Useful for removing unnecessary compression artifacts and improving visual quality when viewing images on the Google Photos website.

By default, only URLs that include `-gm` and a size token (`w*`,`h*`,`s*`) are redirected to avoid forcing originals in place of thumbnails. However, if you have CPU/bandwidth/memory to burn and a high-enough res monitor, you can enable the `rules_thumbnails.json` ruleset in `manifest.json`.

### Compatibility

This branch targets browsers that still support Manifest V2 and `declarativeNetRequest`. Current Google Chrome versions no longer support Manifest V2 extensions, so use the `main` branch for Chrome.

### Install

1. Download or clone this repo.
2. Open your browser's extension management page.
3. Enable developer or temporary extension loading.
4. Click **Load unpacked** or the equivalent action.
5. Select the folder containing `manifest.json`
