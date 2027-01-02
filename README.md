# Composite Actions

A collection of composite GitHub Actions used in my projects.

> NOTE: These actions are intended for my own personal use as they are customized to me. I will not be accepting contributions. These should not be used directly for your projects.

## Usage

### Docker

Checks out the repo, sets up `qemu` (and `buildx` for Docker Hub), signs into Docker, builds an image, and pushes it to the registry.

`publish-private-image` builds a `linux/amd64` image. Pass `registry_url` (the registry prefix for the image name), `username`, `password`, `image_name` and `image_tag`.

`publish-public-image` builds and pushes a `linux/amd64,linux/arm64` image to Docker Hub and requires `username`, `password`, `image_name` and `image_tag`.

Both actions insert their inputs directly into bash, so `image_tag` can use shell expressions such as `${GITHUB_SHA}` and `${GITHUB_REF##*/v}`. Use only trusted values.

```yml
# Private Registry
- uses: justintime50/composite-actions/publish-private-image@v1
  with:
    registry_url: ${{ secrets.DOCKER_REGISTRY_URL }}
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}
    image_name: justintime50/justinpaulhammond
    image_tag: ${GITHUB_SHA}

# Docker Hub
- uses: justintime50/composite-actions/publish-public-image@v1
  with:
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}
    image_name: justintime50/glass
    image_tag: ${{ github.sha }}
```

### Go

Checks out the repo, installs Go (use `go-version` input), and installs `just`. Defaults are in [`bootstrap-go/action.yml`](bootstrap-go/action.yml).

```yml
- uses: justintime50/composite-actions/bootstrap-go@v1
```

### Node

Checks out the repo, installs Node (use `node-version` input, and `registry-url` input for npm publishing), and installs `just`. Defaults are in [`bootstrap-node/action.yml`](bootstrap-node/action.yml).

```yml
- uses: justintime50/composite-actions/bootstrap-node@v1
```

To configure npm publishing:

```yml
- uses: justintime50/composite-actions/bootstrap-node@v1
  with:
    registry-url: https://registry.npmjs.org
```

### PHP

Checks out the repo, installs PHP with Xdebug coverage (use `php-version` input), installs Node (use `node-version` input), installs `just`, and sets up a `traefik` Docker network. Defaults are in [`bootstrap-php/action.yml`](bootstrap-php/action.yml).

```yml
- uses: justintime50/composite-actions/bootstrap-php@v1
```

### Python

Checks out the repo, installs Python (use `python-version` input), installs `just`, and installs `uv`. Defaults are in [`bootstrap-python/action.yml`](bootstrap-python/action.yml).

```yml
- uses: justintime50/composite-actions/bootstrap-python@v1
```

### Shell Lint

Reusable workflow that checks out the repo and runs `luizm/action-sh-checker`, which checks ShellCheck and `shfmt` formatting (use `shellcheck-opts` input to pass `SHELLCHECK_OPTS`, empty by default).

```yml
sh-checker:
  uses: justintime50/composite-actions/.github/workflows/shell-lint.yml@v1
```
