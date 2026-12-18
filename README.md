# munhq/.github

The shared GitHub Actions workflows of munhq. The code lives on the desk server,
and this GitHub repository is its copy, with GitHub Actions on so that other
repositories can call these workflows.

| Workflow | What it does |
|---|---|
| `.github/workflows/npm-publish.yml` | Publishes one npm package with npm trusted publishing (OIDC) and provenance. No npm token. |
| `.github/workflows/attest-release.yml` | Signs the assets of a GitHub release with a build provenance attestation. |

## Publish an npm package

### 1. The caller

Every repository uses the same file name, `.github/workflows/release-npm.yml`,
because npm checks the caller's file name. Pin the shared workflow by commit SHA:

```yaml
name: release-npm
on:
  push:
    tags: ["v*"]
  workflow_dispatch:
    inputs:
      dry-run:
        type: boolean
        default: true
permissions: {}
jobs:
  # Checks that only this repository has (versions of server.json or
  # Cargo.toml, an MCP handshake) go in a job here, before publish.
  publish:
    permissions:
      contents: read
      id-token: write
    uses: munhq/.github/.github/workflows/npm-publish.yml@<commit sha> # <date>
    with:
      package-dir: npm                # folder of the package.json
      wait-for-asset: SHA256SUMS      # only for a wrapper that downloads the release
      dry-run: ${{ inputs.dry-run || false }}
```

Inputs: `package-dir`, `install-command`, `build-command`, `wait-for-asset`,
`tag-prefix` (`v`), `node-version` (24), `environment` (`npm`), `dry-run`.

The workflow refuses to publish when:
- the tag is not the version of `package.json`;
- `repository.url` of `package.json` does not name this repository (npm refuses
  a trusted publish then, with a less clear error);
- the package is `"private": true`.

After the publish it reads the registry and fails unless the version shows a
trusted publisher and, for a public repository, a provenance attestation.

### 2. npmjs.com, once for each package

Packages → the package → Settings:

- Trusted Publisher → GitHub Actions:
  - Organization or user: `munhq`
  - Repository: the repository
  - Workflow filename: `release-npm.yml`
  - Environment name: `npm`
  - Allowed actions: `npm publish`
- Publishing access: "Require two-factor authentication and disallow bypass 2fa tokens".

npm expires a new trusted publisher that no publish validates within 2 days.
Add it when the caller has landed and a version tag is about to be pushed.

A package that was never published has no settings page: its first version is
published by hand with a one-time code, then the steps above apply.

### 3. The repository

- `release-npm.yml` must reach the GitHub copy and run there: move the
  repository with `desk repo move <server> <owner/repo> --keep-actions`.
- Delete any `NPM_TOKEN` secret of the repository. This path never reads it.
- A private repository publishes without provenance: npm cannot verify the
  attestation of a source nobody can read.

## Sign the release binaries

In the release workflow, after the job that uploads the assets:

```yaml
  attest:
    needs: release
    permissions:
      contents: read
      id-token: write
      attestations: write
    uses: munhq/.github/.github/workflows/attest-release.yml@<commit sha> # <date>
```

Then this proves which repository, commit and run made a binary:

```sh
gh attestation verify <file> --repo munhq/<repo> \
  --signer-workflow munhq/.github/.github/workflows/attest-release.yml
```

The shared workflow signs, so the certificate names it as the signer and the
calling repository as the source; without `--signer-workflow` the check fails.

## Changing a shared workflow

Anything these files run can publish every package whose caller points at
them. Callers move their pin to a new commit on purpose, one repository at a
time, and a change here reaches nobody until then.
