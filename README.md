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

The default registry is `ghcr.io/<owner>/charts`. For an authenticated custom
registry, pass `registry`, `registry-username`, and the named `registry-token`
secret. The caller grants the release permission ceiling, while the CI job runs
with only `contents: read`. Enable `github-provenance` for public repositories
or eligible private repositories. Run `./scripts/check` to validate changes.
