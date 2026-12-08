<img src="logo.png" alt="" width="76">

# FactLama documentation

**FactLama is an open-source LLM observability and reliability engine.**

The FactLama handbook: product philosophy, system architecture, the
anatomy of a trace, API reference, configuration, privacy model, and a summary
of every architecture decision.

**Published at <https://factlama.github.io/factlama-docs/>**

The site is a reviewer preview, shared by link rather than announced, so
`index.html` carries a `noindex, nofollow` tag to keep it out of search
results. Remove that tag and `robots.txt` when the handbook goes public.

## Contents

| Path | Purpose |
| --- | --- |
| `index.html` | The whole handbook — a single self-contained page, no build step and no runtime dependencies. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is rather than running Jekyll over them. |
| `logo.png` | The 256px mark used by the topbar, the hero and the link-preview image. |
| `favicon.png` | The same mark at 64px, for the browser tab. |
| `robots.txt` | Records the reviewer-preview intent; see the note in the file about why the meta tag is what enforces it. |

## Editing

Open `index.html` and edit it directly. Styles and the small amount of
behaviour (the ADR filter, section navigation) are inline, so the file renders
identically from a local checkout:

```sh
python3 -m http.server --directory . 8080
# then open http://localhost:8080
```

Pushing to `main` republishes the site.

## Brand assets

`logo.png` and `favicon.png` are generated from the master artwork by cropping
it to the llama, centring that on a square white field with ~14% margin, and
resizing. The master has the mark filling only half its width, so using it
uncropped leaves a large white block with a small llama in it. Keep the master
outside this repository and regenerate both files together if it changes.

## Scope

This handbook is the reader-facing surface for a project whose architecture
repository is private. Two rules follow from that:

- **Link only to public repositories.** `factlama-reliability`,
  `factlama-observability` and `factlama-deploy` are public; the architecture
  repository is not. A link into it would 404 for every reader.
- **Carry the substance, not a pointer.** Where a section would otherwise cite
  an internal decision record, the relevant detail belongs in the page itself.
  The architecture decision summaries exist for exactly this reason.

## Related

- [factlama-deploy](https://github.com/Factlama/factlama-deploy) — run the whole stack locally.
- [factlama-reliability](https://github.com/Factlama/factlama-reliability) — verification, policy and judge dispatch.
- [factlama-observability](https://github.com/Factlama/factlama-observability) — SDK, ingestion, query APIs and dashboard.
