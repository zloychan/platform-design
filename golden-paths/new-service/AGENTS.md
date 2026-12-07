# AGENTS.md: services made from the new-service golden path

This file is copied into every repository made from the `new-service` template. Coding agents read it before they
change anything. Owner: the platform team (the template); the product team (their copy).

## Build and test
- Install: `npm ci`. Test: `npm test`. Both must pass before you open a pull request.
- Do not add a dependency without saying why in the pull request description.

## Where things are
- `src/`: the service. `deploy/`: what the platform deploys. Do not edit `deploy/` by hand; change `service.yaml`.
- Who owns this service: the `owner` in `catalog-info.yaml`. Ask that team, not the platform team, about behaviour.

## What you may do
- Open pull requests. Never push to `main`, never merge, never change a workflow under `.github/`.
- Deploy to dev happens on merge. A deploy to prod needs a person to approve it; do not try another way.
- Use the platform's MCP tools for the catalog, logs and metrics. Use no personal tokens.

## When you are stuck
- Say so in the pull request. Missing context here is a platform gap: label the pull request `platform-gap`.