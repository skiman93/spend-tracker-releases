# Releasing

This repository only ever holds installers, checksums and release notes. Source code, test data, keys and
internal notes stay in the private app repository.

## How a release is made

1. In the private app repository: bump the version and add `release-notes/vX.Y.Z.md`, merged to main.
2. The maintainer runs its installer workflow by hand with the tag and "publish" ticked. It builds the
   Windows and macOS installers, checks what they ship, and smoke-tests the packaged app.
3. A final job creates the release here with the notes, the installers, `SHA256SUMS.txt`, and the files the
   app's updater reads (`latest.yml`, `.blockmap`). Without "publish" it stays a draft to publish by hand.
   It uses a fine-grained token that can only write to this repository (a secret in the app repository).
4. After publishing, the same job points the links on `docs/download.md` at the new version and pushes
   that to `main`. Only the lines between the `download-links` markers change.

## Before the first public release

- [ ] Decide on signing: unsigned with the warnings explained in `docs/install.md`, or buy a Windows code
      signing certificate and an Apple Developer ID (signing and notarization).
- [ ] Ask SimpleFIN about distributing an app that uses SimpleFIN Bridge, especially before charging for it.
- [ ] Choose a license for the downloads and add it here.
- [ ] Turn on GitHub Pages for the docs (Settings → Pages → Deploy from branch `main`, folder `/docs`).
- [x] Opt-in update checks (0.2.0; they read releases from this repository).
