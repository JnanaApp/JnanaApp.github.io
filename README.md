# JnanaApp.github.io

The website for [Jnana](https://github.com/JnanaApp), a local-first desktop knowledge app.

One static page. No build step, no dependencies, no JavaScript. GitHub Pages serves
`main` at the repository root, so pushing to `main` deploys.

```
index.html      the page
style.css       tokens mirrored from the app's src/main.css
fonts/          DM Sans + Newsreader, latin subset, self-hosted (84 KB total)
screenshots/    graph.png, pdf-markup.png, ai-citations.png
favicon.svg
```

## Working on it locally

```bash
python -m http.server 8000
```

Open <http://localhost:8000> and check it at 1280px and 375px wide.

## Adding the screenshots

The page currently renders three dashed placeholder boxes at the exact final size.
Capture each at **2560×1600** from a demo vault (these become permanently public,
so do not shoot your real notes), save into `screenshots/`, then in `index.html`
delete the placeholder `<div>` and uncomment the `<img>` tag above it.

| File | Shows |
| --- | --- |
| `graph.png` | The knowledge graph: notes as nodes, wikilinks as edges |
| `pdf-markup.png` | A PDF with pen marks, a highlight and a text box |
| `ai-citations.png` | An AI answer with citations back to source notes |

## Turning the download button on

When the first release is published, replace this line in `index.html`:

```html
<span class="btn btn--pending" aria-disabled="true">Downloads coming soon</span>
```

with:

```html
<a class="btn" href="https://github.com/JnanaApp/jnana/releases/latest">Download</a>
```

The three `https://github.com/JnanaApp` links (nav, hero, footer) should point at the
app repository once it is public.

## No third-party requests

The page claims your data stays on your machine, so the page itself loads nothing
from anyone else: fonts are self-hosted, there is no analytics and no CDN. This
check must return only `github.com` links:

```bash
grep -oE 'https?://[a-zA-Z0-9.-]+' index.html style.css | sort -u
```
