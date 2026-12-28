# Helm release workflow

Use the [caller example](examples/caller.yml) to test and release a Helm chart
from one reusable workflow. CI packages, lints and renders the archive and
uploads the archive, rendered YAML and checksums. The release job downloads
that bundle by its artifact ID and checks the archive against the SHA-256 that
CI returned. CD publishes the unchanged archive to an OCI registry and signs
the verified digest.

Set `chart-path` to a directory relative to the checkout. Supply optional test
`values-files` as a newline-delimited list. Keep secrets out of those values
because CI uploads the rendered manifests. Use `bundle-name` to distinguish
matrix entries. A release must run from a stable `vX.Y.Z` or `X.Y.Z` tag.

## Version and release

On a branch, the caller runs Helm CI and then calls `vhco-pro/version-workflow`.
GitVersion pushes a stable `vX.Y.Z` tag from the default branch after CI passes.
Set the `RELEASE_APP_CLIENT_ID` variable and `RELEASE_APP_PRIVATE_KEY` secret
for a GitHub App with Contents write access to this repository. The App's tag
push starts a second run. Without the App client ID, the version job calculates
the version without tagging. The example disables prerelease tagging.

The tag run sets the chart package version from the tag and checks the package
before publishing. CD calls `vhco-pro/gh-release-action` to attach the archive and
checksums to the GitHub Release and generate release notes with git-cliff. Set
`app-version` separately to record the application version in the chart.

The default registry is `ghcr.io/<owner>/charts`. For an authenticated custom
registry, pass `registry`, `registry-username`, and the named `registry-token`
secret. The caller grants the release permission ceiling, while the CI job runs
with only `contents: read`. Enable `github-provenance` for public repositories
or eligible private repositories. Run `./scripts/check` to validate changes.
