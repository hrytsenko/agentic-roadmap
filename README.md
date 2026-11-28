# Agentic Roadmap

An opinionated roadmap for agentic engineering.

Published at [Agentic Roadmap](https://hrytsenko.github.io/agentic-roadmap/), with a [slide deck](https://hrytsenko.github.io/agentic-roadmap/deck/).

## Content

```text
src/content/docs/
  index.mdx        # home
  route.md         # route
  areas/
    index.md       # areas overview
    <area>.md      # area page
  practices/
    index.md       # practices overview
    <practice>.md  # practice page
  environment.md   # environment notes
deck/
  index.md         # slides
```

## Develop

```sh
npm install
npm run guide               # run guide at http://localhost:4321/agentic-roadmap/
npm run deck                # run deck at http://localhost:8080/
npm run build               # build the guide and deck
pre-commit install          # install hooks
pre-commit run --all-files  # run hooks
```
