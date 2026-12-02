# Managed-turn guidance review

**Verdict: NOT READY for driver live proof.** The managed Developer path and unmanaged standalone guidance passed. Two Coordinator paths still handle draft evidence differently.

## Workflow context

Both findings occur in `coordinator_review`, after the controller has accepted the Developer report and the Reviewer verdict. The completed attempt already has its Developer and Reviewer evidence. `coordinator_summary.md` belongs to the final Coordinator turn. Its absence cannot tell the operator whether Developer finished or whether Coordinator is working.

The report below distinguishes an **unsent turn with unexpected output** from a **confirmed turn with an unpublished draft**. In the first case, preserve the evidence and investigate. In the second, wait for the final decision.

## 1. Plain trigger can send despite a delivery conflict

**Fixture.** A driver-managed attempt is in `coordinator_review`. There is no recorded Coordinator trigger. `coordinator_proposal.md` exists by itself. The summary, correction scope, final decision, and decision staging file are absent. The fixture placed the draft there deliberately. Its presence does not establish who wrote it or whether any role is currently running.

| Command | Observed result |
| --- | --- |
| `orchestr8 status` | Exit `0`. Reports `delivery_conflict` and advises inspection and evidence preservation. |
| `orchestr8 drive --timeout 0` | Exit `2`. Refuses the unexpected output and sends nothing. |
| `orchestr8 trigger coordinator --ready` | Exit `0`. The fake sender is called once. |

`trigger_view` treats all five Coordinator artifacts as evidence of a conflict before dispatch. The following excerpt wraps the source list for readability. [Status artifact check](../../.agent/orchestrate.py#L1343)

```python
owned = [
    output,
    output.parent / "coordinator_proposal.md",
    output.parent / "correction_scope.json",
    output.parent / "coordinator_decision.json",
    output.parent / ".coordinator-decision.tmp",
]
```

For the same final Coordinator turn, the trigger preflight checks `output` (the summary), the decision, and its staging file. The Coordinator-specific part of that condition is shown below. [Trigger preflight](../../.agent/orchestrate.py#L867)

```python
output = current / "coordinator_summary.md"
coordinator_output_exists = os.path.lexists(output) or (
    os.path.lexists(current / "coordinator_decision.json")
    or os.path.lexists(current / ".coordinator-decision.tmp")
)
```

The trigger check omits the proposal and correction scope. A send can therefore start a Coordinator turn with pre-existing draft evidence already in its output directory.

**Expected behavior.** Use the same managed artifact check in `status`, `drive`, and locked trigger preflight. Cover a proposal-only and a correction-scope-only conflict. Assert that `trigger coordinator --ready` exits `2`, the sender is never called, no dispatch attempt is recorded, and the existing artifacts remain byte-identical. Preserve unmanaged standalone behavior.

## 2. Status replaces publication-wait guidance with proposal inspection

**Fixture.** A driver-managed attempt is in `coordinator_review` with a confirmed Coordinator delivery. The summary and proposal draft exist. The final `coordinator_decision.json` is absent. This is a normal intermediate state while Coordinator is preparing its final publication.

**Observed behavior.** `status` returns `trigger_status: awaiting_publication` alongside `next_action: inspect proposal evidence`. The first field correctly describes a draft that is still arriving. The next action suggests an evidence problem.

The draft inspection branch runs whenever both draft files exist and `trigger_status` differs from `delivery_conflict`. It calls `proposal_identity`, which requires the final decision on a managed attempt. The expected absence of that decision enters the generic error handler and replaces the wait instruction. The following excerpt wraps the condition for readability. [Status branch](../../.agent/orchestrate.py#L1424) · [Managed finality gate](../../.agent/orchestrate.py#L525)

```python
if (
    phase == "coordinator_review"
    and trigger_status != "delivery_conflict"
    and os.path.lexists(current / "coordinator_proposal.md")
    and os.path.lexists(current / "coordinator_summary.md")
):
    # The branch calls proposal_identity to inspect the draft.
    ...
```

**Expected behavior.** Keep the publication-wait next action while the managed turn is `awaiting_publication`. After final publication, validate the decision and show approval guidance only for an eligible, matching proposal. Cover absent and staged decision records, valid final proposals, and genuinely invalid final records.

## Validation from the independent review

- Focused regressions passed **9/9** and `python -m unittest tests.test_orchestrator_safety` passed **164/164**.
- Compilation, affected CLI help checks, and `git diff --check` exited `0`.
- The copied controller and all three installed role instruction files were checked in a disposable project. The managed Developer flow followed the advertised readiness continuation through confirmed fake delivery and final publication, then advanced to Reviewer.
- Both findings were reproduced using disposable fixtures and fake delivery. Source runtime and prior smoke evidence were left untouched.
