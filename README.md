# kirby-workflows

Shared GitHub Actions workflows for slothiestudio's Kirby sites. Each site keeps
four short caller files; checks, deploys and the release PR live here once.

| Workflow         | What it does                                                                                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `deploy.yml`     | Installs Composer (and optionally npm) dependencies and deploys over SSH with [ssh-deploy](ssh-deploy/). Clears Kirby's cache and the Staticache pages afterwards. |
| `check.yml`      | Runs on pull requests: PHP lint, `npm run format:check`, a smoke test and/or Playwright. Auto-merges Dependabot patch groups and deploys them to preview.          |
| `release-pr.yml` | Keeps one "Release: main → live" PR open with a changelog. Merging it deploys live.                                                                                |

The deploy step itself is the [`ssh-deploy`](ssh-deploy/) action in this repo (rsync over SSH),
usable on its own as `slothiestudio/kirby-workflows/ssh-deploy@v1`.

## Site layout these workflows expect

- Kirby with the web root in `public_html/`, `server.php` for PHP's built-in server
- Accounts, cache and sessions in `storage/`, content in `content/`
- Branches: `main` deploys to preview, `live` deploys to live
- Optional: Staticache in `public_html/static/`, `npm run build`, `npm run format:check`, Playwright in `npm test`

## Setup in a site

**1. GitHub environments** `preview` and `Live` (Settings → Environments), each with:

- secrets `SERVER_URL`, `USERNAME`, and `SSH_KEY` (preferred) or `PASSWORD`; optional `SSH_PASSPHRASE`, `SSH_FINGERPRINT`
- variable `SERVER_DIRECTORY`: the project root on the server (not `public_html`)

The deploy job reads these from the environment directly, so callers don't pass secrets.
This also works for site repos outside the slothiestudio organization.

**2. Settings → Actions → General**: allow GitHub Actions to create pull requests (for the release PR).

**3. Caller workflows** in the site's `.github/workflows/`:

```yaml
# preview.yml
name: PREVIEW Deploy website on push

on:
  push:
    branches: ["main"]
  # Started by the Dependabot auto-merge in check.yml (merges made by
  # workflows don't fire push events).
  workflow_dispatch:

jobs:
  deploy:
    uses: slothiestudio/kirby-workflows/.github/workflows/deploy.yml@v1.6.1
    with:
      environment: preview
      php-version: "8.4"
    # Passed by name: secrets: inherit doesn't work across organizations.
    secrets:
      SERVER_URL: ${{ secrets.SERVER_URL }}
      USERNAME: ${{ secrets.USERNAME }}
      SSH_KEY: ${{ secrets.SSH_KEY }}
      PASSWORD: ${{ secrets.PASSWORD }}
      SSH_PASSPHRASE: ${{ secrets.SSH_PASSPHRASE }}
      SSH_FINGERPRINT: ${{ secrets.SSH_FINGERPRINT }}
```

```yaml
# live.yml
name: LIVE Deploy website on push

on:
  push:
    branches: ["live"]
  # Started by the Dependabot auto-merge of live patches in check.yml.
  workflow_dispatch:

jobs:
  deploy:
    uses: slothiestudio/kirby-workflows/.github/workflows/deploy.yml@v1.6.1
    with:
      environment: Live
      php-version: "8.4"
    # Passed by name: secrets: inherit doesn't work across organizations.
    secrets:
      SERVER_URL: ${{ secrets.SERVER_URL }}
      USERNAME: ${{ secrets.USERNAME }}
      SSH_KEY: ${{ secrets.SSH_KEY }}
      PASSWORD: ${{ secrets.PASSWORD }}
      SSH_PASSPHRASE: ${{ secrets.SSH_PASSPHRASE }}
      SSH_FINGERPRINT: ${{ secrets.SSH_FINGERPRINT }}
```

```yaml
# check.yml
name: CHECK Pull request

on:
  pull_request:
    branches: ["main", "live"]

# A new push to a PR cancels its older, still running check.
concurrency:
  group: check-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  check:
    uses: slothiestudio/kirby-workflows/.github/workflows/check.yml@v1.6.1
    permissions:
      contents: write
      pull-requests: write
      actions: write
    with:
      php-version: "8.4"
```

```yaml
# release-pr.yml
name: RELEASE Keep main → live PR up to date

on:
  push:
    branches: ["main", "live"]
  workflow_dispatch:

# One run at a time, so two quick merges can't open two release PRs.
concurrency:
  group: release-pr
  cancel-in-progress: false

jobs:
  release-pr:
    uses: slothiestudio/kirby-workflows/.github/workflows/release-pr.yml@v1.6.1
    permissions:
      contents: read
      pull-requests: write
```

Keep the file names `preview.yml` and `release-pr.yml`: the Dependabot auto-merge starts them by name.

## Inputs

### `deploy.yml`

| Input          | Default | Description                                                                  |
| -------------- | ------- | ---------------------------------------------------------------------------- |
| `environment`  |         | GitHub environment with the server secrets (required)                        |
| `php-version`  |         | PHP version for `composer install`; match the server (required)              |
| `node-build`   | `false` | Run `npm ci` and `npm run build` before deploying                            |
| `node-version` | `24`    | Node version for the build                                                   |
| `exclude`      |         | Extra paths to keep off the server (and protect from deletion), one per line |
| `clear-cache`  | `true`  | After the deploy, clear Kirby's cache in `storage/cache` |
| `clear-static` | `true`  | After the deploy, clear the Staticache pages in `public_html/static` |
| `env-content-salt` | `false` | After the deploy, add `content.salt` to `site/config/env.php` when missing (see below) |
| `env-cookie-key` | `false` | After the deploy, add `cookie.key` to `site/config/env.php` when missing (see below) |

The deploy deletes files on the server that aren't in the repo, except excluded paths.
Always excluded: `content/`, `content-backup-*`, `storage/`, `public_html/media/`, the
Kirby license, `site/config/env.php` (server-only secrets), `config.localhost.php`, and source/tooling files (`src/`, `assets/`, `bin/`,
`tests/`, `package.json`, `composer.json`, configs, README). Dev dependencies aren't installed.

With `env-content-salt: true` and/or `env-cookie-key: true`, the deploy makes sure
`site/config/env.php` on the server has the keys that are turned on, after the sync:

- A key already set, flat (`'content.salt'`) or nested (`'content' => ['salt' => …]`),
  in `env.php`, `config.php` or a domain config: left as it is.
- No `env.php`: creates it with the missing keys, random values made on the server.
  They never pass through GitHub or the logs. The file gets the permissions of
  `config.php` (0640 without one), so the web server can read it.
- `env.php` without a key: adds only that key before its closing `];`. Everything
  already in the file stays as it is; the new file is checked before it replaces the
  old one.
- A config file it can't read (an error in it, or a Kirby class or helper that plain
  PHP doesn't have), an `env.php` it can't edit safely (no `return [ … ];` at the end),
  or no `php` command on the server: leaves everything alone and shows a warning on the
  workflow run. Add the keys by hand.

Needs PHP 7.4 or newer on the server's command line.

Kirby loads `env.php` on its own. A new `cookie.key` logs everyone out of the Panel once;
a new `content.salt` changes the preview links of drafts.

### `check.yml`

| Input          | Default  | Description                                                         |
| -------------- | -------- | ------------------------------------------------------------------- |
| `php-version`  |          | PHP version (required)                                              |
| `php-lint`     | `true`   | `php -l` on `public_html/`, `site/` (without plugins), `server.php` |
| `node-build`   | `false`  | `npm run build`                                                     |
| `node-version` | `24`     | Node version                                                        |
| `format-check` | `true`   | `npm run format:check`                                              |
| `smoke-urls`   | `/panel` | Paths that must load via `server.php`, one per line; empty skips    |
| `playwright`   | `false`  | `npm test` with Chromium and WebKit; uploads the report on failure  |
| `notify`       |          | GitHub usernames to @mention (and so email) when Dependabot opens a PR, auto-merges a patch, or fails its checks |
| `preview-url`  |          | Preview site URL, linked in that email |
| `live-url`     |          | Live site URL, linked in the email after a live patch auto-merge |

## Private Composer packages

Sites that require a private package (e.g. `slothiestudio/slothie-seo`) pass a
`COMPOSER_AUTH` secret to `check.yml` and `deploy.yml`:

```yaml
    secrets:
      COMPOSER_AUTH: ${{ secrets.COMPOSER_AUTH }}
```

Its value is `{"github-oauth":{"github.com":"<token>"}}` with a fine-grained token that
can read the package repos. Store it as an organization secret for **Actions** and for
**Dependabot** (Dependabot PRs only see Dependabot secrets). The secret is optional;
without it, `composer install` runs as before.

## Versions

Sites pin a release (`@v1.6.1`), so a change here never reaches a site unreviewed.
Dependabot (`package-ecosystem: github-actions`) opens a PR in each site for new releases.

To release: merge to `main`, then tag `vX.Y.Z` and move `v1` (`git tag -f v1 && git push -f origin v1`).
Breaking changes (renamed inputs, new required secrets) get a new major version.
