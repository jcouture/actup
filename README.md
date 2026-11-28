# actup

Actup updates external GitHub Actions and reusable workflows in a Git repository. It finds stable releases and updates workflow references. Depending on the repository mode, it writes commit SHAs into workflows or records commits in a lockfile. It is a Go CLI; running it does not require GitHub CLI, Node.js, or Git subprocesses.

## Install

On macOS with Homebrew:

```bash
brew install --cask jcouture/tap/actup
```

With Go:

```bash
go install github.com/jcouture/actup@latest
```

To build the current source, install the Go version in `mise.toml` and run:

```bash
git clone https://github.com/jcouture/actup.git
cd actup
mise install
make build
```

The binary is written to `bin/actup`. Release archives for macOS, Linux, and Windows are available from the [releases page](https://github.com/jcouture/actup/releases).

## Use

Run Actup from anywhere inside the repository you want to update:

```bash
actup --dry-run  # preview changes
actup            # update workflows and, if present, the lockfile
actup --check    # check for updates in CI without writing files
```

Actup scans `.github/workflows/*.yml` and `.github/workflows/*.yaml` directly under the workflows directory. It updates `jobs.<job>.steps[*].uses` for external Actions and `jobs.<job>.uses` for external reusable workflows. It handles Action subpaths such as `owner/repo/path@ref`. Docker references and local reusable workflows are left alone.

Actup chooses the highest eligible stable, complete semantic version (`v1.2.3` or `1.2.3`). It checks GitHub Releases first, skipping drafts, prereleases, releases younger than `min-release-age`, and versions outside any matching `[allow]` rule. If no eligible release exists, it falls back to repository tags; GitHub tags do not provide a publication time for applying the age setting. Unconstrained major version changes are reported as warnings, but are not held back.

### Repository modes

Actup selects a mode based on whether `.github/workflows/actions.lock` exists:

| Mode | Workflow reference | Commit record |
| --- | --- | --- |
| Without a lockfile | `actions/checkout@08c6903cd8c0fde910a37f88322edcfb5dd907a8 # v5.0.0` | The workflow YAML |
| With a lockfile | `actions/checkout@v5.0.0` | `.github/workflows/actions.lock` |

Without a lockfile, Actup writes full commit SHAs for external Actions and reusable workflows. It does not create a lockfile automatically.

With a lockfile, Actup writes exact version tags for external Actions and records their commits, GitHub repository IDs, and transitive dependencies in the lockfile. GitHub Actions still executes the tag from the workflow; the lockfile records and lets Actup verify its expected commit. Composite Action dependencies are read from metadata at the resolved commit. Their declared refs are resolved as written; Actup does not independently upgrade them. External reusable workflows remain SHA-pinned in workflow YAML because the lockfile does not cover them.

To opt in, create `.github/workflows/actions.lock` with the current lockfile schema and an entry for each workflow. For example, if your repository has `.github/workflows/ci.yml`:

```yaml
version: v0.0.3
workflows:
  .github/workflows/ci.yml: []
dependencies: {}
```

Then run `actup` to populate it. Commit the workflow changes and the generated lockfile together. After initialization, let Actup maintain the file.

Local workspace Actions (`./...`) are inspected for nested dependencies. If they use remote Actions, Actup stops because it cannot safely represent that graph. Commit-bound same-repository Actions (`$/...`) can contribute remote dependencies to the lockfile; without a lockfile, remote dependencies reached through them also cause Actup to stop. Expressions and unsupported `uses` values are warned about and left unchanged without a lockfile; with a lockfile, they cause an error rather than an incomplete lock.

### Commands and exit codes

| Command | Behavior |
| --- | --- |
| `actup` | Apply updates. |
| `actup --dry-run` | Report updates without writing; exit 0 if successful, even when updates are available. |
| `actup --check` | Write nothing; exit 0 when current, 1 when updates are needed, or 2 on error. |
| `actup --config <path>` | Read a different config file. |
| `actup --help` | Show CLI help. |
| `actup --version` | Show the binary version. |

`--dry-run` and `--check` cannot be combined. Both inspect workflow references and, in lockfile mode, the dependency graph and lockfile. Normal mode prepares all changes before writing and attempts to restore earlier files if a write fails. A GitHub API error, including a rate limit error, exits with code 2.

## Configuration

The optional `.actup.toml` at the repository root controls release age and can constrain direct Action and reusable workflow updates by repository:

```toml
min-release-age = "24h"

[allow]
"actions/*" = "^7"
"github/codeql-action" = "^4"
```

The default age is 24 hours. Durations use a positive whole number followed by `s`, `m`, `h`, `d`, or `w`. `[allow]` keys are glob patterns matched against `owner/repository`; values are semantic version constraints. `^7` allows stable 7.x releases but excludes 8.x. A more specific matching pattern takes precedence. Repositories without a matching rule have no version restriction. If no eligible release or tag satisfies a rule, Actup warns and leaves that direct reference unchanged. The rules apply to direct updates in both repository modes; they do not rewrite the declared refs of transitive dependencies. Unknown config keys are errors. An explicit `--config` path must exist; it is resolved relative to your current directory when it is not absolute.

Set `GITHUB_TOKEN` to authenticate GitHub API requests. Public repositories can be scanned without a token, but a token raises the API rate limit and is needed when access to private repositories is required.

## Lockfile verification

Before updating a repository with a lockfile, Actup verifies each existing entry against GitHub. It checks repository identity, ref existence, and the locked commit. A moved exact version tag is an error. For a floating ref such as `v5` or `main`, Actup keeps the locked commit if GitHub confirms it is an ancestor of the new tip; a diverged or unverifiable ref is an error. Verification failures stop the update before files are written.

Workflow edits preserve formatting and comments outside the references and version comments Actup manages. The lockfile uses schema v0.0.3 and is validated with GitHub's `actions-lockfile` Go package.

## Develop

The tool versions are pinned in `mise.toml`. Common targets are:

```bash
mise install
make test              # unit tests and coverage
make build             # write bin/actup
make vet               # Go static analysis
make precommit         # format, fix, tidy, analyze, scan, and test
make release-snapshot  # local release archives in dist/
make help              # all targets
```

`make precommit` can modify source files and Go module files. The CI workflow runs tests for pushes to `main` and pull requests targeting `main`. CodeQL runs for pushes to `main`, all pull requests, and the weekly schedule. Version tags trigger the release workflow.

## Verify a release archive

Download the archive, `checksums.txt`, and `checksums.txt.sigstore.json` from the same [release](https://github.com/jcouture/actup/releases). Verify the signed checksums using [Cosign](https://github.com/sigstore/cosign) and the repository's [public key](cosign.pub):

```bash
cosign verify-blob \
  --key https://raw.githubusercontent.com/jcouture/actup/main/cosign.pub \
  --bundle checksums.txt.sigstore.json \
  checksums.txt
```

Then compare the archive's SHA-256 hash with its entry in `checksums.txt`.

## License

[MIT](LICENSE)
