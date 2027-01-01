# Parity Semantics — formal contract for `P(E(C),S)` and `N()`

Status: **NORMATIVE**, frozen for v1. Owned by `spec`
(Consiliency). This is the design/contract step that MUST precede any projection code.

This document, together with the schemas in `spec-parity/schemas/` and the data file
`spec-parity/kind-alignment.json`, defines the parity semantics **completely enough that someone else can
implement `P` and `N` with no further decisions except those explicitly marked `OPEN`.** It builds on
**canon v2** (`../canon/SPEC.md`) and **idmodel v1** (`../idmodel/SPEC.md`) and does not restate their rules;
it cites them.

The functions being defined:

```
P(E(C), S)  -> projection      # projects realized Boundary IR E(C) onto the frontier selected by S
N(projection) -> finding_set + certificate   # the 6-dimension parity checker (projection v7; five before v5); deterministic, NEVER LLM-graded
```

`N(S) = N(P(E(C),S))` is the parity result. `N` emits a machine-readable `finding_set`
(`schemas/result-state.schema.json`) and a `certificate` (`schemas/certificate.schema.json`).

---

## 0. Inputs, identity, and the non-negotiables

- **`S`** — a desired-state graph authored in the desired metamodel: nodes of kind `component | capability |
  interface | operation | type | state | invariant | error | event | security_rule | performance | prohibition |
  acceptance_criterion`, plus decomposition edges. Content-addressed by idmodel v1.
- **`E(C)`** — the realized Interface Boundary IR (realized source `greenfield`) and/or treesitter-chunker boundary/chunk
  output, consumed through the extractors' cleaned API. Nodes carry Tier-2 occurrence ids (idmodel sec 5); their
  Tier-1 logical ids are computed per idmodel sec 3.
- **Identity is idmodel's.** Desired entities are keyed by Tier-1 `logical_id`; realized facts carry Tier-2
  `occurrence_id`. Cross-revision continuity is the **correspondence map** (idmodel sec 6), never a raw hash.
  The engine keys a desired node by idmodel's `engine_join_id` (`file_role` null; the signature of an
  `operation`/`interface` only, exactly what Normalize keeps). Every finding's `desired_logical_id`, the
  verdict overlays and NL intake use this key. spec-graph's per-node `logical_id` is the other named id,
  `spec_revision_logical_id` (`file_role` = level), which feeds the graph digest (idmodel sec 3.1).
  - **The one exception: NL coverage on a normalized graph.** The NL coverage certifier keys a raw node
    by `engine_join_id`. A normalized node keeps the `logical_id` it carries (its
    `spec_revision_logical_id`), because NL mappings over a normalized graph are made in that space. That
    carried id is verified, never trusted: one that does not recompute is refused. Two nodes sharing a
    coverage key are refused too, never merged.
- **Determinism.** Every output of `P` and `N` is content-addressed (canon) and reproducible byte-for-byte
  for fixed inputs + fixed `projection_algo_version`. **No floats anywhere** (canon sec 6): all confidence /
  threshold / score fields are string-decimals or scaled ints.
- **Never silently green.** The result-state machinery (sec 6) exists so that a fact the extractor cannot
  observe yields `unknown`, never a silent `pass`.
- **Inputs are validated before they are graded.** Every engine entry (`projection.load_inputs` /
  `run_engine`, the MCP `parity`/`project` tools, the ingest packages) validates its inputs before
  projecting them. `S` must pass the **full** `spec_graph.validate` rule set (projection v4; the
  0.4.0 engine subset, which relaxed level ordering and operation-requires-signature, is gone): among
  others, every `decomposes_to` descends to a strictly lower level and every `operation` declares a
  signature, or `null` if it isn't known (sec 7.2). `E(C)` must match `schemas/ec.schema.json` with unique `boundary_id`s and no JSON floats,
  and an **extracted** `E(C)` (any extraction-adapter marker, listed in sec 4.2) must carry
  `extraction_coverage` (consiliency-spec 0.6.0, `projection.validate_ec`; sec 4.2: the `declared` basis
  is for hand-authored `E(C)`s only, so a legacy or stripped capture is refused and the fix is to
  re-extract).
  Independently of the entry point, `P` and `N` themselves refuse a malformed input before grading it:
  their shared grading boundary runs the same full `spec_graph.validate` on `S` (projection v4), plus
  the structural checks: duplicate or empty `S` node names, dangling edges, an `operation` without a signature, a malformed `E(C)` (duplicate
  `boundary_id`s, wrong types, floats), run, continuity map or correspondence container. So a driver
  that builds its inputs directly can never grade a malformed `S`. The run descriptor and the
  continuity map must be well formed. An invalid input is refused with an input error. It is never
  graded, because a verdict over a malformed `S` (for example, two nodes sharing a name) would be
  meaningless.

---

## 1. Frontier selection

The **frontier** is the explicit altitude at which parity is checked. Soundness and completeness are
well-posed only *against the frontier* — without it, "is the code complete vs the spec" is unanswerable
because every implementation has detail the spec never mentions.

### 1.1 What the frontier is

The frontier is the set of **desired-graph nodes that are in-scope for a parity run**, together with the
realized facts that correspond to them at or above that altitude. Formally:

```
Frontier(S, run) = { desired node d in S : in_scope(d, run) == true }
```

Everything in `S` is *potentially* in-scope; the run declares which subset is actually checked.

### 1.2 How the frontier is declared/derived (the deterministic rule)

Frontier membership is the **disjunction** of three deterministic sources, evaluated in this order; a node is
in-scope if ANY yields true:

1. **Explicit run selector (highest precedence).** A run MAY carry a `frontier_selector` = a list of desired
   node **`name`s** (the key `S`'s edges and every caller — the brownfield architecture frontier, the MCP
   `parity`/`project` tools — already use). If present and non-empty, the frontier is exactly the declared
   nodes **plus their decomposition descendants** (sec 1.3). An empty/absent selector falls through. An
   entry that names no node in `S` is an **input error** (the run is refused before any verdict), never
   silently dropped: dropping it would turn a one-character typo into an all-`not_applicable` certificate.
   There is no kind filter: no caller needs one, and a selector of names already says exactly what is
   checked.
2. **Node-level `frontier` flag.** A desired node MAY declare `frontier: true` in its metamodel attributes.
   All such nodes (plus descendants) are in-scope. This is the default authoring mechanism.
3. **Default closure (fallback).** If neither (1) nor (2) selects anything, the frontier is **every
   `capability` node and every `component`/`interface`/`operation` reachable from a `capability` via
   decomposition edges.** Leaf `type`/`field` detail below the lowest declared node is NOT auto-in-scope (it
   is refinement-below-frontier, sec 3) unless explicitly named. Only this source filters by kind: a node
   of any other kind reached by the decomposition walk is left out of the default frontier. Sources 1 and 2
   include every decomposition descendant (sec 1.3). **Under this source every prohibition declared in
   `S` is either graded or reported; none drops out silently** (projection v4). A prohibition is graded
   iff it **covers** some in-scope node (sec 4.1; projection v6). Every other prohibition in `S` yields one
   `prohibition` check **`unknown`** with code `prohibition_outside_default_closure`, whatever the
   reason it covers no in-scope node: every node it covers was filtered out by kind (e.g. a
   `type`), is not reachable from any capability by decomposition (an orphan), or it is attached to no node
   at all. It is not graded against anything, so it can never pass; naming the covered nodes in a
   selector (source 1) or flagging them (source 2) grades it. The projection records these names in
   `default_closure_dropped_prohibition_names` (empty under sources 1 and 2).

The chosen source and the resolved node set are recorded in the projection so the run is auditable.

### 1.3 Frontier closure over decomposition

When a node is in-scope, its **decomposition descendants** (children via `spec` decomposition edges,
transitively) are in-scope **up to the next node that itself declares an explicit frontier** (a child marked
`frontier:true` becomes its own boundary; you do not check *through* it twice). This makes the frontier a
clean cut through the desired graph: above the cut = checked; below = refinement-below-frontier (sec 3).

### 1.4 Edges targeting subgraphs — `OPEN-3`

An open metamodel question leaves open "may edges target subgraphs?" (subgraph taxonomy). This shapes
whether a frontier node can be a *subgraph* rather than a single node. **v1 decision:** the frontier is a set
of **nodes** only; an edge whose endpoint is a subgraph is resolved to that subgraph's **root node** for
frontier purposes. If the metamodel later admits subgraph endpoints as first-class, revise sec 1.3. Marked
`OPEN-3`.

---

## 2. Correspondence: matching desired nodes to realized facts

Before any dimension can run, `P` must decide, for each in-scope desired node `d`, which realized facts (if
any) correspond to it. This uses idmodel:

- **Primary:** an engine correspondence entry whose `desired_name` names S node `d` and whose
  `realized_boundary_id` names an E(C) `boundary_id`, resolved to its occurrence id for the run's revision.
- **Fallback (current versus historical):** the engine performs **no** logical-id fallback. With no
  correspondence entry a desired node is unmatched (`match_origin: "none"`; the only other value is
  `"correspondence"`). An earlier design described Tier-1 `logical_id` equality matching; that path
  is not implemented.
- **Kind gate:** a correspondence is only parity-bearing if the realized kind aligns to `d`'s desired kind per
  `kind-alignment.json` (sec 5). A correspondence whose realized kind has more than one candidate desired
  kind that correspondence cannot settle records `ambiguous_kind_alignment` and yields `unknown` for
  kind-dependent checks. A correspondence whose realized kind aligns to a single, **different** desired kind
  is a soundness `fail kind_mismatch` (sec 7.2).

The result of `P` is a **projection**: for each in-scope `d`, a `match` record = `{desired d,
realized_occurrences[], match_origin (correspondence|none), confidence}` — confidence as a
string-decimal.

**Engine correspondence input.** The input is an object `{entries: [...]}`, with optional `doc`,
`ec_revision_id`, `spec_revision_id` and `idmodel_version`. Every entry requires non-empty strings
`desired_name` (an S node name) and `realized_boundary_id` (an E(C) boundary_id), `lifecycle` (the
idmodel lifecycle enum), `mapping_origin` (the idmodel origin enum), and `confidence` (a string decimal
or non-negative scaled integer). `manual_override` is an optional boolean. `member_boundary_ids` is an
optional list of strings: every boundary the node stands for, read only by prohibition coverage (sec 4.1).
Unknown entry keys are ignored. The input can also carry `incomplete_prohibitions`, a list of prohibition names. Whoever
cuts the inputs down to a slice (`spec snapshot`) names there each rule that lost some of what it covers (sec 4.1). This is not the idmodel continuity map at `idmodel/correspondence/schema.json`, which uses
`logical_id`/`occurrence_id` and is read as the optional revision correspondence.

**Correspondence-entry resolution.** A map entry is parity-bearing only if
it *resolves*. Each match record carries `correspondence_status` (and the entry's
`correspondence_lifecycle` when there is exactly one entry):

| map state for `d` | `correspondence_status` | parity-bearing? | completeness (sec 7.1) |
|---|---|---|---|
| no entry | `none` | no | `fail` `missing_desired_element` |
| one entry, boundary in `E(C)`, lifecycle `active`/`moved`/`renamed`/`split`/`merged`/`superseded` | `resolved` | **yes** | present (`pass`) |
| one entry, lifecycle `ambiguous` | `ambiguous` | no | `unknown` `correspondence_ambiguous` |
| one entry, lifecycle `deleted` | `deleted` | no | `fail` `correspondence_deleted` |
| two or more entries for the same `desired_name` | `duplicate` | no | `unknown` `correspondence_duplicate` (never last-wins) |
| one entry whose `realized_boundary_id` is absent from `E(C)` (dangling), lifecycle not `deleted` | `dangling` | no | `unknown` `correspondence_unresolved` |

The lifecycle is classified **before** the dangling check: a `deleted` entry whose boundary is absent from
`E(C)` (the expected state of a removed entity) is still `fail` with its own code, never `unknown`.
`renamed`/`moved`/`split`/`merged` keep the element **present** — the entity is still realized; whether
the spec revision *ratified* that lifecycle event is `revision_alignment`'s question (sec 7.5).

**`superseded` is present (projection v2).** idmodel sec 7 defines `superseded` as the
**signature-only change**: a kept signature component (e.g. the return type) changed, so the Tier-1
`logical_id` moves, but the entity is still realized at the entry's occurrence. Whether it is realized *as
declared* is a signature question, so **soundness** answers it (sec 7.2: the normalized signatures are
compared; `structural_mismatch` while `S` still declares the old signature, `pass` once `S` carries the new
one), and `revision_alignment` still fails the unratified lifecycle event when a continuity map is supplied
(sec 7.5). v1 graded it as a completeness `fail correspondence_superseded`, which misattributed a signature
change to a missing element. A `superseded` entry whose boundary is absent from `E(C)` is `dangling`
(`unknown`), like every other present lifecycle — the signature-changed occurrence is expected to exist. A
non-parity-bearing record has `match_origin: none` and no realized occurrence, so no other dimension ever
compares against an unresolved occurrence.

---

## 3. Allowed-freedom below the frontier

Realized code legitimately contains structure the spec does not mention. Classifying that structure correctly
is what stops the soundness/closure dimensions from drowning in false positives.

A realized fact that lies **below** an in-scope frontier node (i.e. it is a decomposition descendant, in the
realized graph, of a matched frontier node, and is not itself matched to any in-scope desired node) is
classified as exactly one of:

- **`refinement_below_frontier`** — realized detail that *implements* a frontier node without contradicting
  it: private helpers, internal types, sub-operations, bodies. **Allowed; never a soundness violation.** The
  spec deliberately does not constrain it. (idmodel makes this concrete: a **body-only change keeps the
  Tier-1 id stable** — the body is not part of the key, idmodel sec 2 — so body detail is below-frontier by
  construction.)
- **`permitted_freedom`** — realized structure the spec explicitly *permits to vary*: an `interface` the spec
  marks `open`/extensible, an enum the schema declares order-insensitive, an implementation-choice point. The
  desired node must *declare* the permission (via its `permitted_freedom` token set); otherwise it is not
  permitted_freedom.

  **Token vocabulary (the authority).** The exact set of `permitted_freedom` tokens, and the PRECISE
  operational rule each one carries, is pinned by **`spec-parity/permitted-freedom-vocab.json`** (schema:
  `schemas/permitted-freedom-vocab.schema.json`) — the single source of truth across all three layers
  (`spec-graph` validates declared tokens against it; `spec-engine`'s soundness matcher dispatches on each
  token's `rule_kind`). The v1 vocabulary is **closed** (an unknown token is a `spec-graph` validation error,
  and in the engine an in-memory unknown token is `unsupported` — never silently honored) but **additive by
  design** (adding a token + its `rule_kind` handler is a minor vocab bump; re-meaning/removing one is major).
  The v1 tokens:

  | token | `rule_kind` | what realized deviation BELOW the frontier it permits (without being a soundness violation) | how the checker treats it |
  |---|---|---|---|
  | `open_interface` | `allow_signature_superset` | On a **matched** `interface`/`operation`, a realized normalized signature that is a SUPERSET-BY-EXTENSION of the desired one: identical `return_type`, desired param types are a PREFIX of the realized param types (realized may APPEND params, never drop/reorder/retype a declared one or change the return type). | When the realized signature is a strict trailing extension → a `permitted_freedom` finding with `result_state: pass` (the deviation is recorded as permitted, not dropped), and the soundness check is `pass`. A non-extension deviation does NOT fire the token → ordinary `structural_mismatch` `fail`. |
  | `order_insensitive_enum` | `order_insensitive_members` | On a **matched** `type` (enum/record) carrying a `members` list, a realized `members` list that equals the desired one **as a set** (membership ignoring order). Membership is still pinned — a member added/removed is NOT permitted. | Equal set + different order → `permitted_freedom` `pass`; equal set + equal order → ordinary `pass` (no finding); different membership → `structural_mismatch` `fail`; realized side carries no `members` (no evidence) → `unknown` (never a silent pass). |

  A `permitted_freedom` classification is **never** applied to a fact that VIOLATES an in-scope
  constraint/prohibition projected downward (next paragraph) — a token excuses spec-permitted *variation*, not
  a violation.

A realized fact below the frontier that is **neither** — i.e. it sits below the frontier but **violates a
constraint that the frontier node or an in-scope `prohibition` projects downward** — is NOT excused by being
below the frontier. It is a soundness/prohibition finding (sec 7). Example: a frontier `interface` says
"no I/O"; a private helper below it does network I/O → that is a violation, not refinement.

**Rule (deterministic):** a below-frontier fact is `refinement_below_frontier` by default; it is
`permitted_freedom` only if a covering desired node declares the permission; it is a finding only if a covering
in-scope constraint/prohibition is violated. This classification is what the **closure** dimension audits
(sec 7): nothing in-scope may be left unclassified.

---

## 4. Closed-world prohibition domains

A prohibition is a desired assertion that something MUST NOT exist/happen. Checking a prohibition soundly
requires a **bounded fact domain** — you can only conclude "this does not exist" over a domain you have fully
observed. This is the load-bearing mechanism behind `unknown` (validation #8).

### 4.1 Each prohibition declares its closed-world domain

A `prohibition` node in `S` MUST carry a `domain` descriptor naming the **bounded set of facts** over which it
is decided. A domain is one of the v1 domain types (extensible):

| domain type | bounded fact set | example |
|---|---|---|
| `edge_set` | the realized edges of given type(s) that start in the covered code (below) | "no `calls` edge to module X" |
| `node_kind_set` | realized nodes of given kind(s) within the frontier subgraph and in the covered code | "no new `interface` beyond the declared set" |
| `signature_facts` | normalized signatures (idmodel sec 4) of matched operations | "no operation takes a raw socket" |
| `capability_registration` | the realized facts that register a capability/handler/store | pmcp "no new gateway tool/handler/store" |
| `external` | a fact domain the current extractor does NOT model | (always yields `unknown`, see 4.3) |

The domain pins **exactly which realized facts are in evidence** for that prohibition. A prohibition without a
declared domain is invalid (`unsupported`, recorded as a metamodel error) — never assumed global.

**What a prohibition covers (projection v6).** The two scanned domains, `edge_set` with a forbidden list and
`node_kind_set`, use the same coverage. The projection computes it once, in `prohibition_scopes`:

1. every node of `S` that is `governed_by` the prohibition, whether or not this run selected it;
2. every node below those by `decomposes_to`, also past a nested `frontier: true` (sec 1.3 limits the frontier, not
   this);
3. the code matched to those nodes, and every part inside that code (walked as in sec 4.4).

The frontier decides which prohibitions a run grades: those that cover at least one in-scope node. It doesn't limit how
much of one is checked. So a rule on a component still applies in a run that selects only one of its operations.

If the scan finds no violation, the result is `pass` only when all of that code was found. Each of these makes it
`unknown` (`prohibition_unobservable`), and the message names the part:

- **A covered part has no match.** This applies to the kinds that completeness expects code for. A capability or an
  invariant is never missing.
- **Undescribed code breaks the rule.** For each covered component, the files of its match and of the parts below it are
  searched for code that no node of `S` describes. If its entry is `extracted`, the component stands for a directory, so
  all files directly in the directories of its listed members are searched too, but not subdirectories. If that code is clean, it has no effect. If it contains the forbidden call or
  kind, the result is `unknown`, not `fail`, because nothing says whose code it is. If its calls can't be read (sec 4.4),
  that is `unknown` too. A rule on an operation never looks at its neighbours. Nor does a rule on a component that is
  matched to a `class` with all its parts inside, unless its entry is `extracted`.
- **The member list is missing or incomplete.** A correspondence entry can carry `member_boundary_ids`: all the
  boundaries that the desired node stands for. The scaffold matches a component to one member and lists all of them there. All of them are
  covered. Completeness and soundness still use the one match. The result is `unknown` if a listed
  id isn't in the E(C), or if a covered component's entry has `mapping_origin: extracted` and no list. Such an entry was
  built before projection v6 and can't say which parts it left out. For a component written by hand, use
  `mapping_origin: manual`: its match, or its list, is the author's statement of what the component is. An `extracted`
  list only says what was there when it was built, so the directory is searched as above. Rebuild it when code is added.
- **The input is a slice.** `incomplete_prohibitions` names the rule. A `spec snapshot` partition names each rule that lost
  a covered node, an attachment or a fact of its code (such as a call into another partition), and every rule on a
  component, because partitions leave member lists out.

An observed violation in covered code is always `fail`. A `node_kind_set` scan still ranges over the whole frontier, as
before. In covered code outside the frontier, any interface that `S` declares is allowed. A declared
interface allows every occurrence of it: each interface with the same semantic path, name and parent, as when two
TypeScript declarations merge.

### 4.2 The three-way decision rule (verbatim)

For prohibition `p` with declared domain `D`:

```
coverage(D, E(C)) = "full"    if every fact slot in D is observable in E(C)
                  = "partial" otherwise   (at least one slot the extractor cannot observe)

decide(p):
  if exists an observed fact in E(C) that VIOLATES p            -> fail
  else if coverage(D, E(C)) == "full"                           -> pass
  else  (no violation observed, coverage partial)               -> unknown   # NEVER pass
```

A violating fact always wins (a single observed violation is `fail` even on partial coverage). Absence of a
violation is `pass` **only** under full coverage; otherwise `unknown`. This is the construction that makes
"unobservable → unknown" enforceable rather than aspirational.

**Coverage is MEASURED, not declared (projection v2).** `coverage(D, E(C))` is
`full` iff **both**:

1. **declared:** the extractor models the domain *type* at all — `D.type ∈ E(C).modeled_domains.full_coverage`
   (tsc and protobuf model `node_kind_set`/`edge_set`/`signature_facts`, never
   `capability_registration`/`external`. The list is the same for every scan, with one exception: tsc's leaves out `node_kind_set`
   when a YAML or XML file wasn't read, see "Unread YAML and XML files" below); and
2. **measured:** this run's extraction observed all the realized source — `E(C).extraction_coverage.status ==
   "full"`.

Before v2, (1) alone decided coverage, so a repo where the extractor parsed 3 of 40 files still certified
`node_kind_set`/`edge_set` prohibitions `pass` under "full" coverage.

`E(C).extraction_coverage` is written by the realized adapters on every run (root-independent: repo-relative
paths, sorted; no floats):

```
{ "status": "full" | "partial" | "unmeasured",
  "files_total": int,            # files the extractor saw or should have seen
  "files_extracted": int,        # parsed with no syntax error and no attributed diagnostic; code in a listed language (no_parts_extracted) and a file nested too deeply (parse_error) are excluded
  "unextracted": [ {"path", "language", "reason"} ... ],
  "unattributed_diagnostics": { code: count },    # run-level extractor diagnostics
  "unread_data": [ {"path", "language", "reason"} ... ] }   # only if there are any: unread YAML and XML files (below)
```

The ingest scans `b.mjs` as `b.mjs.js` (also `.cjs`, `.mts`, `.cts`, `.pyi`), and the `E(C)` keeps that name in ids, `file` and `site`. `E(C).routed_files`, there only if there are any, lists
`{"path": "b.mjs.js", "original": "b.mjs"}` for each, with the original's spelling on disk. Entry validation refuses a malformed list. No rule reads it.

| `reason` | measured how |
|---|---|
| `parse_error` | tsc `files[].status == "error"` (missing grammar, parser exception); or the file is nested too deeply for tsc (below), still with the status `parsed`; or a YAML or XML file has a NUL byte or a UTF-16 mark, because tsc reads every file as UTF-8 |
| `no_language` | tsc `files[].status == "skipped"` |
| `syntax_error` | tsc reports the file `parsed`, but re-parsing it with tsc's own parser yields a tree with `ERROR`/`MISSING` nodes (before treesitter-chunker 10.0.0, tsc reported these files `parsed` with **empty** diagnostics; now it adds a warning), or a tsc diagnostic is attributed to it, or a TypeScript or TSX tree has a regex at the start of the right operand of `>`, `>>` or `>>>` (the grammar reads the division in `f<T> / bad() / (x)` that way and loses the call; `a > /re/.test(x)` is marked too), or the tree continues a call where TypeScript ends it ("what TypeScript doesn't read as a call" below lists the forms) |
| `parser_lookup_failed` | tsc reported the file parsed, but parser lookup raised during coverage measurement |
| `reparse_failed` | tsc reported the file parsed, but the coverage parser raised before returning a tree, or Spec's scan for calls couldn't read the tree |
| `unsupported_extension` | a source file on disk (spec-pinned extension catalog, `spec_core.engine.realized.extract` `SOURCE_CODE_EXTENSIONS`) that tsc never listed in `files[]` — e.g. `.mjs`, `.cjs`, `.mts`, `.proto`, `.vue` |
| `excluded_directory` | a source file below a directory tsc skips by name although it can hold real source (`build`, `dist`, `archive`), unless the scan was asked to read that name (`--include`), or below a directory the brownfield ingest excluded — its default generated/build set (`baml_client`, `out`, `coverage`, `build`, ...) or an operator `--exclude`, or below `.hg` or `.svn` in a folder that `--include` made it read. The ingest re-walks each excluded directory in the repo with the same walker the direct extract uses, so both paths report the same entry for the same file |
| `unreadable` | a directory that could not be listed (permissions, I/O) — ONE entry, language null — in the direct walk, the protobuf walk and the brownfield mirror; or a source file the coverage pass or brownfield mirror could not read (permissions, I/O), with its language |
| `symlink_not_followed` | a source file tsc never listed because it is a symlink or not a regular file (a FIFO, socket or device, which is never opened); or a symlinked **directory** — never descended (its contents may lie outside the repo, and links can fan out), recorded as ONE entry with `language: null`, exactly as the brownfield mirror records it; or a symlinked or non-regular source file the mirror skipped; or a **dangling** symlink, which may have pointed at a directory of source: recorded whatever its name, with no extension or an unknown one too (`language: null`), unless that extension is in `NON_SOURCE_EXTENSIONS` (`README.md`) |
| `oversize_skipped` | a source file the brownfield mirror dropped at its byte cap before tsc saw it |
| `lfs_pointer` | tsc reported the file parsed, but it is still a Git LFS pointer (first line `version ` and `https://git-lfs.github.com/spec/v1`, or one of the two older addresses Git LFS accepts: `https://hawser.github.com/spec/v1`, `http://git-media.io/v/2`), so its source was never read; this reason goes before `syntax_error`, also when tsc itself warns about the file, and the check comes before the syntax re-parse, because some grammars parse a pointer without an error |
| `sql_unread` | a `.sql` file read as PostgreSQL that tsc didn't read in full (it says so in a diagnostic), or that has a psql command which can use something no part shows: `\copy`, `\c`, `\gexec` and any command that isn't on the harmless list (`_PSQL_HARMLESS`). `\i` and `\ir` are fine when they name a `.sql` file that this scan read in full |
| `no_parts_extracted` | a file with code in a language that tsc parses without giving its definitions, or all of them, as parts with a name: assembly, Erlang, F#, Fortran, Lua, Nim, Pascal, Perl, PowerShell, Verilog and VHDL (`NO_PARTS_LANGUAGES`; below) |
| `submodule_not_checked_out` | a Git submodule whose source is not in the working tree: its path is absent or not a real directory, or the directory has neither a `.git` whose `HEAD` resolves nor any source file (stray files such as `.DS_Store`, and YAML and XML files, do not count) — ONE entry, language null, in the direct extract and the brownfield ingest |
| `not_compiled` | protobuf: a `.proto` below the root that protoc was not given (the adapter compiles the top-level files) — including under `build/` or a symlinked directory |

Older extractors recorded second-pass lookup, read and parse failures as `syntax_error`. Stored
coverage rows retain their original reasons. Failure to import the parser module during coverage
measurement aborts the operation before it produces a coverage record.

If the shared source walk lists an unaccounted entry but cannot inspect its type, it records
one `unreadable` row at that path with null language and leaves descendants uncounted.
The brownfield mirror applies the same rule when it cannot inspect an included file entry,
regardless of its suffix. Stored mirror reports retain their recorded symlink classifications.
If coverage cannot determine the source root type or cannot list a classified root directory,
it records one run-level
`source_root_unreadable` diagnostic. Counts reflect the known files, and coverage is partial.

**Languages without parts.** tsc parses these files without an error, but their named definitions don't reach `E(C)`, or in Lua not all
of them, so "not found" would say nothing about the code. The list is fixed and checked against a sample of every language tsc maps.
A file is judged by its language, not by its number of parts: a Python file with only assignments has none and is read. In a
listed language, an empty file and one with only comments are read too, because they define nothing. A documentation block and a `#!` line are comments; every other line counts as code, such as a pragma or
an include. An include is only noticed where the grammar shows it, or where the comment has one of four known forms: Pascal `(*$`, assembly
`#include "x"` or `<x>`, a Nim source filter `#?`, and Fortran `!$ ` (compiled with OpenMP only). If the file also has a syntax error or is a Git LFS pointer, that reason is given
instead. The PowerShell grammar reports an error for a file without code, and the assembly grammar for a blank line or a comment
that ends with a line break, so those stay `syntax_error`. Lua is on the list for a part of its functions: since treesitter-chunker 10.0.0, `function M.a()`
gives a part with its name, but `M.a = function() end` and `local a = function() end` give one without a name. Those parts stay in
`E(C)`, one with a name can match, and the file is still unread. Text in another language inside a file, such as Perl in a Bash script, doesn't count: the file has one
language, given by its ending.

**Missing submodules are asked of Git.** Both routes list the gitlinks (mode `160000`) in the index of the
repository that holds the scan root, and of each checked-out submodule in turn. `.gitmodules` is not read.
If Git cannot answer (no `git`, a timeout, a damaged or dangling `.git`, a refused owner, or a repository
that has a `HEAD` but no index), the run records the run-level diagnostic
`submodules_unchecked` and is partial. Limits: a tree in no Git repository, such as an export or a copy, records nothing,
because nothing says a submodule belongs there; files deleted from a checked-out submodule are not reported, as for any other deleted file; and an unrelated repository nested in the tree is
not asked about its own submodules. A submodule that is checked out is read as
files, whichever commit it is at: the `E(C)` describes the working tree. The repository asked is always the nearest one
at or above the scan root: `GIT_DIR` and `GIT_CEILING_DIRECTORIES` in the environment are ignored, and the
temporary copy the ingest extracts from is never asked about. The protobuf adapter does not make this check.

**Paths that are not UTF-8.** An `E(C)` cannot hold one. An unread path like that is left out of `unextracted` and
counted in the run-level diagnostic `path_not_utf8`, so the run is partial. The rest of the tree is still extracted.

**One source classification.** "Source file" means the same thing everywhere: an extension in
`SOURCE_CODE_EXTENSIONS`, which contains every code extension tsc itself maps (COBOL, Fortran, SQL,
...) plus the ones it does not (`.mjs`, `.pyw`, `.cljc`, `.proto`, ...). The on-disk diff and the
brownfield mirror fold both use it (`extract.is_source_path`), so a file the mirror drops for size is
reported whenever any catalog calls it source. **Only** version-control, dependency, virtualenv and
tool-cache directories (`.git`, `node_modules`, `venv`/`.venv`/`.tox`/`.toxenv`, `__pycache__`,
`.pytest_cache`, `.eggs`, and the `.next` / `.dart_tool` build caches) are silently outside coverage; nothing else below the root is dropped
without a reason — including the brownfield ingest's excluded directories: an exclusion keeps
generated code out of the draft, but the code it removes was not extracted, so the run is partial
(the committed `ingest-fixture` is partial for exactly this reason: `baml_client/client.ts`). Both
walks are iterative and the `.proto` match is case-insensitive.

**`.tsx` is parsed with the `tsx` grammar since tsc 5.3.0.** Under tsc 5.2.0, `.tsx` mapped to the
plain `typescript` grammar, so any JSX yielded `ERROR` nodes and the file was an honest `syntax_error`
partial (a React/TSX repo's absence-based claims were `unknown`). tsc 5.3.0 routes `.tsx` to `tsx` and
labels it `tsx`, so a JSX file with no real syntax error is fully extracted.

Data / documentation / configuration formats tsc also parses (`.md`, `.json`, `.yaml`, `.toml`, `.xml`,
`.html`, `.css`, ... — `NON_SOURCE_EXTENSIONS`) carry no interface boundary and are not coverage subjects:
a templated YAML that trips its grammar neither counts nor makes coverage partial, but it is listed (next paragraph). Every other file tsc
lists is a source file, including languages outside the on-disk catalog that tsc maps (COBOL, Fortran, ...).
`status` is `full` iff `unextracted` and `unattributed_diagnostics` are both empty.

**Files nested too deeply.** Since treesitter-chunker 11.0.1, tsc reads very deeply nested code in full, such as one expression with 100,000 `+`. If Python's
recursion limit stops it all the same, the file is unread. Spec sees that in either of two ways: tsc gives only lines of the file (kind `fallback_lines`), or it reports the file. The report is a warning
`boundary.code_unread` with the reason `nested_too_deep`, which BAML files don't get, or an error that names the file, when only the calls outside functions are missing. The lines stay in `E(C)`, and
Spec still looks for calls in a file without another problem: a call that breaks a rule is `fail`. YAML and XML files are listed in the same way (next paragraph).

**Unread YAML and XML files.** These are the only files outside coverage that give parts: `element` for XML, and `block_mapping`,
`block_mapping_pair`, `block_sequence`, `flow_mapping` and `flow_sequence` for YAML. A `node_kind_set` rule can forbid such a kind, so it
must not pass over a file that wasn't read. A tsc scan lists each one in `extraction_coverage.unread_data` with a reason from the table
above. If the path isn't UTF-8, `path` is null and the reason is `path_not_utf8`. When the list isn't empty, `node_kind_set` is in
`modeled_domains.partial_coverage` instead of `full_coverage`. So **every** `node_kind_set` rule without a violation is `unknown`, also one on
another kind or another folder; a violation is still `fail`. Counts, `status` and all other checks stay as they are. The finding says only
that the domain isn't fully observable. The cause is in `unread_data`.

Files below a folder that the scan doesn't enter (`build`, `node_modules`, or any that it was told to exclude) are not listed. A component covers the files
directly in its folders (sec 4.1), and such a folder gives no component a part. Without an unread YAML or XML file, neither field changes. An `E(C)` that Spec
0.12.0 or older extracted never has the list, so there a `pass` can rest on an unread file. Extract the code again to find out.

The coverage *basis* of an `E(C)` is one of:

- **measured** — `extraction_coverage.status` is `full` or `partial`.
- **unmeasured** — `extraction_coverage` is present but not a measurement (`status: "unmeasured"`: the adapter
  was handed an IR carrying no coverage record). Graded exactly like **partial**: an unmeasured extraction
  never claims full coverage, so a producer that forgets to measure surfaces as non-`pass`.
- **declared** — `E(C)` carries **no** `extraction_coverage` at all: a hand-authored / `greenfield`-source fixture
  `E(C)` (no extraction marker, below). Its producer's `modeled_domains` declaration stands alone (the v1
  rule). The adapters always emit the field, so a live extraction is never `declared`. An **extracted**
  `E(C)` with no `extraction_coverage` key, such as a frozen pre-v2 capture or a hand-stripped one, is
  **refused at entry** since consiliency-spec 0.6.0 (sec 0); it is no longer graded on the `declared`
  basis. Extracted means any one marker that only an extraction adapter writes (consiliency-spec 0.7.0):
  `source` `treesitter-chunker` or `protobuf`; a `provenance.tsc_*` key other than `tsc_version`; a
  protobuf / baml adapter key (`provenance.descriptor_identity`, `grpcio_tools_version`, `baml_version`,
  or `provenance.realization` `protobuf` / `baml`); a top-level `collapsed_boundary_ids`; or a node whose
  `provenance` has such a `tsc_*` key (every tree-sitter-chunker node carries `tsc_node_id`). Each marker
  refuses on its own. Stripping the top-level markers does not pass a tree-sitter-chunker capture (a baml
  realization included, whose structural nodes are tree-sitter-chunker nodes) off as hand-authored: the
  per-node markers remain. A protobuf capture has no per-node marker (no key of its node `provenance`, such
  as `language` or `semantic_path`, is one only an adapter writes), so one stripped of its top-level
  markers is not refused: it is graded on the `declared` basis, like any `E(C)` stripped
  of every marker (below). A `provenance.tsc_version` alone is **not** a marker, because `tsc` is also
  the TypeScript compiler and a hand-authored `E(C)` may record that compiler's version there. The fix is
  to re-extract. A hand-built `E(C)` that declares `source: "treesitter-chunker"` to select the tsc
  kind-alignment rows must carry a coverage record (a measured `full` record grades exactly like
  `declared`). An `E(C)` stripped of every marker, at the top level and on every node (for a protobuf
  capture, the top-level markers are all it has), is by construction indistinguishable from a
  hand-authored one; the certificate's `ec_digest` still binds exactly the bytes that were graded. (The
  brownfield `ga_author`/`ga_e2e` fixtures were such captures until 0.6.0 re-extracted them with
  measured coverage.) An explicit `null`, malformed or `unmeasured` record is not refused: it keeps the
  `unmeasured` grading below.

**What a partial (or unmeasured) extraction changes.** Absence is not evidence over unobserved source, so every
*universal* (absence-based) claim degrades, while observed facts keep their verdicts:

- **prohibition** (sec 7.4): `coverage` is `partial` for every domain, including the sec-4.4 `edge_set` token
  scan (its token-observability verdict is capped at `partial`). No violation → `unknown`
  (`prohibition_unobservable`); an **observed** violation is still `fail`.
- **completeness** (sec 7.1): a desired element with no realized correspondence is `unknown`
  (`desired_element_unobservable`) — it may be realized in an unextracted file — never `fail
  missing_desired_element`. A correspondence that **was** observed still passes.
- **closure** (sec 7.3): one extra check, `unknown` (`closure_extraction_partial`): realized facts in unextracted
  source were never classified, so the partition cannot be shown total. Observed unclassifiable facts still fail.
- the **finding_set** and the **certificate** pin the summary `extraction_coverage: {status, files_total,
  files_extracted, unextracted_count, unattributed_diagnostic_count}` (certificate: hashed). It is absent when
  the basis is measured-full or declared, so its presence alone says "this result is not over the whole
  source".
- the **vacuity tripwire** (sec 6.5) is unchanged in *when* it fires (no kind-aligned realized boundary) but its
  record also carries that summary when the extraction was partial/unmeasured, so a vacuous refusal says
  *why* there is no code (every source file an unsupported extension, or unparseable).

Scope note: the rule is deliberately global — one unextracted file anywhere makes every universal claim
`unknown`. A finer, per-domain rule (e.g. an `edge_set` scan is unaffected when every *governed* boundary's
file was extracted) is sound **only under adapter preconditions the shipped extractor does not fully
meet**: an edge's existence and call token must be a function of its call-site file's bytes alone,
parents must be same-file, semantic paths must be file-qualified, and unextracted paths must share the
node files' path space. Same-file parents and NFC unextracted paths hold since 0.6.0; edge anchoring,
deduplication and self-edge dropping do not. The 0.6.0 board review rejected such a rule on executed
counterexamples: under treesitter-chunker 5.3.0 a same-stem file can steal an edge's anchor, edges are
deduplicated and self-resolved edges dropped across files, so another file can decide whether a governed
forbidden call exists; a forbidden token may also match the boundary-id grammar. The global rule therefore
stays as shipped (it is still the rule in the current projection, v7), and a partial or unmeasured
extraction never yields a prohibition `pass`. A finer rule could only arrive as a future projection version
(v8 or later), once the extractor meets those preconditions.

### 4.3 Prohibitions the extractor cannot observe

The `capability_registration` and `external` domains are precisely the ones that bite pmcp's Non-Goals ("no
new gateway tool/handler/store") — these are not direct Interface-Boundary facts. If the `E(C)`
extractor does not surface registration facts for the relevant subgraph, `coverage` is `partial` → the
prohibition returns **`unknown`**, recorded as `prohibition_unobservable`. It is **never** a silent `pass` or
green. When the extractor is later extended to surface those facts, the same prohibition can resolve to
`pass`/`fail` with no metamodel change.

### 4.4 The `edge_set` forbidden-call-target scan (the concrete `edge_set` scanner)

An `edge_set` domain says "no edge of these type(s) does X within the frontier subgraph." The most common
instance — and the one the in-anger determinism prohibition uses — is a **forbidden-call-target** assertion:
*the export module MUST NOT call wall-clock time (`new Date()` / `Date.now()`).* To be DECIDED (rather than
left `prohibition_domain_unscanned` → `unsupported` for want of a scanner, sec 7.4), such a domain MUST pin a
**forbidden predicate**, and the engine MUST run the scan below.

**Domain descriptor (the forbidden predicate).** An `edge_set` domain that is to be scanned carries:

- `edge_types` — the realized edge type(s) the domain ranges over (e.g. `["calls"]`).
- `forbidden_call_targets` — an explicit, ordered list of **forbidden target tokens** (e.g. `["new Date",
  "Date.now", "Date"]`). These are matched against the edge's realized **target token** (the callee, as the
  extractor records it). Matching is **exact token equality** against the list (NOT a loose substring — so
  `validateDateRange` does not false-positive). An `edge_set` domain with NO
  `forbidden_call_targets` (a bare `{type: edge_set, edge_types: [...]}`) declares no decidable assertion and
  stays `prohibition_domain_unscanned` → `unsupported` (the checker gap is real; sec 7.4).

**The scan (the bounded fact domain `D`).** `D` = every edge of a type in `edge_types` whose `from` endpoint
shares a **semantic_path with a boundary in the prohibition's GOVERNED subgraph**: the code that the prohibition
covers (sec 4.1). The domain is bounded to **the nodes the prohibition is attached to and the parts below them**, NOT
the entire frontier. (An export-determinism
prohibition `governed_by` `exportBundle` + `canonicalize` scans those two functions' call edges — 12 edges in
the recorded treesitter-chunker 6.0.0 graphbase run, versus 9 in the 5.3.0 capture — not unrelated frontier
methods like `Graph.addNode`.) For each domain edge, the
**fact slot** the prohibition reads is the edge's **target token** (the callee identifier). The decision then
follows sec 4.2:

```
raw(e)     := to_token, when it is a non-blank string
              else to, when e says `to` is not a boundary (below)
              else not recorded
violation  := exists an edge in D whose `to` or raw(e) ∈ forbidden_call_targets       -> fail
coverage(D) = "full"   iff D is not empty,
                           every edge in D has a non-blank `to` and a recorded raw(e) (sec 4.2 slot rule),
                           no governed part is in a language whose calls are never read (below),
                           no edge in D may mean a forbidden boundary id (below),
                           all covered code was found and no undescribed code breaks the rule (sec 4.1), and
                           the extraction was measured full (below)
            = "partial" otherwise
decide: violation -> fail ; else full -> pass ; else partial -> unknown (prohibition_unobservable)
```

**Two slots, one call (projection v6).** `to` depends on resolution. An extractor before treesitter-chunker 9.0.0 can resolve
`time.time()` to an unrelated `other/b.py::time` because the last names match, and `to` is then that boundary id. The raw call
text is still `time.time`. The scan compares both slots, so another file can't hide a forbidden call. It is
`fail` even if the resolution is right: the author's list names callee spellings, so a project's own `fetch` is
caught by a forbidden `fetch`. A forbidden token that is itself a boundary id still matches `to`.

**A forbidden boundary id and a call that did not resolve to it (projection v6).** An id matches only an edge that resolved to
it, and the extractor resolves by name. When a second part has that name, in any file or language, the edge can be
`ambiguous`, or `resolved` to the other part: a top-level `Extract` wins over a nested `run.Extract` or a method
`SDK.Extract`, and before treesitter-chunker 9.0.0 `sdk.Extract()` can resolve to a function named `sdk`. So when a forbidden token is the id of an E(C)
node, a clean scan is `unknown` if any edge in `D` that matches no forbidden token has that node's name, whatever its
`resolution` is. The node's name is the last identifier of `name` or of `qualified_name`. It may be any identifier in the
raw text: `Extract.call(null, x)` calls `Extract`, and treesitter-chunker 9.0.0 leaves that call `unresolved`. (v6 compared only
the last identifier of an `unresolved` edge.) The message
names the call and the forbidden part. It is never `fail` for this reason. To decide it, also list the call's spelling. A
list of spellings only is not affected.

Exception: a resolved edge is trusted when its raw text has several identifiers, they are exactly the identifiers of its
target's `qualified_name`, and the forbidden node's `qualified_name` does not end with them. `A.run()` resolved to `A.run`
leaves a rule that forbids `B.run` clean, but not one that forbids a local `f.A.run`.

Limit: names are compared, not bindings. A call through an import alias (`import {Extract as X}`, then `X()`) doesn't have
the name `Extract`, and the extractor doesn't follow the alias, so a rule that forbids only the id of `Extract` passes.
The same holds when `A` in `A.run()` is an alias of `B`, and for any call whose text doesn't have the name: `SDK()` for the
id of `SDK.__init__`. List the call's spelling as well.

Limit: code that a grammar misreads without an error node can be lost or get a wrong text. The TypeScript forms that Spec recognises count as
`syntax_error` (sec 4.2). Any other still gives a clean scan. Known ones, all rare: an operator before type arguments that `?.[` or a `[` on the
next line follows (`!x<number>?.[k].bad()` keeps the `!` in its text), and a `[` after type arguments and a line break that is a bare CR, U+2028 or U+2029.

Without `to_token`, `to` is the raw text only when it is not an E(C) node id and the edge says it did not resolve
to a boundary: `to_resolved_boundary` is false or, if that key is absent, `resolution` is `unresolved` or
`ambiguous`. A resolved edge without `to_token` (an older or hand-written E(C)) doesn't record what the source
wrote, so a clean scan over it is `unknown`, never `pass`.

**The coverage carve-out (load-bearing, why `edge_set` is observable here despite `unresolved` edges).** Sec 5
degrades a check that **depends on resolving an edge to a boundary** to `unknown` when the edge is
`resolution = unresolved|ambiguous`. A forbidden-call-target scan does **NOT** depend on edge *resolution* —
its fact slot is the **target token**, not the resolved boundary. The treesitter-chunker extractor records the
target token for an unresolved/ambiguous call (e.g. `JSON.stringify`, `Object.keys`, and constructor
callee `Map` in syntax IR 3.0 surface as `calls` edges with `resolution: unresolved` but an intact `to`
token). Therefore, **for a target-token scan, edge `resolution` status does NOT reduce coverage by itself; the
formula above decides it.** This carve-out is *scoped to the
token-presence scan*; it is NOT a blanket "unresolved edges are fully observable." A scan that needed the
resolved callee boundary (e.g. "no call INTO module X" by boundary identity) would still take sec 5's
`unresolved`/`ambiguous` → `unknown` degradation. (Empirically: over the real graphbase governed export
subgraph — `exportBundle` + `canonicalize`, 12 `calls` edges in the recorded 6.0.0 run — every edge carries
an observable target token (0 missing) and none matches the Date list, so the in-anger determinism
prohibition decides `pass` under full coverage. The historical 5.3.0 capture scanned 9 calls.
Had any domain edge carried a missing/computed target token, coverage would be partial → `unknown`, never a
silent pass.)

**Exact-spelling limits (illustrative).** Under treesitter-chunker 6.0.0 syntax IR 3.0, a recognized
call's reference is the raw callee source slice. An unresolved `new Date()` has token `Date`; the
5.3.0 syntax IR 2.0 spelling was `new Date`. The example list covers these two constructor spellings
and literal `Date.now`, but not `Date .now`, a newline-bearing `Date\n.now`, or `Date?.now`. Source
whitespace, comments, line continuations, optional chaining, TypeScript's non-null `!` and receiver/module aliases can change
that exact slice: `a!.b(x)` and `new a!.b(x)` have the token `a!.b`, so a rule that lists only `a.b` doesn't match them. Such a nonmatching token is still observable: a clean scan can return `pass` with
full coverage despite a wall-clock call. Apart from what the plain name leaves out (below), the scan does not normalize callees or expand aliases, so
the list is not general detection of wall-clock use. Exact-token policies are extractor-version-bound
and need a spelling audit when re-extracting.

**The text of a call and its plain name.** Since Spec adopted treesitter-chunker 11, an edge whose `resolution` is `unresolved` can have two spellings, and
a rule that lists either one matches. `to_token` is the extractor's text. `to` is the plain name of the callee: without
the parentheses, casts and types around it, without C++'s `template` and without its last type arguments. For most calls the two are the same.

| Call | `to_token` | `to` |
|---|---|---|
| `f(x)`, and `(f)(x)` in Python, JavaScript, TypeScript and Rust | `f` | `f` |
| `(o.f)(x)` in C, C++ and Go | `(o.f)` | `o.f` |
| `a::f<int>(x)` in C++ | `a::f<int>` | `a::f` |
| `f(1)(2)` in Python, JavaScript and TypeScript | `f(1)` | empty |
| `(*f)(x)`, `(o.*f)(x)` in C and C++ | `(*f)`, `(o.*f)` | empty |
| `unsafe { o }.f()` in Rust | `unsafe { o }.f` | empty |
| `(() => o)().f()` in TypeScript | `(() => o)().f` | empty |

The method of what a block, C's `({ ... })` or a function that is called where it is written gives has no name, also behind a cast, a member or an index: the
code there can give anything. A method of the function itself has one, `(function () {}).call`. Some rare forms still get a name: C's grammar reads `((T)({ o; })).f()` with a `typedef` name `T` as a call of `(T)`. In a file that isn't read in full, `to` can be the text.

An empty `to` says that the callee has no name, or that the name isn't certain. It isn't a non-blank `to`, so by the formula above a clean rule is `unknown`: any function
may be called there. The name covers the callee as a whole: `(o as any).f(x)` keeps its text, and so do the first type arguments in
`a<int>::f<int>(x)`, which has the name `a<int>::f`. The name isn't part of the extractor's output, so `parity_digest` doesn't cover it. An E(C) extracted
before this rule has the text in both fields and keeps its results.

**Call edges that Spec adds.** treesitter-chunker gives some calls no edge. When Spec measures the
coverage of a file that is read in full, it gives each of these calls an edge. The edge is `unresolved`, names no boundary
id, and its `site.ir_edge_id` starts with `spec-call:`. It belongs to the part that the extractor would choose. It isn't part of
the extractor's own output, so `parity_digest` doesn't cover it.

- **A callee without a name** has an empty `to`, and `to_token: null` unless it is a method of what a block or a function written in place gives, so coverage is partial and a clean rule is `unknown`: `a["b"]()`, `(a or f)()`,
  `(0, f)()`, `(*o.f)()` in C, `f()()` in C, C++, Go and Rust, and Go's `f[a](x)`, where `f` may be a table of functions.
- **A callee with a name** has it in both fields. `(*f)(x)` in Go and `(f<T>)(x)` in C++ give `f`, `o.~T()` gives `o.~T`, and conversions such as `int(x)` in C++ are below. A function or
  class written in place gives its own name, if it has one: `(function f() {})()`.
- **In the arguments of a Rust macro** the syntax tree has only tokens. The extractor reads those of the standard macros, such as `assert_eq!` and `vec!`. In any other,
  Spec reads a name before `(...)` as a call, and `name!(...)` as a nested
  macro. The text is the one of the same code outside the macro: `my!(o.f(x), 1)` gives `o.f`. A pattern or a type such as `Some(x)` reads the
  same and counts as a call of `Some`. A method of what a block gives has no name in any macro.
  Its text depends on where it stands: `assert!(unsafe { o }.f())` and `assert!((unsafe { o }).f())` have the extractor's, `my!((unsafe { o }).f())` has the one of the source, and `my!(unsafe { o }.f())` has
  `to_token: null`. There the tokens don't show for certain where the callee starts. The same goes for `my!((f)(x))`.
  The calls belong to the part of the macro. What the macro does with its arguments isn't known: it may drop or change them.
- **Code in `quote!`** is read the same way, so its calls count as calls of the function that writes it, although only the generated code runs them. An
  interpolation keeps the text of the source: `#path(x)` gives `#path`, and `a::#private::f(x)` gives `a::#private::f`. With a
  space, as in `#statement ::a::f(x)`, these can be two things, so the call has no name. Spec doesn't know what it holds: a
  rule on `bad` doesn't match `#path`. To check the generated code, generate it and put the rule on that. A fragment that starts with a dot, `.f(x)`, gives `.f`.

A rule can therefore go from `pass` to `fail` (the call was missed before), from `pass` to `unknown` (nobody can say what is called), and
from `unknown` to `pass` or `fail` (the part had no edge, and its calls are read now). A rule that forbids a part's id can also go from `pass`
to `unknown`, because an added edge has the name but claims no id. Forbid the text as well to decide it.

**A conversion that is written like a call counts as one.** The syntax doesn't tell them apart: `T(x)`, `int(x)`, `http.HandlerFunc(f)` and
`(*T)(x)` in Go, and `size_t(x)`, `int(x)`, `T{1}` and `new int(1)` in C++.
Spec adds nothing for a function or class written in place without a name, a C++ cast such as `static_cast<T>(x)`, and a conversion to a type
that is written out, such as `[]byte(x)` in Go or `new unsigned long(1)` in C++.

**In TypeScript, what TypeScript doesn't read as a call isn't one,** although the syntax tree shows it as a call. In `f<A[0]>(x)` with a line
break before the `[`, `<` is a comparison, so there is no call. In other forms the tree doesn't show for certain which calls there are, so the file
counts as unread (`syntax_error`):

- a call or `new` that goes on after a cast without parentheses. After `const p = a as T`, a line that starts with `(` is a new statement, but the tree reads
  `(f)(x)` there as more of the first one. The same goes for `a++` and for an arrow function;
- a call, member, index or `!` after a `new` without arguments, as in `new f<T>!(x)`, and every `new new`;
- a call inside `typeof` in a type, other than `import(...)`;
- an operand after `>` that starts with `as`, `satisfies`, `in` or `instanceof` as a name, or with a `[` on the next line;
- a line break in a comment between a value and the `!` after it;
- a call for which the extractor and Spec find a different start of the callee.

**An operator before a non-null `!` isn't part of the callee.** The grammar reads `a && b!.c()` as `(a && b)!.c()`, but `.b`, `[0]`, `!`, `(...)` and `new`
bind tighter than every operator. So the callee is `b!.c`, and in `new Date > a!.b(x)` there are two calls, of `Date` and of `a!.b`. This goes for
functions, initial values of variables, class fields and decorators.

**Calls that still have no edge.** A `pass` doesn't cover them. An omitted edge is not a present edge with a missing token, and it doesn't
make scan coverage partial. **One other call with an edge is enough for a `pass`**: in C++ `ok(1); X x(1);`, a rule that forbids `X`
passes, although its constructor runs. With no edge at all the rule is `unknown`. File extraction coverage doesn't establish call-form
completeness either. Found by sampling treesitter-chunker 11.0.2, so the list may be incomplete:

- any language: a function passed as a value (`map(f)`) and called elsewhere;
- Python, JavaScript and TypeScript: the second call of a decorator with parentheses. `@f()` runs `f`, and then what `f` returns. Only the call of
  `f` has an edge, also in `@(lambda: g)()`, which runs `g`;
- JavaScript and TypeScript: `import()` and a `<Comp/>` element;
- Rust: in the arguments of a macro, a call of what `.await` or a block `{...}` gives, as in `f().await(x)`;
- Rust: a call in a `macro_rules!` definition or in the arguments of an attribute, `#[a(f(1))]`, and one that a macro puts in when it is expanded;
- C and C++: a variable with constructor arguments, `X x(1)` or `X x{1}`, and what stands in `__attribute__((...))`;
- every language: the calls above that Spec adds, in a file that isn't read in full. Coverage is partial there, so a clean rule is
  `unknown` anyway.

**Calls outside every part belong to the file.** In the eight languages whose calls are read, a file with code has a boundary of its own: kind `module`, name
`<module>`, id `<path>::<module>#module`, without a parent and without a `line_span`. It owns a call only if no other part does, such as a statement at module level or, in Python, the value of a
module-level variable. It is no part's parent, so matching a component to it covers these calls only. The rest of the file is then undescribed code beside the match, which
gives `unknown` if it breaks the rule (sec 4.1). To cover the whole file, list its parts as `member_boundary_ids`, with the `<module>`.
A scaffolded component lists the `<module>` of each file in its directory, so a rule on it covers them. It is matched to one only if the directory has no other part, because a directory
isn't one of its files. `module` maps to `component`, so a repository that has only scripts is graded like any other.

**Membership is by SEMANTIC PATH, not boundary_id (the occurrence-split guard).** tsc emits the SAME source
symbol at one `semantic_path` as **multiple occurrence nodes** (e.g. a declaration + an overload), each with a
distinct `@<content-hash>` `boundary_id`. The correspondence map (sec 2) matches the desired node to **one**
occurrence, but the call edges may fire from a **sibling** occurrence at the same path (the implementation that
carries the body). Scoping the domain by `boundary_id` alone would silently DROP that sibling's edges. In the treesitter-chunker
3.x graphbase captures where this guard was introduced, that sibling was exactly
`bundle/canonicalize.ts::canonicalize` (the determinism-critical function the prohibition is about): its matched
occurrence carried no call edges while its sibling occurrence emitted all four
(`Object.keys`/`Array.isArray`/`sort`/`value.map`), so a boundary_id-scoped scan would have reported `pass`
**without ever scanning canonicalize** — a silent green over an unobserved-but-governed slot. The 4.0.0 through
5.3.0 captures attributed all four calls to the matched occurrence. In the recorded 6.0.0 capture the matched
occurrence carries five call edges and its sibling carries one (`canonicalize`), which a boundary_id-scoped scan
would omit. So `D` membership is by the GOVERNED boundaries' **semantic_paths**: an edge whose `from` boundary shares
a semantic_path with any governed boundary (or its descendant body) is in the domain (a node lacking a
semantic_path falls back to its boundary_id, so it is never excluded). This reconciles the occurrence split so
every edge of a governed symbol is scanned.

**Descendants are walked by semantic path too (projection v6).** An extractor parents a nested body to one
occurrence of an overloaded symbol, and that can be a different occurrence from the matched one. So a child of any
occurrence at an in-domain path is in the domain, at every depth. Paths are file-qualified, so a same-named symbol
in another file isn't pulled in. The `node_kind_set` scan (sec 4.1) reaches nested nodes the same way: a child of
any occurrence of an in-scope symbol is in its domain.

The walk follows the parents that the E(C) records. A parent id that names no E(C) node links nothing. The
extractor's adapter finds a parent by the part's qualified name. When the name gives none (a computed or quoted name
with a dot, a function nested in an anonymous one, a Kotlin member), the parent is the innermost function, method,
class or similar part in the file whose bytes contain it and whose path differs. An E(C) extracted before this rule
lacks those parents, so a `pass` over it doesn't cover that code.

**What a clean result doesn't cover.** A `pass` says that the covered code (sec 4.1) is clean. It doesn't say that the
package or directory is. These limits stay:

- **Files the Spec never mentions.** A component whose entry is `manual` has no recorded directory. If the forbidden call is in a
  file that no covered part is matched to, the rule can `pass`. A scaffolded component stands for its directory: code there
  that its list doesn't have, because it is newer, gives `unknown` if it breaks the rule.
- **Subdirectories.** The scaffold makes one component per directory. A rule on `p` doesn't cover `p/sub`: attach it to
  each component.
- **Module-level calls.** They belong to the `<module>` of the file (above). A rule on an operation, or on a component matched to a `class` with all its parts
  inside, doesn't look at them. The initial value of a variable that is a
  part belongs to the variable, so a rule on a function doesn't cover it. In the same way, the call in
  `@bad() export class C {}` belongs to the export statement around the class, so a rule on `C` doesn't cover it. In
  `export @bad() class C {}` it belongs to the class.
- **Members that share a path can't be told apart.** A static and an instance method `run` of one class have the
  same semantic path, and so do a getter and its setter. A prohibition on one also covers the other. All anonymous
  functions at module level in one file share one path too (`<anonymous>`), and so do all Kotlin classes in one file
  (the file's own path). A prohibition on one covers the others and what is nested in them, which can be a wrong
  `fail`.
- **Byte-identical parts with one path are one E(C) node, with one parent.** If they sit in different containers, a
  prohibition on a container that isn't the recorded one doesn't reach them.

**Non-vacuity guard.** A `pass` over an EMPTY scanned set would be a vacuous (false) green. The scanner
therefore asserts the scanned domain is **non-empty** (at least one in-domain edge of a declared `edge_type`);
if the domain descriptor names `edge_types` that match no in-scope edge at all, the domain is not actually
observed and the prohibition is `unknown` (`prohibition_unobservable`), not a silent `pass`.

**A language whose calls are never read (projection v6).** treesitter-chunker extracts parts from many languages but
reads calls, imports and dependencies in eight only: `c`, `cpp`, `go`, `javascript`, `python`, `rust`, `tsx` and
`typescript`. A governed Ruby, Java or BAML function that makes the forbidden call has no edge to show it. So when a scan
finds no violation, and `edge_types` is empty or names `calls`, `dependencies` or `imports`, each part in `D`'s
governed subgraph (the same walk by semantic path) is checked against that list:

- `provenance.language` outside the list makes the result `unknown` (`prohibition_unobservable`). The message names
  each language and its number of parts. A language that isn't listed counts as unread, so a new one is safe.
- A `provenance.language` that isn't a string counts as unread too.
- `xml` and `yaml` are exempt: they yield parts, but nothing in them can call.
- A part with no `provenance.language` (a hand-written E(C)) is not affected.

An observed violation is still `fail`. One unread part among many makes that prohibition `unknown`; an author can
govern the readable parts with a separate prohibition. File coverage stays `full`, because it says the declarations
were read, not the calls.

**PostgreSQL parts (projection v7).** Only a scan that asked for it reads `.sql` files as PostgreSQL, and only their parts have `sql` and
the edge types `reads`, `writes`, `names` and `executes`. All their edges are `unresolved`, so the raw text decides.

- **Names are compared as PostgreSQL does**, not as text: unquoted letters are folded and quotes are removed, so `APP."users"` is
  `app.users`. Write a forbidden name as SQL does, with quotes if it needs them. `users` against `app.users` depends on
  `search_path`, so it is `unknown`. So are two names that are equal only if the server folds more than ASCII letters, cuts names at 63
  bytes, or keeps two Unicode forms of one name apart, and a name written `U&"..."`. `other.users` is another table.
- **A forbidden boundary id** of a PostgreSQL part is never a `fail`, because no edge resolves to it. An edge that has its name gives `unknown`.
- **`names` is no use.** `COMMENT ON TABLE app.users` or `DROP TABLE app.users` breaks no rule unless `edge_types` lists `names`. The same goes for
  `LOCK TABLE`, `ALTER TABLE`, also one that rewrites every row, and `CREATE INDEX`.
- **A clean scan can `pass` only for `reads` and `writes`.** A PostgreSQL part in the scanned code, or in the undescribed code beside a covered
  component, makes it `unknown` when `edge_types` is empty or lists any other type (some calls are never reported: an operator,
  a cast, `o.f` for `f(o)`), when `sql.references_read` isn't true (a view, table, trigger, `DO` block that couldn't be read or
  top-level statement), or when it has an `executes` edge. The second condition also holds for a `node_kind_set` rule.
- **`reads` and `writes` rules on other code.** No extractor reads what Python or Go does in a database. A clean scan with one of
  these four edge types over a part in another language is `unknown` (not for `xml` and `yaml`).
- **A function that is defined more than once.** Migrations do that, and each definition is a part of its own, also in one file. Spec
  doesn't work out which one the database ends up with. When a covered function or procedure may also be defined by a part that the
  rule doesn't cover, a clean scan is `unknown`. The names are compared as above; a definition with another number of parameters is an
  overload. A violation in an old definition is still `fail`, and its message lists the files with the others.
  A part also counts when its text creates such a routine, as in a `DO` block, a function body or SQL in a string, or gives it the name by
  `ALTER FUNCTION ... RENAME TO` or `SET SCHEMA`: `sql.defines` lists these names, and they count for any number of parameters. The text is
  searched, not parsed, so a name in a comment counts too. **A definition isn't found when its name or the statement itself is put together
  at run time**, as in `'CREATE ' || 'FUNCTION app.f() ...'`, nor is `ALTER SCHEMA ... RENAME TO`.
  E(C) holds text in Unicode NFC. When NFC changes a name, the server may read it otherwise, so the name isn't known: `sql.name` or
  `sql.schema` is null, or `sql.defines` has a null. A name that isn't known may be any, and one in `sql.defines` for any number of parameters.

A `pass` says that this code doesn't read or write the table by name. It doesn't follow views, triggers, foreign keys, partitions or the
functions that are called. A statement that changes a table gives only a `writes` edge to it, even if it also reads its rows (`UPDATE ... WHERE`,
`DELETE ... RETURNING`), so a rule that lists only `reads` can `pass` over it. A table name is compared in its NFC form with no mark that NFC
changed it, so a rule can wrongly `pass` when NFC replaces a character in the name (U+212A) or shortens a name of more than 63 bytes.

**Extraction coverage caps the scan.** Token observability is necessary, not sufficient: over a
measured-partial or unmeasured extraction (sec 4.2) an unextracted file may hold a governed body or a violating
call, so the scan's coverage is capped at `partial` and a clean scan is `unknown`. An observed forbidden token
is still `fail`.

---

## 5. Kind-alignment matrix

The mapping from realized kinds (Interface Boundary IR kinds, source `greenfield`, + treesitter-chunker boundary/chunk
kinds) to spec desired kinds is the **data file `spec-parity/kind-alignment.json`** (schema:
`schemas/kind-alignment.schema.json`). That file is the single source of truth; this section narrates it and
pins the handling rules.

- **Exact / approximate / edge_evidence** alignments are defined in the matrix. Edges (`imports|calls|
  dependencies`) are `edge_evidence` — consumed as evidence for interface/operation/component checks, never as
  desired nodes. An edge with `resolution = unresolved|ambiguous` degrades the dependent check to `unknown`
  (the fact is not fully observable).
- **Unmapped realized kind** (expected often — chunker kinds are per-grammar/open-set across 47 languages): it
  bears completeness against no desired kind; kind-dependent soundness checks return `unsupported` (the checker
  has no aligned desired kind), never `pass`/`fail`; it is recorded as `unmapped_realized_kind`; it remains
  eligible for closure classification (sec 3).
- **Wrapper kind** (`alignment: "wrapper"` in the matrix — e.g. treesitter-chunker `decorated_definition`
  (python) and `export_statement` (js)): a *syntactic* wrapper the extractor emits ALONGSIDE the wrapped inner
  node (the real def/class/function), confirmed empirically against tsc 3.0.0 — a `decorated_definition` is
  emitted at the SAME `semantic path` as its wrapped `method`/`class`. The wrapper carries no identity of its
  own; the inner node already bears identity + kind + signature. A wrapper is therefore **coalesced to its
  inner node** (`coalesce: inner_by_semantic_path`): when an in-scope realized node shares the wrapper's
  `provenance.semantic_path` and has a *mapped non-wrapper* kind, the wrapper is **NOT counted as an
  `unmapped_realized_kind` and produces NO soundness `unsupported`** — the wrapped node carries the
  soundness/identity. Projection records the `(wrapper, inner)` pair in `coalesced_wrapper_kinds` so the
  coalescing is visible, never silent. **Fallback (the safety guard):** a wrapper kind with NO coincident
  mapped inner is NOT coalesced — it falls through to the unmapped-realized-kind rule above (→ `unsupported`),
  so a lone wrapper never silently vanishes and never silently passes. (`export_statement` in tsc 3.0.0 sits at
  the file-level `semantic path` with no own symbol, so it does not coincide with its exported function and
  takes this fallback — the safe direction; in the realized sample it is out-of-frontier regardless.) A
  coalesced wrapper remains eligible for closure classification (sec 3).
- **Unmapped desired kind** (a future metamodel kind): never silently dropped; its checks return `unsupported`,
  recorded `unmapped_desired_kind`.
- **PostgreSQL kinds** start with `postgres_`, except `function`, so that no row of another language applies to them. `postgres_procedure`, `postgres_table`,
  `postgres_view` and `postgres_type` have rows. The others (triggers, indexes, policies, statements) are unmapped.
- **Ambiguous mapping** (e.g. `greenfield`-source `property` → `type` or `operation`): the desired graph's own declared
  kind, resolved via correspondence, wins; if undecidable → `unknown` + `ambiguous_kind_alignment`.
- **BAML types** (decision D3, no matrix change). BAML has no realized source of its own. treesitter-chunker reads
  `.baml` files directly, and the BAML adapter extracts the *generated* Python SDK with it, so either way a BAML
  `class` reaches the engine through the generic `treesitter-chunker` `class` → `component` row. A desired BAML data type is authored as a
  desired `type`, and a desired `type` is graded by the **declared-kind member-set comparator** (sec 7.2:
  the ambiguous-mapping rule above, where the declared kind wins), not by the row's `component`. So the
  row does not mis-grade BAML types. Changing the generic row would regrade every class in every language;
  a BAML-specific row would need a `baml` realized source (and a kind-alignment version bump).

### 5.1 Interface Boundary IR realized kinds (source `greenfield`) — `OPEN-1` RESOLVED

The Interface Boundary IR producer's node-`kind` values are now reconciled against the **published closed set** in
that producer's `SYMBOL_NODE_KINDS = frozenset({module, class, interface, struct,
trait, function, method})`, as confirmed against that producer's published set. The `greenfield` rows in `kind-alignment.json` are
flagged `CONFIRMED` and cover **exactly** that set. Versus the prior NodeKind proxy this **added
`struct`** (the producer emits it for Go/Rust record types — `struct → type`, mirroring the tsc-source `struct →
type` and protobuf `message → type` rows) and **dropped the dead `field`/`property` rows** (the producer never
emits them; the `field_declaration`/`property_declaration` tsc-source and protobuf `field` spellings remain
under their own `realized_source` keys). A `greenfield`-source kind outside this closed set still uses the unmapped-kind
fallback. `OPEN-1` is **resolved**.

---

## 6. Result states

The verbatim v1 contract enum (`schemas/result-state.schema.json#/$defs/result_state`):

```
pass | fail | unknown | unsupported | not_applicable
```

### 6.1 Per-check definitions (precise)

| state | when it applies |
|---|---|
| **pass** | The check is **in-scope and applicable**, the required fact was **observed**, and there is **no violation**. (For prohibitions: no violation AND full closed-world coverage, sec 4.2.) |
| **fail** | An in-scope violation was **observed**: a structural mismatch against an in-scope desired element; a prohibition violated; a missing capability/required element. |
| **unknown** | The check is **in-scope and applicable**, but the required fact was **NOT OBSERVABLE** in this `E(C)` (data absent). This is the anti-silent-pass guard: partial closed-world coverage (sec 4.2), a measured-partial or unmeasured extraction under an absence-based check (sec 4.2), an `unresolved`/`ambiguous` edge a check depends on, or a correspondence the map cannot resolve. *Distinct from `unsupported`: the question is askable, the answer is just not in evidence.* |
| **unsupported** | The **checker** cannot ask the question — a capability gap in `P`/`N`: an unmapped desired kind, an unmapped realized kind on a kind-dependent check, a dimension not implemented for this entity class, a prohibition with no declared domain. *Distinct from `unknown`: the data might exist, but the checker has no way to evaluate it.* |
| **not_applicable** | No subject exists, so the check is vacuous. E.g. the `prohibition` dimension on an entity that declares no prohibition; `revision_alignment` on a first revision (no prior to align to). Labeled explicitly so it is **not** miscounted as an evaluated `pass`. |

**The `unknown` vs `unsupported` line (the discriminator a reviewer most needs):** *data absent in this E(C)*
→ `unknown`; *checker cannot ask the question at all* → `unsupported`. "We don't know yet" vs "we can't ask."

### 6.2 Each check produces exactly one state

A "check" is one (dimension, subject) pair. `N` evaluates every in-scope check and emits one `result_state`
per check as a `finding` (when not `pass`) and rolls them up per dimension (sec 6.3) and overall (sec 6.4).

### 6.3 Per-dimension rollup

Each dimension reports one `result_state` = the rollup of its checks, using the **same severity
order** as sec 6.4: `fail` if any check fails; else `unknown` if any unknown; else `unsupported` if any
unsupported; else `pass`; `not_applicable` only if the dimension had **no subject at all**.

### 6.4 Overall aggregation rule (pinned — a reviewer would otherwise invent it)

```
overall_result_state =
  not_applicable  if the frontier (sec 1) selected NO in-scope subject at all
                  (every dimension is not_applicable)   # degenerate / empty-frontier guard
  else fail       if any dimension == fail
  else unknown    if any dimension == unknown
  else unsupported if any dimension == unsupported
  else pass
  # not_applicable on an INDIVIDUAL dimension (when other dimensions did have subjects)
  # is NEUTRAL: it never raises or lowers the overall state.
```

**Empty-frontier guard (load-bearing):** a run whose frontier selects nothing — `S` has no capabilities, no
`frontier:true` node, no run selector, so even the sec-1.2(3) default closure is empty — has **zero in-scope
checks**. Aggregating zero checks must NOT fall through to `pass`: a green certificate over no checks is
exactly the silent-green this contract forbids. Such a run returns `overall_result_state = not_applicable`
(the certificate is explicitly "nothing was in scope"), never `pass`. `pass` is reserved for a run where at
least one dimension had a real subject and every in-scope check was clean.

Net effect: **any of `fail` / `unknown` / `unsupported` makes the certificate non-green**, and an empty run is
`not_applicable` (also non-green) — consistent with "never silently green." A green (`pass`) certificate means:
at least one check was in scope, and every in-scope check was askable, observable, and clean. The certificate
carries BOTH the `overall_result_state` and the per-dimension `dimension_results` (sec 9).

> `OPEN-4`: severity ordering of `unsupported`. v1 makes `unsupported` non-green (below `unknown` in
> severity). Rationale: a checker gap on an in-scope check is a real "we didn't verify this" and should not
> read as green. If consumers prefer `unsupported` to be neutral (green-eligible) for genuinely
> out-of-checker-scope kinds, that is a gating-policy decision for a later version. Marked `OPEN-4`.

### 6.5 The vacuity tripwire (no real code to certify)

When `E(C)` has **no kind-aligned realized boundary** (every boundary's realized kind is unmapped — e.g. only
YAML/TOML `block_mapping` noise because the repo's real language was not extracted), every desired element is
trivially "missing" and every prohibition scans an empty set, so a pass/fail certificate would be
vacuous-by-construction. `N` short-circuits: every dimension is `not_applicable`, no findings, overall
`not_applicable`, and a `vacuity` record (`is_vacuous`, `reason: no_kind_aligned_realized_boundary`,
`realized_boundary_count`, `kind_aligned_realized_count: 0`) is pinned in the finding_set and the certificate.

**Partial coverage and the tripwire (v2).** A partial extraction that still yields real code is **not**
vacuous — there is code, and observed violations in it are real — so the tripwire does not fire on partial
coverage alone; instead sec 4.2 degrades every absence-based claim to `unknown` and pins the coverage summary
on the certificate, so no partial run can certify `pass` on a universal claim. When the tripwire *does* fire
over a partial/unmeasured extraction (the motivating case: a JS-only repository of 759 `.mjs` files tsc never listed, 0 code),
the `vacuity` record additionally carries `extraction_coverage` (the summary), so the refusal says why.

---

## 7. The six parity dimensions

Each dimension below has (a) a one-sentence operational definition, (b) what it checks, and (c) its allowed
result-state range. All six ALWAYS appear in `dimension_results` from projection v5 on (a dimension with no subject reports
`not_applicable`).

| dimension | operational definition | allowed states |
|---|---|---|
| **completeness** | Every in-scope desired element has a corresponding realized fact. | pass · fail · unknown · unsupported · not_applicable |
| **soundness** | Every realized fact at/above the frontier that contradicts an in-scope desired element is flagged; allowed-freedom (sec 3) is excused. | pass · fail · unknown · unsupported · not_applicable |
| **closure** | Every in-scope realized fact at/above the frontier is classified — matched, refinement_below_frontier, or permitted_freedom; nothing in-scope is left unclassified. | pass · fail · unknown · unsupported · not_applicable |
| **prohibition** | Every in-scope `prohibition` is decided over its closed-world domain (sec 4). | pass · fail · unknown · unsupported · not_applicable |
| **revision_alignment** | `E(C)`'s revision and `S`'s pinned revision resolve through the idmodel correspondence map; lifecycle is consistent. | pass · fail · unknown · unsupported · not_applicable |
| **acceptance** | Each in-scope criterion reports a command result together with its run authority and verdict role. | pass · fail · unknown · not_applicable |

### 7.1 completeness
For each in-scope desired node `d`, if `P` found at least one parity-bearing realized correspondence → the
element is present. **fail** if a required `d` has no correspondence (`missing_desired_element`; for a
`capability` with no realized decomposition, `capability_missing`), or the map marks its realized entity
`deleted` (`correspondence_deleted`). (`superseded` is present since v2 — its signature change is
soundness's, sec 2.) **unknown** if correspondence is unresolvable (map says `ambiguous`, the map has
duplicate entries for `d`, the entry dangles outside `E(C)`, or the only candidate is via an `unresolved`
edge) — see the sec 2 table — or if `d` has no correspondence but the extraction is measured-partial or
unmeasured (`desired_element_unobservable`, sec 4.2: absence is not evidence over unextracted source). **unsupported** if `d`
is an unmapped/no-realized-path kind (sec 5 / `kind-alignment.json` `no_realized_mapping`). **not_applicable**
if the frontier selected no completeness-bearing nodes. `acceptance_criterion` is never a direct
completeness subject: its observation path is acceptance (sec 7.6).

### 7.2 soundness
For each realized fact at/above the frontier corresponding to a `d`, compare structure (kind alignment,
normalized signature per idmodel sec 4, declared constraints). **fail** on `structural_mismatch`,
`kind_mismatch` or a violated in-scope constraint. Allowed-freedom (sec 3) is **excused** (never a soundness
fail). **unknown** if the comparison depends on a fact not observed (e.g. signature normalization needs a type
the extractor left null where the spec is typed). **unsupported** for unmapped realized kinds on a
kind-dependent comparison. A `superseded` correspondence (idmodel's signature-only change) is compared here
like any present one, so the changed signature is reported as `structural_mismatch` until `S` carries it
(sec 2).

Each matched pair is ONE soundness check, decided by the first rule that applies:

1. **`type`** — the member-set comparison (sec 3 `order_insensitive_members`): `d` declares no `members` →
   **pass** (nothing to compare); the realized fact carries none → **unknown** `member_set_unobservable`;
   different membership, or different order without the token → **fail** `structural_mismatch`. It is
   kind-agnostic: a desired `type` corresponded to a record-shaped class/interface/struct is the sec 5
   ambiguous mapping, where the declared kind wins.
2. **Kind alignment** (every other desired kind) — the realized kind aligns (sec 5) to a desired kind other
   than `d`'s → **fail** `kind_mismatch` (e.g. a desired `component` corresponded to a realized `function`,
   which aligns to `operation`). No signature comparison is made across kinds. An *unmapped* realized kind is
   not a mismatch; it is `unmapped_realized_kind` (**unsupported**, sec 5) and the comparison continues.
3. **Signature** — `d` declares no signature → **pass**: `S` places no signature constraint, so there is
   nothing to compare. This covers the non-operation kinds only: an `operation` always has the field
   `signature`, because `S` is validated with the full spec-graph rule set before grading (sec 0), and an
   `operation` without it is refused as an input error. (Projection v3 graded such an operation, admitted
   by the old engine-entry subset, as **unknown** `signature_undeclared`; projection v4 retires that
   rule, and the code is never emitted.) The "no declared signature → pass" rule also holds when the
   realized signature is **unparseable** (the adapter's give-up marker): the P1 decision that a desired
   node declaring no signature places no signature constraint (D2) supersedes the earlier round-5
   signature-parser ruling that an unparseable realized signature fails against every contract,
   including a desired node with no signature. A *declared* signature is still never a pass against an
   unparseable realized one (**fail** `structural_mismatch`).
   An `operation` with `signature: null` says that its signature isn't known → **unknown** `signature_unobservable`, whatever the
   realized fact carries, also under `open_interface` (projection v7). Never **pass** and never **fail**. A scaffold writes it when `E(C)` has no signature.
   Somebody can also write it by hand, and a **fail** can become **unknown** that way. A gate that must not accept this treats `unknown` as not passed.
   `d` declares one and the realized fact carries none → **unknown** `signature_unobservable`. Otherwise the normalized signatures are compared: equal → **pass**; a
   trailing extension under `open_interface` → **pass** (`permitted_freedom` finding); anything else →
   **fail** `structural_mismatch`.

   **How two types compare (projection v7).** The first level that applies decides, and the worst type decides the signature:
   1. **Equal → pass.** Outside of text with a quote or backtick, white space counts only between two words, and in TypeScript a `|` before the first member
      of a union doesn't count. A type with a quote or backtick must be the same text.
   2. **They differ only in formatting or punctuation → unknown** `signature_unobservable`: white space in or around a literal, a comment in a type without a quote or backtick (Rust's `&'a` has one), a last `,` or `;` before
      a closing bracket, or `,` for `;`. This can be the same type (`{a: A;}`) or another one (`(T,)` and `(T)` in Rust). Write the type as the code has it.
   3. **Anything else → fail.** `int[,]` and `int[]` are different.

   A **return type cut inside a bracket** (`dict[`), as Spec recorded it before v7 if it went over several lines, is **unknown** `signature_unobservable`
   if its tokens begin the other one, and **fail** if not. A type counts as cut if any bracket stays open, and a last `,` in it (`dict[str,`) says that the item before it is whole. If the realized signature is otherwise equal
   and has a type with both a literal and a line break in it, the result is **unknown** too: the break may be in the literal, and `S` keeps only a space for it. Under `open_interface`, parameters that `S` doesn't declare aren't compared.

   If `S` declares no parameters and no return type and the realized signature has any, the **fail** says how to repair `S`: older versions of Spec wrote such an empty signature when they couldn't read the real one.
   Nothing in `S` tells it from an empty signature that is true.

### 7.3 closure
Audits sec 3 over the **matched subtree**: every matched realized fact and every realized descendant of one
(its realized children, transitively, and those of any other occurrence at its semantic path) is in exactly one class — matched, refinement_below_frontier,
permitted_freedom, or the subject of a clean finding (violation_subject). One check per such fact. `P`
classifies every descendant (refinement_below_frontier by default, sec 3), so within this scope the partition
is total by construction and an observed fact never fails closure. **unknown** — one extra check,
`closure_extraction_partial` — if the extraction is measured-partial or unmeasured (sec 4.2: facts in
unextracted source were never classified). **pass** otherwise. **not_applicable** if nothing was matched.

**Scope (what closure does NOT audit).** Realized facts outside every matched subtree — top-level code no
in-scope desired node corresponds to, or a sibling of a matched fact under an unmatched parent — are not
closure subjects. Closure answers "is everything under what the spec claims accounted for", not "is all code
specified". Unspecified code is caught, when it matters, by **completeness** (a desired element with no
realized correspondent) and by **prohibition** (its closed-world domain scan, sec 4, ranges over the realized
facts under the nodes it covers, whether or not the spec names them). Bringing unmatched facts into scope would
need a `permitted_freedom`-style declaration of what unspecified code is allowed; v1 does not have one.

### 7.4 prohibition
Runs sec 4.2 per in-scope `prohibition`. **fail** on observed violation; **pass** on no-violation-under-full-
coverage (declared AND measured, sec 4.2); **unknown** (`prohibition_unobservable`) on no-violation-under-partial-coverage
(including a measured-partial or unmeasured extraction); **unsupported** if a
prohibition declares no domain; **not_applicable** if no in-scope prohibition exists.

### 7.5 revision_alignment
Resolves `E(C)`'s revision and `S`'s pinned revision through the correspondence map. **pass** if continuity
resolves with a consistent lifecycle. **fail** if the map asserts an incompatible lifecycle (e.g. the desired
element is `deleted` in the spec revision but realized as present, or vice-versa with a `superseded` conflict).
**unknown** if the relevant correspondence lifecycle is **`ambiguous`** (idmodel sec 6) — ambiguity is exactly
"we cannot tell," → `unknown`, never `pass`. **not_applicable** on a first revision (no prior to align to).
**unsupported** if no correspondence map is supplied for the run.

---

### 7.6 acceptance

An `acceptance_criterion` is in scope when it is selected by the frontier, or is the target of
`verified_by` from an in-scope spec node. `verified_by` remains a spec-node-to-spec-node edge;
it never points to a test result. Default closure still filters to capability/component/interface/
operation, but their `verified_by` targets are acceptance subjects, just as `governed_by` targets
are prohibition subjects. An unlinked, unselected criterion is out of scope, not an evaluated pass.

E(C) may carry `acceptance_evidence`, an array with at most one record per criterion. Each record has
exactly these seven fields, plus an optional eighth, `authority_id`:

```json
{
  "criterion_logical_id": "<64 lowercase hex engine join id>",
  "argv": ["python", "-m", "pytest", "tests/test_invoke.py"],
  "exit_code": 0,
  "log_sha256": "<64 lowercase hex SHA-256 of command log bytes>",
  "pipeline_mode": "standalone",
  "pipeline_engaged": false,
  "authority": "producer",
  "authority_id": "example-ci"
}
```

`criterion_logical_id` is `projection.desired_logical_id(criterion)` (idmodel's `engine_join_id`),
the same id used in finding subjects and correspondence. It is not the graph's level-bearing node
logical_id. E(C)'s revision and code-head pins identify the run's realized snapshot. The producer
exports one chosen command result per criterion for that snapshot, not a history of retries.
`argv` has a non-empty command; subsequent arguments are strings. Exporters must NFC-normalize
`argv` and redact secrets from it before export: `argv` is in the `ec_digest` preimage, and any
published E(C) exposes it (payloads do not carry it). Exit codes are JSON integers within canon's
bare-integer domain, -(2^53-1) to 2^53-1, including negative signal exits and Windows NTSTATUS exits;
floats, booleans and integers outside that domain are rejected. Log bodies are not embedded.
`pipeline_mode` is `standalone`, `pipeline_optional` or `pipeline_required`; `pipeline_engaged`
records whether an external acceptance pipeline actually engaged on this run. `authority` is a
generic role, never a product name (next table). `authority_id` is an optional producer-declared
name for the concrete owner (for example `example-ci`, or a CI system's or an agent runtime's name).
The WHOLE string must match `[a-z0-9][a-z0-9._/-]{0,127}`, so a trailing newline is refused: the
schemas use the portable `^...$` pattern plus a sibling `"not": {"pattern": "\\n"}` guard, because
Python's `re` also lets `$` match before a final newline (a validator that ignores `not` therefore
admits `"<id>\n"`). spec never interprets `authority_id`: it only copies it
into the result and binds it through `record_digest`. The stdlib `validate_ec` is at least as strict
as the schema on record shape and authority consistency, and the engine fails closed; engine entry
also rejects duplicate criterion records and ids that do not name an `acceptance_criterion` in S,
even if that evidence would be out of scope. Invalid evidence refuses grading, never yields `unknown`.

For each in-scope criterion, exit 0 gives **pass** (`acceptance_command_pass`), any non-zero exit
gives **fail** (`acceptance_command_fail`), and no record gives **unknown** (`acceptance_unobserved`).
One exception (owner decision S2): a `pipeline_required` record with `pipeline_engaged: false` gives
**unknown** (`acceptance_pipeline_unengaged`) whatever its exit code. The required pipeline never
engaged, so it never ruled, and the run must not show a green acceptance pass in its place.
No in-scope criterion gives **not_applicable**. One finding is emitted for every check, including pass,
with an `acceptance_result`. The acceptance dimension's `acceptance_results` copies these records,
sorted by criterion id, into the finding set, certificate and metadata-only payload. Each carries
criterion id, result state, authority, verdict role and, when observed, mode, actual engagement,
`authority_id` (exactly when the record has one) and `record_digest` (canon semantic-content digest
of the exact evidence record, so `authority_id` is bound by it). An unknown result with no record has
null authority and role `unobserved`, with no fabricated producing mode, engagement or
`authority_id`. Such a row copies no record, so only the desired graph can show that its criterion
is not an `acceptance_criterion` of S; a verifier holding S refuses it (the reference verifier's
`acceptance_scope` check). An `acceptance_pipeline_unengaged` result does have a record, so it keeps the
table's authority and role below (`pipeline`, `pipeline_input`) together with
`pipeline_mode: pipeline_required`, `pipeline_engaged: false`, the record's `authority_id` if any and
its `record_digest`; only its state is `unknown`. A `finding_id` covers dimension, state, code and
subject, not authority, command or log, so it stays stable while the evidence changes; finding-id
stability is not evidence stability, and a waiver keyed on it carries across evidence changes.

**Acceptance truth depends on the producing run (owner decision).** `authority` names a role:

- `producer`: the run that executed the command owns its result. Role `run_verdict`, for that run only.
- `pipeline`: an external acceptance authority owns acceptance truth, and this run's result is input
  to it. Role `pipeline_input`.

| Producing mode and actual engagement | Authority | Result's verdict role |
|---|---|---|
| `standalone`, pipeline not engaged | `producer` | `run_verdict`, for its own run only |
| `pipeline_optional`, pipeline not engaged | `producer` | `run_verdict`, for its own run only |
| `pipeline_optional`, pipeline engaged | `pipeline` | `pipeline_input` |
| `pipeline_required`, whether or not engagement succeeded | `pipeline` | `pipeline_input` (state `unknown` when not engaged) |

Standalone with an engaged pipeline is contradictory and is rejected. `pipeline_required` never
falls back to producer ownership, including when engagement fails; its actual engagement is still
recorded. `pipeline_optional` must record actual engagement, not just the declared mode.
For pipeline-owned acceptance, the producer's evidence is an input, **never the pipeline's verdict**:
even a `pass` with authority `pipeline` has role `pipeline_input`. This slice has no channel for
the pipeline's final acceptance verdict. A standalone pass is the producer's run verdict, never
pipeline-certified. Consumers must retain and display the authority and verdict role alongside
acceptance states; neither an acceptance pass nor the overall parity pass asserts pipeline acceptance.
These fields are producer assertions whose consistency the engine checks, not authenticated authority.
Given E(C), the public verifier checks that every row copies the record it names (`record_digest`,
authority, `authority_id`, verdict role, mode, engagement, and its state: unknown for an unengaged
`pipeline_required` record, otherwise pass exactly for exit 0), that a row without a record is
unknown and unobserved, and that the rows are strictly increasing by `criterion_logical_id` (one row
per criterion, in the engine's order); which criteria have rows is scope and needs re-grading, so it
is not re-derived.

**Where the evidence lives (owner decision S5).** Acceptance evidence stays inside E(C). The
consequences, which producers and consumers must plan for:

- Evidence may name only criteria in the S being graded. A record whose id does not name an
  `acceptance_criterion` in S refuses the whole run (above), so a stale or foreign record cannot be
  carried along. Exporters filter evidence to the criteria of the graded S before attaching it.
- Because the evidence is part of E(C), `ec_digest` depends on it. A reproducibility attestation
  (`spec_core.engine.realized.reproducibility`) compares whole-E(C) digests, so a producer that wants
  `ec_reproducible: true` must attach the same evidence records inside the measured build; records
  attached after measurement make the two extractions differ.
- `ingest_from_ec` (the ingest packages' replay entry) refuses an E(C) that carries any evidence
  record: the draft S it scaffolds from code has no acceptance criteria, so every record fails the
  names-a-criterion rule. An empty `acceptance_evidence` list is accepted. This holds until the
  Slice B exporter defines how evidence is replayed.
- `log_sha256`, `pipeline_engaged` and `authority_id` are producer assertions. The engine checks their
  shape and consistency with the declared mode and authority; it does not see the log bytes, observe
  the pipeline handshake or resolve `authority_id`, and no artifact here carries the log.

The outside-agent schemas' `acceptance_truth_owner` constant is a separate, older intake-surface
token; it applies only to pipeline-mode intake and is not this evidence channel's `authority`.

**Honest limit:** exit 0 shows that a command passed, not that it tests the criterion. The
criterion-to-test link stays a human-made assertion. No live criterion pilot or producer exporter
is claimed by this slice.

**Completeness contradiction resolved:** the kind-alignment prose already described a missing
acceptance observation as `unknown`; that is the intended acceptance behavior (sec 6's data-absence
rule). The previous code's `unsupported` came from routing the criterion through completeness's
no-realized-kind branch, where no evidence observation existed. Criteria now skip completeness and
use this dimension. The kind-matching matrix itself and its version remain unchanged.

## 8. Waiver / suppression lifecycle

Schema: `schemas/waiver.schema.json`. A waiver records **accepted drift** without letting it silently pass.

**Core rule (load-bearing):** a waiver **NEVER flips a finding/dimension to `pass`.** The underlying
`result_state` stays `fail`/`unknown`; the finding is marked `waiver_ref`, and the certificate records it as
**waived**. Suppression changes only how the result is *gated/presented* downstream, never the measured truth.
This mirrors the `unknown` philosophy: never overwrite "we don't know / it failed" with green.

- **Scope** (`waiver.scope`) — at least one selector (`minProperties: 1`: an empty scope would match every
  finding); matches a finding iff **every** present selector matches. Every selector the schema allows is
  evaluated: `dimension`, `finding_code`, `desired_logical_id`, `realized_kind` (against the finding's
  `subject`), `realized_source` (the finding's `subject.realized_source` when it has one; else, only
  for a finding that names a realized fact (`subject.realized_occurrence_id`), the source of the `E(C)`
  that fact came from. A finding with no realized evidence — e.g. `missing_desired_element`,
  `prohibition_unobservable` — never matches a `realized_source` selector, so a source-only scope can
  never act as the forbidden empty scope), and
  `prohibition_id` — the prohibition's idmodel Tier-1 `logical_id`, matching only
  `prohibition`-dimension findings whose `subject.desired_logical_id` is it.
- **Validation** — waivers are validated against `waiver.schema.json` at every entry point
  (the engine CLI's `--waivers` option, the spec-mcp `parity` tool) and structurally again inside `parity()`; an
  invalid waiver is a configuration error raised **before** any finding is touched, never a silent
  (non-)suppression.
- **suppressed_states** — a subset of `[fail, unknown]` only. A waiver can **never** suppress `unsupported`
  (that is a checker gap, fix the checker — not accepted drift) and never applies to `pass`/`not_applicable`.
- **expiry** — a bounded ISO date (`YYYY-MM-DD`), end-of-day UTC. **No open-ended waivers.** A fixed date is a
  deterministic, hashed semantic field (NOT a wall-clock). After expiry the waiver lifecycle is `expired` and
  it **stops suppressing** — the finding gates again. "After" is decided against the run descriptor's
  deterministic **`as_of`** date (`schemas/run-descriptor.schema.json`, `YYYY-MM-DD`), never the wall clock:
  a waiver with `expiry < as_of` is expired; `expiry == as_of` still suppresses (end-of-day). A run that
  supplies waivers **must** carry `as_of` — the engine refuses to evaluate waivers without it.
- **approver_ref** — a reference to the governance approval (ratification id / consumer governance_event_id),
  not a name/timestamp. Wall-clock of approval is provenance → `locator` (non-hashed, canon sec 10).
- **waiver_id** — canon `semantic-content` digest over the hashed content fields. Identifies the waiver by
  meaning; changing the reason/scope/expiry mints a new waiver (forces a fresh approval trail).
- **lifecycle** — `proposed → active → expired|revoked`. Only `active` (and unexpired) waivers suppress.

A waiver does not change `overall_result_state` computed from raw results; instead the certificate's
`waivers_ref` (canon `semantic-content` digest of `{as_of, waivers}` — the waiver set *and* the date it was
evaluated at) lets a downstream gate decide whether to treat a waived `fail`/`unknown` as blocking. The raw
truth is always preserved in `dimension_results`/`findings`.

---

## 9. Certificate field set

Schema: `schemas/certificate.schema.json`. The certificate is a **digest-bearing record** under the canon
`certificate` profile (`spec-canon:v2:certificate\n`); its top-level `digest` is excluded from its own
preimage (canon sec 8) and **is the certificate's authoritative identity**. There is deliberately **no
separate hashed `certificate_id` field** — a hashed id would sit inside its own preimage and be circular; a
non-hashed `certificate_id` mirror of `digest` may live in `locator` for storage indexing. **Produce once,
store verbatim** (canon sec 9).

A certificate MUST pin (union of the Storage `certificates` record shape and the certificate design's required fields):

- **`schema_version`** — the **certificate schema version** (currently `"2"`, a `const` in
  `certificate.schema.json`; `"2"` since the authority-in-certificate bump, AUTH-1: hashed
  `spec_authority`, optional `authority_ref`, the normalized `desired_graph_digest`, and a required
  `ec_reproducible`. A `"1"` certificate stays a valid v1 record and is never re-hashed as v2). This IS the certificate-contract version: it is a hashed, meaning-bearing
  field inside the certificate's own preimage, so the version travels with — and is byte-pinned by — the
  certificate's `digest`. It is deliberately named `schema_version` (not `certificate_schema_version`):
  renaming it would change every existing certificate's frozen preimage and break produce-once/verbatim
  replay. Bump it only on a breaking change to the certificate field set.
- **`ec_revision_id`** — the realized-side revision this certificate is about (distinct from the spec
  revision, which `spec_revision_digest` pins).
- **`spec_revision_digest`** — pins the exact spec/desired revision: the canon `semantic-content`
  digest of the two-key object `{"spec_revision_id": <S.spec_revision_id, or "" when absent>,
  "desired_graph_digest": <desired_graph_digest>}`. It moves whenever `desired_graph_digest` moves,
  and it is how the graded but unhashed `spec_revision_id` is bound (see the binding procedure below).
- **`desired_graph_digest`** — the **normalized** desired-graph digest `spec_graph.graph_digest(S)`:
  canon `semantic-content` over `S`'s hashed content only (spec-graph SPEC §2; Normalize sorts nodes
  and edges first). Every field `P`/`N` grade on is inside it; the envelope (`rationale`, `notes`,
  `source_position`, `provenance`, `unratified`, `graph_id`, `doc`) and authoring order are not, so a
  prose edit or moving a node to another line of a `.specdsl` file does **not** move the certificate.
  **The engine grades the digest's own preimage.** `P` and `N` never read the raw `S`: they read the
  *graded view*, `spec_graph.hashed_content(S)` (Unicode NFC applied, token sets sorted, `frontier`
  present only as boolean `true`, a normalized `signature` only on `operation`/`interface`, `members`
  only on `type`, edges reduced to kind/source/target/tags) plus `spec_revision_id` (pinned by
  `spec_revision_digest`). So two `S` with the same **pair** (`desired_graph_digest`,
  `spec_revision_digest`) have the same graded view and grade identically (given the same other
  inputs), by construction, and no field outside that pair can be graded. `spec_revision_id` alone
  is outside the graph digest but is graded (sec 7.5 revision alignment), which is why the pair, not
  the graph digest, is the binding. The authority markers are read from the raw `S` and pinned as
  `spec_authority`; `is_authoritative` fails closed on a malformed marker. At entry, `frontier` and
  `unratified` must be booleans, `provenance` an object, token sets (`tags`, `permitted_freedom`,
  domain sets) lists of strings, and node names must match the spec-graph name pattern (ASCII, so NFC
  cannot change them). A draft and its ratified `S` share this digest; `spec_authority` tells them
  apart.
  **Binding procedure for a verifier that holds a candidate `S'`** (the certified-projection gate
  C1/C6 and any downstream verifier): (1) run the engine's entry check on `S'` (the full spec-graph
  rule set since projection v4) and refuse it if malformed; (2) recompute `spec_graph.graph_digest(S')` and require it to equal
  `desired_graph_digest`; (3) recompute `spec_revision_digest` from `S'`'s `spec_revision_id` (`""` when absent) and
  that digest, as defined above, and require equality; (4) require `is_authoritative(S') == (spec_authority == "grounded")`.
  Any one alone is insufficient: the graph digest excludes `spec_revision_id` and the draft markers. (Schema-1 certificates carried the canon digest of the
  **raw** `S`, envelope included.)
- **`spec_authority`** — `grounded` or `draft` (AUTH-1), hashed and always present:
  `grounded` iff the anti-vacuity predicate `is_authoritative(S)` holds (sec 0 / the brownfield
  bootstrap freeze: at least one `contract`/`architecture` node whose effective provenance origin is
  `human_authored` and that is not marked `unratified`), else `draft` (a code-, doc- or LLM-derived,
  never-ratified `S`). It is derived from the provenance envelope that `desired_graph_digest`
  excludes, which is why it is pinned as its own field: ratifying `S` moves the certificate through
  this field even though the graph digest is unchanged. A `draft` certificate is not deliverable by
  default (sec 12.6). It never changes a finding or a `result_state`. "Grounded" here names
  `is_authoritative`; it is not the AUTHCON grounded-correspondence predicate.
- **`authority_ref?`** — optional, hashed: the authority-ledger `entry_digest` (64 lowercase hex) of
  the `ratify` event the producer cites as making `S` authoritative, recorded verbatim when the caller
  supplies it. Supplying one for a `draft` `S`, or a malformed one, refuses the run (an input fault,
  never a verdict). The engine does **not** verify it: a downstream verifier resolves it against the
  ledger (sec 13). It can never be a ratify of *this* certificate, because that event signs this
  certificate's `digest`, which would then contain it; it points at a ratification of `S` (for
  example the ratify of an earlier certificate over the same `S`). A signed ratification record
  minted for `S` itself is a follow-up.
- **`ec_digest`** + **`ec_reproducible`** — the `E(C)` digest and whether it is byte-reproducible
  (both required). A
  certificate over a non-reproducible `E(C)` is **advisory** (`ec_reproducible:false`) and not gating
  (Benchmark C: parity over non-reproducible `E(C)` is meaningless). **Measured or false**: `parity()` takes `ec_reproducible` as an input defaulting to `false`; only a
  producer that actually *measured* it — extracted `E(C)` twice with independent extractor invocations and
  found the canonical bytes identical (the engine's reproducibility measurement, used by the live realized
  drivers) — passes `true`. A PINNED `E(C)` may be `true` only by citing a committed **reproducibility
  attestation** (`schemas/ec-reproducibility-attestation.schema.json`): a recorded two-extraction
  measurement against the real source whose compared digest equals the digest of the exact `E(C)` being
  certified (the graphbase pin: in-anger run, brownfield E2E, the spec-mcp `graphbase` subject). Any other
  run over a frozen / pinned / caller-supplied `E(C)` that it did not re-extract (the fixture engine gate,
  the engine CLI, inline spec-mcp subjects, the spec-nl loop, the pip `evaluate()`) is `false`. The bit never changes a finding or a
  `result_state` (it sits outside the `finding_set_id` preimage); it changes only the certificate digest
  and whether downstream gates may treat the certificate as authoritative.
- **`code_head_sha`** — the code HEAD the extract came from.
- **`canon_version`, `idmodel_version`, `kind_alignment_version`, `projection_algo_version`** — the certificate pins S
  (`desired_graph_digest`, `spec_revision_digest`), E(C) (`ec_digest`), the waiver set and its evaluation
  date when waivers apply (`waivers_ref`), and these version labels. It does **not** pin: the
  correspondence map; the run descriptor's `frontier_selector`; the optional revision continuity map;
  or the contents of the kind-alignment and permitted-freedom files (only their version labels are
  pinned). Each can change the projection and findings. `findings_ref` binds the result, not those inputs. **`canon_version` is `v2` since NFCBOUNDARY** (canon
  relocated Unicode NFC out of the hash to the ingestion boundary; digest prefix `spec-canon:v1:`→
  `spec-canon:v2:`). This is a **certificate-version boundary**: every cert digest changed at v1→v2 by
  construction (the prefix is in the preimage), but **no parity verdict changed** — only the digests and
  `canon_version` moved. `idmodel_version` was unchanged by that move, so a canon-v2 cert is distinguishable
  from a canon-v1 cert by `canon_version` alone. **Historical-cert policy:** a canon-v1 certificate
  stays valid *as a v1 record*; a v1 digest is never compared against a v2 digest; a mixed-`canon_version`
  graph is rejected at the consumer (never silently re-hashed). See `canon/SPEC.md` §9. Downstream
  consumers cut over to v2 wholesale (metadata-only notification; OPEN-5). Separately,
  **`projection_algo_version` is `spec-engine-projection:v7`** since 0.11.0
  (sec 9.2), under the same historical-cert policy.
- **`overall_result_state`** + **`dimension_results`** (all six from v5 on) — per sec 6. **Invariant:** these are
  byte-equal (after canon canonicalization) to the referenced `finding_set`'s `overall_result_state` /
  `dimension_results` — the certificate copies, never recomputes, them. An implementer derives the embedded
  copies from the `finding_set` at `findings_ref`; they must not drift.
- **`permitted_freedom_vocab_version`** — version of `permitted-freedom-vocab.json`; a vocab change can
  excuse (or stop excusing) a below-frontier deviation, so it is pinned alongside the other input versions.
- **`findings_ref`** — digest pointer to the `finding_set` (pointer, not payload; consumer `metadata_only`).
- **`vacuity?`** — the sec 6.5 tripwire record, present only on a vacuous run (hashed).
- **`extraction_coverage?`** — the sec 4.2 coverage summary, present only when the `E(C)` extraction was
  measured-partial or unmeasured (hashed). Its absence means measured-full or a declared (fixture) `E(C)`.
- **`waivers_ref?`** — digest pointer to the waivers in effect (waived findings stay non-pass).
- **`authority_ref?`** — see above (present only when the caller supplied one).
- **`digest`** — the certificate-profile content digest (the certificate's authoritative identity).
- **`locator`** — non-hashed envelope (wall-clock, producer, run_id, optional `certificate_id` mirror).

### 9.1 Digest byte-match domain + gate type — `OPEN-5`
An open consumer-integration question leaves open, for a later phase: (a) the **digest byte-match domain** between `spec`'s
certificate emitter and downstream verifiers, and (b) **`parity-gate` vs `policy-gate`**
checkpoint_type. The certificate schema is built to satisfy either (the `certificate` profile + verbatim
storage make byte-replay possible), but the exact verifier-side comparison domain and the checkpoint label are
co-designed with consumers in a later phase. Marked `OPEN-5`.

### 9.2 `projection_algo_version` history

`projection_algo_version` pins the **grading semantics of `P`/`N`**: two certificates over byte-identical
inputs (same `E(C)`, `S`, correspondence, kind-alignment, vocab, waivers, run) can differ **only** if their
`projection_algo_version` (or another pinned version) differs. A consumer must never compare verdicts across
algo versions as if they were the same function, and must not re-hash or re-grade a stored certificate under
a newer version: a v1 certificate stays a valid **v1** record.

This guarantee starts when a Spec release contains the version. Until then, two development builds of the same version can give another finding-set id and certificate
digest for the same inputs, for example because a message changed.

The known versions are exactly `spec-engine-projection:v1` through `spec-engine-projection:v7`, listed
below. The certificate and portal-payload schemas enumerate them, and the public verifier refuses any
other version by name instead of checking it under another version's dimension rules.

- **`spec-engine-projection:v7`** (0.11.0; certificate `schema_version` stays `"2"`, still six dimensions). The
  forbidden-call-target scan changes (sec 4.4):
  - A clean scan that forbids a boundary id is `unknown` when that part's name is any
    identifier in the raw text of an `unresolved` edge, as in `Extract.call(null, x)`. v6 compared only the last
    identifier there, so it could give `pass`.
  - On PostgreSQL parts, names are compared as PostgreSQL does (`fail`, or `unknown` when it depends on the server).
  - An edge of type `names` counts only for a rule that lists the type.
  - A clean scan over a PostgreSQL part is `unknown` unless it is about `reads` and `writes` and the part lists all of them. A clean
    `node_kind_set` scan needs a part that lists them too.
  - A clean scan of `reads`, `writes`, `names` or `executes` over a part in another language is `unknown`.
  - A clean scan is `unknown` when a covered PostgreSQL function may also be defined outside what the rule covers, also inside a
    `DO` block or another body, or by `ALTER ... RENAME TO` or `SET SCHEMA`.
  - An E(C) is refused when a node has a `sql` that is neither null nor the object that `ec.schema.json` describes.
  - The kind-alignment file has four new rows, for kinds that only PostgreSQL parts have. Its version stays `"1"`.

  All of these but the first change nothing for an E(C) that has no PostgreSQL parts and no `sql` on a node, except that a rule which names one of those four edge
  types can go from `pass` to `unknown`.

  The signature comparison changes too, in every language (sec 7.2). For the same `S` and E(C), a `fail` becomes `pass` only where the types differ in white space or a leading `|`, outside of
  literals: `Map<string,number>` and `Map<string, number>`. Other differences in formatting or punctuation go from `fail` to `unknown`, and so does a return type that was cut inside a bracket
  (two types cut the same way were a `pass` before v7). Extracting the code again can change more results, because types over several lines are whole then.

  An `operation` can have `signature: null`, "not known", and is `unknown` then (sec 7.2). Older engines refuse such an `S` as an input error. An `S` without
  it keeps its digest, ids and results. `spec_graph_version` stays `"1"`: it is hashed, so a new value would move every digest.

  **A prohibition `pass` under v6 or older doesn't rule out such a call.** To rely on that, require v7 and grade the
  E(C) again. Stored v1-v6 certificates keep their bytes and are not graded again.
- **`spec-engine-projection:v6`** (0.10.0; certificate `schema_version` stays `"2"`, still
  six dimensions). Two prohibition scans change, and so does the realized walk (sec 4.1, 4.4):
  - The forbidden-call-target scan also compares the raw call text, `to_token`. A call whose raw text is
    forbidden is `fail`, even when `to` resolved to a boundary (was `pass`). A clean scan over an edge
    that has no `to_token` and doesn't say that it is unresolved is `unknown` (was `pass`).
  - The forbidden-call-target and `node_kind_set` scans walk nested bodies by semantic path. A violation inside
    a function whose recorded parent is another occurrence of an overloaded symbol is `fail` (was `pass`).
  - A clean forbidden-call-target scan is `unknown` (was `pass`) when a governed part is in a language whose calls
    the extractor never reads. This applies only if `edge_types` is empty or names `calls`, `dependencies` or
    `imports`, and not to `xml` and `yaml` parts.
  - A clean forbidden-call-target scan that forbids a boundary id is `unknown` (was `pass`) when another edge has
    that part's name.

  - A prohibition covers every node below the ones it is attached to and all their code, also outside the frontier
    (sec 4.1). A violation there is `fail` (was `pass`). A run that selects only a covered part grades the rule (was
    not graded).
  - A clean scan is `unknown` (was `pass`) when a covered part has no match, when undescribed code beside a covered
    component's contains the forbidden call or kind, when a component's member list is missing or incomplete, or when
    the input is a slice that cuts the rule (`incomplete_prohibitions`).
  - A declared interface allows every occurrence of itself. This can turn a `fail` on a merged interface into a `pass`.
  - Soundness and closure also walk the parts nested in another occurrence of a matched symbol (sec 7.3). A part of an
    unmapped kind there is `unsupported` (was not reported). The verdict no longer depends on which occurrence is
    matched.
  - The projection has `prohibition_scopes`, `declared_interface_boundary_ids` and `incomplete_prohibition_names`, and no
    longer has `prohibition_governed_boundary_ids`.

  **A prohibition `pass` under v5 or older doesn't rule out a forbidden call that resolved to a same-named function, a
  violation nested in an overloaded function, a call in a language whose calls are never read, or a violation in a
  part below the node the rule is attached to.** To rely on that, require v6 and grade the E(C) again. Stored certificates keep their bytes, and any that verified before still do.
- **`spec-engine-projection:v5`** (0.7.0, acceptance evidence; certificate `schema_version` stays
  `"2"`). Six dimensions, with authority-bearing acceptance results (sec 7.6); criteria no longer
  contribute unsupported completeness checks. Every newly produced certificate and finding-set id
  moves because the version and sixth dimension are hashed. E(C) uses the existing canon v2
  semantic-content digest unchanged: adding or changing evidence, including authority or engagement,
  moves `ec_digest`. An E(C) with no evidence and no other edit retains its digest. Re-pin generated
  bundles, public manifest and active goldens in the same batch; stored v1-v4 certificates retain
  their original bytes and five dimensions and remain readable without re-grading.
- **`spec-engine-projection:v4`** (the 0.5.0 engine-contract release; certificate `schema_version` stays
  `"2"`, no certificate field changes). Every certificate digest changes (the version is in the
  preimage). Grading changes:
  - **Full validation at every entry** (sec 0): `S` passes the full spec-graph rule set at
    `run_engine`/`load_inputs`, the MCP tools, the ingest packages and the render producers (the 0.4.0
    engine subset is gone), and `P`/`N` themselves run the full rule set at their shared grading
    boundary, so a driver that builds its inputs directly cannot grade an `S` the entries refuse. An `S`
    that 0.4.0 graded is now refused if it decomposes same-level or upward, or carries an unsigned
    `operation`.
  - **`decomposes_to` is strictly descending** (spec-graph SPEC sec 4): a level may be skipped going
    down (`contract` → `detailed`); same-level and upward stay invalid. This relaxes the old
    adjacent-only authoring rule, so every graph the old subset admitted for its level skips stays
    valid, and verifier step (1) above still accepts the `S` of an already-delivered certificate whose
    `S` skips a level.
  - **`signature_undeclared` is retired** (sec 7.2): an unsigned `operation` never reaches grading.
  - **Default-closure prohibitions** (sec 1.2(3)): under the default closure every prohibition in `S`
    that no in-scope node is `governed_by` (governed nodes filtered by kind, unreachable from a
    capability, or none) is `unknown prohibition_outside_default_closure` (was silently out of scope).
  - Not grading changes, in the same release: the consumer payload carries the certificate's optional
    `extraction_coverage` summary (sec 12.2); `kind-alignment.json` documents how BAML types are graded
    (sec 5, no version bump).
- **`spec-engine-projection:v3`** (the authority-in-certificate release, certificate `schema_version`
  `"2"`). Every certificate digest changes (the version and the new fields are in the preimage); no
  committed `result_state` or finding changed. The first five grading changes below (absent
  signatures, `kind_mismatch`, unknown selectors, entry validation, closure scope) already shipped in code that still stamped `v2`, so certificates graded by
  that code cannot be told apart by version; they are versioned here. The graded view is new in this
  release:
  - **Absent signatures** (sec 7.2): a desired element that declares no signature passes the signature
    comparison, except an `operation` matched to a realized signature, which is `unknown
    signature_undeclared`; a declared signature over a realized fact that carries none is `unknown
    signature_unobservable` (all were `fail structural_mismatch`).
  - **D2 `kind_mismatch`** (sec 7.2): a realized kind that aligns to a different desired kind is `fail
    kind_mismatch`, for every desired kind except `type`. Where the desired side declared no signature but
    the realized side did, this only re-codes a fail (was `fail structural_mismatch`). Where NEITHER side
    carries a signature it turns a former **pass into a fail** — e.g. a `capability` (or any other
    `no_realized_mapping` kind) bound to a signatureless `class`, or a desired `interface` bound to a
    signatureless realized kind that aligns to `component`. No committed run has such a pair, but new
    inputs can. The old sec 2 text graded a non-aligning correspondence `unknown
    ambiguous_kind_alignment`; it is now `fail` unless the realized kind is genuinely ambiguous.
  - **Unknown selectors** (sec 1.2): an unknown `frontier_selector` name refuses the run (was dropped silently); the
    default closure keeps only capability/component/interface/operation nodes.
  - **Entry validation** (sec 0): `S` and `E(C)` are validated at engine entry and an invalid input refuses the run.
  - **Closure scope** (sec 7.3): closure's scope is documented; the unreachable `unclassified_realized_fact` branch is
    removed. No output changes.
  - **The graded view** (sec 9): `P`/`N` grade `spec_graph.hashed_content(S)`, the preimage of
    `desired_graph_digest`, instead of the raw `S`. Consequences: strings are compared after Unicode
    NFC; a desired `signature` is compared only on `operation`/`interface` and `members` only on
    `type` (the kinds whose field the digest hashes; no committed graph carries one elsewhere); and a
    non-boolean `frontier`, `unratified` or a non-object `provenance` refuses the run instead of being
    read by truthiness.
  - Certificate changes in the same release (no grading effect): `spec_authority` (hashed, required) and
    the optional `authority_ref`; `desired_graph_digest` is the normalized `spec_graph.graph_digest(S)`
    (was the raw-`S` canon digest), so `spec_revision_digest` moves with it; `ec_reproducible` is a
    required certificate field. Delivery refuses a `draft` certificate without an explicit opt-in
    (sec 12.6).
- **`spec-engine-projection:v2`** (with measured coverage and REAL-6 protobuf nested/map/oneof). Every certificate digest changes (the version is in the preimage). Grading changes
  relative to the last v1 code:
  - **Correspondence lifecycle** (shipped under v1 and only now versioned): an `ambiguous` entry is completeness `unknown`; `deleted` is `fail correspondence_deleted`
    (even when its boundary is absent); two or more entries for one desired node are `unknown
    correspondence_duplicate` (never last-wins); a dangling entry is `unknown correspondence_unresolved`
    (was `fail missing_desired_element`).
  - **`superseded` is present** (the projection-v2 ruling, sec 2): soundness grades the changed
    signature; completeness no longer fails it (`correspondence_superseded` is retired). Absent boundary →
    `dangling` → `unknown`.
  - **Measured coverage** (sec 4.2): coverage is declared ∧ measured; a measured-partial or unmeasured
    extraction makes prohibition no-violation `unknown`, completeness absence `unknown`
    (`desired_element_unobservable`), adds `closure_extraction_partial` (`unknown`), and pins
    `extraction_coverage` on the finding_set / certificate / vacuity record.
  - Not grading changes, but they move `ec_digest` in the same release: the tsc and protobuf `E(C)` gain
    `extraction_coverage`; the protobuf `E(C)` walks nested messages / enums, lifts map key/value types onto
    the map field and records `oneof` grouping (REAL-6) — node identities of every pre-existing boundary are
    unchanged.
- **`spec-engine-projection:v1`** — the original engine, and every change made to it before v2 without
  a bump. Those changes are documented here retroactively; certificates pinned under v1 cannot be told apart by
  version across them, which is exactly the gap v2 closes (any later grading change MUST bump the version):
  wrapper-kind coalescing; revision_alignment over a continuity map; the permitted_freedom vocabulary as
  the single source of truth; structural below-frontier kind classification and the real `edge_set`
  forbidden-call-target scan; lossless boundary-id collapse and the vacuity tripwire; AUTHCON
  grounded-intent correspondence; measured `ec_reproducible` and waiver expiry/validation
  (certificate/annotation changes, no `result_state` change); the correspondence lifecycle (above, first versioned at v2). The canon v1→v2 move (NFCBOUNDARY) is versioned by `canon_version`,
  not here.

### 9.3 Digest preimage sidecar (opt-in)

A downstream verifier must not reconstruct a producer digest with its own encoder (canon sec 9:
produce once, store verbatim). So the engine can hand back the exact bytes it hashed. With
`parity(..., emit_preimages=True)` (the engine CLI's `--emit-preimages PATH`; the ingest package's
`evaluate(..., config={"emit_preimages": True})`) the result gains a `preimages` sidecar next to the
`finding_set` and `certificate`:

```
{"sidecar_version": "spec-engine-preimages:v1",
 "entries": {"desired_graph":    {profile, canon_version, preimage_b64, digest},
             "finding_set_core": {...},
             "certificate_body": {...}}}
```

- **`desired_graph`**: the canonical bytes of `spec_graph.hashed_content(S)` (the graded view minus
  `spec_revision_id`), profile `semantic-content`; `digest` equals the certificate's
  `desired_graph_digest`.
- **`finding_set_core`**: the canonical bytes of `{dimension_results, findings}`, profile
  `semantic-content`; `digest` equals `finding_set_id` and the certificate's `findings_ref`.
- **`certificate_body`**: the canonical bytes of the certificate without its top-level `digest` (the
  canon sec 8 exclusion), profile `certificate`; `digest` equals the certificate's `digest`.

`preimage_b64` is standard base64 of the canonical UTF-8 bytes. Each entry verifies from its own fields:
`SHA-256("spec-canon:" + canon_version + ":" + profile + "\n" || preimage) == digest`. A verifier can
then decode the preimage as JSON and compare it with the stored object, without re-encoding it. The
producer refuses to emit an entry that does not re-hash this way.

The sidecar is **opt-in and outside every digest**. With the flag off, `parity()` returns exactly
`{finding_set, certificate}` and every byte is unchanged. With it on, `finding_set` and `certificate`
are still byte-identical, and the CLI's stdout does not change (the sidecar goes only to `PATH`).
`emit_preimages` must be a boolean. The sidecar holds `S` content and findings, so it is **not
metadata-only**: never deliver it as, or inside, a consumer payload (sec 12). It is versioned by
`sidecar_version`, not by the certificate `schema_version` or `projection_algo_version`.

---

### 9.4 What a certificate does not pin: per-node states

Per-node `pass` and in-scope `unknown` exist only in the projection, never as certificate fields.
A consumer deriving per-node states uses one of these grades; a grade never exceeds the certificate's
authority, and "certified" is not a per-node grade:

- **`recomputed`** grades a recompute check over a delivered certificate, finding set and per-node map
  when supplied S, E(C), correspondence and run descriptor reproduce all three byte-for-byte, for a
  grounded, non-vacuous certificate with a reproducible E(C). It proves input sufficiency, not the
  historical producer's input identity. A page is never graded `recomputed` because the same process
  produced its map; it carries the grade of its own binding check.
- **`consistency_checked`** means a producer-attested map agrees with an integrity-verified certificate
  and finding set on every certified non-pass state, graph identity and key membership, for a grounded,
  non-vacuous certificate with a reproducible E(C). Out-of-scope or unwitnessed pass stays
  producer-attested.
- **`advisory`** covers anything else. Draft and vacuous results withhold per-node states altogether.

Integrity is not authenticity. Recomputing the certificate digest, `finding_set_id` and result
consistency establishes internal consistency only. Authenticity needs an authority event (§13) or a
trusted digest.

A matched node's per-node `pass` means correspondence matched it and no non-pass finding names it,
within the measured `extraction_coverage`. An in-scope prohibition's `pass` means its scan ran over
E(C) without a non-pass finding; no correspondence is involved. Neither says anything about code
outside E(C), call completeness or extraction completeness. No certificate schema or field changes.

## 10. Worked examples (the implementability test)

Walking two concrete checks end-to-end. If any step needed a judgment not written above, that would be a gap;
both resolve with only the rules in this document.

### 10.1 pmcp "no new gateway tool/handler/store" prohibition → `unknown`

1. **Frontier (sec 1):** the run selects pmcp's gateway `capability`; its decomposition descendants
   (components/operations) are in-scope (sec 1.3). The `prohibition` node "no new gateway tool/handler/store"
   is in-scope (it hangs off the capability).
2. **Closed-world domain (sec 4.1):** the prohibition declares `domain.type = capability_registration` — the
   bounded fact set = realized facts that register a gateway tool/handler/store within the frontier subgraph.
3. **Observability (sec 4.3):** the `E(C)` extractor (Interface Boundary IR, source `greenfield`) surfaces
   boundaries + `imports|calls|dependencies` edges, but **registration facts are not direct Boundary-IR
   facts**. So `coverage(D, E(C)) = partial`.
4. **Decision (sec 4.2):** no violating fact is observed AND coverage is partial → **`unknown`**, finding code
   `prohibition_unobservable`.
5. **Dimension rollup (sec 6.3):** the `prohibition` dimension = `unknown`.
6. **Overall (sec 6.4):** `overall_result_state = unknown` (no fail, at least one unknown) → **non-green**.
7. **Certificate (sec 9):** `overall_result_state: unknown`, `dimension_results[prohibition].result_state:
   unknown`, `findings_ref` → a finding `{dimension: prohibition, result_state: unknown, code:
   prohibition_unobservable, subject.prohibition_id: ...}`. Never a silent pass. (When the extractor later
   surfaces registration facts, the same prohibition resolves `pass`/`fail` with no metamodel change.)

### 10.2 An ordinary completeness check → `pass`

1. **Frontier (sec 1):** a `capability` with a child `operation` `billing.invoice.computeTotal`
   (`frontier:true`), in-scope with its decomposition descendants.
2. **Correspondence (sec 2):** the correspondence map resolves `computeTotal`'s Tier-1 `logical_id` to a
   realized `occurrence_id` for the run's revision (`match_origin: correspondence`).
3. **Kind alignment (sec 5):** desired kind `operation`; realized `greenfield`-source kind `method` → `exact` per
   `kind-alignment.json`. Parity-bearing.
4. **Completeness (sec 7.1):** a parity-bearing correspondence exists → element present → **`pass`** (no
   finding emitted for a pass).
5. **Soundness (sec 7.2):** normalized signature (idmodel sec 4: names dropped, types canonicalized, arity
   preserved) matches the desired signature → `pass`. A param-rename alone would not change the id and would
   not fail (allowed-freedom / idmodel body-only stability).
6. **Closure (sec 7.3):** the operation's private helpers below the frontier are classified
   `refinement_below_frontier` (sec 3) → closure `pass`.
7. **Overall (sec 6.4):** if all six dimensions are `pass`/`not_applicable` → `overall_result_state: pass` →
   **green** certificate.

---

## 11. OPEN decisions (surfaced, not silently resolved)

| id | decision | where it must be resolved |
|---|---|---|
| `OPEN-2` | chunker kinds are per-grammar/open-set; matrix is known-mappings + fallback, not exhaustive. | Inherent; the fallback rule (sec 5) handles it. Extend the matrix as grammars are characterized. |
| `OPEN-3` | "May edges target subgraphs?" — affects whether a frontier endpoint can be a subgraph. v1: nodes only, subgraph endpoints resolve to root node. | Deferred metamodel decision. |
| `OPEN-4` | Severity of `unsupported` in aggregation. v1: non-green (below `unknown`). | Gating-policy co-design with consumers, if they want it neutral. |
| `OPEN-5` | Digest byte-match domain between emitter and downstream verifiers; `parity-gate` vs `policy-gate` checkpoint_type. | Deferred, co-designed with consumers. |

**Resolved decisions:**

- `OPEN-1` (the Interface Boundary IR producer's exact node-`kind` value list) — **RESOLVED**. The producer published its closed kind set
  `frozenset({module, class, interface, struct, trait, function, method})`; the `greenfield` rows in `kind-alignment.json`
  are reconciled to it and flagged `CONFIRMED` (struct added → `type`; dead `field`/`property` rows dropped).
  See sec 5.1.

Everything not listed here is fully pinned by this document + the three schemas + `kind-alignment.json`.

---

## 12. Delivery — the metadata-only delivery payload (`portal-payload`)

> **Status: v0 draft — pending consumer co-design sign-off.** This section and
> `schemas/portal-payload.schema.json` are drafted producer-side and **freeze after Wave-B review**.
> The shape may change once the consumer co-designs it; until then it is a self-consistent, testable
> contract the producer can produce and prove.

A **delivery** is the metadata-only, render-ready **projection of a certificate** that a consumer
renders. It is NOT the certificate, and NOT the finding_set — it is a redacted, content-addressed *summary*.

Schema: `schemas/portal-payload.schema.json`. Producer: the engine's delivery step, `project(certificate,
finding_set) -> payload`, a pure deterministic function, canon-serialized and content-addressed. The public
package carries a reference implementation of the same projection in its certificate verifier
(`consiliency_spec.certificate_verifier`, the `payload_projection` check), so a payload can be recomputed
and compared without the engine.

### 12.1 Why two inputs (certificate AND finding_set)

The certificate carries `dimension_results` (states + `finding_id`s) and `findings_ref` (a pointer) but **no
`findings` array**. The render-ready finding *summaries* (title, location ref, result_state, waiver_ref) live in
the `finding_set` behind `findings_ref`. So the projection takes **both** already-produced artifacts — it
**re-runs nothing** (produce-once, canon §9) — and asserts `certificate.findings_ref ==
finding_set.finding_set_id` so a certificate can never be paired with the wrong finding_set.

### 12.2 What the payload INCLUDES (allowlist)

The payload is built by **allowlist**: only known-safe fields are copied in. Nothing is "copied then scrubbed".

- **`certificate_digest`** — the certificate's authoritative identity (its `digest`). The consumer can replay-
  verify against the stored certificate by this digest (canon §9 verbatim replay; `OPEN-5` byte-match domain).
- **`spec_revision_digest`, `desired_graph_digest`, `ec_digest`, `code_head_sha`, `ec_revision_id`** — the
  provenance pins. All are **digests/ids** — content-addressed, **not fetchable URLs** (SSRF-safe).
- **`overall_result_state`** + **`dimension_results`** (all six from v5 on, state-only) — for the badge and per-dimension
  rendering. Copied verbatim from the certificate (never recomputed).
  Acceptance additionally retains the authority-bearing `acceptance_results` metadata (sec 7.6),
  including evidence digest refs, but never command argv, exit-code payloads or log bodies.
- **`badge`** — a derived render hint, **green IFF `overall_result_state == pass`**. `not_applicable` is
  **neutral/non-green** (sec "never silently green" / line ~298), `fail`→failing, `unknown`/`unsupported`→
  non-green. The badge is a convenience; `overall_result_state` is the load-bearing truth.
- **`spec_authority`** (+ **`authority_ref?`**) — copied from the certificate (sec 9). Only the exact
  certificate value `grounded` delivers as `grounded`; an absent or other value (a schema-1
  certificate) is `draft`. A `draft` payload exists only when the consumer opted in (sec 12.6).
- **`ec_reproducible`** + **`advisory`** — `advisory = not ec_reproducible`. A non-reproducible E(C) makes the
  delivery **advisory** (the consumer must not gate on it). Only an explicit `ec_reproducible: true` on the
  certificate is reproducible; an absent or non-boolean value delivers as `ec_reproducible: false`,
  `advisory: true` (fail-closed).
- **`extraction_coverage?`** — the certificate's coverage summary (sec 4.2 / sec 9), copied verbatim iff
  the certificate carries it, i.e. only when the `E(C)` extraction was measured-partial or unmeasured:
  `status` plus the measured file counts, never a path. Additive and optional (projection v4;
  `payload_schema_version` stays `"0"`). Its absence means measured-full or a declared (fixture)
  `E(C)`; a payload carrying it must not be rendered as full coverage.
- **`finding_summaries`** — one per finding, each carrying ONLY: `dimension`, `result_state`, `code`,
  `title` (**derived from `code`**, a stable machine label — NOT the finding `message`), a **location ref**
  (`subject.desired_logical_id` / `subject.realized_occurrence_id` — idmodel digests, SSRF-safe), the kinds
  (`desired_kind`/`realized_kind`), and `waiver_ref` if the finding is waived.
- **Version pins** (`canon_version`, `idmodel_version`, `kind_alignment_version`,
  `permitted_freedom_vocab_version`, `projection_algo_version`, `schema_version`, `payload_schema_version`) —
  so a rendered delivery is reproducible and two legitimately-different deliveries are tellable apart.
- **`waivers_ref?`** — the digest pointer (pointer, not payload), present iff the certificate carries one.

### 12.3 What the payload EXCLUDES (the metadata-only guarantee)

A delivery carries **NO** of the following, and the projection's allowlist makes this structural, not
best-effort:

- **Raw evidence** — `finding.evidence_refs` and any `evidence`/`evidence_payload` field are dropped. Only
  content-addressed *refs* would ever survive, and even those are not copied into summaries.
- **Source text** — no realized/desired source snippets, bodies, or file contents.
- **Secrets** — any `secret`/`token`/`credential`-shaped field is never in the allowlist.
- **Finding `message`** — explicitly NOT-meaning-bearing (`result-state.schema.json`) and the field most likely
  to carry incident detail in a real finding; the `title` is derived from `code` instead.
- **Fetchable internal URLs** — every ref in the payload is a digest/id, never an `http(s)://internal-host`
  URL. The consumer resolves digests against its own trusted store; it never fetches a URL the payload hands it.

**Proven, not asserted:** the conformance gate injects synthetic `evidence`/`secret` fields into BOTH the
certificate AND a finding (findings are the higher-risk injection point — real evidence lives there) and proves
the resulting payload contains **none** of them and is byte-identical to the un-injected payload. The allowlist
is what makes the guarantee hold; an additional assert-absent recursive scan is kept as defense-in-depth.

### 12.4 Determinism + content-addressing

The payload is canon-serialized and carries a top-level **`digest`** = canon **`semantic-content`** digest of
the payload (no new canon profile is introduced — that would be a canon-contract change). canon's top-level
digest-exclusion (§8) removes `digest` from its own preimage automatically, mirroring the certificate. The
projection is **byte-reproducible**: two runs over the same `(certificate, finding_set)` yield byte-identical
payloads and the identical `digest`. Volatile/provenance data (wall-clock, host) would live in a non-hashed
`locator` envelope (canon §10) if added later; v0 carries none.

### 12.5 OPEN (folds into `OPEN-5`)

The exact byte-match domain the consumer uses to replay-verify `certificate_digest`, and the final payload field
set, are co-designed with the consumer post-Wave-B. `payload_schema_version` starts at `"0"` to signal
the draft status; it bumps to `"1"` on consumer sign-off.

---

### 12.6 Draft certificates are refused unless the consumer opts in (AUTH-1)

A certificate over a `draft` `S` (`spec_authority` other than `grounded`, including a schema-1
certificate that carries no `spec_authority`) certifies parity against an `S` that no human has
asserted. Delivery therefore **refuses** it by default:

- `deliver.deliver(certificate, finding_set, *, allow_draft=False)` raises `DraftCertificateRefused`;
- `deliver_to_phase(..., allow_draft=False)` raises `DeliveryRefused(reason="draft_spec_authority")`
  before writing anything (CLI: `--allow-draft`);
- the engine CLI's `--emit payload` needs `--allow-draft`; the MCP `export`/`explain` tools need
  `allow_draft: true` (else the broker error `draft_spec_authority`). `explain` applies it to a
  supplied payload too: a payload whose `spec_authority` is not exactly `grounded` (a draft, or a
  payload with no field) renders only with the opt-in, and the report labels it `DRAFT`. The MCP
  models take `allow_draft` as a strict boolean (`1`, `"yes"` are rejected, not coerced).

The opt-in is explicit and literal: only `allow_draft=True` (not a truthy value) opts in. Opting in
never upgrades the certificate: the payload carries `spec_authority: "draft"`, the consumer decides
what a draft delivery may do, and the two-file delivery shape is unchanged. A grounded certificate
needs no flag. `payload_schema_version` stays `"0"` (it bumps only on consumer sign-off, sec 12.5); the
payload gains the required `spec_authority` and the optional `authority_ref`.

## 13. Authority event protocol (`authority_event_protocol.v1`)

The parity certificate proves **parity**. It does **not** confer authority for a consumer decision. Authority
is a separate, issuer-signed **authority event** in the `consiliency.authority_event_protocol.v1` shape,
defined by a vendored, digest-pinned copy of the authority contract
(`authority-event-protocol.schema.json`, `authority-key-registry.json` and the reference `authority.py`,
with a provenance record). spec **verifies** these events at ingress (the engine's authority ingress,
also served over HTTP), records them in an append-only ledger, and **delivers** one next to the certificate
it is bound to (the engine's phase-delivery step). The cert and the authority event travel together, but
they answer different questions:

- the cert proves the producer's parity verdict for a specific `cert_digest` and `canon_version`;
- the authority event proves that the authority issuer granted authority for that exact audience and cert.

An event has four parts: the signed `core` (`authority_event_version`, `event_type` ∈
{`ratify`, `revoke`, `supersede`}, `decision_id`, `audience`, `cert_digest`, `approver`, `key_id`,
`validity`, `custody_binding`, `proposal_ref`, `ratify_ref`), its `signature`, the `schema` tag, and the
ledger `chain` that spec appends outside the signature (§13.3).

### 13.1 Audience scoping

Every authority event carries an exact seven-field audience
`{repo, env, lineage, policy_epoch, canon_version, phase, subgraph}` (`ingress.AUDIENCE_FIELDS`) and binds
one certificate through `cert_digest`. The **resolution key** is the exact audience plus `cert_digest`.
Matching is **exact** and fail-closed: there is no prefix, wildcard, or partial match, and a drift in any
field (or a different cert) is a different key. Delivery refuses an event whose `cert_digest` is not the
digest of the certificate being delivered.

### 13.2 Signature, trust root, and separation of powers

The authority issuer (the key holder registered in the vendored `authority_key_registry.v1`)
**mints** authority: it holds the Ed25519 private key and signs the domain-separated preimage
`"spec-canon:v2:authority\n" ‖ canonical_core_bytes(core)` (canon-core v2 bytes of the `core`). spec is a
**verifying ledger**: it holds no private key and never re-signs. It verifies every event against the
vendored `authority_key_registry.v1` registry, which is authoritative for the scheme and public key (the
event's self-declared `signature.scheme` is never trusted). Ingress rejects, fail-closed and before
anything is appended: an unknown, revoked or expired key; a missing or bad signature; algorithm
confusion; a signer whose registry `approver` is not the core's `approver`; and a core outside its
`validity` window. Ingress is also gated by a bearer token checked before any parsing (optionally mTLS).

**Re-verification at delivery (MUST).** A ledger row is not trusted because it carries a `chain`
(the chain is unkeyed, §13.3). Delivery re-runs the same vendored verifier ingress uses, against the
vendored registry, under the ledger lock:

- **before resolving**, every admitted row for the delivered event's resolution key — earlier ratifies,
  the delivered row, and any `revoke`, `supersede` or later `ratify` that would refuse it — has its key
  status, scheme, approver, cert binding and Ed25519 signature verified (`ingress.verify_key_rows_at_delivery`).
  Each row is verified at its *signing instant* (the later of its key's and its core's `not_before`), not
  at delivery time: a history row whose window has since lapsed is legitimate, but a lapsed window never
  skips the signature check (the verifier checks windows before the signature). A row whose key and core
  windows never overlap could never have verified and is refused. A resolution refusal (`revoked`,
  `superseded`, `not_current`) is therefore only ever reached over verified rows.
- **after resolving**, the delivered `ratify` (the stored ledger row) is verified in full, windows
  included, bound to the delivered certificate's digest, at the delivery clock (`ingress.verify_delivered_at`).
  The clock is sampled after the ledger lock is held and again after every directory lock is held,
  immediately before publishing, so a lock wait cannot let an expired authority through.

Any failure refuses the delivery with the verifier's own reason (`bad_signature`, `unknown_key_id`,
`key_revoked`, `key_expired`, `core_validity_expired`, `algorithm_confusion`, `signer_approver_mismatch`,
`missing_signature`, …). An authority that has left its validity window, or whose key was since revoked or
expired in the registry, is no longer deliverable.

The `core.custody_binding.phase_loop_driver_allowed` field is schema-fixed to `false`: the **phase-loop
driver cannot mint authority**. The driver may verify and route authority events; the authority-conferral
event originates from the authority issuer only.

### 13.3 Append-only history, revocation, and supersession

The ledger is an append-only JSONL file of chain-appended events. Each row's `chain` block holds
`entry_digest` = SHA-256 of `canonical_core_bytes(core)`, the `previous_entry_digest` link (all zeros
for the first row), a running `root_digest`, and an `inclusion_proof` mirroring the three. Because the
chain lies outside the signed core, appending it never invalidates the signature. Authority history is
never rewritten:

- revocation is a later signed entry that marks the scoped decision revoked;
- supersession is a later signed entry that retires older entries while preserving history.

The effective-authority resolver (`ingress.resolve_effective_authority`) selects the effective `ratify`
for the exact key after applying revocation and supersession. Tampering, duplicate entries, broken links,
revoked entries, superseded entries, and scope mismatches all fail closed.

**Live protocol (`authority_event_protocol.v1`) binding.** On the live ingress → delivery path
(the engine's authority ingress and its phase-delivery step) the resolution key is the exact
seven-field audience plus the bound `cert_digest`, and entries are ordered by ledger append order. These
rules are **normative** (MUST):

- `ratify` confers authority; the effective authority for a key MUST be the latest `ratify` for that key.
  Only a `ratify` can be delivered as authority.
- `supersede` MUST retire every earlier entry for the key (the v1 signed core names no explicit target, so
  the key is the target); it is not itself authority, and a later `ratify` is required for the key to carry
  authority again.
- `revoke` MUST be terminal for the key: once a `revoke` for an exact (audience, cert_digest) is in the
  ledger, no `ratify` for that key — earlier or later, and regardless of arrival order — is effective.
  Renewed authority requires a new scope (for example a new `policy_epoch`) or a new cert.

Only `revoke` is arrival-order independent. `ratify` and `supersede` take effect in ledger append order: v1
cores carry no signing time, so a `ratify` appended after a `supersede` is effective even if it was signed
earlier. Ingress admits every verified `ratify`/`revoke`/`supersede` (history is append-only); delivery
requires the live ledger and refuses any event that is not a `ratify`, not a row of that ledger, or not the
effective entry for its key. Delivery resolves the effective authority and publishes its artifacts while
holding the ledger's exclusive lock, so no entry can be admitted between the check and the write. Delivery
also checks the ledger against its **head anchor** (below) under the same locks. `decision_id` is the authority identity and is admitted
at most once: a byte-identical re-submission is an idempotent replay (accepted, not appended, and the stored
row is returned), while a re-used `decision_id` with different signed content is a duplicate entry and is
rejected.

**Ledger integrity (MUST).** Ingress verifies the whole stored chain on load, under the ledger's exclusive
lock, before it reads the head or the admitted `decision_id`s; it refuses to extend a ledger whose chain
is tampered (`ledger_tampered`), broken (`ledger_chain_broken`) or unparseable (`malformed_ledger_entry`),
so such a ledger is never extended. The verified state may be cached only while the ledger file is
unchanged (same device, inode, size, mtime and ctime). Delivery re-reads the ledger from disk and
re-verifies it. Every append writes one newline-terminated row and fsyncs it, and the append that creates
the ledger also fsyncs its directory. A non-empty ledger whose final byte is not a newline has a **torn
tail** (an interrupted append): ingress and delivery MUST refuse it with `ledger_torn_tail` and MUST NOT
truncate it themselves. The operator repair is
the ingress tool's `repair-torn-tail <ledger.jsonl>` command. Without `--confirm` it is a
dry run that reports the tail's kind. It verifies the intact prefix and then classifies the tail.

- **Partial row:** an interrupted append, never acknowledged. With `--confirm` the repair archives the
  torn bytes atomically to a `<ledger>.torn-<digest>` sidecar and fsyncs the directory, both before it
  truncates to the last complete row. The sender's retry re-admits the event.
- **Complete row:** a whole row that verifies and links to the chain, with only its newline missing. It
  may have been acknowledged (for example a `revoke`), so the repair MUST NOT truncate it. It refuses
  with `ledger_tail_complete_row` unless `--restore-newline` is given, which appends the newline and
  keeps the row.
- **Complete row that does not verify:** complete JSON that fails chain verification (tampered,
  corrupted, broken link, or a re-used `decision_id`). An interrupted append cannot produce complete
  JSON, so this is damage, not a torn write. The repair MUST refuse it with the row's own reason
  (`ledger_tampered`, `ledger_chain_broken`, `decision_id_conflict`, …) and MUST NOT truncate it.

The ingress tool's `verify-ledger <ledger.jsonl>` command verifies a ledger without
changing it. Both tools refuse a missing path with `ledger_not_found`.

**Delivery head anchor (MUST).** The hash chain is an unkeyed, recomputable hash.
On its own it detects accidental corruption, torn writes and edits that do not recompute the chain, but
not a writer who deletes, reorders or truncates rows and recomputes it — for example dropping a `revoke`
so that the revoked `ratify` becomes deliverable again — nor a rollback to a valid shorter prefix, which
needs no recomputation at all. Delivery therefore keeps a **monotonic head anchor outside the ledger
file**:

- **Where and key.** One JSON file, `.spec-authority-ledger-anchor.json`, in the directory of the
  delivery's decision log when one is used (an operator state directory shared by every delivery that
  uses it), otherwise in the delivery's target directory. It maps `realpath(ledger)` to
  `{rows, head_entry_digest, head_root_digest}` of the last physical row. `root_digest` is the chain's
  running accumulator and so commits to the whole prefix; `entry_digest` alone hashes one core.
- **Check.** Before publishing, the live ledger MUST hold at least `rows` rows (else `ledger_rollback`)
  and its row `rows − 1` MUST carry the anchored root and entry digests (else `ledger_forked`: the
  anchored chain is not a prefix of the live one). With no anchor for that ledger yet (first use), the
  delivery proceeds. An unreadable or malformed anchor file is refused (`ledger_anchor_unreadable`), never
  treated as first use.
- **Update.** A delivery advances the anchor to the verified head it delivered against **after**
  publishing. The final clock sample and verification (§13.2) come immediately before the publish, with no
  anchor I/O in between, so an anchor write can never stall an expired authority into publication. A
  delivery refused `revoked`, `superseded` or `not_current` — reached only after
  the chain verified and every row for the key passed signature re-verification (§13.2) — MUST also
  advance an **existing** anchor file to that verified head before the refusal is returned, so a `revoke`
  is anchored as soon as anyone attempts the revoked delivery. An existing anchor file may thereby gain an
  entry for a ledger it has not recorded before. A refusal MUST NOT create the anchor file, and every other
  refusal (`ledger_rollback`, `ledger_forked`, a signature or window failure, `ledger_anchor_unreadable`,
  a ledger-integrity failure) MUST leave it unchanged. The anchor never moves backward. Anchor writes are
  atomic and durable when they succeed: the temp file is fsynced, renamed over the anchor, and the
  directory fsynced.
- **Anchor problems after publishing are never refusals.** After publishing, the delivery has happened:
  nothing in the anchor advance may refuse or raise. A failed anchor re-read (an I/O error, a corrupt or
  unreadable anchor), a failed rename, and even a rollback or fork found by the advance's re-check (it
  cannot un-publish) all leave the anchor at its previous value (it lags, which only weakens rollback
  detection); if only the directory fsync fails, the new verified head is in place but may not survive a
  crash. In every case the delivery succeeds with a `ledger_anchor_warning` result field and a log line.
- **Anchor write problems on the refusal path.** The **original** refusal reason is returned, with the
  problem in the refusal's `anchor_warning` attribute and a log line: a failed rename leaves the anchor
  unchanged, and a failed directory fsync leaves the verified head this refusal was allowed to advance
  to. No refusal reason ever means "the anchor was changed". These problems are reported through the
  result, the refusal and logging only, never the `warnings` module, so a caller's warnings filter cannot
  turn them into an exception.
- **Locks.** The anchor is read and written inside delivery's existing lock order — the ledger lock, then
  the decision-log and target directories in sorted realpath order — and its directory is always one of
  those locked directories, so concurrent deliveries neither deadlock nor lose an update.

**Remaining limits.** A rollback or fork is *detected against the delivery anchor*: it is refused by every
delivery whose anchor has seen a longer head. The anchor does not help against:

- a party that controls both the ledger and the anchor file (it can roll both back together);
- a rollback that happens before the first successful delivery through a given anchor (first use trusts
  the ledger as it is, and refusals never create the anchor), including a fresh target directory when no
  decision log is used;
- rows admitted after the last delivery attempt that reached a verified head: if no delivery (successful,
  or refused `revoked` / `superseded` / `not_current`) is attempted through the anchor after a `revoke`,
  a rollback to just before that `revoke` is not detected;
- a delivery pointed at a different ledger path (an operator input; that path starts at first use);
- **ingress** extending a rolled-back ledger: ingress has no anchor, so it admits new rows onto the
  rolled-back head. The next anchored delivery then sees a fork and refuses, but the ledger itself is not
  repaired.

Signatures are re-verified at delivery (§13.2), so a writer without the authority issuer's key cannot forge an
authority row; the consumer also re-verifies the delivered event. Closing the remaining gap needs
checkpoints signed by a key the ledger writer does not hold (a tracked, cross-repo follow-up).

### 13.4 External freeze reference

`authority_event_protocol.v1` is a **contract-owned** shape (`consiliency-contract`), vendored verbatim and
digest-pinned here. A downstream **fail-close acceptance gate** consumes what delivery writes:
`authority-event.json` (the stored, chain-appended ledger row) and `authority-event.schema.json` (a copy of
the vendored protocol schema), next to `spec-certificate.json`. spec owns the verifying ingress, the
append-only ledger, and the resolver semantics above; it does **not** own the signing key, the consumer
enforcement switch, or the downstream UI ratification flow.

The earlier authority-event design (a `governance_bridge_decision` entry with a six-field audience and
a keyless, hash-only "signature") is **superseded** by this protocol and is not implemented. Its
schema `spec-engine/authority/authority-event.schema.json` is still published in the package for
compatibility, but it is not normative and no spec code reads it.
