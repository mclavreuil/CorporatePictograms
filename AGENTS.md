# Repository instructions

This repository publishes SVG pictograms for Increcio diagrams. The catalog is `index.json` at the repository root.

## Files and paths

- Use one short top-level directory per category, such as `infra`.
- Use lowercase ASCII letters, digits, and hyphens for directory and file names. Use the `.svg` extension.
- Keep SVGs self-contained, with a fitted `viewBox` and a transparent background. Preserve vector geometry and avoid external references, fonts, and scripts.
- Keep source presentations and working files outside this public repository.

## Catalog

- Store a JSON array at the root of `index.json`. Each item has exactly two fields, `path` and `title`.
- Set `path` to the case-sensitive path from the repository root, written as `category/filename.svg` with a forward slash. Set `title` to a short, descriptive English title.
- Keep entries sorted by `path` and update the index alongside any SVG addition, move, or removal.
- Verify that each indexed path is unique, resolves to an existing SVG, and that every pictogram SVG has an entry.
- Consumers fetch the current index when they need to look up pictograms, then retrieve the selected SVGs using their paths.
