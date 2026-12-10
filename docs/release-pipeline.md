# Release pipeline

One reusable workflow (`.github/workflows/release.yml`) for all projects. Each project only
adds a small caller (`templates/release-caller.yml`).

## How it behaves

On every push to `main`:

1. Reads the version from the project (see table). If tag `v<version>` already exists, it stops: ordinary commits do nothing.
2. If the version is new, it extracts the `## [<version>]` section of `CHANGELOG.md` (fails if missing, so you can't forget it).
3. Builds on Linux, Windows and macOS (arm64) in parallel.
4. Creates the tag and a GitHub Release with the changelog text, `<name>-<version>-<os>-<arch>.zip|tar.gz` and `SHA256SUMS.txt`.

Your flow stays: bump the version + add the changelog entry in the same commit/PR, merge to `main`, done.

## Three pieces

| Workflow | Does | Use it when |
|---|---|---|
| `release-check.yml` | version, "is it new?", changelog notes | always (all-in-one uses it) |
| `release-publish.yml` | tag + GitHub Release from your `dist-*` artifacts | always |
| `release.yml` | check + built-in build + publish | simple projects: one small caller |

Complicated build? Skip `release.yml` and chain check -> your own build job -> publish.
See `templates/release-caller-custom-build.yml`. The only contract: your build uploads
artifact(s) named `dist-*`, and the files inside get attached to the release.

## Per language (all-in-one `release.yml`)

| `language` | Version read from | Build | `entrypoint` |
|---|---|---|---|
| `dotnet` | `<Version>`/`<VersionPrefix>` in `Directory.Build.props` or a `.csproj` | `dotnet publish` self-contained single file | optional `.csproj` path |
| `go` | `VERSION` file (or `version-file` pointing at a `.go` file with `Version = "x"`) | `go build`, injects `main.version` | optional package, default `.` |
| `python` | `pyproject.toml` | PyInstaller `--onefile` | **required**, main script |
| `node` | `package.json` | `bun build --compile` | **required**, main script |
| `custom` | `VERSION` file | your `build-command` | - |

Pick OSes with `platforms: windows` or `platforms: linux,windows` (default: linux,windows; add `macos` if needed).

Anything that doesn't fit (Electron, Tauri, installers...) : use `build-command` + `artifact-glob` on any language.
`version-file` overrides detection (.csproj/.props, package.json, pyproject.toml, .go, or a plain file).

## Using it in a project

Copy `templates/release-caller.yml` to `.github/workflows/release.yml`, set `language` and any inputs.
The reusable workflow lives in a public repo, so other repos can call it; for private repos, enable
Settings > Actions > Access on the hosting repo. If you later move it to a dedicated repo
(e.g. `release-pipeline`), only the `uses:` line in the callers changes. Pin to a tag (`@v1`) once it's stable.
