# Swarm-ready handoff

Repository: `Kitkitkittt/duck-kernel-simulator`. Contract: `swarm-ready/v1`. Source inspection: 2026-11-23.
Default branch: `master`. Inspected base: [3bf2f8a2e06e](https://github.com/Kitkitkittt/duck-kernel-simulator/commit/3bf2f8a2e06e9dd8d65218ecd54bf2edbf29aa88).

**Status: documented; runtime qualification is unverified.** This file defines an agent workflow. It does not install a shell command, enroll the repository in a scheduler, certify test success, or activate VMs. Follow the current user task and existing repository instructions; retain prior authorization within its actual scope.

## Invoke

Give the working agent this prompt:

```text
swarm ready: <one measurable repository objective>
Read SWARM_READY.md and the applicable AGENTS.md. Continue the current owned
work or ready issue, establish the baseline and acceptance check, then prepare
a bounded worker handoff. Use existing authorized tools and capacity. Report
what is documented, implemented, tested, and observed separately.
```

If a `swarm-ready` skill is installed, load it. Otherwise execute the documented workflow directly. Treat the phrase as an agent instruction unless the installed CLI explicitly advertises it. Inspect help/version before using optional command adapters.

## Repository starting point

Read: [README.md](README.md).

Continue an existing approved issue or a clearly scoped user objective after inspecting the source map below. If none is selected, return the smallest useful improvement and its verifier as the handoff; do not begin a portfolio-wide rewrite.

Start with one writer. Add workers only for disjoint changes or independent experiments whose results can be checked separately. Keep shared interfaces and final integration with one owner.

The base above is an inspection snapshot, not a permanent working branch. Refresh the actual target branch, current issues, incumbent worker and applicable nested instructions before editing. Preserve unrelated changes and upstream/fork boundaries.

## Upstream-first changes

1. **Inspect inward first.** Trace the affected entry point, its configuration and existing checks before looking outside the fork. At `c092fcaf2476b33214807f17cc9bdfa56232db34`, the [dispatcher](judge/judged.cc) reads and claims jobs in MySQL, then passes the solution ID, runner ID and judge home to the [judge client](judge_client/judge_client.cc), with an optional debug argument. For similarity work, start with the client's `get_sim` and the [vendored SIM source](sim/sim_3_01/sim.c). The client refers to `sim.sh`, but the wrapper is not tracked here.
2. **Compare outward and choose one path.** Search with public terms only; never send nonpublic code, logs, credentials or data to external search. The [pinned HUSTOJ dispatcher](https://github.com/zhblue/hustoj/blob/9582d44c9bf99de8e4c082fbc4f2a42e0c5d3328/trunk/core/judged/judged.cc#L688-L702) can fetch jobs over HTTP or from Redis as well as MySQL; this fork's fetch and claim paths are MySQL-only. Keep the existing MySQL-to-client path: it already meets the local queue and client argument contract, while adding a transport or replacing the dispatcher would add integration and verification work without a demonstrated need. Use HUSTOJ as a reference and prefer a supported upstream fix that fits the local contract over a parallel implementation.
3. **Check licenses by component.** The local dispatcher and client headers declare GNU GPL version 2 or later (`GPL-2.0-or-later`), as do the pinned [HUSTOJ dispatcher](https://github.com/zhblue/hustoj/blob/9582d44c9bf99de8e4c082fbc4f2a42e0c5d3328/trunk/core/judged/judged.cc#L1-L21) and [client](https://github.com/zhblue/hustoj/blob/9582d44c9bf99de8e4c082fbc4f2a42e0c5d3328/trunk/core/judge_client/judge_client.cc#L1-L24) headers. [SIM's tracked license](sim/sim_3_01/LICENSE.txt), copyright Dick Grune (1986, 2007), has BSD 3-Clause terms: retain the copyright, conditions and disclaimer in source redistributions, reproduce them in the materials accompanying binary redistributions, and honor the non-endorsement clause. These findings are component-specific. Record the exact source and revision, the fit decision, the applicable license and notices, and any local delta. Reuse code only under compatible terms.
4. **Fix the cause.** For an authorized behavior fix, reproduce and attribute the original failure before editing. Check the affected upstream version for a supported remedy. Retain or add a repeatable check that fails for the original behavior on the baseline and passes on the exact candidate under independent verification. If using a temporary workaround, verify the failure is prevented in its stated scope and record when to remove it. For docs-only changes, check byte scope, links and whitespace; do not install, start a service or submit a job. These checks do not establish runtime readiness.

## Execution logic

1. **Recover context.** Read the current issue, work order and last evidence-backed handoff. Keep useful work and the active worker. Record source commit, unresolved criteria and the next action; avoid repeating completed investigation.
2. **Define success.** State one outcome, baseline, target, changed paths, verification command and expected result. Keep acceptance criteria and reference data fixed unless the user changes the requirement.
3. **Bound the attempt.** Reuse the existing owner/task/attempt identities, action scope, resource limits, time/cost budget and retry allowance. Do not demand a new user-written permission receipt for already authorized work. If a real capability or grant is missing, name the exact blocked action and continue independent work.
4. **Partition only useful work.** Use one writer per branch/worktree and non-overlapping change scope. Reuse the existing task ledger and dependency graph. Reserve verification capacity before adding workers; avoid recursive worker growth and duplicate coordinators.
5. **Implement and measure.** Make the smallest coherent change. Use differential checks when a trusted reference exists, and deterministic failure simulation when it materially improves reproduction. Record the seed/configuration and counterexamples. Do not weaken tests, rewrite baselines or hide pre-existing failures to claim success.
6. **Verify and integrate.** Verify the exact returned commit independently in a clean environment. Recheck the final integrated revision when changes interact. Follow existing review, merge and deployment rules; a green worker report alone cannot override them. Use the narrowest checks that resolve a concrete risk.
7. **Checkpoint and finish.** Save candidate SHA, evidence, measured outcome, remaining blockers and a precise next action before context/lease expiry. Reconcile lost or duplicate completions before retrying. Release only the run's owned resources after preserving evidence. Stop when the requested outcome is met or a concrete blocker prevents the next required action.

## Verification starting point

No executable acceptance command was established by this bounded source inspection. Read `README.md` and record the narrowest existing check before implementation. Do not invent a `test` command or infer that the repository has no tests from this gap. For a documentation-only task, check links, factual source anchors and whitespace; do not build unrelated application code.

## Required handoff result

Return a concise record with `repository`, `objective`, `issue_or_work_order`, `base_sha`, `candidate_sha`, `owner`, `task_id`, `attempt_id`, `worker/session`, `branch/worktree`, `changed_paths`, `environment`, `resource/budget limits`, `acceptance`, `commands_and_results`, `evidence_refs`, `known_failures`, `blocker_owner`, `next_action`, and `cleanup_status`. Use null/unknown when a field is unavailable; never manufacture evidence or authority.

Keep documentation readiness, command availability, source tests, live environment qualification and accepted outcome as separate states. Count verified outcomes, regressions, elapsed time, cost and human interventions. Commits, lines, tokens and worker count describe activity only.
