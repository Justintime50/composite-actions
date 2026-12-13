# Composite Actions

A collection of composite GitHub Actions and reusable workflows used in my projects.

> NOTE: These actions are intended for my own personal use as they are customized to me. I will not be accepting contributions. These should not be used directly for your projects.

## Usage

### Docker

Checks out the repo, sets up `qemu` (and `buildx` for the public image), signs into Docker, builds the image, and pushes it to the registry.

Inputs are passed to the shell as environment variables, so `image_tag` must be an already resolved value (e.g. `${{ github.sha }}`), not shell syntax like `${GITHUB_SHA}`. The actions fail fast when it isn't.

```yml
# Private Registry (builds `linux/amd64`)
- uses: justintime50/composite-actions/publish-private-image@v1
  with:
    registry_url: ${{ secrets.DOCKER_REGISTRY_URL }} # Required
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}
    image_name: justintime50/example
    image_tag: ${{ github.sha }}
    build-args: PROD=true # Optional, one `KEY=VALUE` per line, defaults to `PROD=true`

# Docker Hub
- uses: justintime50/composite-actions/publish-public-image@v1
  with:
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}
    image_name: justintime50/example
    image_tag: latest
    platforms: linux/amd64,linux/arm64 # Optional, defaults to `linux/amd64,linux/arm64`
    build-args: | # Optional, one `KEY=VALUE` per line, defaults to `PROD=true`
      PHP_VERSION=8.5
```

Setting `build-args` replaces the default, so include `PROD=true` if the image still needs it.

### Node

Checks out the repo, installs Node (use `node-version` input, defaults to `24`). Installing dependencies and running scripts is left to the caller.

```yml
- uses: justintime50/composite-actions/bootstrap-node@v1
  with:
    node-version: '24' # Optional
    registry-url: https://registry.npmjs.org # Optional, set when publishing to npm
    submodules: true # Optional, checkout submodules, defaults to `false`
```

### PHP

Checks out the repo, installs PHP (use `php-version` input), installs Node (use `node-version` input), installs `just`, and sets up a `traefik` Docker network.

```yml
- uses: justintime50/composite-actions/bootstrap-php@v1
```

### Python

Checks out the repo, install Python (use `python-version` input), installs `just`, and installs `uv`.

```yml
- uses: justintime50/composite-actions/bootstrap-python@v1
```

### Shell Lint

A reusable workflow that lints shell scripts with `shellcheck` and `shfmt` (read-only `contents` permission).

```yml
jobs:
  shell-lint:
    uses: justintime50/composite-actions/.github/workflows/shell-lint.yml@v1
    with:
      shfmt_opts: -i 4 -d # Optional, defaults to `-i 4 -d`
      shellcheck_opts: -s bash # Optional, defaults to none
```

## Development

Every push and pull request runs `actionlint` and smoke tests the actions on GitHub (`.github/workflows/build.yml`). The Docker actions are only tested with inputs they must reject so nothing is ever pushed.

## Releasing

Publishing a (non-pre) release runs `update-stable.yml`, which moves the floating major tag that callers use:

- `v0.x.y` releases move `v1` (this repo has always been consumed as `@v1` while pre-1.0)
- `v1.x.y` releases move `v1`, `v2.x.y` move `v2`, and so on
- Prereleases (e.g. `v0.7.0-rc1`) never move the floating tag, so a single repo can canary one with `@v0.7.0-rc1`
- To move it by hand, run the workflow with an existing release tag
