# Kirill Kireev — portfolio

A static English portfolio. No dependencies or build step.

Live site: [lambdaderta.github.io](https://lambdaderta.github.io/).

Run the local preview from this directory:

```sh
python3 -m http.server 4321 --bind 127.0.0.1 --directory dist
```

Open `http://127.0.0.1:4321/`. The entire deployable site is in `dist/`.
To refresh the downloads, replace the two files under `dist/cv/` with
the current English and Russian PDFs.

GitHub Pages publishes `dist/` automatically after a push to `main`.
Only the contents of `dist/` are served; local preview screenshots are ignored.
