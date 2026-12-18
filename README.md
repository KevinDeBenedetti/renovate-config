# renovate-config

[![CI/CD](https://img.shields.io/github/actions/workflow/status/KevinDeBenedetti/renovate-config/ci.yml?style=for-the-badge&label=CI%2FCD)](https://github.com/KevinDeBenedetti/renovate-config/actions/workflows/ci.yml) [![License](https://img.shields.io/github/license/KevinDeBenedetti/renovate-config?style=for-the-badge)](LICENSE)

> A shared [Renovate](https://docs.renovatebot.com/) preset that any repository can extend to get Renovate's best practices, one weekly update window and a 3-day soak on every release.

## Features

- [`config:best-practices`](https://docs.renovatebot.com/presets-config/#configbest-practices) as the base: digests pinned for Docker images and GitHub Actions, config migration, abandoned-package detection, weekly lock file maintenance
- One update window a week, Monday before 6am (Europe/Paris), with no hourly cap on pull requests
- A 3-day [minimum release age](https://docs.renovatebot.com/key-concepts/minimum-release-age/) on every update, whatever the ecosystem, with security fixes (GitHub and OSV advisories) exempt from it and from the schedule, and the releases of [`KevinDeBenedetti/github-workflows`](https://github.com/KevinDeBenedetti/github-workflows), the account's own reusable workflows, exempt from it
- prek hook revs kept current, from a `# renovate:` comment above each `rev` in `prek.toml`
- Three weekly pull requests, security fixes aside: every non-major update in `renovate/all-non-major`, automerged once its checks pass, every major in `renovate/major-all`, left for review, and the `KevinDeBenedetti/github-workflows` pins in `renovate/github-workflows` (a major of theirs in `renovate/major-github-workflows`), left for review too: a release that removes an input a caller still passes can fail that caller without reporting a check
- Majors of data-owning images (`postgres`, `redis`, `valkey`, `mariadb`, `mysql`, `mongo`, `qdrant`, `seaweedfs`, `minio`, `rustfs`) held for approval on the Dependency Dashboard, then added to the weekly major pull request
- Labels by kind (`dependencies`, `security`, `major`, `github-actions`, `prek`, `data-migration`), and the weekly pull requests always committed as `chore(deps)`

## Prerequisites

- Renovate on the repository: the [Mend Renovate app](https://github.com/apps/renovate) or a [self-hosted run](https://docs.renovatebot.com/getting-started/running/)
- A public repository of this account needs nothing but the release GitHub App installed on it and the `renovate.json` below: the scheduled [Renovate workflow](.github/workflows/renovate.yml) of this repository runs Renovate for every repository listed in [`global.json`](global.json)

## Usage

`renovate.json` at the root of the repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>KevinDeBenedetti/renovate-config"]
}
```

Renovate reads [`default.json`](default.json) from this repository's default branch: a change here reaches every repository that extends it at its next run. Each rule there carries a `description` of its reason.

The repository's own [settings](https://docs.renovatebot.com/configuration-options/) come after the preset's, so they win — another timezone, a daily window, release dates for images outside Docker Hub:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>KevinDeBenedetti/renovate-config"],
  "timezone": "America/New_York",
  "schedule": ["* 0-5 * * *"],
  "packageRules": [
    {
      "matchDatasources": ["docker"],
      "matchPackageNames": ["ghcr.io/**"],
      "minimumReleaseAgeBehaviour": "timestamp-optional"
    }
  ]
}
```

A public repository of this account joins the scheduled run in four steps: install the release GitHub App on it, give it the `renovate.json` above, add `KevinDeBenedetti/<name>` to `repositories` in [`global.json`](global.json), then once merged dry-run it alone with `gh workflow run renovate.yml -f repository=<name>`. Without a `renovate.json` the run skips it: `global.json` does not extend the preset itself, or a repository that names it too would get it twice, its `prek.toml` read twice with it. A private repository is never listed there — this repository and its run logs are public — and keeps a run of its own.

Check the config before a push, as the [Git hooks](#git-hooks) do: the preset and this repository's own config, then the scheduled run's global config. Given no file, the validator reads only `renovate.json`, never `default.json`.

```sh
npx --yes --package renovate -- renovate-config-validator --strict --no-global default.json renovate.json
npx --yes --package renovate -- renovate-config-validator --strict global.json
```

## Caveats

- **Schedule.** Pull requests open only inside the window, security fixes aside: a self-hosted run has to start there, or it opens no update until the next Monday. The [Mend Renovate app](https://docs.renovatebot.com/mend-hosted/job-scheduling/) picks its own times: every 4 hours at best, daily until a Renovate pull request is merged, so a 6-hour window can pass with no run. With the app, widen the window to the whole day, lock file maintenance included: `"schedule": ["* * * * 1"]` and `"lockFileMaintenance": { "schedule": ["* * * * 1"] }`.
- **Cargo.** `config:best-practices` pins dev-dependencies, Cargo's too: `serde_json = "1"` would become `=1.0.x` while every other crate keeps its range. A Rust repository adds a rule with `"matchManagers": ["cargo"]` and `"rangeStrategy": "update-lockfile"` to move `Cargo.lock` only.
- **Grouping and automerge.** Non-major updates share one pull request, majors another, and one failing update holds its whole group: exclude it on the Dependency Dashboard. Renovate merges every non-major pull request itself once each of its checks has passed — the group, lock file maintenance, replacements, non-major security fixes and the repository's own non-major groups — and never one without checks: a repository with no CI is never automerged. Majors and the `github-workflows` pins are never automerged: check that the callers still pass only inputs the new release knows, the ones that run only on `main` included, before merging. The repository's own `groupName` rules keep their own pull request; a package that must stay alone, a checksum pinned next to its version say, gets a rule with `"groupName": null`, and `"automerge": false` too when the repository refreshes that checksum by hand.
- **Release dates.** The soak needs a release timestamp, and Docker images get one from Docker Hub only: an image from another registry never passes it unless a rule sets `minimumReleaseAgeBehaviour` to `timestamp-optional`, as above.
- **prek.** A `rev` is updated only with the comment on the line above it: `# renovate: datasource=github-tags depName=<owner>/<repo>`, any datasource, with optional `packageName=`, `versioning=` and `extractVersion=`. The `rev` is a tag (`rev = "v1.2.3"`) or a commit frozen to its tag (`rev = "<sha>"  # frozen: v1.2.3`, as `prek update --freeze` writes it), whose commit and comment move together.
- **Examples.** `config:best-practices` ignores `**/examples/**`: set your own `ignorePaths` to update the pins there.

## Git hooks

The [prek](https://prek.j178.dev) hooks of `prek.toml` check file hygiene and the workflows, and validate `default.json` and `renovate.json` with `renovate-config-validator --strict --no-global`, and `global.json` as a self-hosted global config with `--strict`. CI runs them on every pull request and every push to `main`.

```sh
prek install           # once after cloning
prek run --all-files
```

## License

MIT — see [LICENSE](LICENSE).
