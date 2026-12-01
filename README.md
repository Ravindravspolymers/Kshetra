# Kshetra · Integrated sales

A self-contained web page. No build step, no server code.

## Put it on GitHub Pages

1. Sign in to GitHub and create a new repository, for example `kshetra`.
2. On the repository page choose **Add file → Upload files**.
3. Drag in everything from this folder: `index.html`, `README.md`, and the `data` and `vendor` folders. Keep the folders as they are.
4. Press **Commit changes**.
5. Open **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, branch **main**, folder **/ (root)**, and press **Save**.
6. Wait a minute or two, then refresh that page. It shows the address, like `https://<your-user>.github.io/kshetra/`.

Note: on a free GitHub plan a Pages site is public, even if the repository is private. Anyone with the link can open it.

## Try it on your laptop first (optional)

The page loads its data files, so double-clicking `index.html` will not work. From this folder run:

    python3 -m http.server 8000

then open http://localhost:8000.

## Ask tab

Typed questions go to OpenAI. Paste your OpenAI key in the **Your OpenAI key** box on the Ask tab each time you use it. The key stays in that browser tab only; it is never saved or sent anywhere except OpenAI. The eleven suggested questions work without a key.

## Demo, links and print

- **Demo** in the header walks through five screens: Overview, a DMart opening, the map, a voice note and Ask. Adding `#demo` to the address starts it on open.
- **Share** copies a link to the exact view: tab, period, filters and the opening or note on screen.
- **Print** gives a clean page; choose Save as PDF to send it.

## What is inside

- `index.html` – the whole app
- `data/` – sales cube, SKU detail and map shapes
- `vendor/leaflet.js` – the map library, so maps load without a CDN
- Map tiles come from CARTO / OpenStreetMap over the internet.
