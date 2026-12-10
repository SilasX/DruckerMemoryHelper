# Picture-memory multiplication

Multiply big numbers in your head using a recognition-memory trick.

Every digit you need but may not write down is stored by looking at **one** picture from a block of ten. To get it back, you look at all ten: the one that feels familiar sits at the digit's position. The app does the bookkeeping for you: which block holds which digit, which picture to look at, which block to open later. You just do the arithmetic and remember pictures.

The method comes from Andrew Drucker's article ["Multiplying 10-digit numbers using Flickr: The power of recognition memory"](https://people.csail.mit.edu/andyd/rec_method) (2011).

## Features

- **Multiply:** long multiplication from 2 × 2 up to 10 × 10 digits. Step-by-step coaching, then a review that separates *calculation slips* (you stored the wrong digit) from *memory slips* (you picked the wrong picture).
- **Memory drill:** tests the picture trick on its own. Study pictures without being told their digits, then pick each one out of its row of ten. Optional mental math between pictures adds working-memory load. Scores are kept per picture type.
- **Picture sources:**
  - **Web photos** (default): random Wikimedia Commons *Featured Pictures*, fetched fresh each session. Photos you've already seen are skipped.
  - **Scenes:** drawn on your device from emoji. Works offline, and is used automatically if the web photos can't load.
  - **Patterns:** abstract shapes, mostly for comparison.
- Dark, light, or system theme. Fits the window. No accounts, no tracking. Your scores and seen-photo list stay in your browser.

## Run it on your own computer

Download `index.html` and open it in a browser. That's all: there is no build step and no server. Web photos need an internet connection; without one the app falls back to scenes.

## Put it on the web (free)

The app is one static file, so any static host works. Three easy options:

### Netlify Drop (fastest, no account to start)

1. Put `index.html` in a folder by itself.
2. Go to <https://app.netlify.com/drop> and drag the folder onto the page.
3. You get a live `…netlify.app` address right away. Sign up to claim the site, or it is removed after a short time.
4. To update it later, open the site in your Netlify dashboard and drag in the new folder.

### GitHub Pages (code and site in one place)

1. Create a **public** repository on GitHub (free accounts need public repos for Pages) and upload `index.html` and `README.md`.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**. Pick `main` and `/ (root)`, then **Save**.
4. After a minute the site is live at `https://<your-username>.github.io/<repository-name>/`. Every push to `main` updates it.

### Cloudflare Pages (direct upload)

1. In the Cloudflare dashboard, open **Workers & Pages** and create a Pages project with **Direct Upload**.
2. Drag in the folder (or a zip of it) containing `index.html`.
3. You get a `…pages.dev` address. Upload a new version the same way to update it.

All three give you HTTPS automatically and let you attach your own domain name later.

## About the photos

Wikimedia Commons photos are freely licensed, but most licenses (such as CC BY-SA) ask that the author and license be credited when the photo is shown publicly. This version of the app does not yet show per-photo credits. Add a credits list before promoting a public site widely.

## License

MIT. See [LICENSE](LICENSE). The photos the app shows come from Wikimedia Commons and keep their own licenses.
