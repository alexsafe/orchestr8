# Drive checkpoint — Coordinator dispatch and status recheck

**Verdict: READY FOR LIVE PROOF for the opt-in `drive` checkpoint.** Both findings are closed. Live proof requires separate authorization.

This is the independent recheck of the two findings in the [original managed-turn review](DRIVE_MANAGED_TURN_REVIEW.md). The original report records the behavior before the fixes and remains unchanged.

Both fixtures start in `coordinator_review`. Developer has finished, and the controller has accepted Reviewer’s verdict. The summary and proposal discussed here belong to Coordinator.

## 1. Unsent Coordinator turn with unexpected draft evidence

**Setup.** A driver-managed attempt has no recorded Coordinator delivery. Run one fixture with only `coordinator_proposal.md` present and another with only `correction_scope.json` present. Neither has a Coordinator summary or final decision.

| Check | Before the fix | Recheck |
| --- | --- | --- |
| `orchestr8 status` | `delivery_conflict` | `delivery_conflict`, with guidance to inspect and preserve evidence |
| `orchestr8 drive --timeout 0` | Refused | Exit `2`, zero sends |
| `orchestr8 trigger coordinator --ready` | The proposal-only fixture sent once | Exit `2` for both fixtures, zero sends |
| Evidence after refusal | The reproduced trigger recorded delivery | Controller state, authority, current files, and history remain byte-identical. No Coordinator attempt is recorded. |

The trigger checks the same artifact list as `status` and `drive`. This check runs under the controller lock, before dispatch evidence is written or delivery is attempted. The source excerpt is formatted for readability. [Shared artifact list and locked trigger check](../../.agent/orchestrate.py#L839)

```python
if session.get("driver_managed") is True and any(
    os.path.lexists(path)
    for path in managed_owned_artifacts(current, session, name)
):
    raise RuntimeError(
        "unexpected role output without a confirmed delivery; inspect and preserve evidence"
    )
```

**Manual compatibility.** The unmanaged control permits the existing Coordinator trigger with a preserved proposal-only draft. It sends once and leaves the draft bytes unchanged. [Conflict and manual controls](../../tests/test_orchestrator_safety.py#L590)

## 2. Confirmed Coordinator turn while a proposal is being published

**Setup.** Coordinator delivery is confirmed. The summary and proposed correction are present. The operator checks `status` before publication, during staging, and after the final decision becomes available.

| Final-decision state | `status` result on recheck |
| --- | --- |
| Absent | `awaiting_publication`. “wait for the Coordinator to publish its final decision” |
| Final path present with staging file still present | Same wait guidance |
| Valid published proposal with matching scope | `awaiting_approval`. Displays `approve-next` with the proposal and correction-scope identities. |
| Published proposal hash mismatches the draft | `invalid`. “inspect proposal evidence” |
| Published record contains malformed JSON | `invalid`. “inspect proposal evidence” |

Before the fix, the proposal branch ran as soon as the summary and draft both existed. A missing decision replaced normal wait guidance with “inspect proposal evidence.” The branch now leaves publication-wait guidance intact. The source excerpt is formatted for readability. [Status proposal gate](../../.agent/orchestrate.py#L1431)

```python
if (
    phase == "coordinator_review"
    and trigger_status not in ("delivery_conflict", "awaiting_publication")
    and os.path.lexists(current / "coordinator_proposal.md")
    and os.path.lexists(current / "coordinator_summary.md")
):
    # Inspect proposal identity and finality before showing approval guidance.
    ...
```

The fixture records exactly one Coordinator send and creates no human approval. [Publication sequence regression](../../tests/test_orchestrator_safety.py#L622)

## Validation

| Check | Result |
| --- | --- |
| `python -m unittest tests.test_orchestrator_safety -k unsent_coordinator -k unmanaged_coordinator_trigger -k confirmed_coordinator_drafts -k managed_stage_guidance -k manual_status_retains -k initialized_cli_follows_managed -k drive_cli_waits_for_proposal -k driver_human_required_is` | Exit `0`, 9 passed |
| `python -m unittest tests.test_orchestrator_safety` | Exit `0`, 168 passed |
| `python -m py_compile .agent/orchestrate.py .agent/iterm_probe.py orchestr8.py` | Exit `0` |
| `git diff --check` | Exit `0` |
| `python .agent/orchestrate.py <command> --help` for `drive`, `accept`, `trigger`, `status`, `ready-developer`, `proposal`, `approve-next`, both rollovers, and `stop-proposal` | Exit `0` for each |

All role delivery used disposable fake fixtures. No live roles ran. Source runtime and prior smoke evidence were left untouched.
