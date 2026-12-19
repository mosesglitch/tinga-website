# Tinga Website

Landing page for Tinga, which rents out excavators, lowbed trailers, dumper trucks and other heavy equipment.

The hero plays a scroll-driven animation from the frames in `frames/`: the first 24 frames autoplay on load, then scrolling moves through the rest.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python -m http.server 8000
```

## Settings

In the script at the bottom of `index.html`:

- `INTRO_END`: last frame (index) that autoplays on load
- `INTRO_DURATION`: length of the intro, in milliseconds

The scroll length of the animation is set by `height: 500vh` on `.scrolly`.
