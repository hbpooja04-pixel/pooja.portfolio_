# Pooja · Digital Content Manager

Personal portfolio site for Pooja: brands managed, viral reels, events, and photography.

It's a single static page (`index.html`) with images and videos in `assets/`. No build step and no dependencies.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, pick **Deploy from a branch**, choose `main` and `/ (root)`, then **Save**.
4. The site goes live at `https://<your-username>.github.io/<repo-name>/` within a minute or two.

Netlify, Vercel or Cloudflare Pages also work: import the repo and leave the build command empty.

## Structure

```
index.html        the whole site (HTML, CSS, JS inline)
assets/           logos, photos, reel videos and their cover images
.nojekyll         tells GitHub Pages to serve files as-is
```

## Editing

- Brand logos are the `*-dp.jpg` files; client links point to each brand's Instagram.
- Reels are `<video>` tags pointing at `assets/*.mp4`, with `*-cover.jpg` as posters.
- Fonts load from Google Fonts (Titan One, Lilita One, Josefin Sans, Caveat).
