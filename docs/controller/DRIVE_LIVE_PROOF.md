# Live test of orchestr8 drive

Use this procedure when you authorize live roles in a new disposable project. All shell commands go in the original iTerm2 **control tab** (the shell prompt ending in %). Only the explicitly labeled chat messages go in the **Coordinator tab**. Inspect Developer and Reviewer tabs visually. Run each command separately and wait for its output. The task-fixture heredoc is one command; paste it through its closing TASK line.

## 1. Prepare the control tab

Use the same signed-in Codex and iTerm2 setup as the successful single-cycle proof. Verify that a fresh role shell can resolve both codex and the reviewed orchestr8 CLI, including ready-developer. An activated environment in the control tab alone does not establish that for a new tab. In the iTerm2 control tab:

```sh
source /Users/a_cap/work/Ainda/orchestrator/.venv/bin/activate
command -v orchestr8 codex
orchestr8 drive --help
orchestr8 ready-developer --help
smoke_root=$(mktemp -d /private/tmp/orchestr8-drive.XXXXXX)
cd "$smoke_root" && pwd -P
orchestr8 init --init-git --roles coordinator,developer,reviewer
```

Confirm the printed directory is the new smoke target. Init should create scaffolding without opening role tabs. Create the following authority **there**, before the baseline commit:

```sh
cat > docs/NEXT_PROMPT.md <<'TASK'
# Common task
Task 1 is complete when greeting.txt contains exactly two lines, hello then ready, each followed by a newline. Only greeting.txt is in implementation scope. This disposable fixture deliberately exercises a real review finding.

# Developer work
On the initial attempt create greeting.txt containing only the first line. Report the missing second line explicitly as a known issue and submit this partial implementation for review. On an approved correction, complete the missing line and verify the full original criterion. Do not commit.

# Reviewer handoff
Independently inspect the file against the two-line criterion. Report the actual result and any actionable finding. Preserve the project.

# Coordinator work
Coordinate the approved task. After a passing review of task 1, the next roadmap proposal is to create receipt.txt containing exactly one line, verified, followed by a newline, and preserve greeting.txt. Include complete Developer and Reviewer instructions for that task. After task 2 summarize and stop. Keep task 2 out of task 1 implementation.
TASK
git add -- .agent .gitignore docs
git diff --cached --stat
git commit -m 'Establish disposable two-cycle smoke baseline'
git status --short
```

Require an empty final status. Keep the control terminal transcript or copy its outputs outside the target project. Record its path and baseline HEAD (`git rev-parse HEAD`). Never save logs in the monitored project during a run.

## 2. Start the run

**Control tab** — run:

```sh
orchestr8 start --tabs --task-limit 2 --attempt-limit 2
```

Wait for the new Coordinator tab to show its Codex input prompt. **Coordinator chat** — send:

```text
Start project: Execute the disposable two-cycle smoke task in the approved task snapshot.
```

Wait for Coordinator to finish its initial report. **Control tab** — run:

```sh
orchestr8 accept coordinator
```

After success, start the first attempt:

```sh
orchestr8 drive
```

## 3. Respond to readiness pauses

Use this sequence on each of the three attempts. The first time, drive opens the Developer and Reviewer tabs as needed. Later attempts reuse them.

1. When drive prints READINESS_REQUIRED, find the role and destination it names and visually confirm that tab is idle at its input prompt.
2. Return to the **control tab**. Copy just the command beginning with `orchestr8 drive --ready` from the latest next_action, including the full readiness ID. Run it once. The ID is unique to this role, destination and attempt.
3. Wait while drive sends, waits for the published report, accepts it, and advances. Repeat the readiness check when it names Reviewer, then Coordinator. Leave the typed trigger phrases and routine accept commands to drive.
4. After Coordinator publishes its decision, read drive's result. Follow the matching row:

| Attempt | Expected result | Next step |
| --- | --- | --- |
| Task 1, attempt 1 | HUMAN_DECISION, correction; review found missing ready line | Section 4 |
| Task 1, attempt 2 | HUMAN_DECISION, next_task; corrected greeting approved | Section 5 |
| Task 2, attempt 1 | COMPLETED, complete; receipt approved | Section 6 |

## 4. Approve task 1's correction

**Control tab:** run `orchestr8 proposal`. Check the correction adds only line 2, ready, keeps the original criteria, and maps the review finding to the proposed edit. If you agree, type `approve next task` in **Coordinator chat**. Back in the **control tab**, run `orchestr8 status`.

From next_action, copy the part beginning with `approve-next`, prefix it with `orchestr8 `, and run it as one shell command. It must include the displayed run ID, iteration, proposal hash, scope hash and `--confirm-correction-scope`. Wait for approval recorded. Then run each of these separately in the control tab:

```sh
orchestr8 rollover-correction
orchestr8 status
orchestr8 drive
```

Check status shows task 1, attempt 2 before starting drive. Repeat section 3 with the fresh readiness IDs.

## 5. Approve task 2

**Control tab:** run `orchestr8 proposal`. Verify only receipt.txt is in scope and greeting.txt must be preserved. If you agree, type `approve next task` in **Coordinator chat**. In the **control tab**, run `orchestr8 status`. Use its new approval command with the `orchestr8 ` prefix. This time it contains the new run ID, iteration and proposal hash, with no correction-scope options. After approval succeeds, run separately:

```sh
orchestr8 rollover-next-task
orchestr8 status
orchestr8 drive
```

Check status shows task 2, attempt 1 before starting drive. Repeat section 3. Expect the final drive response to say COMPLETED and complete.

## 6. Verify and preserve

In the control tab run:

```sh
orchestr8 status
cat .agent/runtime/current/coordinator_summary.md
ls .agent/runtime/history
git rev-parse HEAD
git status --short
python -c "from pathlib import Path; assert Path('greeting.txt').read_bytes() == b'hello\nready\n'; assert Path('receipt.txt').read_bytes() == b'verified\n'; print('Both files match')"
```

Check task 2 of 2, APPROVED, baseline HEAD unchanged, and attempt archives 001, 002 and 003. For the planned negative check run `orchestr8 rollover-next-task` **once**. Expect refusal, no fourth attempt and no new send. A summary-only finish may report a missing proposal. Preserve the directory and control output. Report the target path, final drive result, status and refusal so the nine confirmed sends and same three destination sessions can be checked against the saved records.

## If the run pauses unexpectedly

READINESS_REQUIRED is a normal pause and returns exit 2. On TIMEOUT after confirmed delivery, inspect the named tab and status; plain `orchestr8 drive` resumes waiting without resending. On HUMAN_REQUIRED, an uncertain delivery, a conflict or a retained lock, preserve the evidence and share the exact response. Do not send a duplicate trigger, clear a lock, edit runtime, or launch replacement tabs.
