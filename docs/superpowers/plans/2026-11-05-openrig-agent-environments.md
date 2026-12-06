---
review:
  plan_hash: 5e0a8162aac2bd51
  last_run: 2026-11-05
  phases:
    structure: { status: passed }
    coverage: { status: passed }
    dependencies: { status: passed }
    verifiability: { status: passed }
    consistency: { status: passed }
  findings:
    - id: F-001
      phase: dependencies
      severity: CRITICAL
      section: "2. Concrete contracts and file responsibilities"
      section_hash: af76d840cdb071b23
      fragment: null
      text: "Prelaunch operation-to-attempt discovery and persistence were incomplete."
      fix: "Reserve the attempt before approval/tmux, bind the exact ID in dispatch, and create the existing-store migration in T2."
      verdict: fixed
      verdict_at: 2026-11-05
    - id: F-002
      phase: coverage
      severity: CRITICAL
      section: "2. Concrete contracts and file responsibilities"
      section_hash: af76d840cdb071b23
      fragment: null
      text: "A project allowlist did not bind requests to an authorized dispatch scope."
      fix: "Define a trusted parent dispatch projection and compare exact project, topic, subtask, route, operation, and attempt."
      verdict: fixed
      verdict_at: 2026-11-05
    - id: F-003
      phase: dependencies
      severity: CRITICAL
      section: "2. Concrete contracts and file responsibilities"
      section_hash: af76d840cdb071b23
      fragment: null
      text: "Resource validation consumed an undefined manifest input."
      fix: "Define resource root, kind, source, target, digest, producer, and catalog reference."
      verdict: fixed
      verdict_at: 2026-11-05
    - id: F-004
      phase: consistency
      severity: WARNING
      section: "4. Implementation tasks"
      section_hash: ac96ba08c74b1bdc7
      fragment: null
      text: "Final-only full-suite wording omitted the required per-slice PR gate."
      fix: "Require focused and full checks per changed stable slice fingerprint and reuse matching evidence."
      verdict: fixed
      verdict_at: 2026-11-05
    - id: F-005
      phase: consistency
      severity: INFO
      section: "Task 1: ihar admission and verifiable native launch evidence"
      section_hash: 7cd9ae0148d5568e
      fragment: null
      text: "The process fixture declaration and example had different signatures."
      fix: "Declare the zero-argument context manager used by the example."
      verdict: fixed
      verdict_at: 2026-11-05
    - id: F-006
      phase: coverage
      severity: CRITICAL
      section: "2. Concrete contracts and file responsibilities"
      section_hash: af76d840cdb071b23
      fragment: null
      text: "Managed resume/handoff lacked verified source binding and exact CLI propagation."
      fix: "Bind source in dispatch/request, map resume exactly, validate switch before export, and persist target/package identity."
      verdict: fixed
      verdict_at: 2026-11-05
    - id: F-007
      phase: coverage
      severity: CRITICAL
      section: "2. Concrete contracts and file responsibilities"
      section_hash: af76d840cdb071b23
      fragment: null
      text: "Existing runtime linking would replace staged role resources with shared store links."
      fix: "Define private generation composition, effective inventory, recursive sealing, and runtime/store byte checks in T4."
      verdict: fixed
      verdict_at: 2026-11-05
    - id: F-008
      phase: coverage
      severity: CRITICAL
      section: "Task 5: lifecycle correlation, resume, and guarded input"
      section_hash: dcbc8b5f278a2c2f
      fragment: "An agent acknowledgment names operation and generation and is distinct from task success."
      text: "Agent acknowledgment has no defined producer, scoped ingress, strict record, or verified transition. Upstream pickup/activity and persistence receipts do not prove acknowledgment."
      fix: "Specify a scoped acknowledgment path, exact operation/generation/attempt binding, sender verification, replay rules, and negative tests before plan approval. Keep unknown when evidence is absent."
      verdict: fixed
      verdict_at: 2026-11-05
    - id: F-009
      phase: coverage
      severity: WARNING
      section: "2. Concrete contracts and file responsibilities"
      section_hash: af76d840cdb071b23
      fragment: null
      text: "Full route resolution preceded the task implementing protected admission evidence."
      fix: "Keep unconditional protected refusal from T1 through T6; replace it only in T7."
      verdict: fixed
      verdict_at: 2026-11-05
    - id: F-010
      phase: dependencies
      severity: WARNING
      section: "4. Implementation tasks"
      section_hash: ac96ba08c74b1bdc7
      fragment: null
      text: "S1 required live evidence before the planned live runner existed."
      fix: "Create launch-identity runner and command in T2; extend it in T7 and T9."
      verdict: fixed
      verdict_at: 2026-11-05
chain:
  intent: docs/superpowers/intents/2026-10-21-openrig-agent-environments-intent.md
  spec: docs/superpowers/specs/2026-10-21-openrig-agent-environments-design.md
---

# OpenRig Agent Environments Implementation Plan

> **For agentic workers:** Use `superpowers:executing-plans` for approved inline execution. Use `superpowers:subagent-driven-development` only after the user selects delegation. Execute tasks in order. Checkboxes describe future work.

**Goal:** Route a Claude implementer and a Codex reviewer through ihar, with reproducible previews, verified session identity, safe delivery, recovery, and authoritative iwiki evidence.

**Architecture:** Add a bounded module to a separate pinned OpenRig fork. Reuse OpenRig tmux transport, profiles, lifecycle transactions, and participant generations. Extend ihar's existing admission, runtime publication, and native session mechanisms with machine-readable evidence; keep direct launches independent.

**Tech Stack:** Bash 5; Python 3.11+; OpenRig TypeScript, SQLite, tmux, npm workspaces, and Node `^22 || ^24`.

**Spec:** `docs/superpowers/specs/2026-10-21-openrig-agent-environments-design.md`, checked body `0c435a2b7d57ef3a`.

**Intent:** `docs/superpowers/intents/2026-10-21-openrig-agent-environments-intent.md`, approved body `588ba1454224f260`.

**Status:** Draft plan. The user requested planning on 2026-11-05. That continuation accepts the checked specification. No implementation, installation, public fork publication, authentication operation, or protected promotion has occurred.

## Global Constraints

The following sentences are copied from the specification. They apply to every task.

- The first supported integration is local Linux with Claude Code and Codex, using one Claude implementer and one Codex reviewer.
- Deliver standard integration first. Admit protected integration only after live conformance through the new launch path.
- Refuse isolated, ACP routing, unknown vendors, and unverified runtime combinations. Preserve existing direct CLI and console workflows.
- Keep participant recovery in OpenRig. Do not add a bridge service, control credential, PTY supervisor, or parallel participant registry.
- Only ihar constructs vendor argv and selects credentials.
- Native authentication or model refusal is surfaced without trying another model. Only a new authorized dispatch can choose another mapping.
- Never authenticate this tuple from the terminal screen or environment alone.
- Add no `OPENRIG_*` wildcard to enforced environments.
- Do not add hooks or background integration code that write iwiki directly.
- Keep the fork in a separate repository and distribute it as an optional pinned build.
- Do not vendor the whole OpenRig source tree into ihar or make ihar depend on its build toolchain for direct commands.

## 1. Baselines, ownership, and execution gates

Planning inspected ihar `600c73f` and OpenRig `4ee6e7a9bdea248c735bf54d50daa56e2669df89` (0.6.12). The ihar product baseline beneath the approved intent is `fa87b33`. The hosted graph is stale by age; use repository search (`graph_unavailable`). Do not update upstream during implementation without compatibility review against these inputs.

Use `I:` for paths relative to ihar and `O:` for paths relative to the separate OpenRig checkout. The temporary planning clone is not a fork delivery or an installation. Create the private local fork checkout at `../openrig-ihar` during Task 2. Public repository creation requires separate approval.

Keep canonical topic `openrig-agent-environments`. Record task IDs T1-T9 as subtasks of its existing iwiki page. Preserve the existing planning branch `dev-openrig-agent-environments`. Before slice implementation, reconcile CLAUDE.md's per-slice branch convention with the canonical-topic rule: resolve the user's base/worktree choice and record each slice branch as a delivery reference under this same topic. Do not create competing canonical task pages. Do not commit to master, push to master, or merge locally.

HUMAN CHECKPOINT H0: Approve the checked plan before implementation. Apply the proposed HLD/LLD amendments with their owning tasks; plan approval approves their described scope. Obtain separate review if their contract diverges.

HUMAN CHECKPOINT H1: Before live pilot runs, select disposable projects, installed exact model IDs/efforts, available accounts, and permitted test payloads. No reauthentication or account mutation is implied. Do not select a model from the chain tooling profile as runtime entitlement evidence.

HUMAN CHECKPOINT H2: Review S4 live evidence before enabling protected routes. Plan approval permits implementing and testing a closed promotion gate; it does not enable protected routing for ordinary dispatch.

HUMAN CHECKPOINT H3: Approve public fork publication or optional installation into real user paths separately. Local source work and disposable build fixtures remain within implementation scope.

Stop and return to the design gate if verified identity/readiness, bootstrap confinement, or content confinement cannot be delivered by the bounded module. Do not introduce another service to bypass a failed gate.

## 2. Concrete contracts and file responsibilities

These are proposed additions, not existing commands. Add strict `ihar.jsonio.check` schemas in the same task that adds each record. Reject unknown fields, wrong types, unsupported versions, invalid UUIDs, and noncanonical digests. Use canonical JSON: sorted keys, compact separators, UTF-8, no NaN. Compute SHA-256 over the declared inputs, not over timestamps or display strings.

### 2.1 Operator inputs and preview

Store operator configuration under `$IHAR_STATE_ROOT/integration/openrig/`, outside the checkout. Direct launches never read it. Mode 0700 for directories and 0600 for files; reject symlinks and unsafe ownership. This prevents accidental cross-project authority; it does not claim isolation against hostile unrestricted processes with the same UID.

| Schema | Required fields and meaning |
|---|---|
| `openrig-config` v1 | `schema`, `projects` (project key to canonical absolute root), `catalog_digest`, `catalog_path`, `capability_path`, `dispatch_path`, `resource_roots`, `fork_digest`, `enabled`, `promotions` (operator-approved conformance evidence digests with approval timestamps; initially empty) |
| `openrig-catalog` v1 | `schema`, `profiles`; each profile has `id`, `execution_class`, `role`, `resource_manifest`, `resource_digest`, ordered `targets`; each target has `vendor`, exact `model`, `effort`, `capabilities`, `security_profiles` |
| `openrig-capabilities` v1 | `schema`, `revision`, `entries`; each entry binds `vendor`, binary digest, exact `model`, `effort`, supported capabilities, entitlement `available` or `unknown`, and evidence reference |
| `openrig-request` v1 | `schema`, `project`, `topic`, `subtask`, `operation_id`, `attempt_id`, `participant`, `generation`, `execution_class`, `role`, `security_profile`, `catalog_digest`, `capability_revision`, `resource_digest`, `decision_ref`, `mode`, `resume_session_id`; `mode` is `fresh`, `resume`, or `handoff`; session ID is null except on resume |
| `openrig-preview` v1 | `schema`, request identifiers, `fingerprint`, `selected` target or null, `reason`, ordered bounded `refusals`, `input_digests`; no transcript, credential, or shell field |
| `openrig-dispatch` v1 | `schema`, `decisions`; each has `decision_ref`, iwiki dispatch-event reference, exact project/topic/subtask/operation/attempt/participant/generation/class/role/profile/mode/resume session, catalog/resource/capability revisions, approved preview fingerprint, and explicit escalation/delegation authorization flags; `attempt` is the exact request `attempt_id` |
| `openrig-resources` v1 | `schema`, `root_id`, `entries`; each entry has `kind` (`guidance` or `skill`), root-relative `source`, safe relative `target`, SHA-256 `digest`, and `required`; root_id resolves only through operator `resource_roots` |

The six execution classes are `mechanical`, `engineering`, `synthesis`, `deep`, `escalation`, and `parallel-audit`. A request does not grant delegation authority. Require parent decision evidence for escalation and parallel-audit; refuse absent evidence in dispatch admission, without embedding model-driven classification.

Define Python interfaces in `I:lib/python/ihar/integration/openrig.py`:

```python
def canonical_digest(value: dict) -> str: ...
def preview(config: dict, request: dict, catalog: dict, capabilities: dict) -> dict: ...
def admit(config: dict, request: dict, expected_fingerprint: str) -> dict: ...
```

`preview` has no native subprocess, account probe, terminal, network, or persistent side effect. `admit` reloads trusted files and project policy, verifies every digest and required capability, and recomputes the fingerprint before launch. Unknown entitlement refuses selection. Preserve exact target order. An unavailable first target can be excluded by preview evidence; a target's native launch failure never triggers automatic fallback.

At S1, admit only an operator-selected single-target standard catalog with empty role resources. Use the canonical digest of an empty resources manifest until T4 lands. S2 adds complete class/role resolution. Both use the same request and fingerprint contract. `decision_ref` identifies the parent-approved dispatch decision under this topic; preview does not invent one or turn a profile into delegation approval.

Install unconditional managed protected refusal in T1. Retain it through T3-T6 even when a catalog lists protected targets. T7 alone replaces it with the evidence-plus-explicit-promotion gate. Test refusal before any vendor invocation at every earlier slice. A disabled integration also refuses new launches while metadata-only status remains readable.

The module first reserves operation/attempt in the existing lifecycle transaction without launching anything. The interactive parent obtains a preview, records the approved dispatch with that exact attempt in iwiki, and writes its minimal local projection to `dispatch_path` outside agent-writable roots. Admission compares every routing/scope field, including `attempt_id`, and preview fingerprint against that projection, not just membership in `projects`. A request cannot select another allowed project, operation, or attempt. A retry with a different attempt needs a new parent decision; repeating the approved attempt reconciles its existing evidence. The local projection is an admission input, never a second task index or evidence of task completion. During iwiki outage, an already approved projection can be reused for its identical operation only; new dispatch waits for parent authorization and recorded spool evidence. Background code never approves or writes this file. Exclude `decision_ref`, operation/attempt IDs, and timestamps from the pure route-choice fingerprint; bind them in admission and operation payload digests instead, avoiding a circular preview/approval dependency.

Add `ihar integration preview <request-path>` and `ihar integration status <attempt-id>` in Task 1. Preview prints one JSON object and starts no vendor. Status reads local metadata only. Add `--integration-request <path>` and `--route-fingerprint <digest>` to the existing Claude/Codex command parser. Require both together; refuse arbitrary passthrough, prompts at launch, approval overrides, web, ACP, and fork flags for a managed request. Resolve project from trusted configuration, not request paths or shell cwd alone. Preserve the ordinary CLI path when these flags are absent.

### 2.2 Admission and launch evidence

For managed resume, add required `source_binding` to request and dispatch records: null for fresh launch, otherwise exact project, participant, generation, source attempt ID, ihar ID, vendor, and native session ID. Compare it against verified stored evidence. Set `IHAR_FLAG_RESUME` from `resume_session_id` and retain the source ihar ID; refuse a different explicit resume flag or mismatched vendor/session. Fresh mode refuses resume fields. Until T5 lands, refuse both resume and handoff modes before execution.

For managed handoff, extend the existing `switch` parser with the paired integration flags. Use `source_binding` instead of ambient `IHAR_LAUNCH_ID`; validate source ownership, target route, dispatch, and profile before context export or any native probe. Keep the existing same-security-profile switch behavior; explicitly refuse a requested profile change. Use the existing deterministic local distiller for managed handoff, avoiding an additional model launch. Reuse the existing sanitized package builder. Bind its newly allocated target ihar ID and package digest atomically to the reserved target attempt before `ihar_cmd_launch`; revalidate target admission there. Record the target ID before package publication so crash recovery cannot allocate a second target silently. The internal package carrier is allowed only after this verified handoff path; user-supplied launch prompts remain refused. Add these changes in T5/T6 to `lib/cli/args.sh`, `lib/handoff/handoff.sh`, `lib/sessions/sessions.sh`, and their regression tests.

Create `I:lib/python/ihar/integration/evidence.py`. Keep evidence under `$IHAR_STATE/integration/openrig/attempts/<attempt-id>/`. Use exclusive creation and atomic replacement; refuse an existing attempt with different input digests. No caller-controlled evidence output path.

An `attempt_id` is a new UUIDv7 for every process launch. OpenRig allocates it and persists `(operation_id, payload_digest, attempt_id, pending)` in the existing lifecycle transaction before issuing tmux input. It then passes that ID in the validated request. ihar validates the ID and exclusively creates its fixed attempt directory; the ID alone proves no authority. `status` therefore has a known lookup key even when launch acknowledgment is lost. `ihar_id` retains existing canonical session semantics and can survive native resume. Do not repurpose `IHAR_CONSOLE_LAUNCH_ID`, reuse an attempt on resume, or silently change direct-session identity semantics. Repeated identical operations reconcile the same recorded attempt; only an explicit authorized new launch allocates another attempt.

| Record | Fields and authority |
|---|---|
| Admission v1 | `schema`, `attempt_id`, `ihar_id`, `operation_id`, `fingerprint`, project/topic/subtask/participant/generation, admitted vendor/model/effort/security profile, runtime/resource/binary/fork digests, `admitted_at` |
| Process v1 | `schema`, `attempt_id`, boot ID, wrapper PID/start ticks, native PID/start ticks or null, guardian identity or null, `observed_at`; read Linux `/proc` with start identity checks |
| Session v1 | `schema`, `attempt_id`, native vendor/session ID, native evidence reference/digest, matched process identity, `verified_at`; absent until verification succeeds |
| State v1 | `schema`, `attempt_id`, `state`, `input_ready`, evidence reference, monotonic observation sequence; states `starting`, `running`, `waiting-approval`, `idle`, `stopped`, `unknown` |

An admission record proves accepted arguments only. A session record requires native evidence correlated with process lineage and runtime, including gateway/guardian wrappers. Existing `session-register.py` oldest-claim matching and `session-status.py` badges are candidate discovery, never sufficient proof. Unknown or ambiguous candidates stay unknown. No terminal-derived identity, environment-derived session binding, or screen text in durable records. Store monotonic observation time internally; treat an input-state observation older than two seconds as unknown and obtain a new observation before delivery.

Implement `read_status(attempt_id: str) -> dict` and `verify_session(attempt_id: str, candidate: dict) -> dict | None` in the evidence module. Status reports `ready` only if current process identity, native session evidence, and positive input-state evidence agree. Readiness evidence is not an indefinitely reusable badge: recheck under the OpenRig delivery fence immediately before text/Enter. A login, trust, approval, human-input-owner, expired/absent state, or uncertain frame blocks sending.

Reuse measured native process/session readers and OpenRig readiness guard seams. In Task 1, record the exact vendor evidence source and invalidation rule in LLD. If a vendor exposes no positive readiness proof for this path, keep it attention-required and stop S1 completion. Do not count a fake event as proof of live compatibility.

### 2.3 Fork module boundary

Managed task acknowledgment extends the existing queue claim path, not queue pickup inference. Add `rig queue claim <qitem-id> --ihar-operation <operation-id> --ihar-generation <generation> --ihar-attempt <attempt-id> --ihar-payload-digest <digest>` to the existing CLI. The receiving agent invokes this command explicitly after receiving the bounded task envelope. No launcher, activity observer, terminal parser, or coordinator fabricates the acknowledgment.

Extend the existing `POST /api/queue/:qitemId/claim` body for managed participants with a strict `ihar_ack` object containing `schema: 1`, `operation_id`, `generation`, `attempt_id`, and `payload_digest`. Reject unknown fields. Require the transport-derived sender from existing request handling and compare it with the current verified participant binding, native session evidence, process start identity, project, queue destination, and the exact sent operation digest. An environment/header identity alone never satisfies these checks. Refuse managed body-claimed identities and unbound, stopped, stale-generation, wrong-attempt, wrong-digest, or foreign-project requests. This uses the existing local daemon endpoint and authorization; it adds no listener or transport credential. Restrict the managed agent CLI surface to acknowledgment for its own delivered item; it grants no launch, approval, cross-project queue, or task-completion authority. Preserve the existing same-UID trust limitation.

Store a metadata-only acknowledgment in the existing queue/lifecycle transaction: schema, queue item ID, operation ID, payload digest, project, participant, generation, attempt ID, native session ID, and receipt time. Persist `queued` before delivery, `sent` only after guarded text/Enter succeeds, and `unknown` when delivery is ambiguous. Transition `sent` or `unknown` to `agent-acknowledged` only on the validated explicit claim. Claiming a merely queued item refuses. The identical acknowledgment is idempotent; conflicting replay refuses. An acknowledgment neither marks the business task successful nor closes iwiki. If an earlier acknowledgment response was lost, return its recorded receipt without repeating terminal delivery.

T5 defines this record and state transition; T6 adds the scoped CLI/claim ingestion after content guarding. Modify `O:packages/cli/src/commands/queue.ts`, `O:packages/daemon/src/routes/queue.ts`, and the existing queue repository with the integration lifecycle/content modules. Test each invalid tuple, body-only sender, acknowledgment after participant replacement, duplicate/conflicting replay, crash after receipt commit, acknowledgment from unknown delivery, and queue completion remaining independent. Include an explicit agent claim in the T9 live pilot; keep acknowledgment unknown if that command is absent.

Create `O:packages/daemon/src/integrations/ihar/{contracts,adapter,route,lifecycle,content}.ts` only as their owning tasks land. Do not create a framework. `contracts.ts` carries strict external record decoders and error categories. `adapter.ts` implements the existing `RuntimeAdapter` interface for `claude-code` and `codex` within a managed instance. `route.ts` calls the fixed ihar executable; `lifecycle.ts` binds evidence to the existing lifecycle rows; `content.ts` guards persistence and delivery.

Use argv arrays for subprocesses. At the tmux command boundary, quote each fixed argv element with the existing quoting helper. Treat model IDs, roots, and filenames as values, never shell fragments. No request-supplied executable, native command, provider endpoint, or environment assignment.

In T2, extend OpenRig's existing lifecycle storage with an `ihar_binding_json` column through its migration mechanism. Allocate the next migration number at execution from the then-current pinned local fork; do not overwrite a numbered upstream migration. The JSON holds current attempt/fingerprint/process/session references and operation digests, not a second participant registry. Own occupant generation through the existing session registry transaction. T2 persists the pending launch before tmux; T5 adds complete replay, resume, and delivery fencing against this same record.

### 2.4 Resources, content, and conformance

Use `I:lib/python/ihar/integration/resources.py` to validate role guidance/skills and stage them into the existing render directory before runtime publication. Include the validated digest in integration runtime identity; keep the existing nine-argument `ihar_config_hash` contract intact for direct launches. Derive an integration-specific identity from the existing config hash plus the resource digest. Reject executable hooks, foreign MCP, tracked instruction overwrites, escapes, symlinks outside approved resource roots, and mutable resources after preview.

The current runtime linker replaces guidance and skills with shared store symlinks after copying render output. T4 must change integration-only materialization in `lib/state/links.sh` and the effective asset inventory in `lib/python/ihar/inventory.py`: compose base guidance plus approved role guidance, and merge approved skills into private generation files before publication. Preserve identifiable base instructions; reject target collisions. Do not follow or replace shared-store targets to install role content. Record the composed files and their digests in the integration generation inventory; use it for drift verification, sealing, diagnostics, and reuse. Seal nested resource files/directories recursively under enforced profiles. Direct launches retain their existing inventory and links. Verify the copied bytes immediately before atomic publication to close the validation/copy race.

Use `I:lib/python/ihar/integration/content.py` for `sanitize_task(text: str, policy: dict) -> dict`. Add `ihar integration sanitize <attempt-id>` in Task 6; read text from stdin and emit sanitized bounded content only to the calling pipe. Never log stdin or sanitizer output. Cap UTF-8 input/output at 65536 bytes; refuse over-limit or undecodable content before persistence. Reuse `ihar.mask.engine.Masker` and existing handoff sanitization. Record effective masking level explicitly: standard-profile masking off remains off and confers no PII guarantee. Credentials/transcript bodies never enter metadata records.

Add `I:lib/python/ihar/integration/conformance.py` and `ihar integration check <request-path>` in Task 7. The command is metadata-only by default. Explicit `--live` runs approved isolated scenarios through the actual fork and guardian path. Store sanitized conformance evidence keyed by binary, hooks, fork, resources, catalog/profile policy, and relevant test-input digests. Include `verified_at` and `expires_at`; the integration evidence expires after 24 hours even when digests match. Refuse absent, failed, unmeasured, expired, or mismatched protected evidence. Evidence records are inputs to a separately approved operator promotion; writing a passing record does not itself enable ordinary protected dispatch.

## 3. Delivery map and expected closure

| Slice | Tasks | Dependency | User problem closed | Spec / outcomes |
|---|---|---|---|---|
| S0 | This plan and approval H0 | Checked approved spec | An executable and reviewable delivery sequence | Sections 10-12; O1-O9 |
| S1 | T1-T2 | H0 | Launch only through ihar; no false-ready or bootstrap bypass | Sections 3,5,7; R2/R5; O3/O4/O8 |
| S2 | T3-T4 | S1 | Explainable repeatable selection and immutable role inputs | Sections 4,7; R1/R2; O1/O2/O4 |
| S3 | T5-T6 | S2 | Safe recovery/delivery and sanitized queue content with parent task authority | Sections 6-8; R3/R4; O5/O6/O7 |
| S4 | T7 | S3 and H1 | Measured protected support, closed until H2 | Sections 7,10,12; R2/R6; O3/O4/O9 |
| S5 | T8-T9 | S4 and H2 for protected claims | Truthful diagnostics and optional reproducible delivery | Sections 8-12; R5/R6; O1-O9 |

All subsequent DoD and test results are expected evidence. No implementation result is claimed here. S1-S3 can demonstrate standard support without enabling protected. T8-T9 can package standard-only diagnostics while H2 is pending, but the topic cannot close against all intent Done-when criteria until S4 and H2 complete.

## 4. Implementation tasks

Every task follows test-first changes: add named negative/positive cases, run the focused test and observe the expected missing-behavior failure, implement only the named behavior, then rerun. Code excerpts below define required assertions, not a complete implementation. Use existing isolated test helpers; keep real homes, accounts, stores, and network out of fixture runs.

Before each slice PR, run that slice's focused checks and the full suite for each changed repository on its final stable relevant fingerprint. For ihar use `bash tests/run.sh`; for the fork use `npm run build`, `npm run lint`, `npm test`, and `npm run test:ui`. Run each full check once per unchanged fingerprint; T9 reuses matching evidence. A later slice changes relevant inputs and requires its own full-suite gate. Finish a task's verification before committing its implementation; finish slice integration verification before PR delivery.

### Task 1: ihar admission and verifiable native launch evidence

**Closure:** S1, R2, O3/O4. Prevent false identity and premature readiness.

**Files:** Create `I:lib/python/ihar/integration/__init__.py`, `openrig.py`, `evidence.py`, `I:lib/integration/openrig.sh`, `I:tests/test_openrig_contracts.py`, `I:tests/test_openrig_launch.sh`, and `I:tests/openrig_helpers.py`. Modify `I:ihar.sh`, `lib/cli/{args,commands,usage}.sh`, `lib/python/ihar/jsonio.py`, `manifests/tests.json`, and `docs/lld/unified-harness.md` sections 3,10,15,17. Touch existing native readers only to expose measured evidence, preserving their current callers.

**Interfaces:** Produces all section 2.1/2.2 interfaces, single-target admission, and CLI flags. `openrig_helpers.py` provides `fixture_request(root)`, `fixture_config(root)`, and the zero-argument context manager `fixture_process()` with its own temporary files, fake boot/start identities, and no real vendor. The Bash harness sources `tests/helpers.sh` and uses the existing fake record-exec pattern.

- [ ] Write strict-schema, project mismatch, unsafe evidence path, request mutation, and unsupported mode cases. Assert malformed requests exit 2; integrity/identity refusals exit 3; neither starts a native process.

```python
def test_pid_reuse_never_verifies_session():
    with fixture_process() as fixture:
        fixture.replace_pid_start_ticks()
        assert verify_session(fixture.attempt_id, fixture.candidate) is None
        assert read_status(fixture.attempt_id)["ready"] is False
```

- [ ] Run the new contract and launch tests before implementation. Expect missing integration module/flags, not an unrelated environment failure.

```bash
python3 tests/test_openrig_contracts.py
bash tests/test_openrig_launch.sh
```

- [ ] Add the opt-in parser/dispatcher and call `admit` before gateway/runtime/native work. Enter the existing Codex guardian route before any Codex probe. Emit admission/process evidence around the existing launch path without adding a supervisor. Missing metadata never means ready. Preserve guardian and gateway cleanup.
- [ ] Correlate native evidence with boot ID, PID/start identity, runtime, vendor, and session. Test concurrent same-runtime candidate sessions, reused canonical IDs on resume, forged hook claims, wrapper ancestry, dead parents, and missing SessionStart. Do not strengthen global best-effort indexing by guessing.
- [ ] Rerun focused tests plus existing lifecycle, session, adapter, guardian, and hook regressions. Add every new Python test to `manifests/tests.json`; declare failure classes and exact measured native evidence in LLD.

```bash
python3 tests/test_openrig_contracts.py
bash tests/test_openrig_launch.sh
bash tests/test_lifecycle.sh
bash tests/test_sessions.sh
bash tests/test_adapters.sh
python3 tests/test_codex_auth_owner.py
bash tests/test_hooks.sh
```

**DoD:** Invalid requests execute zero vendors; direct flags retain behavior; every managed attempt has distinct process identity; only verified native evidence can unlock readiness. Live identity/readiness remains an S1 gate in T2.

**Commit after checks:** `feat(openrig): add scoped admission and launch evidence`.

### Task 2: bounded fork module and closed bootstrap paths

**Closure:** S1, R2/R5, O3/O4/O8. Make every managed launch use the same boundary.

**Files:** Create `O:packages/daemon/src/integrations/ihar/{contracts,adapter}.ts`, `adapter.test.ts`, `bootstrap.test.ts`, the next numbered lifecycle binding migration, and `O:docs/reference/ihar-integration.md`. Modify `O:packages/daemon/src/startup.ts`, `domain/{runtime-adapter,seat-launch-environment,runtime-verifier,kernel-boot,node-launcher,startup-orchestrator,session-registry}.ts`, `domain/restore-orchestrator.ts`, and `adapters/community-harness-runtime-adapter.ts` only at managed-instance entry points. Create `I:tests/test_openrig_bypass.sh`; update test manifest and proposed HLD optional-layer amendment.

**Interfaces:** Consumes T1 CLI contracts. Produces `IharRuntimeAdapter implements RuntimeAdapter`, including `launchHarness` and `checkReady`, plus one managed-instance startup switch derived from trusted configuration. Replaces both launch and restore adapter maps for managed participants. Ordinary upstream instance behavior remains unchanged.

- [ ] Create the separate local fork from the pinned revision. Inspect its AGENTS.md before edits. Install build dependencies only in its disposable development checkout; never run workstation setup or an install against real vendor homes.
- [ ] Add fake ihar and tmux adapters that record every executable, argv, write, and input byte. Cover bootstrap, probes, restore, coordinator, community presets, account switch, auto-update, and direct-native adapter access.

```typescript
it("does not treat an admitted launch as ready", async () => {
  const fixture = managedFixture({ admission: "accepted", session: null });
  await fixture.adapter.launchHarness(fixture.binding, { name: "builder" });
  expect((await fixture.adapter.checkReady(fixture.binding)).ready).toBe(false);
  expect(fixture.tmux.inputBytes()).toBe(0);
});
```

`managedFixture` is defined in `adapter.test.ts`; it supplies an in-memory lifecycle store, fake fixed ihar executable, and fake tmux. It cannot invoke a vendor.

- [ ] Run failing fork tests, then wire the bounded module. Start the instance with private state/staging homes, sanitized environment, and `OPENRIG_NO_KERNEL=1`. Disable native provider account/probe/update paths instead of letting those touch ihar credentials. Reject unsupported rig runtimes and resource writers before startup side effects.

```bash
npm run test -w packages/daemon -- src/integrations/ihar/adapter.test.ts src/integrations/ihar/bootstrap.test.ts
```

- [ ] Migrate the existing lifecycle store and persist pending operation/attempt before tmux input. Construct fixed ihar argv; perform a single launch attempt under existing lifecycle serialization. Map ambiguous startup to attention-required, never `retry_fresh`. Verify status from T1 before input. Refuse `forkSource` until a separately verified native fork contract exists; native resume/handoff are delivered in T5.
- [ ] Run bypass tests with write sentinels around disposable operator homes, credential directories, published runtimes, and tracked guidance. Assert zero unmanaged native invocations and unchanged pre-existing configuration bytes. Record Node/tmux/build pins.

```bash
bash tests/test_openrig_bypass.sh
```

- [ ] Create `I:tests/live/openrig_pilot.py` with the basic `launch-identity` scenario and the `--scenario`, `--profile`, `--config`, `--output` contract described in T7. At H1, measure one Claude and one Codex standard launch through the actual tmux module. Verify session/lineage/readiness and exact model/effort using vendor evidence where available; label unavailable observations unknown. Do not type into trust/login/approval screens. Record a refusal or stop S1 if positive readiness cannot be proven.

```bash
python3 tests/live/openrig_pilot.py --scenario launch-identity --profile standard --config /tmp/ihar-openrig-pilot/operator.json --output /tmp/ihar-openrig-pilot/identity-evidence.json
```

**DoD:** Fake bypass matrix passes; live standard identity/readiness is measured for each admitted vendor; native launch configuration is unchanged; all alternative startup and restore paths refuse or route through ihar. Passing mocks alone does not close S1.

**Commit after checks:** `feat(openrig): route managed participants through ihar`.

### Task 3: deterministic class and role routing

**Closure:** S2, R1, O1/O2/O4. Explain selection without hidden precedence or fallback.

**Files:** Extend `I:lib/python/ihar/integration/openrig.py` and `I:tests/test_openrig_contracts.py`. Create `I:tests/test_openrig_routes.py`. Create `O:packages/daemon/src/integrations/ihar/route.ts`, `route.test.ts`; modify `O:packages/daemon/src/domain/profile-resolver.ts` and managed binding validation. Update LLD routing contract and test manifest.

**Interfaces:** Consumes T1 contracts and T2 module. Produces full `preview`/`admit` behavior and `resolveIharRoute(request): Promise<Preview>` in `route.ts`. Use existing OpenRig role/profile resources; reject conflicting member/AgentSpec/native permission/model overrides before normal precedence applies.

- [ ] Add fixture targets for all six classes and two roles. Use synthetic model names only in unit fixtures; runtime operator configuration must use H1's measured exact model catalog.

```python
def test_unchanged_inputs_select_identical_route():
    with route_fixture() as f:
        a = preview(f.config, f.request, f.catalog, f.capabilities)
        b = preview(f.config, f.request, f.catalog, f.capabilities)
        assert a == b
        assert a["selected"]["model"] == "fixture-model-a"
        assert f.native_calls == []
```

Define `route_fixture` in `tests/test_openrig_routes.py` using T1 temporary input builders. Cover catalog order, unknown entitlement, empty eligible set, class/role mismatch, model/effort conflict, missing escalation authority, unsupported security profile, and changed capability/resource/policy inputs after preview.
- [ ] Run failing focused tests; implement pure deterministic resolution and launch-time reload. Include project-policy bytes, binary/fork/resource digests, explicit overrides, and required capability evidence in fingerprint inputs. Return bounded categories rather than raw vendor output.

```bash
python3 tests/test_openrig_routes.py
npm run test -w packages/daemon -- src/integrations/ihar/route.test.ts
```

- [ ] Assert native model refusal does not call the next target. Assert repeating preview has no writes, account probes, or native processes. Verify exact model/effort reach the existing ihar adapter argv, including arguments containing shell metacharacters as literal values.

**DoD:** Identical input yields identical selection/refusal; any relevant input change invalidates admission; requested and admitted targets match; provider failure never silently substitutes another target.

**Commit after checks:** `feat(openrig): resolve deterministic task and role routes`.

### Task 4: immutable role guidance and skills

**Closure:** S2, R2, O3/O4. Prevent OpenRig projection from modifying published security configuration.

**Files:** Create `I:lib/python/ihar/integration/resources.py`, `I:tests/test_openrig_resources.py`; modify `I:lib/cli/commands.sh` at render/publication, `I:lib/state/runtime.sh`, `I:lib/state/links.sh`, and `I:lib/python/ihar/inventory.py` for integration-only composition, identity, sealing, and drift verification. Modify `O:packages/daemon/src/integrations/ihar/adapter.ts` and managed calls in `domain/{projection-planner,startup-orchestrator}.ts`. Update LLD sections 2,4,15 and manifests as needed for delivered runtime assets.

**Interfaces:** `validate_resources(manifest: dict, root: str) -> dict` returns the canonical digest and validated guidance/skill paths. `stage_resources(validated: dict, render_dir: str) -> None` writes only staging files before publication. Only ihar writes native runtime artifacts.

- [ ] Add read/write sentinels for existing runtime homes, shared-store assets, and tracked AGENTS.md/CLAUDE.md. Cover escaping paths, mutable files, executable hooks, undeclared MCP, conflicting guidance, and a preview/resource mutation race. Assert composed guidance/skills remain present after `ihar_link_runtime`, shared-store bytes remain unchanged, and nested resource drift prevents generation reuse.

```python
def test_resource_change_creates_new_generation():
    with resource_fixture() as f:
        first = f.publish("role-a")
        second = f.publish("role-b")
        assert first.path != second.path
        assert first.current_bytes() == first.initial_bytes
```

Define `resource_fixture` in the new test file around temporary render/state/store roots. Do not patch a real runtime.
- [ ] Run the failing resource tests. Implement validation, staged composition, and integration runtime digest derivation. Preserve direct generation hashes and the nine-argument hash interface. Route OpenRig projection/startup guidance through this stage; refuse send-text startup files until T6's content boundary exists.

```bash
python3 tests/test_openrig_resources.py
bash tests/test_state.sh
bash tests/test_profiles.sh
```

**DoD:** Changed resources select another generation; published files remain byte-identical; OpenRig performs zero native config/trust/hooks/MCP writes; direct runtime identity retains its contract.

**Commit after checks:** `feat(openrig): stage validated role resources before publication`.

### Task 5: lifecycle correlation, resume, and guarded input

**Closure:** S3, R3, O5/O7. Prevent duplicate launches and delivery to stale participants.

**Files:** Create `O:packages/daemon/src/integrations/ihar/lifecycle.ts` and `lifecycle.test.ts`. Extend the T2 binding record without creating another registry or duplicate column migration. Modify `O:packages/daemon/src/domain/{session-registry,seat-lifecycle-service,restore-orchestrator,session-transport,seat-delivery-guard}.ts` and `integrations/ihar/adapter.ts`. Create `I:tests/test_openrig_recovery.py`; extend T1 evidence only where verified resume needs it. Update LLD lifecycle/failure contracts.

**Interfaces:** `bindAttempt(binding, evidence)`, `reconcileAttempt(binding)`, and `withDeliveryFence(binding, operation, send)` operate inside existing OpenRig lifecycle serialization. `binding` carries project/participant/generation plus attempt/native session/process/fingerprint. `operation` contains ID and canonical payload digest. Same ID/same digest returns prior result; same ID/different digest refuses.

- [ ] Add crash points before launch, after tmux command, after admission, after native identity, and before result publication. Use a persistent temporary SQLite database and fake process tree, not just in-memory mocks. Test migration/reopen against a pre-module fixture; preserve existing occupant rows and reject malformed binding JSON.

```typescript
it("reconciles an unacknowledged launch without another native start", async () => {
  const f = await recoveryFixture("after-native-start");
  await f.restartCoordinator();
  await f.reconcile();
  expect(f.nativeStarts()).toBe(1);
  expect(f.currentBinding().attemptId).toBe(f.originalAttemptId);
});
```

Define `recoveryFixture` in `lifecycle.test.ts` with a reopenable database and injected crash points.
- [ ] Run failing tests. Extend T2's attempt binding with payload-digest idempotency and reconciliation. Implement the managed resume and handoff-source binding defined in section 2.2; test conflicting resume flags, stale source attempts, wrong source vendor/project, lost handoff publication acknowledgment, and duplicate target launch. Preserve occupant generation on same-session native resume; mint a new attempt. Use a new generation/session for replacement or cross-vendor handoff. Keep managed handoff refused until T6 completes sanitized package delivery.
- [ ] Fence text and Enter writes against current generation, attempt, PID/start identity, verified session, positive readiness, pending approval, and human input ownership. Never automatically answer approval or login prompts. Mark uncertain delivery as unknown; never automatically resend after a crash. An agent acknowledgment names operation and generation and is distinct from task success.
- [ ] Stop only owned descendants after rechecking start identity. Test PID reuse, old attempts, old generations, replaced panes, stale session evidence, and a second independent Codex owner. Busy refusal must preserve the first owner and queue the second operation.

```bash
npm run test -w packages/daemon -- src/integrations/ihar/lifecycle.test.ts
python3 tests/test_openrig_recovery.py
bash tests/test_concurrency.sh
python3 tests/test_codex_auth_owner.py
```

**DoD:** Resume retains verified native session and correct occupant tenure; replacement invalidates old input; every crash point yields one launch or explicit attention-required; uncertain delivery is not replayed; foreign processes are never stopped.

**Commit after checks:** `feat(openrig): correlate native attempts with existing lifecycle`.

### Task 6: content boundary and authoritative task linkage

**Closure:** S3, R3/R4, O5/O6/O7. Prevent unsanitized durable copies and competing task authority.

**Files:** Create `I:lib/python/ihar/integration/content.py`, `I:tests/test_openrig_content.py`, `O:packages/daemon/src/integrations/ihar/content.ts`, `content.test.ts`. Modify managed paths in `O:packages/daemon/src/domain/{queue-repository,session-transport,startup-orchestrator}.ts`, `O:packages/daemon/src/routes/queue.ts`, and registered content collectors found by the bounded persistence audit. Add `I:docs/manual/openrig.md`; extend CLI sanitize dispatch, LLD content contract, and test manifest.

**Interfaces:** Consumes T5 delivery fence and existing ihar handoff commands. Produces `sanitize_task` from section 2.4 and `prepareManagedContent(binding, input): Promise<SanitizedContent>` in the fork. Queue metadata carries canonical topic/subtask/operation/generation/attempt/fingerprint and operational status; no copied native transcript.

- [ ] Before edits, enumerate every managed queue, message, startup-file, inter-agent, event/audit log, collector, and CLI/API ingestion path. Write a path-to-guard table in `O:docs/reference/ihar-integration.md`. Refuse any unguarded entry point for managed participants. Disable raw transcript collectors and broad agent-facing MCP exposure.
- [ ] Add secret/PII sentinels, malformed UTF-8, over-limit bodies, masking failure, and alternative ingestion-path cases. Inspect DB/WAL, files, event output, and error logs. Under protected, no original sentinel may survive; under standard/off, report the absence of masking without claiming PII protection. Metadata remains body-free in both modes.

```python
def test_failed_masking_persists_nothing():
    with content_fixture(masking_failure=True) as f:
        result = f.enqueue("secret-sentinel")
        assert result.exit_code == 3
        assert f.persisted_body_count() == 0
        assert "secret-sentinel" not in f.logs()
```

Define `content_fixture` around a disposable fork queue bridge and injected sanitizer; make raw input unavailable to logging callbacks.
- [ ] Run failing tests. Place sanitization before any durable transaction/event emission. Apply existing sanitized cross-vendor handoff with a new native session; never resume foreign history. Refuse unavailable sanitizer rather than persisting raw text.
- [ ] Document the parent workflow: resolve iwiki binding; record dispatch; launch/deliver; collect outcome/checks; record return; only then transition lifecycle. Reference existing task-ledger/spool helper instead of adding a new writer or copying its implementation. Test the integration's queue metadata and a fixture task-ledger boundary: outage retains completion-pending; replay of the same operation produces no duplicate dispatch/completion request. Do not mutate real iwiki during fixture tests.

```bash
python3 tests/test_openrig_content.py
npm run test -w packages/daemon -- src/integrations/ihar/content.test.ts
python3 tests/test_handoff_build.py
python3 tests/test_handoff_history.py
```

**DoD:** Every managed durable-content path is guarded or refused; sanitized handoff works; metadata is body-free; only the interactive parent writes iwiki; queue completion alone never closes a task.

**Commit after checks:** `feat(openrig): guard content persistence and task linkage`.

### Task 7: protected conformance and closed promotion gate

**Closure:** S4, R2/R6, O3/O4/O9. Measure guarantees through the actual integration.

**Files:** Create `I:lib/python/ihar/integration/conformance.py` and `I:tests/test_openrig_conformance.py`; extend the live runner created in T2 with protected scenarios. Extend `I:lib/cli/{args,check,usage}.sh`, integration command dispatch, `I:lib/python/ihar/integration/openrig.py`, and `O:packages/daemon/src/integrations/ihar/{adapter,route}.ts`. Update LLD conformance inputs and HLD support table only to match measured results. Keep the live runner outside normal test discovery; fixture tests remain in the test manifest.

**Interfaces:** Produces conformance input fingerprint and promotion decision. Add `ihar integration check <request-path> --live` parsing here. The live runner accepts `--scenario`, `--profile`, `--config`, and `--output`; validates explicit disposable roots, operator fixture inputs, and complete pins before launching. A failed/unmeasured scenario exits nonzero and retains a sanitized bounded reason.

- [ ] Add fixture tests for missing, stale, mismatched, unmeasured, and failed evidence; all refuse ordinary protected dispatch before vendor execution. A passing fixture record is insufficient without operator promotion matching the exact evidence digest.
- [ ] Implement a closed test-only conformance admission path reachable only by the explicit live command and approved operator fixture configuration. It must retain all existing ihar protected gates. It cannot promote a catalog or bypass guardian, trust, masking, or MCP policy to acquire evidence.
- [ ] At H1, run actual deny/rewrite execution, unknown gateway route/content refusal, disallowed MCP, environment allowlist, resource immutability, credential ownership, bootstrap/probe/restore bypass, pending native approval, and stale delivery scenarios. Include both vendors and current live binary/hook/fork digests.

```bash
python3 tests/test_openrig_conformance.py
python3 tests/live/openrig_pilot.py --scenario protected-conformance --profile protected --config /tmp/ihar-openrig-pilot/operator.json --output /tmp/ihar-openrig-pilot/protected-evidence.json
```

The absolute `/tmp/ihar-openrig-pilot` paths are disposable fixture locations created by the runner after H1, not existing evidence. The config supplies approved exact models and isolated state roots; it contains references to existing supervised credentials, never copied credential bytes.
- [ ] Run relevant hook/gateway/MCP/guardian/environment regressions. Have a separate integration review inspect security bypasses and evidence validity. Request independent review only through the selected execution workflow; record dispatch/return before any reviewer delegation.
- [ ] At H2, present commands, exit codes, input fingerprints, refusals, and native evidence. Keep protected disabled until explicit promotion. Any input change invalidates promotion; remeasure the affected scenarios without weakening policy.

**DoD:** Actual integration evidence proves deny and rewrite execution for supported vendors; stale inputs close the gate; no independent concurrent Codex owner or implicit approval path appears. H2 is recorded separately from test success.

**Commit after checks:** `feat(openrig): gate protected routes on measured conformance`.

### Task 8: truthful diagnostics and optional pinned delivery

**Closure:** S5, R5/R6, O8/O9. Make support and unknown state visible without making routing mandatory.

**Files:** Extend `I:lib/cli/check.sh`, `I:lib/python/ihar/integration/{openrig,evidence}.py`, and `I:lib/python/ihar/console/sidebar.py` for optional metadata references. Create `I:tests/test_openrig_delivery.py` and `I:manifests/openrig-integration.json` (pin/digest metadata only). Modify `O:docs/reference/ihar-integration.md` and optional build packaging scripts; add managed route fields to existing diagnostic surfaces. Update `I:README.md`, `docs/README.ru.md`, `docs/manual/openrig.md`, HLD/LLD amendments, and test manifest.

**Interfaces:** Consume existing records; expose requested/admitted/vendor-observed values separately, native identity, approval/unknown states, refusal categories, and measured standard/protected support. Missing integration is a normal optional state; it cannot block direct commands.

- [ ] Add fixtures for absent/stopped/disabled OpenRig, incompatible build digest, unknown observed model, pending approval, and mismatched protected evidence. Preserve console cookie/Origin authentication and memory-only terminal behavior.
- [ ] Run failing delivery tests. Add fixed pin metadata for upstream revision, fork commits/patch digest, build digest, Node/tmux prerequisites, and verified contract versions. Verify build compatibility before enabling the module; never patch an active installed tree in place.
- [ ] Implement update/deactivation checks in the optional module: disable new dispatch, inspect owned active/unknown attempts, defer uncertain updates, and stop participants only by explicit owned lifecycle action. Keep vendor state and credentials. Public fork publication or real installation waits for H3.

```bash
python3 tests/test_openrig_delivery.py
python3 tests/test_console.py
bash tests/test_console.sh
bash tests/test_lifecycle.sh
```

**DoD:** Diagnostics never imply an observed model without evidence; standard/protected/unsupported states are distinct; direct CLI works with no OpenRig build/toolchain; disabled routing stops new dispatch without deleting vendor state; live compatibility limits appear in both READMEs.

**Commit after checks:** `feat(openrig): expose measured support and optional build pins`.

### Task 9: integrated pilot, regression evidence, and result reconciliation

**Closure:** S5, R1-R6, O1-O9 and all three intent Done-when criteria.

**Files:** Extend `I:tests/live/openrig_pilot.py` and `I:docs/manual/openrig.md`; reconcile measured HLD/LLD and wiki subsystem/specification pages. Parent alone updates `reference/tasks/openrig-agent-environments` and linked history. Do not revise accepted intent/spec/plan to disguise missing behavior.

**Interfaces:** Consumes all prior interfaces and evidence. Produces an O1-O9 matrix of exact command, scope, exit status, repository revisions, relevant input fingerprints, native evidence references, and expected-versus-observed results.

- [ ] At H1, use separate disposable workspaces for one Claude builder and one Codex reviewer. Demonstrate stable preview, launch, explicit refusal, native resume, sanitized cross-vendor handoff, restart without duplicate launch/completion, approval hold, Codex busy refusal, and parent iwiki dispatch/return evidence.

```bash
python3 tests/live/openrig_pilot.py --scenario acceptance --profile standard --config /tmp/ihar-openrig-pilot/operator.json --output /tmp/ihar-openrig-pilot/acceptance-evidence.json
```

- [ ] Run focused integration tests and affected regressions first. After the final executable state stabilizes, run ihar's full suite once and fork build/lint/full tests once for that unchanged relevant fingerprint. Do not count focused evidence as a full-suite pass.

```bash
bash tests/run.sh
npm run build
npm run lint
npm test
npm run test:ui
```

Run the Bash command from I and npm commands from O. If a check fails, diagnose its narrow failing case before broad reruns. Record environment/dependency pins so matching evidence can be reused. Documentation/ledger edits do not invalidate code evidence.
- [ ] Perform final integration review of cross-repository contract, migration/recovery, content, guardian, and protected promotion. Fix confirmed defects within scope; return material drift to the earliest affected gate. Publish/rebuild code graphs only through supported repository-aware tools, resolve scenario bindings where available, or record graph_unavailable and executable evidence.
- [ ] Update explicit GWT specification pages for the new public contracts with canonical implements/verifies selectors after source symbols exist. Preserve existing scenario IDs; resolve bindings through a ready graph or retain declared selectors with graph_unavailable. Run wiki lint after final parent writes.
- [ ] Run `$check-chain result docs/superpowers/plans/2026-11-05-openrig-agent-environments.md` before branch finishing. Close slices only after their PRs merge. Retain in-progress or completion-pending for unmerged delivery, unapproved protected promotion, or unreplayed spool evidence.

**DoD:** All O1-O9 have real evidence; protected live checks and H2 are complete; unsupported combinations refuse; direct workflows retain their behavior; docs describe measured support; result gate passes; delivery and authoritative ledger closure meet project rules.

**Commit after checks:** `test(openrig): record integrated pilot and compatibility evidence`.

## 5. Verification and review summary

| Risk / requirement | Expected proving evidence | Owner |
|---|---|---|
| Determinism and exact route, O1/O2 | Pure previews equal; stale input refuses; exact native argv, observed fields separately labeled | T1/T3 |
| Native identity and policy, O3/O4 | Positive lineage/session/readiness; zero unmanaged starts; invalid profile exits before native execution | T1/T2/T4 |
| Resume/handoff, O5 | Same-session native resume; new generation/native session for sanitized cross-vendor handoff | T5/T6/T9 |
| Authoritative lifecycle, O6 | Parent dispatch/return and completion evidence; outage completion-pending and replay idempotency | T6/T9 |
| Restart, O7 | Reopened DB and crash matrix; no duplicate launch or event; unknown delivery not resent | T5/T9 |
| Optionality, O8 | No OpenRig installation: direct launch/session/handoff/console tests retain results | T2/T8/T9 |
| Truthful support, O9 | Distinct unsupported/unmeasured/standard/protected diagnostics; H2 tied to exact passing evidence | T7/T8/T9 |

All eight health metrics in intent map to the table above: unmanaged launches T2; substitutions T3; unauthorized writes T4; overlapping Codex owners T1/T5/T7; stale messages T5; duplicate records T5/T6; metadata content T1/T6/T8; direct regressions T8/T9.

Each implementation task records its focused commands, exit status, relevant input fingerprint, changed paths, docs/wiki updates, and outcome in the shared task history. Commands in this plan are future checks, not executed results.

Planning-only validation checks links, numbering, placeholders, contract consistency, requirement coverage, and canonical hashes. No product tests or live compatibility claims are needed for writing this plan. HLD/LLD product text remains unchanged during planning because no shipped behavior changed.
