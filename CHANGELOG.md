# Changelog

All notable changes to actup are documented here.

---

## v0.3.0 - 2026-11-28

- Support `[allow]` version constraints for direct Action and reusable workflow updates in both SHA-pinned and lockfile repositories.
- Add opt-in workflow lockfile mode: repositories with `.github/workflows/actions.lock` keep exact Action versions in workflow YAML and lock their commits, repository identities, and transitive dependencies in the lockfile. Repositories without a lockfile continue to use SHA pins in workflows.
- Verify locked refs and commits against GitHub. Reject moved exact-version tags, changed repository identities, and floating refs whose locked commit is no longer reachable.
- Make `--check` and `--dry-run` inspect the complete dependency graph and lockfile without writing. Normal updates prepare the graph before writing and restore files if a write fails.
- Simplify the CLI and configuration: remove positional repository paths, `--ignore`, `--verbose`, and the `ignore` config setting.
- Update the Go toolchain and GitHub Actions dependencies, add this repository's Actions lockfile, and combine CI and CodeQL into one workflow run per push or pull request.

## v0.2.0 - 2026-10-09

- Add `--verbose` (`-v`) to show diagnostic output on stderr while scanning workflows, resolving actions, calling the GitHub API, and writing updates.
- Fix the Homebrew cask postflight hook that removes macOS quarantine from the installed binary.
- Update CodeQL to v4.38.2 and add the Go dependencies needed for diagnostic logging.

## v0.1.1 - 2026-09-24

- Publish macOS, Linux, and Windows archives automatically from version tags, with a Homebrew cask for macOS.
- Sign release checksums with Cosign and document how to verify downloaded archives.
- Add CodeQL analysis for pushes, pull requests, and weekly scans.
- Pin release and development tools with mise and add a local release snapshot target.

## v0.1.0 - 2026-09-15

Initial version.
