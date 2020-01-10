# Cypress

Metabase uses [Cypress](https://www.cypress.io/) for e2e tests. It runs 

# Getting started



# Tips/Gotchas

### `contains`/`get`/`find` 

### Increase viewport size to avoid scrolling

### Code reloading vs test reloading

# Creating/Editing DB Snapshots

At the beginning of each test suite we wipe the backend's db and settings cache.
Typically, we use the default snapshot by adding `before(restore)` at the top.

# Running in CI

## How it runs

## Artifacts