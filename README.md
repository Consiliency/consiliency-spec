# consiliency-spec

**A deterministic, machine-checkable way to certify "does the code match the intent?" — and keep that answer trustworthy as both the code and the intent change over time.**

Every software project has two things: a **blueprint** (what it's *supposed* to be — the intent, the rules, the must/must-never) and the **actual building** (the real code). Normally nobody can *prove* the building matches the blueprint; people eyeball it, or trust an AI's opinion, which can be confidently wrong.

`consiliency-spec` is the open **contract and verifier** for that proof. A deterministic engine compares the blueprint with the real code and issues a **certificate**: these match, or here is exactly where they diverge. These packages define what such a certificate means and check that one is consistent with itself and with the inputs you supply; they can't tell who made it. They don't extract code or grade it. AIs may *propose* changes; only the deterministic engine *certifies*. And the engine stays honest as things change: rename or move code and it sees *"same thing, relocated"*, not *"deleted + re-added"*.

> This repository is the neutral contract and its verifier. It is source-disclosure of the canon engine surface, digest-pinned in [`consiliency-spec.public-manifest.json`](consiliency-spec.public-manifest.json).
> The published packages verify certificates and carry the contract: schemas, `SEMANTICS.md`, canon and test vectors. **They don't extract code or grade it.**

---

## Core principles

- **Deterministic, never LLM-graded.** The projection `P` and the checker `N` are pure code. The certificate is reproducible byte-for-byte; an LLM is never in the grading path.
- **Two authoritative sources.** The **desired state** (a semantic graph `S` = intent) and the **realized state** (`E(C)` = facts extracted from the source). Everything else — renderings, reports, payloads — is a **disposable projection**, regenerable and never authoritative.
- **Honest about uncertainty.** A check the extractor *cannot observe* returns `unknown`; a check the engine *cannot ask* returns `unsupported`. Neither is ever silently turned into `pass`. An empty run is `not_applicable`, never green.
- **Identity survives change.** Refactor-tolerance comes from a **correspondence map**: logical identity is tracked across rename/move/split/merge, with a lifecycle enum.
- **Content-addressed everything.** One canonical serialization, one hash domain scheme, byte-identical across languages (Python ↔ TypeScript).

---

## What's in this repository

| Component | What it is | Key guarantee |
|---|---|---|
| [`canon/`](canon/) | Canonical serialization + content-addressing (SHA-256; **canon v2** — NFC at the ingestion boundary, not in the hash). Includes the Rust core (`canon/core/`) and the dependency-free TypeScript and Python ports. | Python and TypeScript produce **byte-identical** bytes + digests. |
| [`idmodel/`](idmodel/correspondence/schema.json) | Two-tier identity (logical key + occurrence) + the correspondence map schema. | Logical identity tracked across rename/move/split/merge. |
| [`spec-graph/`](spec-graph/schema/) | The desired-state semantic metamodel schema (the blueprint format). | Open versioned `kind` system; per-node content-addressed. |
| [`spec-parity/`](spec-parity/) | The formal parity contract: `SEMANTICS.md` + schemas (kind-alignment, result-state, waiver, run-descriptor, `E(C)`, reproducibility attestation, **certificate** (schema `"2"`), **portal-payload**, permitted-freedom). | A reviewer can implement `P`/`N` from it directly; result states + closed-world prohibitions + waiver lifecycle are pinned; projection algorithm `spec-engine-projection:v7` (stored v3-v6 certificates still verify). |
| [`spec-engine/authority/`](spec-engine/authority/authority-event.schema.json) | The authority-event schema for the deterministic projection/checker boundary. | Certificate byte-reproducible. |

The six parity dimensions: **completeness**, **soundness**, **closure**, **prohibition**, **revision-alignment**, **acceptance** (`spec-engine-projection:v7`; certificates from before 0.7.0 carry the first five).

### Calls outside every other part, and plain names 0.13.0

**If you only use these packages, this release updates the rules document and one schema.** `spec-parity/SEMANTICS.md` changed, and
`spec-parity/schemas/ec.schema.json` has one new optional list, `routed_files`. You don't have to upgrade: the 0.12.0 and 0.13.0 verifiers accept the same
certificates, and new ones stay at `spec-engine-projection:v7`.

These packages verify certificates and carry the contract. They don't extract or grade code. The verifier, its API, the other schemas, the test vectors, certificate
schema `"2"`, canon bytes, the Python 3.14 floor and canon-core `0.5.0` don't change.

What `SEMANTICS.md` says now, in short (§4.2, §4.4):

- In the eight languages whose calls the extractor reads, a call that no other part owns now belongs to the file's `<module>`.
- For an unresolved call, a rule can match the recorded text, or the plain name if there is one.
- A YAML or XML file that wasn't read makes a rule on kinds of parts `unknown` if it finds no violation. Files in folders that the scan skips don't count.

If you only verify certificates, your verifier needs no change. Verifying doesn't grade again.

If you rely on a `pass` of a rule on calls, dependencies or kinds of parts that an engine gave before it followed these rules, ask the producer to extract
the same code again. That `pass` can miss something. A new `pass` can also mean that the rule stopped matching, so they should compare what each rule finds
in the old and the new `E(C)`, and correct the rule, before they grade again. For example, a rule that lists the id of a function `f` can go from `fail` to `unknown`, if a second function `f` is read now. If you mean
every call spelled `f`, add `f` to the rule. For a qualified call, add its exact spelling, such as `sdk.f`. If you mean only one function, check which function the call
reaches before you change the rule. Certificates are v7 before and after, so they don't show the difference.
See [`CHANGELOG.md`](CHANGELOG.md).

### Clarified rules 0.12.0

**If you only use these packages, this release is a clarified rules document.** `SEMANTICS.md` is the only file of the contract that changed since
`0.11.0`. The verifier, the schemas and the test vectors are the same, so you don't have to upgrade: the `0.11.0` and `0.12.0` verifiers accept the
same certificates. New certificates stay at `spec-engine-projection:v7`. These packages don't extract code or grade it.

What `SEMANTICS.md` says now (§4.2, §4.4):

- **Which calls a rule covers.** An engine can add an edge for a call that its extractor doesn't give, such as `(f)(x)` in Python. If the callee has no single name, as in
  `table[key](x)`, a rule without a violation is `unknown`. A longer list names the calls that a `pass` still doesn't cover.
- **When code counts as unread.** Code in a language where the extractor omits some or all definition names, such as Lua or Fortran, has the new coverage
  reason `no_parts_extracted`. Some TypeScript forms that a grammar misreads count as `syntax_error`.

If you only verify certificates, your verifier needs no change. Verifying doesn't grade again. If you rely on a rule about calls, ask the producer to
extract the same code again and compare the old and new call texts and target IDs. Update the rule for any changed spellings or IDs, then grade again.
An old `pass` can miss a call, and a new `pass` can mean the rule stopped matching. For example, a rule that lists only `new a!.b` now misses
`new a!.b(x)` in TypeScript. Add `a!.b`. Certificates are v7 before and after, so they don't show the difference. See [`CHANGELOG.md`](CHANGELOG.md).

### Projection v7 0.11.0 — breaking for certificate consumers

**Upgrade the readers first**, before you accept new certificates or desired graphs:

- **Certificates.** New ones carry `spec-engine-projection:v7`, so every new certificate and payload digest moves. Verifiers up to
  `0.10.0` refuse v7. The `0.11.0` verifier accepts it and still accepts stored v3 to v6 certificates.
- **Desired graphs.** An `operation` can now have `signature: null`: its signature isn't known. `0.10.0` refuses such a graph, in the schema and in
  the verifier.

The verifier API, certificate schema `"2"`, canon bytes and the Python 3.14 and canon-core `0.5.0` requirements don't change.

What v7 changes (`SEMANTICS.md` §4.4, §7.2):

- **Forbidden boundary ids.** If a rule forbids a boundary id and finds no violation, it gives `unknown` when the forbidden name occurs as
  an identifier in an unresolved callee. Also forbidding the exact spelling, such as `Extract.call`, makes a matching call in the governed
  code a violation.
- **How two types compare.** Fewer differences in how a type is written give `fail`. For example, `Map<string,number>` and
  `Map<string, number>` compare equal. Spacing around a literal can give `unknown`, and punctuation that changes a type can still give
  `fail` (SEMANTICS §7.2).
- **A signature that isn't known** always gives `unknown` when it is compared.
- **PostgreSQL code.** The contract has rules for it. They bind an engine that extracts such code; these packages don't.

A v7 `pass` has the same limits as a v6 one, below. All 101 public files remain; see [`CHANGELOG.md`](CHANGELOG.md) for the ones that change.

### Projection v6 0.10.0 — breaking for certificate consumers

**Upgrade the verifier before you accept v6 certificates.** Certificates made with 0.10.0 carry `spec-engine-projection:v6`, so every new
certificate and payload digest moves. Verifiers `0.7.0` to `0.9.1` refuse v6 by name. The `0.10.0` verifier accepts v6 and
still accepts stored v3 to v5 certificates. Its API and certificate schema `"2"` don't change, nor do canon bytes and the
Python 3.14 and canon-core `0.5.0` requirements.

What v6 changes is the prohibition dimension (`SEMANTICS.md` §4.1, §4.4). A forbidden call is found by its raw text as well as
by its resolved target. A prohibition covers every part below the ones it is attached to. A clean check is `unknown`, not
`pass`, when some of that code wasn't found or its calls can't be read. A v5 or older prohibition `pass` doesn't cover these
cases: grade the code again and require v6 where you rely on one.

A v6 `pass` still doesn't cover calls at module level, subdirectories, files that a hand-written desired graph never
mentions, or calls through an import alias. All 101 public files remain; see [`CHANGELOG.md`](CHANGELOG.md) for the ones that change.

### Shared strict decoder 0.9.1 — patch

0.9.1 is a patch on 0.9.0: the Python 3.14 floor and canon-core `0.5.0` still apply. 0.9.0 stays published;
it is superseded by 0.9.1, not by a defect, and may stay pinned. The verifier's strict JSON-text decode moves into
`spec_core.canon.canon_text`, which ships in `src/spec_core/canon/` and in the verifier bundle beside
canon; the verifier's verdicts, reasons and messages are unchanged, as are projection
`spec-engine-projection:v5`, certificate schema `"2"`, canon bytes, vectors and stored certificates. The
manifest has 101 files (was 99) and records `authority_contract_version` `"0.7.2"`. See CHANGELOG.md for
the files whose bytes change.

### Python 3.14 floor 0.9.0

**0.9.0 requires Python 3.14 or later** (`requires-python = ">=3.14"`; it was 3.12). pip will not
install 0.9.0 on 3.12 or 3.13; 0.8.0 stays published and installable there. The public verifier API,
projection `spec-engine-projection:v5` and certificate schema `"2"` are unchanged, stored certificates
keep their bytes, and no canon byte or digest changes. The bundled canon ports match canon-core `0.5.0`
(its Python binding is a CPython 3.14 wheel; canon output bytes and digests are unchanged from
`0.4.0`).

The `verify` and `ingest` extras no longer install `unicodedata2` on CPython 3.14, whose stdlib
Unicode database is 16.0.0. When the backport is not installed, the ingest boundary uses the stdlib
database only if it reports Unicode 16.0, and fails closed otherwise; an installed backport at another
version is still refused. `canon/conformance/test_unicode_skew.py` checks that the stdlib and backport
16.0 databases normalize every code point identically. All 99 public manifest files remain; see
CHANGELOG.md for the files whose bytes change.

### Producer migration 0.8.0

The 0.8.0 version boundary documents a producer input migration. The public verifier API,
projection `spec-engine-projection:v5`, certificate schema `"2"`, canon-core `0.4.0` and Python 3.12
floor stay unchanged. Stored certificates remain readable and keep their bytes. These packages do
not contain the treesitter extractor or add a parser dependency.

Producer integrations adopting treesitter-chunker 6.0.0 must audit exact forbidden-call spellings
and regenerate affected inputs and certificates. Raw callee slices preserve qualification and
formatting; a full-coverage scan can pass when an actual call has a different spelling or was not
emitted as an edge. No alias expansion or callee normalization is implied. See SEMANTICS §4.4 and
CHANGELOG.md for the bounded token and occurrence examples. All 99 public manifest files remain.

### Schema patterns 0.7.2 — patch

`0.7.2` keeps projection `spec-engine-projection:v5`, certificate `schema_version` `"2"` and canon-core
`0.4.0`; no certificate, finding-set or payload digest moves. Every schema `pattern` is a plain
RE2-portable `^…$` with a sibling `not` that refuses a newline (on the outside-agent path field it also
refuses a `..` segment), so any validator that applies `not` reads them alike; **keep `not` wherever
you copy a `pattern`**. This reverses the 0.7.1 note below about lookahead. The reference verifier
reads `$` as the true end of the string and applies `not`. The outside-agent submission schema digest
moves, the workflows pin their actions to commit SHAs, and `rust-toolchain.toml` joins the repository.
See [`CHANGELOG.md`](CHANGELOG.md).

### Acceptance scope 0.7.1 — patch

`0.7.1` keeps projection `spec-engine-projection:v5`, certificate `schema_version` `"2"` and canon-core
`0.4.0`; no certificate, finding-set or payload digest moves. The reference verifier gains the
`acceptance_scope` check (see "Verify a certificate" below). The `authority_id` pattern in
`ec.schema.json` and `result-state.schema.json` ends in a lookahead, so it refuses a trailing newline
and needs a regex engine with lookahead (not RE2; reversed in `0.7.2`, above).
`spec-parity/conformance/check.sh`, which needs engine files that are not public, is removed. See
[`CHANGELOG.md`](CHANGELOG.md).

### Acceptance evidence 0.7.0 — breaking

`0.7.0` moves the projection to `spec-engine-projection:v5`: certificates gain a sixth dimension,
`acceptance`, whose `acceptance_results` carry each criterion's command result with its authority and
verdict role (`SEMANTICS.md` §7.6), so every certificate, finding-set and payload digest moves once.
Verifiers `0.6.0` and earlier refuse v5 certificates; the `0.7.0` verifier reads v1-v5 and refuses
any other version by name. Upgrade verifiers and consumers before producers, and require v5 where
acceptance matters. An evidence record's `authority` is a generic role (`producer` or `pipeline`);
an optional `authority_id` names the concrete owner and is never interpreted.

`0.7.0` also requires Python 3.12 or later, bundles the verifier's reference modules under
`consiliency_spec/_bundle/spec_core/` (they moved into the `spec_core` package; `src/spec_core/canon/`
is now public too), and changes the extracted-`E(C)` markers that are refused without an
`extraction_coverage` record (`SEMANTICS.md` §4.2). Certificate `schema_version` stays `"2"` and
canon-core stays `0.4.0`. See [`CHANGELOG.md`](CHANGELOG.md).

### Realized extraction 0.6.0 — breaking for realized digests

`0.6.0` kept certificate `schema_version` `"2"`, projection `spec-engine-projection:v4`, canon-core
`0.4.0` and the reference verifier unchanged. The realized side moves: `E(C)` is extracted with
treesitter-chunker `5.3.0` (`.tsx` parsed with the `tsx` grammar; `jsx_element` / `jsx_fragment` align
as wrappers in `kind-alignment.json`), an edge may carry its raw call token (`edges[].to_token` in
`ec.schema.json`), and an extracted `E(C)` without an `extraction_coverage` record is refused at entry
(`SEMANTICS.md` §0, §4.2). So every realized `ec_digest`, and every certificate and payload over a
realized `E(C)`, differs from `0.5.x`; certificates over hand-authored `E(C)`s, including the public
certificate test vectors, keep their bytes. See [`CHANGELOG.md`](CHANGELOG.md).

### Reference certificate verifier (0.5.1) — additive

`0.5.1` adds `consiliency_spec.verify_certificate` (see "Verify a certificate" below), its `verify`
extra and a public certificate test vector. Nothing else changes: every certificate, payload and
`ec_digest` from `0.5.0` keeps its bytes and verifies unchanged.

### Projection v4 (0.5.0) — breaking

From `0.5.0` through `0.6.x` the certificate was still `schema_version` `"2"`, but the projection algorithm was
`spec-engine-projection:v4` (`SEMANTICS.md` §9.2), so every certificate and payload digest differs from
`0.4.0`. The reference engine validates the desired graph `S` with the full spec-graph rule set at every
entry (§0): every `operation` declares a signature, and a `decomposes_to` edge descends to a strictly
lower level. Under the default closure, a prohibition no in-scope node is governed by is reported
`unknown` (`prohibition_outside_default_closure`) instead of dropping out. The canon ports track
canon-core `0.4.0`: a bare JSON integer must lie within ±(2^53 − 1), anything larger is a `$int` tag.
See [`CHANGELOG.md`](CHANGELOG.md) for the full BREAKING CHANGES list and the migration steps.

### Certificate contract 2 (0.4.0) — breaking

Since `0.4.0` every certificate is `schema_version` `"2"`, so every certificate digest differs from
`0.3.0`. A certificate pins `spec_authority` (`grounded` or `draft`) and optionally `authority_ref`;
`desired_graph_digest` is the normalized spec-graph digest; `ec_reproducible` is required and measured.
A verifier binds a candidate graph `S` with the four steps in `SEMANTICS.md` §9 (entry check, graph
digest, revision digest, authority), and a delivery refuses a `draft` certificate unless the consumer
opts in explicitly (§12.6). Coming from `0.3.0`, apply the `0.4.0` migration in
[`CHANGELOG.md`](CHANGELOG.md) before the `0.5.0` one.

---

## Packages

This repository is the source for two packages:

- **npm:** `@consiliency/spec`
- **PyPI:** `consiliency-spec`

The packages are an **extraction of the existing canon bytes, not a reimplementation**: canon-core v2's Rust core, the dependency-free TypeScript and Python ports, vectors, conformance checks, and public schemas are digest-pinned in [`consiliency-spec.public-manifest.json`](consiliency-spec.public-manifest.json). CI hard-fails if the package artifacts drift from those source bytes.

The enforcing JavaScript surface is the pure TypeScript v2 port in [`canon/ts/canon.ts`](canon/ts/canon.ts). The WASM binding is a cross-language parity artifact only; see [`canon/conformance/wasm_surrogate_finding.mjs`](canon/conformance/wasm_surrogate_finding.mjs) for the documented lone-surrogate boundary finding.

> Packages are published to npm and PyPI by the maintainer via Trusted Publishing when a GitHub Release is created in this repository. A version is available only once its release has been published; check the registry for the versions that exist.

### Use it

Python (`consiliency-spec` has no runtime dependencies; it needs Python 3.14 or later — 0.8.0 and
earlier also run on 3.12 and 3.13):

```bash
pip install consiliency-spec
```

The `consiliency_spec` module is a thin reader over the digest-pinned public files:

```python
import hashlib
import consiliency_spec

consiliency_spec.__version__                  # the package version, e.g. "0.7.1"

# The manifest: {"schema_version", "package", "source", "public_files": [{"path", "sha256"}, ...]}
manifest = consiliency_spec.load_manifest()

# Every public file path the manifest pins (repo-relative), e.g. "spec-parity/SEMANTICS.md"
paths = consiliency_spec.list_public_files()

# The exact bytes of one public file. A path the manifest does not list raises ValueError.
data = consiliency_spec.read_public_bytes("spec-parity/schemas/certificate.schema.json")
pinned = {f["path"]: f["sha256"] for f in manifest["public_files"]}
assert hashlib.sha256(data).hexdigest() == pinned["spec-parity/schemas/certificate.schema.json"]

# A JSON schema by name, with or without the ".schema.json" suffix. An unknown name raises ValueError.
certificate_schema = consiliency_spec.load_schema("certificate")   # spec-parity/schemas/certificate.schema.json
spec_graph_schema = consiliency_spec.load_schema("spec-graph")     # spec-graph/schema/spec-graph.schema.json
```

`read_public_text(path)` and `load_json(path)` are the text and parsed-JSON forms of
`read_public_bytes(path)`. To validate a certificate, feed `load_schema("certificate")` to any JSON
Schema 2020-12 validator (for example `jsonschema`); to bind it to a desired-state graph, follow the
verifier procedure in `SEMANTICS.md` §9, or call `verify_certificate` (below), which implements it.

npm: `npm install @consiliency/spec` ships the same public files. Import them through the package's
`exports` map, for example `@consiliency/spec/manifest.json` (the manifest),
`@consiliency/spec/schemas/certificate.schema.json` (any `spec-parity/schemas/*` file) and
`@consiliency/spec/canon/ts/canon.ts` (the TypeScript canon port).

### Verify a certificate

`consiliency_spec.verify_certificate` (new in 0.5.1) is the reference verifier for a parity certificate
(`SEMANTICS.md` §9). It re-derives everything the certificate pins that you can recompute, using only
what this package ships: the bundled canon v2 port and its strict JSON-text decode, the spec-graph and
idmodel reference modules (`consiliency_spec/_bundle/`) and the public schemas. It never re-grades.

```bash
pip install "consiliency-spec[verify]"   # jsonschema (always required); unicodedata2==16.0.0 except on CPython 3.14 (to bind S)
```

```python
from pathlib import Path
from consiliency_spec import verify_certificate

result = verify_certificate(
    Path("spec-certificate.json").read_bytes(),               # JSON text or bytes: parsed strictly
    desired_graph=Path("spec.graph.json").read_bytes(),      # S': the binding procedure of §9
    ec=Path("ec.json").read_bytes(),                         # E(C): ec_digest
    payload=Path("spec-portal-payload.json").read_bytes(),   # optional: the portal payload
    # finding_set=...                                        # optional: the finding set at findings_ref
    # require_authoritative=True                             # also fail unless the certificate may gate
)
result.valid            # no check failed
result.bound            # S' is valid and binds: desired_graph_digest, spec_revision_digest, spec_authority
                        #   (reported on its own, whatever the other checks say)
result.authoritative    # valid, bound, E(C) supplied and matching ec_digest, spec_authority ==
                        #   "grounded" and ec_reproducible is True
result.advisory         # ec_reproducible is not true: the certificate must not gate
for check in result.checks:
    print(check.name, check.status, check.reason)   # status: "pass" | "fail"
```

What it checks:

- **The record.** The certificate decodes under canon's strict number rules, its field set matches
  `certificate.schema.json` (`schema_version` `"2"`, `spec_authority` and `ec_reproducible` present and
  well-typed), `canon_version` is `v2`, and the canon `certificate`-profile digest recomputes (the
  non-hashed `locator` envelope is excluded). Its `overall_result_state` must be the §6.4 aggregation
  of its own `dimension_results`, so a re-hashed `pass` over failing dimensions is refused. Where a
  dimension records `checks_evaluated`, it must be `not_applicable` exactly when it evaluated no check
  (§6.3); a dimension without that field is not held to the rule.
- **The binding pair.** Given `desired_graph=S'`, it runs the four steps of §9: `S'` passes the full
  spec-graph rule set; `spec_graph.graph_digest(S')` equals `desired_graph_digest`;
  `spec_revision_digest` recomputes from `S'`'s `spec_revision_id` (`""` when absent) and that digest;
  and `is_authoritative(S')` agrees with `spec_authority`. A draft graph never binds to its ratified
  twin's certificate, and changing only `spec_revision_id` is caught.
- **Everything else you supply.** `ec_digest` from `E(C)`; from the finding set, its JSON Schema
  (`result-state.schema.json`), `finding_set_id`,
  `findings_ref`, the copied `overall_result_state` / `dimension_results`, every `finding_id`, and each
  dimension's state against the rollup of its findings; the payload's digest and every field it copies
  from the certificate, after validating it against `portal-payload.schema.json`. With the finding
  set, the payload must be exactly the §12 projection of (certificate, finding set); without it, its
  `finding_summaries` must be one per finding the certificate lists, titled by code, and roll up to
  each dimension's state.
  `require_authoritative=True` needs both `desired_graph` and `ec`.
- **Acceptance rows** (certificates with an `acceptance` dimension, §7.6). `acceptance_evidence`
  (given `E(C)`): each `acceptance_results` row copies the `E(C)` record it names (`record_digest`,
  `authority`, `authority_id`, pipeline mode and engagement, verdict role, result state), a row with
  no record is `unknown`, and the rows are strictly increasing by `criterion_logical_id`.
  `acceptance_scope` (given `desired_graph=S'`, since `0.7.1`): every row names an
  `acceptance_criterion` of `S'`. Which in-scope criteria have rows is not checked; that needs
  re-grading.

What `valid` does not prove is origin. Anyone can edit a certificate and re-hash it, which yields a
different certificate that is consistent with itself. The digest is the certificate's identity (§9):
compare `result.digest` with a digest you obtained from a channel you trust, or resolve `authority_ref`
against the authority ledger (§13), which this verifier does not do. A re-hash cannot defeat the
bindings to inputs you hold yourself: `S'`, `E(C)`, the finding set and the payload.

Numbers are never trusted. A fraction or exponent spelling (`2.0`, `2e0`), a bare `-0`, `NaN`/`Infinity`
and an integer beyond ±(2^53 − 1) are rejected exactly as canon-core 0.4.0 rejects them, and so is a
duplicated key. Pass inputs as text or bytes: a parsed `dict` can no longer show that `2` was spelled
`2.0`. Bad input never raises; it is a failed check with a reason. Only misuse raises: `TypeError` for an
argument of the wrong type, and `VerifierUnavailable` when the environment cannot run a check you
asked for: `jsonschema` is missing (always required); a bundled module, schema or vocabulary file's
bytes do not match the package manifest; or, **only when `desired_graph` is given**, no Unicode 16.0
database is available (an installed `unicodedata2` must be 16.0; without it, the stdlib database must
report 16.0, as CPython 3.14's does) (binding `S'` applies NFC; without `desired_graph` the
Unicode database is never consulted). The verdict never depends on what is installed: every check you
asked for runs, or the call raises. The verifier is Python only. The npm tarball carries its Python
source (`consiliency_spec/certificate_verifier.py`, a manifest-pinned public file) like every other
public file, but there is no JavaScript or TypeScript verifier.

A worked example ships in [`test-vectors/certificate/`](test-vectors/certificate/): a certificate with
the desired graph, `E(C)`, finding set and portal payload it binds to, plus tampered copies (a flipped verdict, a forged finding
summary) that must fail. `scripts/check_certificate_vectors.sh` (part of the release gate) runs the verifier over it.

### canon-core relationship

Runtime consumers that need a compiled core use the separately published `@consiliency/canon-core` (npm) and `consiliency-canon-core` (PyPI) packages. This repository discloses the canon-core Rust **source** (`canon/core/**`) for independent verification; it does not change or republish those runtime packages.

---

## Conformance

Every push and PR to `main` runs one gate in CI, `scripts/consiliency-spec/check_release.sh`, and the publish workflow runs the same gate before any upload. Run it locally with:

```bash
bash scripts/consiliency-spec/check_release.sh
```

It runs four self-contained gates:

- `canon/conformance/check.sh`: Python and TypeScript canon v2 conformance against the pinned vectors, ingest-boundary NFC under the pinned Unicode 16.0 DB, the vector corpus regenerated by `gen_vectors.py --check`, and Python <-> TypeScript byte-identity.
- `canon/conformance/check_xg4_canon_core.sh` (XG4): the Rust core tests, then the BUILT PyO3 and WASM bindings checked byte-identical to the reference ports, including the engine boundary vectors and the vendored cross-repo consumer corpus.
- `scripts/check_outside_agent_vectors.sh`: the outside-agent schemas, conformance vectors and reference router.
- `scripts/check_certificate_vectors.sh` (since `0.5.1`): the reference certificate verifier over `test-vectors/certificate/`. It needs the `verify` extra's dependencies; `check.sh` installs `canon/py/requirements.txt` first (`unicodedata2==16.0.0`, which its marker leaves out on CPython 3.14).

It then runs a publish dry run: `python -m build` builds the wheel and sdist and checks their version against `pyproject.toml`, and npm's dry-run mode packs the npm tarball. Nothing is uploaded.

The authority-event contract vectors are not run here. They are checked in the private source repository, which vendors the authority contract; this repository ships only `spec-engine/authority/authority-event.schema.json`.

---

## License

Licensed under the **Apache License, Version 2.0** — see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE).

Apache-2.0 is a permissive license with an explicit patent grant. It grants **no trademark rights**: "Consiliency" is retained as a name/brand even though the source is public.

## Contributing

**This project is not accepting external contributions yet.** Issues may be opened for discussion, but pull requests from outside the maintainer are not being merged at this time. A contribution policy (DCO or CLA) will be published if and when contributions are opened.

## Security

Please report security issues privately to the maintainer rather than opening a public issue.
