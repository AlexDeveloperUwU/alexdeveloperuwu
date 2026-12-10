# Release pipeline

Two reusable workflows do the common work; each project owns its own build job.

| Workflow | Does |
|---|---|
| `release-check.yml` | Reads the version, stops if tag `v<version>` already exists, extracts the `## [<version>]` section of `CHANGELOG.md` (fails if missing). |
| `release-publish.yml` | Creates the tag and GitHub Release with the changelog text, every file from artifacts named `dist-*`, and `SHA256SUMS.txt`. |

## Flow

On every push to `main`: **check** -> **build** (yours, only if the version is new) -> **publish**.
Your routine: bump the version, add the changelog entry, merge. Ordinary commits do nothing.

## Using it

Copy the template for your language from `templates/` to `.github/workflows/release.yml`:

| Template | Version read from | Build |
|---|---|---|
| `release-dotnet.yml` | `<Version>`/`<VersionPrefix>` in `Directory.Build.props` or a `.csproj` | `dotnet publish` single file, linux + windows |
| `release-go.yml` | `VERSION` file (or `version-file`: a `.go` file with `Version = "x"`) | cross-compiled `go build` |
| `release-python.yml` | `pyproject.toml` | PyInstaller, native per OS |
| `release-node.yml` | `package.json` | `bun build --compile`, cross-compiled |

Edit the marked `# <- change` lines and the build job freely (add macOS, installers, extra steps...).
The only contract with `publish`: upload artifact(s) named `dist-*`.

`check` inputs: `language` (just to locate the version file), `name`, `project-path`, `version-file`, `changelog-file`.
`publish` inputs: `tag`, `name`, `prerelease`.

## Notes

- Callers reference the workflows with `@main`; pin to a tag (e.g. `@v1`) once stable.
- Works from other repos if this repo is public (private: Settings > Actions > Access).
