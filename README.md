# Helm release workflow

Use the [CI example](examples/ci.yml) to check a Helm chart on branch pushes
and the [release example](examples/release.yml) to publish from a tag. The
reusable workflow packages, lints and renders the archive and
uploads the archive, rendered YAML and checksums. The release job downloads
that bundle by its artifact ID and checks the archive against the SHA-256 that
CI returned. CD publishes the unchanged archive to an OCI registry and signs
the verified digest.

Set `chart-path` to a directory relative to the checkout. Supply optional test
`values-files` as a newline-delimited list. Keep secrets out of those values
because CI uploads the rendered manifests. Use `bundle-name` to distinguish
matrix entries. A release must run from a stable `vX.Y.Z` or `X.Y.Z` tag.

## Version and release

Use the CI action on its own if you only need chart checks. To publish, push a
stable `vX.Y.Z` tag by hand or with your existing release tooling. You can also
dispatch the release workflow on an existing stable tag to retry it.

For automatic tagging, the CI example has an optional `version` job that calls
`vhco-pro/version-workflow` after the checks. Set the `RELEASE_APP_CLIENT_ID`
variable and `RELEASE_APP_PRIVATE_KEY` secret for an App with Contents write
access. GitVersion then tags the default branch and the App's tag push starts
the release workflow. The job skips without the App client ID and disables
prerelease tagging.

The tag run sets the chart package version from the tag and checks the package
before publishing. CD calls `vhco-pro/gh-release-action` to attach the archive and
checksums to the GitHub Release and generate release notes with git-cliff. Set
`app-version` separately to record the application version in the chart.

The default registry is `ghcr.io/<owner>/charts`. For an authenticated custom
registry, pass `registry`, `registry-username`, and the named `registry-token`
secret. The caller grants the release permission ceiling, while the CI job runs
with only `contents: read`. Enable `github-provenance` for public repositories
or eligible private repositories. Run `./scripts/check` to validate changes.
