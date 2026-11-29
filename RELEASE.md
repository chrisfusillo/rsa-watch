# Release procedure

Releases are created manually by maintainers. Pushing source does not create a release or change repository visibility.

## Prepare

1. Review the source changes, synthetic test cases, and installation instructions.
2. Update `CHANGELOG.md` and `RELEASE-NOTES.md` for the version being released.
3. Confirm the working tree is clean and `main` contains the intended commit.
4. Keep assessment reports, working notes, logs, credentials, and personal paths out of release assets.

## Tag and package

Run these commands only when creating v0.1.0. Do not replace an existing tag with different content.

```sh
git tag -a v0.1.0 -m "RSA Watch v0.1.0"
git push origin v0.1.0
mkdir -p dist
git archive --format=zip --output=dist/rsa-watch-v0.1.0.zip v0.1.0 rsa-watch
(cd dist && shasum -a 256 rsa-watch-v0.1.0.zip > SHA256SUMS)
```

Inspect the archive before uploading it. It should contain only the installable `rsa-watch/` folder: `SKILL.md`, `LICENSE`, and three reference documents. Tests, generated reports, logs, and Git metadata do not belong in the bundle.

## Draft and publish

```sh
gh release create v0.1.0 --repo chrisfusillo/rsa-watch --verify-tag --draft --title "RSA Watch v0.1.0" --notes-file RELEASE-NOTES.md
gh release upload v0.1.0 dist/rsa-watch-v0.1.0.zip dist/SHA256SUMS --repo chrisfusillo/rsa-watch
```

Review the draft and attached files before publishing:

```sh
gh release edit v0.1.0 --repo chrisfusillo/rsa-watch --draft=false
```

These commands do not change repository visibility.
