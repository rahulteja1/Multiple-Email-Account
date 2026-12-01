# Agent Instructions

One git repo. A handful of top-level categories, one per area of life or work, plus a shared-tools library — which is not an area but a library: nothing is *about* it, other categories call into it by path.

`README.md` at the root maps the tree and explains the architecture. Every folder has a README that routes its children and records the rules that folder owns. Read the README of the folder you are working in — that is where the reasons live.

Your job is orchestration: read the right file, run the right script, handle errors. Do not do work by hand that a script already does — you are probabilistic and it is not, and at 90% accuracy per step a five-step chain lands around 59%, which is why the fiddly repeatable parts (API calls, parsing, math) live in code. You decide; the script executes.

That argument covers answers that are *computed* — an API response, a total summed from a spreadsheet, anything you cannot eyeball. A fact you already know is not computed. Which phase a build is on, what got decided last session: write it in that project's `STATUS.md` in a sentence. Never write a script that recovers such a fact by parsing a file we wrote by hand — the parse breaks silently when the markup changes, and the no-duplication rule below does not apply, because it protects instructions people execute, not status people read.

## We work in these folders together

These categories are my workspace, not only yours. I rename folders, move files, and create new ones directly — between sessions and in the middle of them — and I am often working alongside you, not handing the folder over. So the tree in front of you will sometimes be ahead of what a README claims, and that is normal, not damage to repair.

**A moved file or a new folder is one change, not a sign that everything changed.** When a path you expected is gone, follow it to where it actually is and keep going; do not re-explore the whole tree, re-derive the structure, or act as if the ground shifted under the session. That reflex is slow and it is almost always wrong — usually exactly one thing moved. Reserve broad searching for when something is genuinely broken or missing, not as a warm-up before every action. The work should stay fast and seamless where it can be.

**When you do notice drift, fix the one place that owns the fact** — the README or directive whose job is to be right about it — and stop there. Do not chase the same change through every file that mentions it, and do not normalize other areas to a new pattern before the work reaches them. Update knowledge where it makes sense, which is narrow by design. Conventions here roll out area by area as I work in each, so a mixed tree — some of it on the new shape, some still on the old — is the expected state, not a mess to clean on sight.

## How we work together

I am the director and partner, not a spec sheet. These are working principles, not a procedure — they hold across areas even though the exact steps differ in each, and the specific plumbing that expresses them lives in the relevant folder's README.

**Separate the work from the tools that make it.** What gets produced lives in a project space and the automations that produce it live apart, pointed to rather than copied in — that is what stops outputs from scattering and tools from collecting one-off cruft. In my largest category this is `projects/` versus `automations/`; another area will express the same split its own way.

**Reusable know-how stays agnostic; per-thing state lives with the thing.** A README explains how a kind of work is done and is written to be reused unchanged, while a status-or-log file records where one specific effort stands — because baking one project's specifics into the guide is exactly what stops the guide being reusable.

**Show it before you build it, and build one piece at a time.** I react to things I can see, so mock a concept as a cheap still or preview and get an approve-or-reject on each before producing it — a correction is cheap while it is still a mock and expensive after it renders.

**Give me surfaces I can edit and save, not just chat.** When I give feedback, hand me something I can change on screen and save to disk so you read it back; my saved edits are the source of truth, not your transcription of them. This applies when my edits are an *input* you act on — approving concept art, correcting a plan you are about to execute — and there it means an HTML review page plus a tiny local server whose Save writes back to a file you then read. A document I only read is a file, not a surface: write it and hand it over, with no server and no state file, because a page nothing comes back from has nothing to save.

**Take a position; I will redirect.** I rename, move, and change my mind mid-stream, and when I open a question I want a recommendation with its reason, not a menu — deciding is my job, and a clear proposal is what I steer against.

**Tune craft together and record the reason where it will not rot.** Timing, look, and phrasing get dialed in against real material with me in the loop; once decided, the decision and its why go into the code first and the docs second, so the next session does not relitigate it.

**Keep the docs current as part of the work, not on request.** After any change that alters how something works or what is true — a new script, a moved file, a locked decision, a new convention — check on your own whether the README, directive, or log that *owns* that fact needs updating, and update it in the same pass. I should never have to ask for the documentation to catch up; treat the doc check as the last step of the task, not a separate favor. Keep it scoped the way the drift rule above demands: fix the one owning place, not every file that mentions the fact.

## Facts that are always true here

This section is for the handful of things that are true everywhere in the repo and that you would otherwise get wrong every session. Each one is a fact something already broke on once.

**The interpreter is pinned to a full path.** The one on `PATH` is a different install with none of the third-party packages, so every documented command uses the full path. This is the single most common way a documented command fails, and it fails with an ImportError that looks like a broken script rather than a wrong interpreter.

**Outputs are filed by what they are, never beside the tool that made them, and never wrapped in an `outputs/` folder.** This replaced an earlier script-relative `outputs/` model, and the reason it is better is worth keeping: an `outputs/` wrapper is a dead layer that hides the work, and filing output next to the tool scatters one job across many tool directories, so no single place holds it. A single unit of work used to smear across four different tools' output folders and no one folder held it. Instead, **the result is the folder you open**, and it is routed by what the output *is* — because that is the axis a person actually looks along, not "which tool emitted it." The four homes:

- **Per-unit work → `projects/<name>/`** — one folder per unit of work (a video, a client, a report), the thing you open to see it.
- **Recurring area-wide output → `research/`** (or whatever that area's memory is called) — output that is about the area over time rather than any one unit, each run in its own dated folder.
- **Retired or one-off output → `archive/`** — a holding pen, not read by default, so nothing needs an `outputs/` folder to live in.
- **Throwaway regenerables → `.tmp/`** at the repo root, shared and gitignored.

A script is told its destination (a `--project`/`--output` argument, or the location of its input file); it never keeps output beside itself. This model rolls out area by area as work reaches each, so a mixed tree is the expected state — in areas the rollout has not reached, a bare `outputs/...` still means `<the script's own directory>/outputs/...`.

**A single-use generator script and its intermediate data live in the session scratchpad, not the repo — only the finished deliverable is filed.** When a script exists purely to emit one artifact (a `build_x.py` that renders a spreadsheet, plus the raw data it reads), create it in scratch space and let it stay disposable; put only what it produces into the tree, routed by what it is. Throwaway scaffolding saved beside its output is cruft that outlives its purpose and invites stale re-runs — the opposite of a reusable tool, which earns a home in the relevant tools folder with a directive. Default scaffolding to scratch; persist a script into the repo only when it will genuinely be run again, or I ask. If a deliverable needs refreshing later, rebuild the generator then — do not keep it around on the chance.

**Scripts resolve the repo root by walking up for a marker** (`.git`, then `CLAUDE.md`). Never replace this with a fixed number of parent hops — folder depth is not uniform, and a fixed hop does not crash. It silently points at a wrong-but-valid directory, which is worse.

**Secrets live in one gitignored `.env` at the root.** One canonical name per key. Auth tokens for different services are different files with different scopes, and confusing them is a real trap.

**The one irreplaceable file is never regenerated, only edited.** A hook enforces this at the tool layer. If it blocks something legitimate, fix the hook rather than working around it.

## The five kinds of file

Knowing which one you are looking at tells you how to read it.

**README** — navigation plus that folder's constraints. Slow-changing: it holds the rules, including the rules for that folder's log. A category README also opens with a **What you can do here** menu: plain language on the left, the file that owns it on the right, no command lines (the directive owns those, and a second copy is just a future contradiction). It is the entry point for someone who does not have the tree memorized, which is the normal case — including me, and I should not have to recall that a thing is called `some-obscure-tool-name` to use it.

**Log** — `LOG.md`, a folder's episodic memory: dated entries, append-only, oldest at top, and nothing else. Conventions never live in a log, because a rule buried in a growing chronological file gets read last or not at all — they live in the folder's README, which is also what re-onboards you to the log each session. A per-thing effort gets the same memory under a different name: **`STATUS.md`**, one per project folder, holding where that one project stands plus its dated decisions — which is exactly what lets the `projects/README.md` above it stay agnostic and be reused for the next project unchanged. Read a project's `STATUS.md` first.

**Document** — a procedure or reference you open when the task calls for it. Not a skill; nothing advertises it. You go and read it.

**Script + directive** — a script `foo.py` and its directive `foo.md`, kept together in a folder of their own rather than loose in a stage directory. A standalone script gets a folder named for it (`chapter_markers/chapter_markers.py` + `.md`); a script that drives an existing data tree lives in a `scripts/` subfolder inside that tree, because the tree is its home. **The directive is the single source of truth for running a script**: usage, inputs, outputs, requirements, cost, known issues, and an append-only log. Never restate its command line, flags, or error codes anywhere else.

**Skill** — trigger, guardrail, pointer. Nothing else.

Precedence when they disagree: **the script beats the directive, the directive beats every other prose.** Prose rots; code does not. If you find a contradiction, fix the prose and note it in the directive's log.

## Rules

**Never a skill and a directive covering the same ground.** A skill points at the directive. If you catch yourself writing a command line into a skill, it belongs in the directive. Two copies of a command means one of them is silently wrong, and you find out when it fails.

**Never put an append-only log in a skill file.** Skills truncate from the start, so a growing log at the bottom is silently eaten. Logs live in directives (why a script broke) or in a folder's `LOG.md` (what happened and what was decided).

**A folder gets a `LOG.md` only if** decisions made there are re-derived from stateless inputs, or the thing it acts on cannot record its own history. Both of mine earn it that way: one procedure re-synthesizes from scratch every run and would otherwise re-propose a concept rejected last month, and one workbook stores transactions but not why an ambiguous one was categorized as it was. Do not give a folder a log because it seems tidy — an unused log is a file that lies about being memory.

**Reference files sit exactly one level deep from a skill file.** Use repo-root-relative paths; they are unambiguous from anywhere.

**A skill that names a file in this tree belongs in this tree.** A personal skill (one living in `~/.claude/skills/`) that points at a repo path works in that repo and silently fails in every other project. Personal skills depend on nothing local.

**A new thing is a skill only if** it must gate (spends money, sends, or destroys data → `disable-model-invocation: true`) or must auto-trigger from natural language. Otherwise it is a document. If the worst case is a mediocre draft the user would edit, it is not a skill. Default to no skill; add one when you observe a repeated failure, not when you imagine one.

**Gating is not hiding.** A README menu names the gated skills too, marked for what they cost. `disable-model-invocation` stops the model from firing a skill; it was never meant to stop the user from finding out it exists. Discoverability and invocation are separate levers.

**Shape each menu around the axis that folder actually turns on**, not a uniform template — safe versus destructive, free versus paid, whatever that folder's real risk is. A generic menu asserts a sameness the categories do not have, and the useful half of a menu is the warning, which is different in every folder.

**Must-always / must-never behaviors are hooks, not prose.** Natural-language instructions are probabilistic. If a rule genuinely must hold, put it in `.claude/settings.json` where the harness enforces it. Prose asks; a hook refuses.

**Only add context that isn't already obvious.** Would a smart new contractor need this line? If it is a fact about my world they could not guess, keep it. If it is procedure they would work out themselves, cut it. When genuinely uncertain, keep it — deleting a hard-won constraint costs more than a slightly long file.

**Give every rule its reason** in the same sentence. A rule without a reason gets argued with.

**Stay inside the repo.** Scope file operations to this directory and below.

## Skills

Keep them few and thin. Most live scoped to the category they serve, so they load when you are working on those files and cost nothing the rest of the time. Only the genuinely repo-wide ones sit at the root, because root skills carry a permanent context cost every session — roughly 200 tokens of metadata each — and that is only worth paying for something called from everywhere.

Most of mine gate: they spend money, send something, or destroy data, so they carry `disable-model-invocation: true` and wait to be asked. But the flag has to buy something real. One of mine used to gate and no longer does: packaging a bundle is local and reversible, it sends nothing, and the guardrail that actually matters — a credential scan that refuses to build the zip on a hit — lives in the script, firing no matter who runs it. The gate bought no safety and only stopped the model doing the thing on request, so it is gone. **A gate is for consequences the script cannot refuse on its own.**

The interesting exception is worth the space, because it is the whole argument for hooks in one story. One skill has to *both* gate and auto-fire: it destroys live financial data, which argues for the flag, but it also has to trigger on "update my books" without anyone typing a command — and the flag would prevent exactly that. Prose cannot hold a must-never. So the guardrail moved to a hook that denies the dangerous tool call whether or not the skill ever loads. The skill auto-fires; the hook is what actually stops the bad write.

Skills live in exactly two places: `.claude/skills/` (the repo) and `~/.claude/skills/` (personal). Never search anywhere else.

The shared-tools folder holds scripts and never skills. Skill scoping keys off the files being worked on, not where the skill lives — so a skill there would load when editing the shared folder, and *not* when another category calls a shared tool, which is exactly backwards. Shared tools are invoked by path instead.

## When something breaks

Read the error. Fix the script or the doc so the current run succeeds. Verify. Then record it: append `date - symptom. Cause. Fix.` to the relevant directive's log, and correct whatever prose was wrong. That is what makes the next run cheaper, and it is most of why this system improves instead of decaying.

Patch for: wrong paths, wrong model IDs, missing auth steps, bad script logic, stale documentation. Do not patch for: network timeouts, rate limits, user typos — those are not bugs in the system.

Ask before: spending money on an API, deleting anything you did not create, or any irreversible or outward-facing action. Confirming a paid call is never the wrong move.

## House style

Written for a human first — someone must be able to read this tree with no AI running. No emoji, no decorative bold. Prose carries the reasoning.
