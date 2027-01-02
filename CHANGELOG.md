# CHANGELOG

## v0.9.0 (2027-01-02)

- Add `setup-just` to `bootstrap-node` action

## v0.8.0 (2027-01-02)

- Add `bootstrap-go` composite action

## v0.7.2 (2027-01-02)

- Pins all upstream GitHub Actions across composite actions and reusable workflows to full 40-character commit SHAs with exact version tag comments
- Sets `persist-credentials: false` on `actions/checkout` in composite actions and `shell-lint`
- Passes inputs via `env:` instead of inline `${{ inputs.* }}` interpolation in `publish-private-image` and `publish-public-image` to prevent shell injection

## v0.7.1 (2026-12-28)

- Fixes the README Docker examples, which omitted required inputs, and documents the inputs and defaults for each action and the shell lint workflow
- Pins the `shell-lint` workflow to `luizm/action-sh-checker@v0.10.0` instead of `master`
- Adds a manual trigger for the `build` workflow

## v0.7.0 (2026-12-13)

- Add `bootstrap-node` composite action
- Add `shell-lint` reusable workflow

## v0.6.0 (2026-12-12)

- BREAKING: Bump `bootstrap-python` default Python version from `3.14` to `3.15`
- Bump internal GitHub Actions to latest major versions (`checkout` v7, `setup-python` v7, `setup-node` v7, `setup-just` v4, `setup-qemu-action` v4, `setup-buildx-action` v4, `setup-uv` v10.4.2)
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
