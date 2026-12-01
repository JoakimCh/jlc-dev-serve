# Preservation and release preparation

Redact sensitive configuration logging, especially TLS passphrase fields. Validate path confinement and live reload lifecycle before release.

This branch is a preparation checkpoint, not a release. The existing default branch is unchanged. Dropbox remains the original source archive; full local parity and runtime validation are not yet established. Preserve existing licensing and avoid private data, credentials and third-party assets.

## Workshop validation

The archived server, live-reload sources, package metadata and primary documentation were compared with the GitHub branch. Startup reporting omits the TLS certificate, key and passphrase settings plus custom bootstrap content. The edited server passes Node.js 24 syntax checking. A server startup smoke test is pending dependency installation, including `mime`. Path confinement and live reload still need functional checks.
