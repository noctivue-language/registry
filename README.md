# registry

Noctivue's Package Registry — the index for external libraries released from
`libs/` in the language project. Standard libraries ship with the SDK and are
**not** in this registry.

> **Bootstrap status:** the active catalog is snapshot 2, signed by the
> production root `noctivue-production-root-2026` (fingerprint and publisher key
> in `keys/TRUST_ROOTS.md`). The original staging-signed snapshot 1 is archived
> under `index/v1/history/snapshot-1/` for audit only. No package records are
> present yet: publication and the CLI transport are still being implemented.

## Installed layout

```text
index/v1/catalog.json                   canonical, signed, empty catalog
index/v1/catalog.sig                    hex Ed25519 signature over the canonical bytes
keys/noctivue-staging-root-2026.pub     hex staging public key
keys/noctivue-staging-root-2026.fingerprint
schema/catalog-v1.schema.json           envelope + package-record schema
docs/REGISTRY_INDEX_V1_DESIGN.md        frozen policy and canonicalization rules
```

- `schema`: `noctivue-registry-index/v1`
- `registry_id`: `noctivue-external-libs`
- `snapshot_version`: `2` (monotonic; rollback and duplicates are rejected)
- `created` / `expires`: `2026-12-13T00:00:00Z` / `2027-06-13T00:00:00Z`
- catalog digest: `sha256:b477d82fdf7a3bc6951e66ee6e657370c7d6d6aa93e460e319cd2e24d24d5243`
- pinned production root fingerprint: `sha256:579443a1249d066377f7d66656bcde067acdf053dd4d15cf286df81fbc7f26fe`

The catalog signature payload is domain-separated:
`noctivue-registry-catalog-v1:<registry_id>:<snapshot_version>:<sha256(canonical catalog bytes)>`.

## Release model

Artifacts are **immutable GitHub Release assets** under tags `<name>-<version>`
(for example `gui-button-0.0.1`), with assets `manifest.nvpm`, `pkg.bin`, and
`pkg.sig`. The catalog pins exact HTTPS URLs, digests, size, publisher key, and
signature URL. Tags and assets are immutable by policy: corrections use a new
version, and a yank is a signed catalog `status: "yanked"` decision — never a
deletion or edit of old bytes. A snapshot signature authenticates discovery
metadata; a publisher signature authenticates name, version, and archive digest.

## Status

- [x] v1 catalog schema, canonicalization rules, and record schema
- [x] empty signed catalog installed and verified
- [x] production root and publisher keys generated; private seeds stored outside git; public fingerprints pinned in `keys/TRUST_ROOTS.md`
- [x] root fingerprint pinned in the CLI (`noct registry keys` / `verify`)
- [x] publish transport via the authenticated `gh` CLI (TLS, redirects, uploads)
- [x] real publication path: `noct registry publish --yes` (`noct publish` remains dry-run)
- [x] generic HTTPS adapter for consumer `noct add/get/outdated` (`--index <dir|https-url>`)
- [x] first production package: `semver@0.2.0` (snapshot 3), consumed from a fresh project with `noct run --frozen --offline`
- [ ] production canary release (staging publish path validated 2026-12-13; clean install, tamper/rotation/yank/offline checks still pending)
- [ ] first `gui-<slug>` package release and `libs/ui` pinned to published versions

A commit or push to the Noctivue language repository does **not** publish a
package. Publication is a separate, signed release operation recorded here.

The format specification and publication protocol live in the language project:
`docs/REGISTRY_INDEX_V1_DESIGN.md`, `docs/PACKAGE_REGISTRY_INDEX_PLAN.md`, and
`docs/GUI_LIBRARIES_0.0.1_PLAN.md` at
<https://github.com/visionarysoftworks-sys/noctivue>.
