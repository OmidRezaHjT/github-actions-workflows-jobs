# GitHub Actions: Job Artifacts, Outputs & Caching

A practice project for learning how data moves between jobs in GitHub Actions, using a small React + Vite app.

## Pipeline

Defined in [`.github/workflows/demo.yml`](.github/workflows/demo.yml). Runs on every push to `main`.

```mermaid
graph LR
  test --> build --> deploy
```

| Job | What it does |
|---|---|
| `test` | Installs dependencies, lints and runs tests |
| `build` | Builds the app, sets the JS filename as a job output, uploads `dist` as an artifact |
| `deploy` | Downloads the artifact, prints the filename, deploys (placeholder) |

## Concepts

- **Job dependencies:** `needs` runs the jobs in order.
- **Artifacts:** `upload-artifact` and `download-artifact` pass the build files to `deploy`.
- **Job outputs:** `build` passes a value to `deploy` through `$GITHUB_OUTPUT`.
- **Caching:** `actions/cache` stores `~/.npm`, keyed by the hash of `package-lock.json`.

## Run locally

```bash
npm ci
npm run lint
npm run test
npm run build
```
