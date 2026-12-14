# Releasing

Two registries, one rule: no credential on a machine or in CI can make a version installable on its own. A human with 2FA stands between CI and the registry.

## Versions

`Cargo.toml`, `napi/Cargo.toml`, `napi/package.json` and every `optionalDependencies` entry in it carry the same version. A release commit changes those files and `CHANGELOG.md`, and nothing else. A lifecycle script or a workflow file changing in the same commit is a red flag, not a release.

## npm

The maintainer pushes a signed `v*` tag at the release commit. It starts the `napi` workflow, which builds the addon for eight targets and stages all nine packages with provenance. Nothing is installable until each staged version is approved:

```sh
npm stage view <stage-id>       # one id per package, printed by the workflow
npm stage download <stage-id>   # diff against the previous tarball: only what the changelog says
npm stage approve <stage-id>    # 2FA; this is the publish
```

A tag pushed by anyone else stages at most a version nobody approves. Each package's trusted publisher (`nubjs/microbe`, `napi.yml`) allows `npm stage publish` only, and each package requires two-factor authentication and disallows tokens.

## crates.io

Published from the maintainer's own machine at the tagged commit, never from CI. crates.io has no staging step, so a publish from CI would make a stolen push credential enough to ship a crate. The token is scoped to this crate and never written to a file:

```sh
git checkout v<version>
cargo publish --dry-run --locked
cargo publish --locked          # CARGO_REGISTRY_TOKEN in the environment
```

## New packages

A trusted publisher can only be set on a package that exists. A new npm package, such as one for a new platform, gets a `0.0.0` placeholder before the release that ships it:

```sh
npm publish <dir> --access public    # a package.json with only the name, version 0.0.0, license and repository
npm trust github @nubjs/microbe-<platform> --file napi.yml --repo nubjs/microbe --allow-stage-publish --yes
npm access set mfa=publish @nubjs/microbe-<platform>
```

Each command asks for 2FA. One authenticator code in `npm_config_otp` covers the three, run back to back.
