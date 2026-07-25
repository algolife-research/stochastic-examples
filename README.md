# Stochastic Example Library

The example library for [Stochastic](https://github.com/algolife-research/stochastic),
the node-based generative music environment. The app fetches this content on
demand (nothing here is bundled with the app) and caches it client-side.

## Layout

```
index.json          manifest: version, categories, example + composition lists
examples/*.json     in-app graph examples (Example format: nodes/edges or scenes)
compositions/*.sto  full serialized compositions (the Dune suite, showcase pieces, ...)
build-manifest.mjs  regenerates index.json from the files present
```

The app resolves the library from its `VITE_EXAMPLES_BASE_URL` setting, which
defaults to this repository's raw URL:
`https://raw.githubusercontent.com/algolife-research/stochastic-examples/main`

## Contributing an example

1. **Graph example**: add `examples/<snake_case_key>.json` following the
   `Example` shape (`name`, `category`, `description`, `bpm`, then either
   `nodes` + `edges` or `scenes`). Categories: Tutorials, Demos, Synthesis,
   Generative, Effects & Routing, Composition, Physics & Timing, Orchestral,
   Evolutionary.
2. **Full composition**: save your piece in the app (File → Save) and add the
   `.sto` file under `compositions/`, named in `snake_case` after the piece.
3. Regenerate the manifest: `node build-manifest.mjs`
   (bumps the manifest version, which invalidates client caches).

The app validates every fetched example before loading it (node types, prop
names, edge integrity) — an entry with a typo'd prop or an unknown node type
is rejected with a visible error rather than half-loaded.
