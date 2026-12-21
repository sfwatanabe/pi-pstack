# Build an internal skill stack without installing packages

Start with a task your team has had to redo. Suppose someone fixed a retry bug, all the tests passed, and the next release still sent four requests instead of three. The suite never counted requests. What would you want the next person, or their coding assistant, to do differently?

Write that down before choosing tools. You can build a small version of pstack with Markdown files in an internal repository, an approved editor, and the checks your team already runs. If your organization permits a coding assistant, give it the same instructions. No package install, external service, or automatic skill discovery is required.

## Why pstack works this way

A stack is a set of instructions with rules for deciding which ones apply. In pstack, [Poteto Mode](../skills/poteto-mode/SKILL.md#playbooks) matches a request to a playbook. A playbook orders the work. A skill teaches one operation. A principle tells you how to judge a decision, even when the procedure changes.

```mermaid
flowchart TD
    Request[What does the requester want?] --> Route{Choose a playbook}
    Route -->|Explain retries| Read[Investigation: trace the call path]
    Route -->|Fix extra retries| Fix[Bug fix: reproduce before editing]
    Read --> Evidence[Show evidence for the claim]
    Fix --> Evidence
    Evidence -->|Explanation| Trace[Cite the branch that allows attempt four]
    Evidence -->|Fix| Count[Show request counts before and after]
```

The same topic leads to different work. Routing by intent keeps an explanation read-only. The [bug-fix playbook](../skills/poteto-mode/playbooks/bug-fix.md) puts reproduction before the fix so you can tell whether the check would have caught the defect. The [prove-it-works principle](../skills/principle-prove-it-works/SKILL.md) applies to both paths, but the evidence differs.

Keeping these instructions separate lets you change how to count requests without rewriting every playbook. It also lets a reader open only the procedure they need. The cost is another file to find and maintain. Keep a step in its playbook until you can name a second use or a good reason to test it separately.

## Outline the first workflow

Ask a maintainer to fill in the right column for one real task. Use an approved, sanitized example. Resolve disagreements about expected behavior before writing instructions.

| Decision | Example answer |
| --- | --- |
| What request starts the work? What sounds similar but is out of scope? | Fix an extra retry. A question about retry behavior needs an explanation only. |
| Which source defines correct behavior? | The service contract allows three attempts total, including the first request. |
| What inputs and access are required? | A local checkout, the contract, a fake transport, and the existing test runner. No production traffic. |
| What may the operator change? | Local code and tests. Stop before publishing. The repository owner controls release approval. |
| What would disprove the fix? | The fake records a fourth request on repeated timeouts, or a second request after success. |
| What does the reviewer need? | The diff, exact checks run, observed counts, and anything still unverified. |
| Who maintains these instructions? | The service team updates the example when the retry contract or test runner changes. |

## Set up the hierarchy

Start with the entry file and one playbook. The tree shows how to split out reusable parts as the stack grows. These are example paths in **your** repository, not paths that a tool has to recognize.

```text
team-guide/
├── START.md                    Entry point: scope, permissions, routing
├── playbooks/
│   └── fix-a-bug.md            Ordered steps and stop conditions
├── principles/
│   └── verify-the-claim.md     What counts as evidence across tasks
├── skills/
│   └── count-attempts/
│       └── SKILL.md            Procedure for one observable behavior
└── examples/
    └── retry-timeout.md        Sanitized input and expected observations
```

1. In `START.md`, state which tools and data are allowed, who approves external actions, and when to stop. Add one route: "For a reported defect and a request to fix it, read `playbooks/fix-a-bug.md`. For an explanation, stay read-only. If intent is unclear, ask before editing."
2. In `playbooks/fix-a-bug.md`, name the expected behavior, reproduce the failure, make the smallest relevant change, repeat the same check, and hand the diff to a reviewer. If the fixture is misconfigured, correct it and retry once. If evidence is unavailable or the failure still won't reproduce, report what you tried and stop. Link the counting skill at the reproduction step for retry defects.
3. In `principles/verify-the-claim.md`, write the shared rule: "Measure what the request names. A passing suite alone cannot establish how many requests went out." Link it from the playbook's verification step.
4. Put local test details in the skill. Save a worked case in `examples/retry-timeout.md` so a new teammate can check their interpretation without a live service.

Repository permissions and required reviews must enforce access limits. Markdown can explain a boundary but cannot enforce it. If a procedure conflicts with organizational policy, stop and ask the policy owner. Never send restricted code or logs to an unapproved model.

## Write one skill someone else can run

Here is a starting `skills/count-attempts/SKILL.md`. Replace the test runner instructions with your team's exact approved command and fixture location before handing it off.

```markdown
# Count outbound attempts

Use when checking a retry limit. Do not use against a live endpoint.
Inputs: the attempt limit, a local fake transport, and the focused retry test.

1. Express the limit as total attempts. Three attempts means three sends. Three retries
   means four sends including the first. Stop if the contract is unclear.
2. In one test, make every send time out. Assert that sends equal the total attempts.
3. In another, use a fresh fake and make the first send succeed. Assert exactly one send.
4. Run both tests before editing production code. Confirm the timeout test fails on the
   extra send and the success test passes. Otherwise stop and investigate the fixture.
5. After the fix, rerun both tests. Require both to pass. Keep them in the suite.

Return the command, expected and observed counts for each case, and any missing evidence.
If the fake cannot record sends, report the gap. Do not infer sends from log lines.
```

To run this manually, open `START.md` and follow its links or paths. With an approved assistant, point it at the entry file explicitly. If it cannot read files, supply only the permitted text for the selected path. Keep a checklist in the task record if the assistant has no task tracker. A teammate can review the diff without a second agent.

## Test the stack before adding more skills

```mermaid
flowchart LR
    Case[Replay a known defect] --> Before{Check catches it?}
    Before -->|First fixture error| Revise[Correct fixture and retry once]
    Revise --> Case
    Before -->|Missing evidence or no reproduction| Stop[Stop and report the gap]
    Before -->|Yes| Change[Apply the fix and rerun]
    Change --> After{Contract met?}
    After -->|No| Change
    After -->|Yes| Review[Hand evidence to a reviewer]
```

Give a teammate the entry file and a known broken revision without coaching them. For the retry example, their handoff should look like this. These numbers illustrate the expected record, not results from this repository.

| Fake response | Expected sends | Before | After |
| --- | ---: | ---: | ---: |
| Always times out | 3 | 4 | 3 |
| Succeeds immediately | 1 | 1 | 1 |

Now try two requests that should stop short of a patch. Ask "Why did it send four requests?" and check that no files change. Remove the fake transport and ask for a fix. The operator should report missing evidence rather than call a live service.

When a trial fails, change the instruction that led to the mistake. A mistaken edit belongs in the routing rule. A count of retries instead of total attempts belongs in the skill. Replay the same case after the edit. Add another playbook when a recurring task needs a different sequence, not every time a new bug arrives.
