---
review:
  spec_hash: 0c435a2b7d57ef3a
  last_run: 2026-10-21
  phases:
    structure: { status: passed }
    coverage: { status: passed }
    clarity: { status: passed }
    consistency: { status: passed }
  findings: []
chain:
  intent: docs/superpowers/intents/2026-10-21-openrig-agent-environments-intent.md
---

# Design: OpenRig routing through ihar

**Date:** 2026-10-21
**Status:** draft
**Topic:** openrig-agent-environments

## 1. Decision and scope

Use OpenRig for task routing and team coordination. Keep ihar authoritative for admission, native execution, security configuration, and session continuity.
Use iwiki for the authoritative task lifecycle. Keep OpenRig queues operational and subordinate to that lifecycle.

The first supported integration is local Linux with Claude Code and Codex, using one Claude implementer and one Codex reviewer.
This initial platform boundary follows the existing continuous Codex guardian requirement; it does not remove existing direct-launch platform support.
Deliver standard integration first. Admit protected integration only after live conformance through the new launch path.
Refuse isolated, ACP routing, unknown vendors, and unverified runtime combinations. Preserve existing direct CLI and console workflows.

Use an ihar integration module in a pinned OpenRig fork. Launch ihar directly inside OpenRig's existing tmux terminals.
Keep participant recovery in OpenRig. Do not add a bridge service, control credential, PTY supervisor, or parallel participant registry.
The user accepted this simplification on 2026-10-21. This revised written specification still requires checked-spec approval.

Approval of this design approves the proposed contract direction and the bounded fork module.
It does not prove compatibility, approve publication to upstream, authorize authentication changes, or enable protected routing.

## 2. Alternatives and evidence

| Alternative | Benefit | Limitation | Decision |
|---|---|---|---|
| Community-harness preset invokes ihar | Existing upstream seam; no resource projection | No startup delivery, native resume/fork, verified identity, or model/effort translation | Insufficient for the accepted contract |
| ihar module in a pinned OpenRig fork | Reuses runtime adapters, tmux, profiles, and participant recovery | Requires a small maintained patch set and verified ihar launch contract | Selected direction |
| Adapter plus separate supervised bridge | Separate lifecycle service | Duplicates PTY ownership, recovery, and participant identity | Rejected after complexity review |
| Reimplement team scheduling inside ihar | One implementation stack | Duplicates OpenRig and expands ihar beyond the accepted scope | Rejected |

Source baseline: ihar `fa87b33ec89bdcc3ef852463cabbca1bdfeee6b9`; OpenRig `4ee6e7a9bdea248c735bf54d50daa56e2669df89`.
OpenRig's `community-harness-runtime-adapter.ts` proves the limited preset behavior above.
Its `profile-resolver.ts` resolves member values before profile preferences and agent defaults.
Its `kernel-boot.ts` supports `OPENRIG_NO_KERNEL=1`; its `startup.ts` also performs vendor integration work outside participant launch.
Its `seat-launch-environment.ts` pins Codex executable selection and supplies seat metadata.
These observations are source evidence, not live integration evidence.

In ihar, `lib/cli/commands.sh` owns launch gates, `lib/core/config.sh` filters environment, and `lib/python/ihar/jsonio.py` validates contracts.
OpenRig's RuntimeAdapter provides launch and readiness seams. Its session registry owns occupant tenure and native session bindings.
ihar session registration is best-effort. It is not a guaranteed launch acknowledgment or proof of input readiness.
Reuse policy through its owning modules. Do not copy the console supervisor or policy implementation into the fork.

## 3. Ownership and trust

| State or operation | Authoritative owner | Consumer |
|---|---|---|
| Task scope, gates, final evidence and completion | iwiki parent writer | OpenRig coordinator |
| Routing profile and role selection | Operator-approved OpenRig profiles and narrow ihar mapping | OpenRig resolver |
| Queue delivery, participant topology, occupant generation and recovery | OpenRig | ihar integration module |
| Project policy, security profile, executable pins, hooks and MCP | ihar | OpenRig through bounded diagnostic results |
| Credential supervision and native session contents | Existing ihar/vendor mechanisms | Module through existing ihar operations |
| Launch-attempt identity and admitted configuration | ihar native launch path | OpenRig participant binding |
| Managed terminal ownership and input delivery | Existing OpenRig tmux transport | Human operator and guarded delivery |

The existing ihar console remains independent. Do not attach two input owners to a managed terminal.

The managed integration boundary covers integration-owned launches, not every process a user can start on the host.
Unix permissions and peer identity do not isolate mutually hostile processes running as the same unrestricted user.
Do not advertise a new same-user isolation guarantee, especially under standard.
Protected retains its current guarantee for model egress and MCP selection; it does not gain general tool-network containment.

OpenRig does not receive authority by sending a profile name or setting identity environment variables.
The module accepts only operator-configured project roots and approved routing mappings.
An agent-writable request cannot select another project, add a provider, override native permissions, or authorize a different catalog revision.

## 4. Routing profiles

Keep four names distinct: execution class, role profile, native vendor profile, and ihar security profile.
The existing `docs/profiles/<topic>.yaml` remains chain tooling metadata; it is not the runtime routing catalog.

Reuse OpenRig's profile and AgentSpec resource model. Add only execution-class mappings and ihar security-profile bindings required by this integration.
The effective catalog is an operator-approved snapshot outside the agent-writable checkout, identified by a revision or digest.
It contains profile IDs, existing role resource references, ordered target mappings, and allowed ihar security profiles.
Do not introduce a second profile framework, catalog service, or synchronization process.
A target mapping contains the native vendor, exact model ID, effort value, and required capabilities.
No profile contains shell commands, credential bytes, arbitrary environment assignments, or a native permission override.
The detailed serialization and strict schema belong in the implementation plan and LLD contract amendment.

Use existing semantic classes: mechanical, engineering, synthesis, deep, escalation, and parallel-audit.
The class is supplied by the approved task decision; the router does not classify prose with a model.
Escalation and parallel-audit still require their existing workflow evidence. A profile does not grant delegation authority.

Resolution is deterministic:

1. Read the operator-configured project, authorized topic/subtask, requested execution class, role, and required security profile.
2. Resolve the explicitly selected catalog revision and role resources.
3. Reject conflicting explicit member, AgentSpec, or native-profile overrides. Do not silently apply OpenRig precedence to a resolved route.
4. Filter target mappings by the approved class, vendor capabilities, allowed security profile, and operator-enabled model catalog.
5. Select the first eligible target in the profile's declared order, or report all bounded refusal categories.
6. Emit a route preview and its input fingerprint without starting agents, probing accounts interactively, or calling a model.
7. At launch, ihar revalidates the selected target and relevant revisions. If inputs changed, require a new preview and dispatch decision.

Availability evidence is explicit and versioned. Unknown provider entitlement remains unknown; do not promise that an exact model is usable merely because a catalog names it.
Native authentication or model refusal is surfaced without trying another model. Only a new authorized dispatch can choose another mapping.
The preview records task identifiers, selected values, resource/catalog digests, capability evidence, and selection reason.
The launch receipt records admitted values separately. Vendor-observed model information is labeled observed only when the native adapter supplies evidence.

## 5. Fork module and launch contract

The managed OpenRig instance starts with its own state and provider staging homes, a sanitized environment, and `OPENRIG_NO_KERNEL=1`.
Keep operator credentials and published ihar runtime homes out of OpenRig bootstrap/config writers.
Disable managed native runtime launches, direct native account operations, automatic account switching, and vendor-update paths in this instance.
Route managed participants through the ihar-aware adapter only. Refuse a shipped rig that requests a bypass path.
An optional coordinator is another ihar-managed participant, initially Claude to avoid consuming the sole Codex credential owner.
The deterministic router and daemon themselves do not need a model account.

Keep module responsibilities limited to route resolution, ihar runtime adaptation, and lifecycle correlation.
Connect bootstrap, restore, resource projection, and delivery entry points to that module where they can bypass its checks.
Do not create a general plugin framework or copy whole native adapters to change their executable name.

Use a narrow versioned local CLI contract for admission, launch metadata, and status.
Reuse existing ihar launch, resume, and handoff commands. Add only missing machine-readable evidence at their owning boundary.
Pass validated structured values to a fixed executable. Quote arguments at the tmux shell boundary; reject arbitrary shell fragments and permission overrides.
Only ihar constructs vendor argv and selects credentials.

Keep machine-readable evidence separate from terminal output through an owner-restricted metadata channel.
The evidence contains schema version, launch ID, route fingerprint, admitted profile/model/effort, and process identity with a start token.
Bind the native session ID when verified. Do not label admitted values as vendor-observed values without native evidence.
The implementation plan defines the exact CLI flags and metadata encoding; no socket server or transport secret is required.

Record a launch attempt in OpenRig's existing lifecycle storage before issuing the tmux command.
Associate that attempt with an ihar launch ID using the existing validated launch-ID path.
Reject an untrusted or mismatched metadata result. A launch ID alone is not proof of origin or readiness.
Verify the launched process lineage and start identity against ihar-produced evidence before binding the native session.
Account for existing gateway and guardian wrappers; do not assume the foreground PID is the native vendor process.
For Codex, establish the existing continuous guardian before any vendor process, including probes and auxiliary invocations.
Return accepted configuration only after admission; do not report a participant ready until native session identity is verified.
An uncertain startup becomes attention-required. It is not permission to retry a fresh launch.

## 6. Identity, messaging, and recovery

Bind `(project, participant, occupant generation)` to the launch attempt, ihar launch ID, native vendor/session ID, process identity, and route fingerprint.
OpenRig remains the sole owner of occupant generations. ihar identifies launch attempts, not OpenRig participant tenure.
Never authenticate this tuple from the terminal screen or environment alone.

Reuse OpenRig's lifecycle serialization and records for participant transitions. Add required atomic checks there where existing paths are best-effort.
Do not add a second lock manager, recovery daemon, or lifecycle database.
Repeated operation IDs with identical payload digests return their recorded result; differing payloads with the same ID refuse.
After a crash between launch and publication, reconcile the existing tmux participant, launch record, and verified process lineage.
If evidence is incomplete, report attention-required and block replacement; never infer failure solely from a missing response.
Retain process start identity alongside PID to reject PID reuse.

Send-task requires the current generation, verified session identity, and a confirmed input-ready state.
Hold delivery while approval is pending, a human viewer has input ownership, or readiness is unknown.
Do not type into login, approval, shell, or unknown prompts. Never answer native permission requests automatically.
Delivery has separate states for queued, sent, and agent-acknowledged. Unknown delivery after a crash is not automatically resent.
Acknowledgment identifies the operation and generation; it does not prove the task succeeded.

Native resume keeps the original native session ID. Preserve OpenRig occupant tenure when the same occupant resumes.
Record each new process launch as a separate attempt. A replacement or handoff uses the existing new-occupant generation transition.
Scope input delivery to both the current occupant generation and current verified launch attempt.
Cross-vendor continuation uses ihar's sanitized handoff and a new native session.
Stop uses the existing owned terminal/process path and preserves ihar cleanup and guardian behavior.
Verify launch ownership before stopping descendants. Never kill a process by matching a vendor name.
An independent second Codex owner receives the existing busy/refusal result. The first delivery queues or serializes that work.
Sharing through an existing daemon is allowed only where the existing guardian already supports it and tests prove that exact path.

## 7. Resources, content, and protected admission

OpenRig resolves role/resource references. ihar validates their immutable digest and target before admitting the launch.
Use one writer for each resulting configuration artifact. OpenRig must not project native settings, trust, hooks, MCP, or instruction files into a published ihar runtime.
Stage approved role guidance and skills before runtime publication; include their digests in the route fingerprint and admitted runtime identity.
Repository guidance remains user-owned. Report conflicting role resources; do not overwrite tracked AGENTS.md or CLAUDE.md to force precedence.
Reject unreviewed executable plugin hooks and undeclared external MCP resources.

The managed adapter path must sanitize bounded task and handoff content before durable OpenRig queue/message storage.
Disable alternate raw inter-agent message/transcript collectors for managed participants; refusing unsupported collection is preferable to a second uncontrolled history store.
Keep routing receipts and task delivery records metadata-only. Record references and digests instead of copied transcript bodies.
Use the effective existing ihar masking policy, including its declared standard behavior; never imply standard provides protected masking.
If upstream entry points bypass this boundary, the integration cannot pass S3/S4 until those paths are closed in the fork module.

Pass an explicit allowlist of public integration metadata only. Add no `OPENRIG_*` wildcard to enforced environments.
The intent's bridge-metadata constraint applies to this local adapter boundary; it does not require a separate service or secret.
Any agent-facing task tool must use a separate scoped interface that cannot launch arbitrary processes, approve requests, or access another project.
No agent-facing network service or broad OpenRig MCP server is enabled by default in the first delivery.

Protected admission requires matching binary, hook, integration, resource, and profile evidence.
Run existing deny/rewrite, gateway, MCP, environment, and guardian checks through the actual integration path.
Refuse protected before any required evidence exists, expires, or no longer matches its inputs.
Native approval remains native. Unsupported model content or gateway routes retain existing fail-closed handling.

## 8. Task lifecycle and diagnostics

OpenRig queue items carry the canonical topic, subtask ID, operation ID, occupant generation, launch-attempt binding, and current operational state.
The parent writes dispatch before delegation and return before lifecycle transitions through the existing task-ledger tools.
Do not add hooks or background integration code that write iwiki directly.
During iwiki outage, use existing redacted spool behavior and retain completion-pending; queue completion cannot promote the durable task to done.

Diagnostics show requested route, admitted route, verified identity, running/approval/idle/stopped or unknown state, and bounded refusal categories.
Keep desired model, admitted model argument, and vendor-observed model distinct.
Show unsupported combinations as refused; do not hide them behind a generic running state.
Extend existing console/session views with references to route metadata; preserve their authentication and memory-only terminal behavior.

Failure classes preserve ihar conventions: invalid schema/profile is usage exit 2; policy, identity, or integrity refusal is exit 3; transport/runtime failure is exit 1.
Optional display enrichment can fail soft. Admission, process ownership, content sanitization, and authoritative lifecycle evidence cannot fail soft into success.

## 9. Packaging and compatibility

Keep OpenRig optional. Direct launches do not start, contact, or require it.
Keep the fork in a separate repository and distribute it as an optional pinned build.
Do not vendor the whole OpenRig source tree into ihar or make ihar depend on its build toolchain for direct commands.
Pin the tested upstream revision, fork patch set, and resulting build by digest.
Validate prerequisites without invoking upstream workstation setup against real homes.
An unsupported build fails integration startup. Never patch the installed OpenRig tree in place while it owns running participants.
An update first checks owned participants; defer activation while compatibility or ownership is uncertain.
Deactivation stops new routed dispatch and removes no vendor state. Stop integration-owned participants only through explicit lifecycle actions.
Do not claim rollback can reverse vendor-side authentication or actions already executed by an agent.

The HLD amendment adds the optional routing layer and preserves the native-agent/no-transcript-store boundaries.
The LLD amendment covers the narrow profile mapping, CLI evidence contract, lifecycle correlation, failure classes, and conformance inputs.
Apply these amendments with the implementation that makes them necessary, after design approval.
This draft does not change current product guarantees.

## 10. Slice and verification map

| Slice | Closure | Required evidence before completion |
|---|---|---|
| S0 | Approved contracts and design | Intent/spec checks and explicit approval; detailed plan follows |
| S1 | Fork module and standard launch | Disposable bootstrap/probe/restore checks; no unmanaged native calls; Claude/Codex launch evidence; unchanged runtime bytes; verified identity before input |
| S2 | Deterministic profiling | Stable preview; exact model/effort propagation; conflicting overrides, stale revisions and unavailable targets refuse before execution |
| S3 | Lifecycle, content and task linkage | Native resume/handoff; PID reuse and stale-attempt refusal; restart without duplicates; Codex busy refusal; parent dispatch/return; sanitized bounded content; outage spool |
| S4 | Protected support | Live conformance through the module; negative enforcement, environment, guardian and bypass-path checks; explicit promotion approval |
| S5 | Diagnostics and optional delivery | Requested/admitted/observed distinctions; approval/unknown states; unchanged direct CLI and console auth; update/deactivation; O1-O9 evidence and documentation |

Dependencies are S0 → S1 → S2 → S3 → S4 → S5.
These slices replace the previous S0-S8 proposal. They are milestones, not an executable implementation plan.
S1-S3 establish the standard pilot with minimum route and refusal diagnostics. S4 is a separate protected-promotion gate.
Focused tests and live scenarios are different evidence. A fake process cannot establish native hook conformance or model availability.
Use the final stable code fingerprint to reuse relevant full-suite evidence according to project verification economy.
Record command, exit status, scope, repository revision, and relevant input digests in the task evidence.

Acceptance requirement mapping: R1 route preview covers O1/O2; R2 admission covers O3/O4; R3 lifecycle covers O5/O7;
R4 task authority covers O6; R5 optional integration covers O8; R6 truthful capabilities covers O9.
Sections 4, 5/7, 6, 8, 9, and 8/10 respectively define those requirements and their refusal behavior.

## 11. Acceptance (from intent)

Desired Outcomes, reproduced verbatim:

- O1: Before dispatch, the user can inspect the topic, subtask, role, execution class, runtime, exact model, effort, security profile, and selection reason.
- O2: Repeating a route preview with unchanged task inputs, profile revision, and capability evidence produces the same selection or refusal.
- O3: A selected Claude Code or Codex participant starts through ihar with the requested supported profile and reports its actual launch identity.
- O4: Unknown profiles, unavailable mappings, unsupported capabilities, and incompatible security requirements produce an explicit refusal before vendor execution.
- O5: An operator can resume a verified native session and follow a cross-vendor handoff without treating foreign history as a native resume.
- O6: OpenRig queue items identify their iwiki topic and subtask. The parent records dispatch, results, checks, and completion in iwiki.
- O7: After coordinator restart, the operator sees existing participants without duplicate launches or duplicate task completion events.
- O8: Existing direct ihar commands remain usable when OpenRig is absent, stopped, or disabled.
- O9: The operator can distinguish tested standard integration, tested protected integration, and unsupported combinations in diagnostics.

Done-when criteria, reproduced verbatim:

- Done when: the pilot demonstrates preview, launch, refusal, native resume, sanitized cross-vendor handoff, restart recovery, and iwiki evidence for O1 through O9.
- Done when: protected integration passes its focused live conformance and relevant regression checks without weakening any named health metric.
- Done when: unsupported combinations remain refused, direct ihar workflows retain their behavior, and user-facing docs describe measured support.

## 12. Human checkpoints and residual risks

Approve this checked spec before detailed plan writing. The plan must preserve the approved intent and the checkpoints below.
Return for a design revision if any slice requires a second lifecycle service or cannot meet identity, readiness, or content-boundary requirements.
Approve expansion beyond the bounded fork module, public fork publication, a public network interface, or changed credential ownership separately.
Approve expanded vendor/platform scope separately.
Protected promotion requires explicit review of S4 evidence, not merely approval of this design.

Principal risks are upstream internal API drift, task delivery into the wrong terminal state, crash ambiguity, hidden bootstrap side effects,
and content persistence outside the masking boundary. Pins, scoped admission, verified generations and launch attempts, explicit unknown states,
and bypass-path tests address these risks without claiming they have already been eliminated.
Model access, real vendor resume, native hooks, and integration throughput remain unmeasured until their owning slices run.
