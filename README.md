# Securely Noted releases

The public record of the Securely Noted web app's releases, as served at
https://securelynoted.com. The deploy adds each new release here before it
uploads it to the site. It only adds to this record: it never rewrites it,
and it publishes a release number once.

## Files

- `<number>/release-manifest.json`: a release's manifest, byte for byte as
  the site serves it. It lists the release's files with their SHA-256 and
  size (not itself, the signature file, the 404 page or the host's
  `_headers` and `_redirects`), the release's number, and `previous`: the
  SHA-512 of the manifest the site served when this one was signed.
- `<number>/release-signature.json`: the release's signatures (Ed25519 and
  ML-DSA-87) by the release key over the SHA-512 of the manifest's exact
  bytes; the release key's certificate, signed by the root; and the root
  succession chain.
- `root.json`: the root's public keys (Ed25519 and ML-DSA-87), the ones the
  app's verifier is built with.
- `certificate.json`: the current release key's certificate.
- `succession.json`: the chain of root successions; empty until the root
  moves.

A release's number is its certificate's generation × 2^32 plus its signing
time in Unix seconds. When the record began, the release the site served
then was added with the first new one, after it had gone live; its commit
says so. Releases before it aren't here. A number here may never have gone
live, when a deploy stopped after adding it; it isn't used again.

The code that verifies a release isn't published yet.

© 2026 Cool Cat Ventures LLC. All rights reserved.
