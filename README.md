# Soft-Board Mood Board

A cozy digital mood board and scrapbook. It runs entirely in the browser: boards, folders, photos and stickers are saved in the browser's local storage. There is no backend.

## Run it locally

Open `index.html` in a browser. The page loads React and the export library from cdnjs, so an internet connection is needed.

## Publish on GitHub Pages

1. Create a new public repository on GitHub, for example `softboard`.
2. Upload `index.html` and `README.md` to the repository root (or use the commands below).
3. In the repository, go to **Settings > Pages**, set **Source** to **Deploy from a branch**, choose branch `main` and folder `/ (root)`, then save.
4. After a minute, the site is live at `https://<your-username>.github.io/softboard/`.

## Notes

- Data lives in the browser you use. It does not sync between devices or browsers.
- Clearing site data for the GitHub Pages address erases your boards and stickers.
- Browsers allow roughly 5 MB of local storage, so many large photos or imported stickers can fill it.
