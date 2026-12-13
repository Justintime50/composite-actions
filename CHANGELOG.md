# CHANGELOG

## v0.6.0 (2026-12-12)

- BREAKING: Bump `bootstrap-python` default Python version from `3.14` to `3.15`
- Bump internal GitHub Actions to latest major versions (`checkout` v7, `setup-python` v7, `setup-node` v7, `setup-just` v4, `setup-qemu-action` v4, `setup-buildx-action` v4, `setup-uv` v10.4.2)
- BREAKING: Pass `publish-private-image` and `publish-public-image` inputs to the shell via `env` instead of expanding them into the script, so `image_tag` must be a resolved value
- BREAKING: Make `registry_url` required for `publish-private-image`
- Add `actionlint` CI
- Only move the stable tag for non-prerelease releases, drop `workflow_dispatch`, and set `contents: write` on `update-stable`

## v0.5.0 (2026-01-13)

- Split `publish-docker` into `publish-private-image` and `publish-public-image`
- Re-print the image name once published for Docker action

## v0.4.0 (2026-01-12)

- Add `setup-uv` to `bootstrap-python` action
- Fix publish-docker reference

## v0.3.0 (2026-01-12)

- Adds `publish-docker` action
- Creates `traefik` Docker network for `bootstrap-php` action

## v0.2.0 (2026-01-11)

- Adds `coverage: xdebug` to `setup-php` step of `bootstrap-php`

## v0.1.0 (2026-01-11)

- Initial release of `bootstrap-php` and `bootstrap-python` composite actions
