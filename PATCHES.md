# Patches on top of upstream

This branch is upstream **v1.4.1** plus the patches below. It exists so that
fixes which are still waiting on review upstream can be built and run. When a
patch is merged upstream, remove its row and rebase onto the new release.

Rows that begin `| #123 |` are read by the publish workflow to fill the
`patched.prs` image label, so keep that format.

## Included patches

| PR | Branch | What it does |
|---|---|---|
| #31 | `fix/date-based-episode-search-v2` | Retries a TV search using the date format (for example `2026.05.12`) when the usual `SxxExx` search finds nothing, for date-named releases. |
| #52 | `fix/webdav-proxy-ghost-streams-v1.4.1` | Stops reading from the WebDAV upstream as soon as the player disconnects, and handles HEAD requests without opening a body stream. Fixes "ghost" streams that kept running after playback stopped. |
| #53 | `feat/movie-category-fallback` | When a movie search finds nothing in Movies, retries once across the TV and Other categories (default `2000,5000,7000`; adult `6xxx` is never requested). Helps pay-per-view and sporting events that indexers file outside Movies. Settings: `searchConfig.movieCategoryFallback`, `searchConfig.movieFallbackCategories`. |
| #54 | `chore/node-24` | Security updates: npm dependencies (production `npm audit` clean), Node 20 to Node 24, `apk upgrade`, and npm/corepack/yarn removed from the runtime image. |

## Image contents

- Base: `node:24-alpine`, with `apk upgrade` applied at build time.
- No npm, npx, corepack or yarn in the runtime image.
- The publish workflow scans each build with Trivy and fails on fixable
  critical or high findings before pushing.

## Versioning

Images are published to `ghcr.io/<owner>/usenet-ultimate`.

- `<upstream version>-<YYYY.MM.DD>` (for example `1.4.1-2026.12.31`) is the tag
  to pin in compose. A second build on the same day adds `.2`.
- `sha-<short commit>` identifies the exact source.
- `patched` always points at the newest build. Do not pin it.

Each image carries labels: `patched.base`, `patched.build`, `patched.prs`,
`patched.node`, plus the standard `org.opencontainers.image.*` ones.
`docker inspect --format '{{json .Config.Labels}}' <image>` shows them.

## Cutting a build

1. Update the table above if the patch set changed, and commit.
2. Tag the commit and push the tag:
   `git tag build-YYYY.MM.DD && git push origin build-YYYY.MM.DD`
3. Wait for the "Publish patched image" workflow to finish.
4. In the compose file, set `image: ghcr.io/<owner>/usenet-ultimate:<upstream version>-<YYYY.MM.DD>` and recreate the container.
5. Add a row to the build history below.

## Build history

| Build | Content | Notes |
|---|---|---|
| local `patched-v9` | v1.4.1 + #31, #52, #53, #54 | Last local build, before moving to dated tags. Node 24.24.0, Alpine 3.25.1, Trivy clean. |
| local `patched-v8` | as v9 without the base hardening | Rollback for v9. |
| local `patched-v7` | as v8 on Node 20 | Rollback for v8. |
