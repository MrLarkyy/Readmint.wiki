# Readmint

> Generated from the `docs/` folder of the repository. Edit it there; changes made on the wiki are overwritten.

**Design your README. Any font, any data, any style.** Readmint renders README graphics from designs you make
yourself and keeps them current with a GitHub Action in your own repository.

## Getting started

1. Write a design (YAML or JSON) in your repository, for example `readmint/designs/card.yaml`. Start from a
   template ([Components and templates](Components-and-templates)) and shape it with the
   [Design format](Design-format).
2. Add this workflow as `.github/workflows/readmint.yml`, with an exact release tag instead of `vX.Y.Z`:

```yaml
name: Readmint

on:
  schedule:
    - cron: "17 3 * * *"
  workflow_dispatch:

permissions:
  contents: write

concurrency:
  group: readmint
  cancel-in-progress: false

jobs:
  render:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: MrLarkyy/Readmint@vX.Y.Z
        with:
          designs: |
            readmint/designs/card.yaml
            readmint/designs/languages.yaml
```

3. Run it once with *Run workflow*. It commits the rendered files and prints the `<picture>` snippet in the log
   group `README snippet`; paste the snippet into your README.

Every input, the permissions the push needs and the errors are in [GitHub Action](GitHub-Action). To try a design
on your machine first, use the [CLI](CLI).

## Pages

- [GitHub Action](GitHub-Action): inputs, outputs, pushing, errors, releases
- [Design format](Design-format): layers, assets, animation, JSON Schema, versioning
- [Expressions](Expressions): placeholders, filters and functions
- [Components and templates](Components-and-templates): the starter templates and the contribution calendar
- [GitHub data](GitHub-data): what the GitHub source provides, privacy, errors
- [Data sources](Data-sources): the data object a design binds to
- [CLI](CLI): render, validate and preview
- [Output formats](Output-formats): SVG, PNG, WebP, APNG and GIF
- [Fonts and licensing](Fonts-and-licensing): your own fonts and when they are embedded
- [Asset loading](Asset-loading): which files and images a design may load
- [Renderer](Renderer): how a design becomes an SVG
- [Editor](Editor): the visual editor
- [Troubleshooting](Troubleshooting): common failures and where to look

Source of these pages: [docs/](https://github.com/MrLarkyy/Readmint/blob/main/docs)
