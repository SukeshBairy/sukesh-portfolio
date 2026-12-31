# Sukesh Bairy, portfolio

My personal site: a night trek you climb by scrolling, ending at sunrise.

It is one static page with no framework or build step. The scene is drawn with WebGL2, and there is a still image for devices without it.

## Run it

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Files

- `index.html`: the page, styles, scene and dashboard demo
- `v2/index.html`: the same page told in the third person, served at `/v2`
- `fonts/`: Newsreader for headings and Figtree for text, both under the SIL Open Font License
- `images/poster.jpg`: the still image used when WebGL2 isn't available
- `Sukesh_Bairy_Resume.pdf`: the resume visitors can download

## Deploy

Import the repository in Vercel, choose the "Other" preset and leave the build command empty. Every push to `main` goes live.
