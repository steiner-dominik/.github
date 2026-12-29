# 🧰 steiner-dominik/.github

Shared defaults and reusable GitHub Actions workflows for all
[steiner-dominik](https://github.com/steiner-dominik) repositories.

## 📄 Default community files

GitHub uses these for every repository that has no file of its own:

- [`SECURITY.md`](SECURITY.md): how to report a vulnerability
- [`.github/FUNDING.yml`](.github/FUNDING.yml): the sponsor button

## 🔁 Reusable workflows

| Workflow | Does |
|---|---|
| [`secrets.yml`](.github/workflows/secrets.yml) | gitleaks over the full history |
| [`pr-title.yml`](.github/workflows/pr-title.yml) | Conventional-Commit PR titles + release-note labels (not for PRs from forks: set the label by hand) |
| [`dependabot-auto-merge.yml`](.github/workflows/dependabot-auto-merge.yml) | auto-merge for Dependabot patch/minor (not runtime images) |
| [`calver.yml`](.github/workflows/calver.yml) | decides / cuts the CalVer `YYYY.M.N` release (tag + draft) |
| [`finalize-release.yml`](.github/workflows/finalize-release.yml) | publishes the draft once images and assets are in place |
| [`dependency-review.yml`](.github/workflows/dependency-review.yml) | fails PRs that add vulnerable dependencies (public repos) |
| [`docker-release.yml`](.github/workflows/docker-release.yml) | multi-arch GHCR image with SBOM, provenance, attestation |
| [`ghcr-cleanup.yml`](.github/workflows/ghcr-cleanup.yml) | removes untagged / ghost / partial image versions |

Callers run `dependabot-auto-merge.yml` as the last job of `ci.yml` with `needs:` on every
other job, so an update merges only after CI passed (also without rulesets).

Call them pinned by commit SHA with the release as comment; Dependabot keeps the pin current:

```yaml
jobs:
  secrets:
    uses: steiner-dominik/.github/.github/workflows/secrets.yml@<sha> # 2026.12.0
```

## 🏷️ Versioning & releases

CalVer `YYYY.M.N`. **Actions → Release → Run workflow** cuts the next version.

## 📄 License

[MIT](LICENSE)
