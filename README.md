# Cole Abruzi — Goaltender Site

Plain HTML/CSS/JS replacement for the Google Sites page. No build step, no dependencies.

## Structure

```
index.html      Home — profile, quick facts, current stats, contact
videos.html     Highlight clip list (placeholders until links are added)
schedule.html   Tournament schedule
stats.html      Season-by-season stats table + accomplishments
assets/css/     Stylesheet
assets/js/      Mobile nav toggle + active-link highlighting
```

## Local preview

Open `index.html` directly in a browser, or serve it locally:

```
python3 -m http.server 8000
```

then visit `http://localhost:8000`.

## Updating content

- **Stats**: edit the table in `stats.html` and the two stat cards in `index.html`.
- **Schedule**: edit the list in `schedule.html`.
- **Videos**: each clip in `videos.html` has a `.video-embed` div with a placeholder.
  To embed a real video, replace the placeholder with an iframe, e.g. for YouTube:

  ```html
  <div class="video-embed">
    <iframe src="https://www.youtube.com/embed/VIDEO_ID" title="..."
      allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen></iframe>
  </div>
  ```

## Deploying to GitHub Pages

1. Push this repo to GitHub (branch `main`).
2. In the repo on GitHub: **Settings → Pages**.
3. Under "Build and deployment", set **Source** to "Deploy from a branch".
4. Pick branch `main`, folder `/ (root)`, then **Save**.
5. GitHub will publish the site at `https://<username>.github.io/cole-abruzi-web/` (or your custom domain, if configured under Settings → Pages → Custom domain).
