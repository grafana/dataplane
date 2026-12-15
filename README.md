<div align="center">
  <img
    src="./docs/img/logo.svg"
    alt="Grafana Logo"
    width="100px"
    padding="40px"
  />
  <h1>Grafana Data Plane</h1>
  <p>Grafana data plane tools and docs</p>
</div>
<div align="center">
  <a href="https://github.com/grafana/dataplane/actions/workflows/ci.yml"
    ><img
      src="https://github.com/grafana/dataplane/actions/workflows/ci.yml/badge.svg"
      alt="Tests & builds status" /></a
  >
  <br />
  <br />
</div>

This is a monorepo of Grafana dataplane tools and docs

## Docs
- [Data Plane Contract - Technical Specification](https://grafana.com/developers/dataplane/)

## backend packages

- [sdata](./sdata/) (**experimental** Structural way of building typed dataframes)
- [examples](./examples/) (Examples of dataplane typed dataframes in json files, and a go library for using them in tests)

## Releases

### Releasing docs

The docs (the [Data Plane Contract](./docs/contract/contract.md) and the Docusaurus site in [docusaurus/](./docusaurus/)) are published to the Grafana Developer Portal at <https://grafana.com/developers/dataplane/>.

- **Production:** To release a docs change, merge a PR to `main`. Changes in the docs and docusaurus folders will be auto deployed via [deploy-to-developer-portal-prod.yml](./.github/workflows/deploy-to-developer-portal-prod.yml)
- **Local preview:** run `yarn docs` from the repo root.

### Releasing `sdata`

[sdata](./sdata/) is a Go module (`github.com/grafana/dataplane/sdata`) that lives in a subdirectory of this repo. Go resolves versions of a nested module from git tags prefixed with the module's directory, so a release is just a tag named `sdata/vX.Y.Z`. There is no release workflow or artifact to build.

1. Merge everything you want in the release to `main` and make sure CI is green.

2. Find the latest version, then tag the commit on `main` and push the tag:

   ```sh
   git fetch --tags && git tag --list 'sdata/v*' --sort=-v:refname | head -n 1
   ```

   ```sh
   git checkout main && git pull && git tag sdata/v0.0.11 && git push origin sdata/v0.0.11
   ```

3. Consumers can then pick it up with `go get github.com/grafana/dataplane/sdata@v0.0.11`.
