# FactLama documentation

The public FactLama handbook: product philosophy, system architecture, the
anatomy of a trace, API reference, configuration, privacy model, and a summary
of every architecture decision.

**Published at <https://factlama.github.io/factlama-docs/>**

## Contents

| Path | Purpose |
| --- | --- |
| `index.html` | The whole handbook — a single self-contained page, no build step and no runtime dependencies. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is rather than running Jekyll over them. |

## Editing

Open `index.html` and edit it directly. Styles and the small amount of
behaviour (the ADR filter, section navigation) are inline, so the file renders
identically from a local checkout:

```sh
python3 -m http.server --directory . 8080
# then open http://localhost:8080
```

Pushing to `main` republishes the site.

## Scope

This handbook is the public surface for a project whose architecture repository
is private. Two rules follow from that:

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
