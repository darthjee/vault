# Folder Structure

## Project Root

| Directory / File | Description |
|-----------------|-------------|
| `Dockerfile` | Builds the Vault image (`FROM docker:${DOCKER_VERSION}-dind`, adds bash, installs `source/`, the CLI bundle `build/vault` as `/usr/local/bin/vault` and the completions, `EXPOSE 80`, `VOLUME /var/lib/docker`, `WORKDIR /vault`). |
| `source/` | Files installed into the image: `bin/entrypoint.sh` (the container entrypoint), `bin/install.sh` (the `vault-install` entry) and `lib/*.sh` (function libraries). Owner `dev`. See [source/](#source). |
| `cli/` | The host-side `vault` CLI: `bin/vault`, `lib/*.sh`, `completion/vault.bash`, `completion/_vault`. Owner `cli`. See [cli/](#cli). |
| `install.sh` | The `curl \| bash` installer of the CLI (published as a release asset). Owner `cli`. |
| `test/` | Bats tests and fixtures. See [test/](#test). |
| `scripts/` | Repo scripts for development and CI: `bump_version.sh`, `check_tag_version.sh`, `check_guides_links.sh`, `check_reproducible.sh`, `bundle_cli.sh`, `lint.sh`, `test.sh`, `test_image.sh`, `test_cli_e2e.sh`, `release.sh`, `github_release.sh`, `ci/`. See [scripts/](#scripts). |
| `build/` | Generated, git-ignored: `build/vault` (the CLI bundle) and `build/github-release/` (release assets staged by `github_release.sh`). Owner `automation`. |
| `.circleci/` | CI and release pipeline. |
| `Makefile` | The only entry point for developers and CI. See [Makefile](#makefile). |
| `VERSION` | Current version; checked against the release tag. |
| `DOCKERHUB_DESCRIPTION.md` | Docker Hub page content. |
| `README.md`, `AGENTS.md`, `LICENSE` | README: overview, quick start, links to the guides and a short Security summary (detailed usage lives in `docs/guides/`); project instructions for agents; license. |
| `docs/agents/` | Agent documentation, issues (`issues/`), implementation plans (`plans/`) and temporary per-epic specs (`specs/`, see [specs.md](specs.md)). Every `*.md` here, issues and plans included, is link-checked by `make test-docs`: relative links may point anywhere inside the repo but must resolve (anchors included), other links are `https://`. Name files that do not exist yet in inline code instead of linking them. |
| `docs/guides/` | Portable user guides, owner `product-owner`. `vault/` is self-contained: `README.md` is the index (top block, `**Vault version:** X.Y.Z` line, links to every page), alongside `concepts.md`, `base-image.md`, `docker-run.md`, `cli.md`, `configuration.md`, `operations.md`, `security.md`, `troubleshooting.md`, `examples.md` and `agents-snippet.md`. Consumer repos can copy `vault/` as a whole, so relative links stay inside it and every other link is an absolute `https://` URL. The version line is kept in sync by `bump-version` / `check-version-tag`. Checked by `make test-docs`. |
| `.github/` | PR template, commit message template, Copilot pointer. |
| `.claude/` | Claude agents, check scripts and configuration. |

## source/

| Subdirectory | Description |
|--------------|-------------|
| `bin/` | `entrypoint.sh` — the container entrypoint (`vault-entrypoint`); the only file of the runtime flow that reads environment variables. `install.sh` — the in-image install entry (`vault-install`), run by the root `install.sh` to copy the CLI and completions into a bind-mounted `/install`. |
| `lib/` | Function libraries: `preflight.sh`, `dockerd.sh`, `images.sh`, `compose.sh`, `signals.sh` (sourced by the entrypoint) and `install.sh` (`install_copy`, sourced by `bin/install.sh`). |

## cli/

| Path | Description |
|------|-------------|
| `bin/vault` | Entry point: dispatches the commands and resolves options, `.vaultrc`, name, runtime and `docker run` arguments. The only script that reads the environment, `PWD`, `DOCKER_HOST` and `.vaultrc`. Its `# BEGIN LIBS` / `# END LIBS` block sources the libraries and is replaced by their content in the bundle. |
| `lib/output.sh` | `vault: error/warning/hint:` diagnostics on stderr. |
| `lib/usage.sh` | The usage text. |
| `lib/docker.sh` | `docker_run_cmd`: the single entry point for docker calls (stubbed in tests). |
| `lib/args.sh` | Option, `[dir]` and passthrough parsing into `ARGS_*`. |
| `lib/naming.sh` | Instance name, `vault-<name>` container, `vault-<name>-data` volume. |
| `lib/config.sh` | `.vaultrc` parsing (from stdin), precedence merge, `.vault.env` placement. |
| `lib/guardrails.sh` | Refuses Docker socket mounts and ports 2375 / 2376. |
| `lib/runtime.sh` | `docker` on `PATH`, `docker info` probe, rootless check, runtime selection. |
| `lib/container.sh` | The `docker run` argument list of `up` and `run`. |
| `lib/instance.sh` | Instance state, TTY flags, status output, `docker run` result attribution. |
| `completion/vault.bash` | bash completion (bash 3.2+). Not bundled; installed next to the CLI. |
| `completion/_vault` | zsh completion. Not bundled; installed next to the CLI. |

`scripts/bundle_cli.sh` concatenates the libraries, in a fixed order, into the single
executable `build/vault`.

## test/

| Path | Description | Owner |
|------|-------------|-------|
| `lib/` | Bats tests for `source/lib/`. | `dev` |
| `fixture/` | `docker-compose.yml`, the stack used by the smoke and CLI end-to-end tests. | `dev` |
| `cli/` | Bats tests for the CLI (`cli/bin/vault`, `cli/lib/`, completion); `helpers/` holds the docker stub and CLI loaders. | `cli` |
| `install/` | Bats tests for the root `install.sh`; `helpers/` holds its stub. | `cli` |
| `bash32/` | `Dockerfile` of the bash 3.2 bats image (`BASH32_TEST_IMAGE`) that also runs `test/cli/` and `test/install/`. | `automation` |
| `scripts/` | Bats tests for repo scripts: `scripts/github_release.sh` (stub `gh` in `helpers/`), `scripts/check_guides_links.sh` (on fixture guide trees, with and without a `BOUND`), `scripts/bump_version.sh` and `scripts/check_tag_version.sh`. | `scripts` |

## scripts/

- **Owners.** Top-level `scripts/*.sh` are owned by `scripts`; the path decides the owner, even for scripts coupled to another agent's domain.
- `scripts/ci/` is owned by `automation`.
- **Make is the only entry point.** Developers and CI call make targets, never scripts directly.
- A recipe longer than one line moves to `scripts/*.sh`.
- CI-only steps live in `scripts/ci/`:
  - `docker_login.sh` — `docker login` to Docker Hub.
  - `install_gh.sh` — installs the GitHub CLI from cli.github.com (apt) for the `github-release` job.
  - `setup_buildx.sh` — QEMU / buildx setup for multi-platform builds (creates or selects the `vault-builder` builder).
  - `update_description.sh` — fetches `docker_hub.sh` (pinned) and pushes `DOCKERHUB_DESCRIPTION.md`.
- Build script: `bundle_cli.sh` (builds `build/vault` from `cli/bin/vault` and `cli/lib/*.sh`).
- Release scripts: `release.sh` (multi-arch build and push, imports and exports the registry layer cache, see [release.md](release.md)), `github_release.sh` (GitHub release of the
  CLI assets with `gh`).
- Test scripts: `test.sh` (bats), `test_image.sh` (smoke test), `test_cli_e2e.sh` (CLI end-to-end test),
  `check_guides_links.sh [ROOT [BOUND]]` (link check of the guides and agent docs; `ROOT` defaults to
  `docs/guides`, `BOUND` defaults to `ROOT` and relative links must stay inside it).
- Manual check: `check_reproducible.sh` (builds the image twice with `--no-cache` and compares the layer digests; not run in CI, see [release.md](release.md#checking-reproducibility)).
- Everything under `scripts/` is shellchecked by `make lint`.

## Makefile

| Target | Behaviour |
|--------|-----------|
| `bundle-cli` | Builds the CLI bundle `build/vault` (`scripts/bundle_cli.sh`). |
| `buildx-builder` | Creates the `BUILDER` (`vault-builder`) `docker-container` builder from `BUILDKIT_IMAGE` when it does not exist yet. |
| `build-image` | Depends on `bundle-cli` and `buildx-builder`, then `docker buildx build`s the image as `IMAGE` on the `BUILDER` builder (`--output type=docker,rewrite-timestamp=true`, loaded locally) with `SOURCE_DATE_EPOCH` (env, default `0`) and `--build-arg APK_REFRESH`, importing the registry layer cache `BUILD_CACHE` when set and passing `--build-arg DOCKER_VERSION` when set. Never exports the cache. See [release.md](release.md). |
| `lint` | shellcheck over `source/`, `scripts/`, `cli/` and `test/`, plus `cli/bin/vault`, `cli/completion/vault.bash` and `install.sh` (`scripts/lint.sh`). |
| `test` | Builds the CLI bundle, then bats over `test/lib/`, `test/cli/`, `test/install/` and `test/scripts/` on `BATS_IMAGE`, `test/cli/` and `test/install/` again on the bash 3.2 image, and `zsh -n cli/completion/_vault` (`scripts/test.sh`). |
| `test-docs` | Checks the links of every `*.md` under `docs/guides/` (`scripts/check_guides_links.sh`) and under `docs/agents/` (`scripts/check_guides_links.sh docs/agents .`), on the host. Guides: relative links stay inside the tree. Agent docs: relative links stay inside the repo. Both: relative links resolve (anchors included), other links are absolute `https://`, no reference-style links, no images; code is ignored. One `test-docs: OK (<n> file(s))` line per tree. |
| `test-image` | Depends on `build-image`, then runs the smoke test (`scripts/test_image.sh`). |
| `test-cli-e2e` | Depends on `build-image`, then runs `scripts/test_cli_e2e.sh` (CLI end-to-end test). |
| `bump-version [VERSION=patch\|minor\|major\|X.Y.Z]` | Bumps from `VERSION` (default `patch`) or sets an explicit version, then updates `VERSION`, the README `**Current Version:**` / `**Next Release:**` links and the `VAULT_VERSION` lines of `cli/bin/vault` and `install.sh`, and the `**Vault version:**` line of `docs/guides/vault/README.md` (`scripts/bump_version.sh`). |
| `check-version-tag TAG=X.Y.Z` | Fails unless the tag matches `VERSION`, the README, the `VAULT_VERSION` lines and the `**Vault version:**` line of `docs/guides/vault/README.md` (`scripts/check_tag_version.sh`). |
| `release TAG=x` | Depends on `bundle-cli`; multi-arch build and push (`scripts/release.sh`), importing `RELEASE_IMAGE:buildcache` and exporting it (`mode=max`) when `PUSH=true`. Passes `APK_REFRESH`. Fails fast without `TAG`. See [release.md](release.md). |
| `github-release TAG=X.Y.Z` | Builds the CLI bundle and `SHA256SUMS`, creates (or reuses) the GitHub release and uploads the assets (`scripts/github_release.sh`). Fails fast without `TAG`. |
| `update-description` | Pushes `DOCKERHUB_DESCRIPTION.md` to Docker Hub (`scripts/ci/update_description.sh`). |
| `ci-release-setup` | CI-only: buildx setup and Docker Hub login. |
| `ci-github-release-setup` | CI-only: installs the GitHub CLI (`scripts/ci/install_gh.sh`). |

| Variable | Default | Purpose |
|----------|---------|---------|
| `SHELLCHECK_IMAGE` | `koalaman/shellcheck:v0.11.0` | Image used by `make lint`. |
| `BATS_IMAGE` | `bats/bats:1.14.0` | Image used by `make test`. |
| `BASH32_TEST_IMAGE` | `vault-bash32-test:local` | bash 3.2 bats image built from `test/bash32/` by `make test`. |
| `ZSH_IMAGE` | `zshusers/zsh:5.9` | Image running `zsh -n` on the zsh completion in `make test`. |
| `IMAGE` | `darthjee/vault:dev` | Tag built by `build-image` and tested by `test-image` and `test-cli-e2e`. |
| `SMOKE_TIMEOUT` | `120` | Seconds `test-image` and `test-cli-e2e` wait for the stack to answer. |
| `RELEASE_IMAGE` | `darthjee/vault` | Repository `release` pushes to. |
| `PUSH` | `true` | Whether `release` pushes (set `false` to build only). |
| `DOCKER_VERSION` | unset (Dockerfile default) | Base image version passed as a build arg. |
| `BUILDER` | `vault-builder` | `docker-container` buildx builder used by `build-image` (created by `buildx-builder`). |
| `BUILDKIT_IMAGE` | `moby/buildkit:v0.33.1` | BuildKit image `buildx-builder` creates `BUILDER` from. |
| `APK_REFRESH` | UTC month (`date -u +%Y-%m`) | Cache-bust build arg of the `apk` layer, passed by `build-image` and `release`. |
| `SOURCE_DATE_EPOCH` | `0` (env) | Layer timestamp of reproducible builds; read from the environment by `build-image`, not a make variable. |
| `BUILD_CACHE` | `darthjee/vault:buildcache` | Registry layer cache `build-image` imports (`--cache-from`); empty (`BUILD_CACHE=`) disables the import. |
