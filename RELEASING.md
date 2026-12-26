# Releasing

This checklist prepares the `hangul_choseong_search` version in `pubspec.yaml` for release. Run commands from the package root. Local checks don't write to GitHub or pub.dev.

## 1. Confirm the release identity

```sh
version="$(sed -n 's/^version: //p' pubspec.yaml)"
test "$(grep -m 1 '^## ' CHANGELOG.md)" = "## $version"
test "$(grep -c '^name: hangul_choseong_search$' pubspec.yaml)" -eq 1
git diff --check
git status --short
```

Review the changelog of that version against the final diff. Confirm that the working tree contains only intended release changes and that the release commit is the commit being checked.

## 2. Run local quality checks

```sh
fvm dart pub get
fvm dart format --output=none --set-exit-if-changed .
fvm dart analyze
fvm dart test
fvm dart doc
fvm dart run example/main.dart
fvm dart run benchmark/search_benchmark.dart
```

The benchmark is a smoke check only. Its measured times aren't release thresholds.

## 3. Validate and inspect the package archive

```sh
fvm dart pub publish --dry-run
```

The command builds and validates the archive without publishing it. Read the complete package file list in its output. Confirm that it contains the public library, metadata, license, changelog, documentation, and examples. It must not contain `.dart_tool`, generated dartdoc output, local evidence, credentials, editor files, or other private files. Resolve every warning before continuing.

Run the dry run again after any archive or metadata change. The final run must exit successfully with zero warnings.

## 4. External write gates

Each action below changes an external service. Stop before every gate and get explicit maintainer approval for the exact commit and command. Don't combine these commands into an unattended script. Existing authenticated Git and pub.dev sessions must be managed outside the repository.

### One-time setup for the owner

In [pub.dev Admin](https://pub.dev/packages/hangul_choseong_search/admin), open **Automated publishing**, enable publishing from GitHub Actions for `beomq/hangul_choseong_search_flutter` with the tag pattern `v{{version}}`, and save. The workflow uses a short-lived GitHub OIDC token, so no credential is stored in this repository.

### Gate A: release

The owner starts the release in the maintainer's release tool. That is the only approval: the `pub.dev` environment on GitHub has no reviewer. The tool pushes the version commit, when one is needed, together with the tag `v<version>`. Don't push a `v*` tag by hand, and never move one.

The tag starts [Publish to pub.dev](.github/workflows/publish.yml). The tagged commit must be on `main` and the tag must match the root package version. Analysis, tests and a warning-free dry run must pass before the upload.

If the workflow fails, rerun its failed jobs. Don't publish by hand. When it succeeds, verify the new version on pub.dev.

### Gate B: create a GitHub Release

Get separate approval after the tag and published package are verified, then run:

```sh
version="$(sed -n 's/^version: //p' pubspec.yaml)"
gh release create "v$version" \
  --repo beomq/hangul_choseong_search_flutter \
  --title "hangul_choseong_search $version" \
  --notes-from-tag
```

Confirm that the release targets that tag and links to the reviewed source. A tag, GitHub Release, or pub.dev publication is never implied by passing local checks.
