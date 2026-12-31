# Development

## Repository Structure

```
├── Makefile
├── README.md
├── LICENSE
├── packaging/
│   └── arch/
│       ├── local/          PKGBUILD for local development builds
│       ├── ci/             PKGBUILD for GitHub CI builds
│       └── common/         Shared packaging functions (Arch Linux)
├── src/
│   └── usr/share/argvus/svg/
│       ├── ARGVUS-logo.svg       Logotype mark
│       └── ARGVUS-wordmark.svg   Full wordmark
├── tools/
│   └── sh/                 Build and validation scripts
└── docs/
    ├── en/                 English documentation
    └── pt-br/              Brazilian Portuguese documentation
```

## Building

```bash
make build
```

The package is built into `build/dist/`.

## Validation

```bash
make validate
```

Runs PKGBUILD validation and shell script checks.

## Installation

```bash
make install
```

Installs the locally-built package via `pacman -U`.

## Contributing

See [CONTRIBUTING.md](https://github.com/argvus/.github/blob/main/CONTRIBUTING.md).

## GitLab CI

`.gitlab-ci.yml` includes `ci/gitlab/arch-package.yml` from the GitLab project `orbitbits/packaging` (branch `main`). It sets only the inputs that differ from the defaults, such as `pkgbuild_dir` and `validate_command`.

- Merge request: `validate` runs `validate_command` as an unprivileged user, and `spellcheck` runs cspell on the changed files.
- Push to the default branch: the same two jobs are manual, to save GitLab compute minutes.
- Tag `v*`: `package` runs `make validate`, builds the Arch package, writes `SHA256SUMS` and keeps the artifact for one day. `release` creates the GitLab release. `publish` asks `orbitbits/packaging` to publish the package.

If the PKGBUILD names ARGVUS sources as GitHub archives, `package` creates them from the GitLab clones with `git archive`, so the PKGBUILD does not change. No secret is needed: `publish` uses `CI_JOB_TOKEN`.

GitLab and GitHub are independent. Push a tag to each platform to release there. Each platform builds its own copy, so the files of one version can differ. Configure only one of the two repositories as a package source.
