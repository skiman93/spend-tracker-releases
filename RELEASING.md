# Releasing (plan)

This repository only ever holds installers, checksums and release notes. Source code, test data, keys and
internal notes stay in the private app repository.

## How a release will be made

1. A version tag (`v0.x.y`) in the private app repository starts its installer workflow, which builds the
   Windows and macOS installers and checks what they ship.
2. A final job uploads them, with a `SHA256SUMS.txt`, to a **draft** release here. It uses a fine-grained
   token that can only write releases in this repository (a secret in the app repository; nothing here).
3. The maintainer downloads the draft's files, tries them, writes the release notes, and only then
   clicks **Publish**. Nothing is published automatically.

## Before the first public release

- [ ] Decide on signing: unsigned with the warnings explained in `docs/install.md`, or buy a Windows code
      signing certificate and an Apple Developer ID (signing and notarization).
- [ ] Ask SimpleFIN about distributing an app that uses SimpleFIN Bridge, especially before charging for it.
- [ ] Choose a license for the downloads and add it here.
- [ ] Turn on GitHub Pages for the docs (Settings → Pages → Deploy from branch `main`, folder `/docs`).
- [ ] Opt-in update checks (they will read releases from this repository).
