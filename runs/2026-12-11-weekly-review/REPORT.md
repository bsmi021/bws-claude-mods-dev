# Weekly Claude Code review: Dec 4 to Dec 11, 2026

## Evidence and limits (read first)

- **Source:** the session list across all environments (about 130 sessions seen, back to Nov 17). Each has a title, status, origin and a last-turn summary written by the session itself.
- **Not read:** transcripts. The session service refused them ("trusted device only"). Findings are therefore inferred from outcomes and end-of-turn summaries, not from watching the work.
- **Not seen:** the list had more pages past Nov 17. The Nov 29 "weekly retrospective" is unreadable too, so the week-over-week comparison uses session outcomes, not that report.
- **Counts are approximate**, tallied by hand from the listing.
- **This repo had no commits after Dec 1.** Its last run folder is 2026-11-09. This week's work was in other repos (the Unreal game and tooling, Transport Fever 3 mods, a website).

## Shape of the week

About 55 sessions started Dec 4 to 11, against about 20 the week before (Nov 27 to Dec 3). Roughly a quarter are short "btw:" side-sessions. The work clusters like this:

| Cluster | Sessions |
|---|---|
| Overworld and landscape (polish, Meadow Forest, Orlansford move, downtown St. Augustine, perf baseline, Synty kit import) | ~15 |
| Unreal tooling (unreal-mcp skills, skill doctor, UE 5.9 support, Python in Unreal, deployed-skills testing) | ~8 |
| Gameplay and AI (Moca pawn AI and attacks, Hobb rebalance, Alrec IK, Anselm abilities, DD2 healer study, gameplay audit) | ~10 |
| Transport Fever 3 mods (delivery drone, messaging mod, mixed consist, conveyor crashes) | ~6 |
| Housekeeping (worktree cleanup, dead-code removal, memory profile) and one-offs (Kindle Wi-Fi, Zillow tour PDF) | ~8 |

## Highlights

1. **Work now lands with proof.** Typical end-of-turn lines this week:
   - "main pushed, fast tier 282/282 passed"
   - "build and 26/26 headless tests passed"
   - "Maps 45/45"
   - "32/32 tests pass"
   - "Hobb test passed headless"

   Nov 17 to 24 sessions more often ended "unverified in game", "nothing pushed" or "committed locally, unpushed".
2. **Big batches finished and merged:**
   - 356 Vikings, 266 Adventure and 477 Farm meshes imported, matching their manifests.
   - Gameplay audit: all 16 Medium and 5 Low findings fixed on main.
   - Dead code removed from TMS Source.
   - Pond nav link live on production (PR 72).
   - Moca pawn AI merged, with a reel.
3. **A coordinator/lane way of working has emerged.** Sessions hand work to each other ("handed to the Meadow Forest session", "coordinator owns the push", "summary handed to the Streetwar testing session"). TASKS.md was cut from 30 open items to 8 in seven ordered steps, with RUNLOG pointing at the next one. This is the kind of structure that lets Claude carry more.
4. **Rules are being saved at the source.** The "PCG-first" rule went to memory. Editor-access instructions were removed from AGENTS.md, skills and hooks (Nov 25). `~/.agents/AGENTS.md` was trimmed from 83 to 49 lines (Nov 18).
5. **Tooling matured.**
   - unreal-mcp, create-toolset and unreal-skill are installed globally, match the repo at 2202b12, and have no shadowing copy.
   - Skills were promoted and rubric-scored on Nov 21 to 22 (84.5, 88.6 and 89.5 out of 100).
   - UE 5.9 support is on a branch.
   - The UWM workspace manager got PR #1 and a release build and daemon swap.
6. **Side-sessions work well as cheap questions.** The conveyor curves, max belt length, cargo research and block-cancel recovery questions each got an answer plus a concrete next step, without disturbing the main session.

## Lowlights and problems

1. **"Done" often stops one step short of shipped.**
   - Not pushed: Nature pack ("push still pending"), the btw Unreal-integration session (commit 2202b12 unpushed), Meadow Forest village pass ("not yet on GitHub, coordinator owns the push"), Lilypond ("committed locally, not pushed").
   - Waiting for you: Unreal MCP skill doctor ("push `ue59-support` and open a PR?") and the plan-pointer commit.
   - About five sessions ended on a yes/no question whose answer was almost certainly yes.
2. **Visual and feel checks are always parked for you.** Examples: "Feel verdict and editor captures parked for you", "rendered feet and slopes not yet checked", glass and water imported as opaque. The Dec 9 blown-out daylight is the same pattern. Nov 26 landed "EV100 9 to 15 kept" and it was only caught by your playtest, then fixed on Dec 9 by raising the floor from EV 9 to about 13.
3. **You are policing the agents.** Five "btw" sessions were supervision, not questions:
   - "Why is this taking so long? Is the model looping?"
   - "What is the agent doing?"
   - "Confirm the primary agent is working within th..."
   - "Why is the main conversation asking about the carpet again?"
   - "Why is Unreal opening with 1 core?"

   They suggest there's no cheap way to see what a long-running session is doing.
4. **A wrong approach cost a rebuild.** The carpet and script-placed trees had to be discarded and redone in PCG with stock routes. The PCG-first rule was written down after the rework, not before.
5. **Session and worktree sprawl.**
   - About 20 leftover worktrees, a stale dashboard row and empty folders.
   - "Stale branches and worktrees left for uwm or you to remove."
   - Duplicate-title sessions (4 "Overworld polish TASKS.md verification", 3 "Wifi scan for Kindle Fire", 2 "Conveyor belt crashes", 2 "Hobb encounter rebalance").
   - A run folder "deleted outside the session".
6. **Cross-session collisions.** "Waystation edits left uncommitted; the leg IK session needs their owner to commit them." One session hit a git "push finishes first" ordering problem.
7. **Autonomy hit a wall at a secrets guard.** The Nov 29 ZIP-password task ended with "run the 4 PowerShell commands, or turn off auto mode or the secrets plugin". Auto mode became the default on Nov 30, so guard-versus-autonomy rules need definition, not workarounds.
8. **Five sessions are blocked on you right now:**
   - Overworld fork: start the live run as the manifest stands, or narrow to tasks 5 to 7?
   - Kindle: reboot to finish Play Store, or try Launcher Hijack?
   - Unreal MCP skill doctor: push `ue59-support` and open a PR?
   - Nature pack: run the overworld `git push`.
   - Block-cancel spec: which moves, how early, can it parry, does the flask stay committed?

## Gaps

- **No shared definition of done.** Some sessions end pushed and tested, others local and unverified.
- **No machine-checkable acceptance for visual work.** Without numbers (luminance range, clearance counts, a screenshot diff) Claude can't judge "blown out" or "looks wrong" itself.
- **No standing authorization for routine git steps**, so pushes and PRs wait on you.
- **No weekly record Claude can compare against.** The Nov 29 retro exists but isn't in a repo, so each review starts from titles.
- **The mods repo went quiet.** If the board and cockpit mods are meant to give you visibility into running sessions, nothing this week used or improved them.

## Improvement vs previous weeks

| Then | Now |
|---|---|
| Nov 17 to 19 "juice" lanes: nearly every session ended "unverified in game" | Headless test tiers with counts, and a stated list of what was not verified |
| Nov 17 to 26: many local-only commits | More sessions end "pushed to main" with test counts |
| Lots of audit and cleanup of prompts and AGENTS.md | The rules now live in memory and a smaller AGENTS.md; sessions cite them |
| Single-threaded sessions | Coordinator/lane handoffs with a TASKS.md queue |
| Environment friction (ports, MCP access, editor lifecycle) | Editor released explicitly, with MCP-first access and deployed skills verified |

Still unchanged: the final feel/visual check rests with you, and so do routine confirmations.

## Recommendations

Ordered by how much responsibility they move to Claude. Each is small, in line with your KISS and goal-backward style.

1. **Write a three-line Definition of Done into global AGENTS.md.** "Done = committed, pushed to a branch, PR open if the repo uses PRs, test count stated, plus one line: *Not verified:* ..." A task that ends unpushed with no *Not verified* line is not done.
2. **Grant standing git authorization in tiers.**
   - *Do and report:* commit, push to your own feature branch, open a PR, run headless tests, remove worktrees the session created.
   - *Do after green tests, then report:* merge to main in repos where you already allow it.
   - *Always ask:* deleting anything you own, killing processes not started by the session, secrets, spending, force-push.

   This removes most of the yes/no endings. Then tune the secrets plugin to the tiers instead of turning it off.
3. **Put numeric acceptance in the finish line.** For lighting: target EV or luminance range at the play profile. For placement: clearance and floating counts. Have Claude capture a screenshot and the numbers before and after. You then review a short batch (images plus pass/fail numbers), not open-ended "feel".
4. **Put forbidden approaches in PLAN.md at the start.** Before work begins, a "do not" line ("PCG with stock routes only, no script-placed actors") would have avoided the carpet rework. Claude should read it first.
5. **Give long sessions a heartbeat.** Each lane session writes a one-line `STATUS` (current step, last action, blocker) to its RUNLOG. A side-session or dashboard reads it. Check whether bws-board or cockpit already does this before building anything.
6. **Make the coordinator's push a command.** One script or slash command lands a lane's branch (merge origin/main, run the fast tier, push). Lane sessions then never wait on "the coordinator owns the push".
7. **Schedule worktree hygiene.** A weekly task lists worktrees and branches that are merged or empty, and removes them after your OK. Same for duplicate-title sessions: name forks "(fork)" or the lane, and archive finished ones.
8. **Commit each retro.** Save this as `runs/<date>-weekly-review/REPORT.md` every week, so next week's comparison is against a file, not titles.
9. **Triage the five blocked sessions first** (list above). The block-cancel spec and the Overworld live-run scope are the two that stall the most downstream work.

## Questions only you can answer (the interview, short form)

1. Which of this week's sessions felt most wasted or most frustrating?
2. Where did you re-explain something Claude should have remembered?
3. What do you still personally do on every task (checking, pushing, playtesting) that you wish you didn't?
4. Are you comfortable with the tiered git authorization above, or is any tier too loose?
5. Is the mods repo still a priority, or did the work move on to the game and Unreal tooling for good?
