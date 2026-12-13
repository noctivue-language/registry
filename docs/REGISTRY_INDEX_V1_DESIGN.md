# Signed registry index v1 — local design and fixtures

**Status:** design-step deliverable, now installed as a **staging bootstrap**
at `https://github.com/noctivue-language/registry` (commit `442c044`). The
catalog has an **empty package list** and a **staging-only signing key**. It is
not a production trust root and is not permission to build or publish a package.
The remaining blockers are recorded in §8.

This document freezes the policy decisions that
`docs/PACKAGE_REGISTRY_INDEX_PLAN.md` ("Delivery sequence", step 1) requires
before an index is installed or a package is built. It also fixes the wire
format precisely enough that a local fixture and a future HTTPS adapter can
validate the same bytes.

## 1. Verified registry link and current state

The registry link used by this project is real and consistent across
`README.md`, `docs/TOOLCHAIN.md`, `docs/PROGRESS_SURVEY.md`,
`docs/GUI_LIBRARIES_0.0.1_PLAN.md`, and `docs/PACKAGE_REGISTRY_INDEX_PLAN.md`:

- **Registry repository:** `https://github.com/noctivue-language/registry`
- **Owner:** GitHub org `noctivue-language` (the org currently contains this
  single repository)
- **Default branch:** `main`
- **Current contents:** placeholder only — one commit, a 26-byte `README.md`
  (`# registry`), no branches beyond `main`, no forks, no Releases, no packages.

This project's own remote (`visionarysoftworks-sys/noctivue`) is intentionally a
**different repository and org**. A commit or push here changes only the
language project; it never publishes or versions a package (GUI plan §
"Repository, registry, and package-index boundary"; Index plan § "Purpose and
current boundary").

## 2. Frozen policy decisions

| Decision | Frozen value | Rationale / consequence |
| --- | --- | --- |
| Registry identity | `registry_id = noctivue-external-libs`, canonical URL `https://github.com/noctivue-language/registry` | One external-library registry only. SDK-bundled `stdlib/` and `import @<slug>` stay outside it. |
| Artifact hosting | **GitHub Release assets** in the registry repo | Immutable, versioned, HTTPS-addressable, and co-located with the metadata. Tags and assets are **immutable by policy**: corrections require a new version; a yank is a signed catalog status change, never a deletion or edit of old bytes. |
| Artifact tag/asset layout | Release tag `<name>-<version>` (e.g. `gui-button-0.0.1`); assets `manifest.nvpm`, `pkg.bin`, `pkg.sig` | Stable, predictable `releases/download/<tag>/<asset>` URLs. The catalog pins exact URLs and digests; nothing may point at a branch, mutable tag, working tree, or source-repo commit. |
| Snapshot numbering | `snapshot_version` is a positive integer, strictly increasing | Reject a lower or equal version as rollback/duplicate. Old snapshots and release objects are retained so existing locks stay fetchable. |
| Snapshot freshness | `expires = created + 180 days`; reject an expired snapshot during fresh resolution | Frozen/offline builds need no catalog and are unaffected; they use only the lock and already-verified store content. |
| Trust root | **Staging key only in this design step**: key id `noctivue-staging-root-2026`, derived from a documented, deliberately non-secret seed | Fixtures are reproducible and safe to commit. **Production root must be provisioned out-of-band by the registry owner** and pinned in the SDK/CLI config. A key served beside its own signature by the index can never bootstrap first-use trust. |
| Role separation | Registry root authorizes snapshot signing keys; snapshot signature authenticates discovery metadata; publisher signature authenticates name/version/archive digest | Matches Index plan § "Trust and signing". The existing `noct-cli/src/registry.rs` publisher domain (`noctivue-publish-v1:<name>@<version>:<hash>`) is reused unchanged. |
| Yanking | `status: "active" \| "yanked"`, with `status_reason` and `status_time` for a yank | Yanked versions remain addressable for existing locks; fresh resolution skips them. |

**Explicitly not frozen here:** production root-key holder and rotation
procedure (owner decision), the HTTP transport implementation, and named
registry selection in `.nvpm`/locks. Those are later delivery steps and must not
silently become "eventually" — signing is a launch gate, not a follow-up.

## 3. Canonical JSON rules (frozen before signing)

The catalog signature covers the **exact bytes** of `catalog.json`. Those bytes
are canonical, with no trailing newline:

1. UTF-8, no BOM, LF endings.
2. Compact serialization: no insignificant whitespace.
3. Object members sorted by UTF-8 byte order of the key, recursively.
4. Arrays keep their declared order; package records are sorted by
   `(name, version)`.
5. Only integers are permitted for numbers (no floats, exponents, `NaN`,
   infinities, leading `+` or zeros). A non-integer is a hard error.
6. Strings use minimal JSON escaping: `\"`, `\\`, `\b`, `\f`, `\n`, `\r`, `\t`,
   and `\u00XX` for other C0 controls; all other Unicode is emitted literally
   as UTF-8.
7. Timestamps are RFC 3339 UTC with `Z`, no fractional seconds, so lexical
   comparison equals chronological comparison.
8. Unknown top-level or record fields are rejected (fail closed), not ignored.

`noct-cli/tests/registry_index_v1.rs` is the executable definition of these
rules: it canonicalizes, signs, verifies, and exercises the rejection cases.

## 4. Catalog envelope and record schema

Envelope fields (all required):

| Field | Type | Purpose |
| --- | --- | --- |
| `schema` | string | Must equal `noctivue-registry-index/v1`; unknown major version is rejected. |
| `registry_id` | string | Must equal `noctivue-external-libs`. |
| `snapshot_version` | positive integer | Monotonic; rollback and duplicate are rejected. |
| `created`, `expires` | RFC 3339 UTC strings | Freshness window; `expires > created`. |
| `packages` | array of records, sorted | Empty in this design step; populated only by published releases. |

Package/version record fields (all required, matching Index plan § "Recommended
index format"):

`name`, `version`, `manifest_url`, `manifest_hash`, `archive_url`,
`archive_hash`, `archive_size`, `publisher_key_id`,
`publisher_key_fingerprint`, `signature_url`, `status`; plus `status_reason` and
`status_time` when `status` is `yanked`.

URLs must be HTTPS, hashes must be `sha256:<64 lowercase hex>`, `archive_size`
must be a positive integer, and `name` must match the parsed release manifest.
Names `gui-<slug>` are reserved for the 35 GUI catalogue entries and must agree
with their manifests (GUI plan § "Package contract").

## 5. Signing and trust

- **Catalog signature payload** (domain separated):
  `noctivue-registry-catalog-v1:<registry_id>:<snapshot_version>:<sha256(canonical catalog bytes)>`
  The signature is hex Ed25519 stored in `catalog.sig`.
- **Package signature payload** (already implemented in
  `noct-cli/src/registry.rs`):
  `noctivue-publish-v1:<name>@<version>:<content_hash>`.
- **Fingerprint:** `sha256:` + lowercase hex of the raw 32-byte Ed25519 public
  key. Committed beside the key as `<key-id>.fingerprint`.
- **Staging key derivation (fixture only):** SHA-256 of the literal string
  `noctivue-staging-root-2026/catalog-signing-seed` is used as the Ed25519 seed.
  This is intentionally reproducible and **not a secret**. Never use it to
  sign anything that a consumer could mistake for a real release.
- The index-provided `.pub` is used only to verify a fixture against the
  **pinned** key recorded here. Production clients must pin the owner-provided
  root fingerprint out of band; TOFU is development-compatibility only.

## 6. Fail-closed rules exercised by the fixtures

The test rejects, rather than falls back from: an unknown `schema`, a non-integer
number, an unsigned/tampered catalog (payload digest changes), a signature from
a different key, an expired snapshot, a non-monotonic snapshot version, a
non-HTTPS artifact URL, a malformed hash prefix, unsorted records, and a record
missing a required field. A failed verification leaves no store entry.

## 7. Local fixture layout

```text
noct-cli/tests/fixtures/registry-index/
  index/v1/catalog.json                 # canonical, empty catalog, no trailing newline
  index/v1/catalog.sig                  # hex Ed25519 over the canonical bytes
  keys/noctivue-staging-root-2026.pub   # hex public key
  keys/noctivue-staging-root-2026.fingerprint
  schema/catalog-v1.schema.json         # machine-readable record/envelope schema
```

Regenerate deterministically (Windows PowerShell):

```powershell
$env:NOCT_REGISTRY_INDEX_REGENERATE = '1'
cargo test -p noct-cli --test registry_index_v1 regenerate_fixtures_when_requested
Remove-Item Env:NOCT_REGISTRY_INDEX_REGENERATE
```

Run that filtered test alone: the verification tests in the same file assume the
fixtures already exist, and tests run in parallel.

Verify without regenerating:

```powershell
cargo test -p noct-cli --test registry_index_v1
```

`noct publish` remains dry-run only; no fixture here is a published artifact.

## 8. Install procedure and installation record

Push access was granted and the index was installed on 2026-12-13:

- Registry: `https://github.com/noctivue-language/registry`, branch `main`.
- Install commit: `442c044` ("Install signed v1 external-library catalog
  (staging bootstrap)").
- Installed paths: `index/v1/catalog.json`, `index/v1/catalog.sig`,
  `keys/noctivue-staging-root-2026.pub`, `.fingerprint`,
  `schema/catalog-v1.schema.json`, `docs/REGISTRY_INDEX_V1_DESIGN.md`,
  `README.md`, and `.gitattributes` (keeps signed bytes exact under
  `core.autocrlf=true`).
- Catalog digest as installed:
  `sha256:88db533cff2a3c188b44743f02a01f3a74eae4c495b836644f19ab0a68e963c7`.
- Every installed file was fetched back through the GitHub API and byte-compared
  against the local fixtures (SHA-256 match for all five signed/schema files).

Status of the remaining steps:

1. **DONE:** production root and publisher
   keys were generated; private seeds are outside git at
   `%APPDATA%\noctivue\registry-keys\` with a user-only ACL; public keys and
   fingerprints are pinned at `registry/keys/TRUST_ROOTS.md` and in local public
   fixtures, and pinned in the CLI (`noct-cli/src/cmd_registry.rs`). The staging
   key is archived audit-only and is not trusted by the production catalog.
2. **DONE:** committed the schema, canonicalization rules, empty signed catalog,
   and staging key/fingerprint. Snapshot 2 is re-signed by the production root
   (install commit `fdd6f8d`). `packages: []`.
3. **DONE:** verified byte-exact installation and signature/fingerprint binding
   with the local fixture suite (`noct-cli/tests/registry_index_v1.rs`, 5/5 pass).
4. **DONE for the first package:** `noct registry publish` packages
   deterministically, signs with the publisher key, creates immutable GitHub
   Release assets, binds the manifest by hash, adds the catalog record, bumps
   `snapshot_version`, re-signs with the root, verifies, commits and pushes.
   `noct publish` itself stays dry-run only. For each release: package
   deterministically, validate its manifest, compute hashes, obtain the
   publisher signature, create the immutable `<name>-<version>` Release with its
   assets, add the signed catalog record, bump `snapshot_version`, re-sign, and
   verify from a clean consumer project. `semver@0.2.0` was published to the
   production registry as snapshot 3; a fresh consumer project resolved it over
   HTTPS, fetched/verified it, and ran `noct run --frozen --offline`.
5. **PENDING (production), VALIDATED IN STAGING:** the full publish path was
   exercised on 2026-12-13 against a disposable private staging repo: Release
   assets, hash fetch-back, snapshot 3 signed by the pinned root, verification,
   and push all passed. The remaining production canary items are clean-cache
   install, tampered-catalog and tampered-archive rejection, key rotation, yank,
   frozen/offline rebuild, and old-lock retention before any `gui-<slug>`
   package and before moving `libs/ui` to published versions.
6. **DONE:** consumer fetch is no longer local-only. `noct add/get/outdated`
   accept `--index <dir|https-url>`; the HTTPS adapter verifies the signed
   catalog against the pinned root, enforces HTTPS, allow-listed hosts
   (redirects included), size limits and timeouts, and binds manifest hashes,
   publisher keys and archive hashes before writing the store.

A registry push is a package release operation; a Noctivue source-repo push is
not. Keep the two statuses separate in release notes and CI.

## 9. Relation to the GUI catalogue

The index-before-package prerequisite is a registry-repository operation (§8),
not a `libs/gui/index` directory in this project. The empty signed catalog is now
installed, but §8 steps 1 and 4–5 are still blocked, so **no package may be built
or published yet**. Keep developing against local path fixtures only and label
their provenance as local/unpublished. No `gui-<slug>` package is built, and
`libs/ui` keeps local relative `path` dependencies, until a real registry record
exists.
