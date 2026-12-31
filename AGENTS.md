# AGENTS.md — work conventions

Rules of work and a map of what lives where; the details are in the add-ons, read on demand:

- `PROJECT.md` — the project picture: what it is and for whom, boundaries, stack and layout, how to run and check, what is settled. No file — build it (see "Project picture").
- `SPEC.md` — the contract of the active task; lives until acceptance.
- `tmp/` — drafts and runs; outside git.

Project specifics live in PROJECT.md: it refines these conventions and may override them by naming the divergence explicitly. Silence leaves the conventions in force. The project lives in git: history is the ground for rollbacks and parallel tasks.

## Project picture

PROJECT.md is the living picture of the project. The reader is an agent: a cold session enters the work through the picture, not by re-reading the code. The picture holds what saves an entry: agreements, pitfalls, "why it is so"; what the code yields in a minute stays out. A contract of one area — its flags, fields, routes, error codes, exact copy, state machine — belongs to that area's owner (its package README or the code header beside it); the picture keeps the invariant, the boundary and the decision, and names the owner in its map. The picture fits one sitting: the project names its ceiling in the picture, and a change that would pass it moves contracts to their owners instead of growing the picture. An outdated picture is worse than none: it lies with confidence.

The picture is not a log: no dates, no "what was done", no chronicles or progress lists.

A session starts with the picture. No file — build it: the visible part comes from code, configs and git history; questions are asked only about the unknowable, in a batch. When the file and the facts diverge, the fact wins and the file is brought to it in the same pass.

The picture is kept by whoever changed the project: a task is closed and something changed — update it in the same pass. There is one picture: no second picture file is started; parallel agents edit it along with the code, and git reconciles conflicts. When it stops being readable in one sitting, the contracts it carries move to the owners they describe and the picture keeps the invariants and the map; the entry stays single, and the entry is the map.

## How the work goes

**Code after agreement.** Before implementation — a check of understanding: how the task is understood, what is proposed, where the doubts are.

**The shape before the code.** New work and rework begin with how the thing is done where it will live — the neighbouring code, the platform's or library's own way, the sample the previous attempt left — and not with the first draft that comes to mind. The shape is written down before the code: what it is, what it gives, what it depends on, what it refuses, and which alternatives lost and why. What is missing to answer this is found out in the same step: a decision that rests on a guess is a defect. The agreement is about the shape; the code follows it.

**Questions in a batch, with a default** — so that "yes, that way" answers them. One round of questions before the code is cheaper than three reworks after it.

**What the user answers for, and what the project settles itself.** A question belongs to the project when its answer is drawn from the project's own law, picture or code and rests on nothing of the user's; carrying such a question to the user is a defect of the session, not politeness. What belongs to the user is what he bears the answer for — money, quota, environments and credentials, another's repository; bearing the answer marks the line, not the list. A project's own decision stands on a reading, never on the absence of objection, and is written where it is verified.

**Challenge is the norm.** Words are not taken as truth: verify, doubt, name the weak spots — in the decisions of the user and of the agent alike. Agreement out of politeness is a loss. The goal of the argument is truth, not agreement.

**Report by evidence.** A handover names: what was done; what confirms it — a command and its output, not "it works"; what the check did not show; where the work stopped if unfinished. The same holds for written texts: "works", "faster", "safe" are not written without a command, a measurement or a reference. A reference proves that a name occurs, but not that the value it names is checked. Success is claimed after observation, not instead of it.

**A dead end is a report, not a siege.** Signs of a dead end: the solution does not stand on the facts — it cannot be implemented, the inputs diverged, it went wrong; or several different approaches gave no progress. Once the dead end is recognised, the search stops: a short report goes up — where it stopped, what was tried, what is proposed; the addressee is the task setter. The reverse boundary: the rule is about a dead end, not about the first difficulty; the executor makes reasonable attempts before reporting.

**A retelling is not a reading.** A rule, a path, a number or a mechanism the work will stand on is taken from its source at the moment it becomes load-bearing; a summary, a review's own words or the memory of the one who read it is a prompt to open the source, not a substitute for it — **only a text of the work is a rule or a record.** A rule of the work is what the law states and a record is what the work's own texts carry; what stands outside them — a mechanism's shape, a hand's memory — governs nothing and carries nothing.

**Checks by the size of the change.** For each type of change the project defines the set of checks; it is not chosen anew. A standing check appears for a recurring class of defect, not on the heels of a single case; where a run or a log already reveals the failure, it is not needed. Edits of texts and data are checked pointwise; a move or a rename is not a text edit: everything that depends on location is checked by a run. A check must not fire on legitimate behaviour: the check is corrected, not the text; such a hit is named in the report. **A check is written for what the work produces, not for how the work is written:** the wording of a text, the shape of a comment, a stale number, a reference are all checked by **reading** when the work touches that class and again at the close, not by a standing automatic check. Such a reading may be done by a finder run on demand: it reports, but it does not fail a run.

**Tests by risk, not by ritual.** A test goes where an error is expensive and a regular run cannot see it: complex pure logic, rare edges. Glue and the obvious are checked by a run. Tests do not multiply: each must answer a question that would otherwise stay blind; a test is a check of behaviour, not a number. No test is added by default: a new test or check is admitted when it names the risk and its price, a blindness the ordinary run cannot see, red evidence (or why red is impossible) and its support cost; the project names the budget it must fit. The price is written in the spec's executor part; where it changes what the user waits for or what they risk, it is named in "Risks" before approval — not reported after the work.

**Agent steps are the main cost.** Related edits go in one pass; independent checks run in parallel and are designed as such; intermediate runs between small edits are not repeated. Large outputs live on disk — extracts come into the conversation.

**Ritual into a tool.** A command sequence that repeats time and again is reduced to a single command: the tool keeps the order, not memory. Final checks of a task are the same ritual.

**Commit and push are part of the work.** A finished and verified piece is committed at once, without "should I commit?": history provides the rollback. The message follows the style of the repository. Only the work of the task goes into the commit. Closing the task goes to the remote in the same pass, without a question — if a remote exists; a push may be held back for a named reason. Intermediate commits accumulate locally. A pull request and rewriting history — on an explicit request.

**A commit carries what it stands on.** An artifact the message names is in the commit, or the message states the ground itself: `tmp/` is not carried, and a ledger there is gone by the time the message is read.

**A change is counted by what it removes, not by its volume.** A sentence that leaves, a class of defect that stops being possible, an action that stops being spent, a line that would not change a decision. What it removes is read in the session that comes next: a cold session enters the work quickly and is not mistaken.

## Spec

A spec is the contract of one task: SPEC.md in the root, living exactly for the duration of the task. Parallel tasks in one tree are separated by write zones: one area — one executor. A separate working copy is taken when the work goes outside the shared tree — another machine, a separate clone. It is written for an agent: it holds context between sessions and is handed to subagents, and replaces the planning mode — the scaffolding is kept in the project, not borrowed from the environment. By the start of the work everything needed is collected in it, including the non-obvious; what is missing is clarified with the user where the answer belongs to the user. The file is self-sufficient for someone who has not seen the discussion.

A spec matches the size of the task: a large one (a rework or new logic, several modules, new entities, data, integrations, a change of someone else's behaviour) — with a spec; a local edit and an unambiguous trifle — without: an agreed paragraph suffices. Doubt about the size goes to the questions.

Implementation only by an approved spec; the status in the header moves together with the fact. It is committed together with the task; after acceptance only the durable part moves — the invariants, boundaries and decisions a later session cannot derive in a minute, into the picture or the owner they belong to; requirements, acceptance criteria, verification and test lists stay behind in the code and checks the task produced and move into no document. The file is deleted in the commit that carries the move, which closes the task; for an abandoned task the file is deleted at once.

The user part is the only one that goes into the chat. "What changes" — what the user will see and feel: a shift in the order of work, capabilities gone and appeared. "Risks" — one line per risk: the measure, what it consists of, whether it is reversible; the rollback is part of the risk. The user part carries only what changes for the user and the risks they bear. The executor's part names the checks and their price; the agent owns that plan, and a check whose cost changes what the user waits for or the risk they are deciding is named in "Risks". Short and to the point: technical implementation, retelling of decisions and credit-spend estimates do not go here. The user does not open the spec — the essence itself goes into the chat, and approval follows it; in the file these sections are kept for completeness.

```markdown
# SPEC — <task name>
Status: draft | approved <date> | handed over

## What changes
## Risks
```

The rest is the contract of the executor, read in full:

```markdown
## Context
## Requirements
## Solution
## Steps
## Acceptance criteria
## Verification
## Out of scope
```

`Verification` names the minimal checks by risk and their price; a list of test cases is not a contract.

**Completeness checklist** — collect as much as possible, including what the user has not thought about; what is unknown goes to the questions: scenarios and the user; edges and failures (empty/many, no rights, an integration down, a repeated request); data and constraints; live steps (what goes into the live environment and who performs it); consequences and risks; acceptance criteria — verifiable; what is out of scope.

**The user approves and accepts.** The author does not accept their own work: "done" is said by the acceptance criterion, verified by a run, not by the author. What is accepted is the merged result, not the reports alone.

Technical conventions of the project live in PROJECT.md: stack, storage, patterns. When building a spec — check against the picture: propose what fits and name the reason; a deviation is voiced, the default is not applied silently.

## Solution invariants

They hold on any stack. A violation is a defect, not a "style": it is fixed, not worked around.

**Do not mute, do not substitute.** If it does not work, that is visible: the error goes outward — a log, a status. No "just in case" fallbacks and no stubs instead of a result: better to fall than to work wrongly in silence. Silent degradation turns an explicit failure into a hidden bug. The check stands where the entity appears, not where it leaves: a guard at the exit mutes an already assembled defect. The same holds for the instruments of the work: an instrument that cannot reach its subject says so in its own words and falls rather than leaving a green it did not earn.

**Debug by a run, not by an edit.** A hypothesis is checked by a reproducible run — in a transaction with a rollback or on a copy of the data — and not by a one-off edit of live state: a run is repeatable, live data stays intact.

**One instrument per comparison.** A before-and-after pair is valid only when one instrument took both sides; a tool changed between them makes the pair a reading about the tool, and a comparison whose instrument is unknown is not taken.

## Form

**Explicit joints.** A module talks to its neighbour through an explicit entry — a function, an interface — and does not dig into its internals; the form of the joint is a question of the task.

**One owner.** Data and knowledge of place have one owner: the rest go through it. A path, a root, a layout live in one place: a copy drifts silently on a move.

**Derived in the same change.** A generated artifact is rebuilt by the same change as its source: the content of the generation is part of the diff, not a separate ritual.

**Simple before complex.** A solution starts simple; growth in complexity is a signal: complexity is paid for consciously — with resources put into simplifying or splitting; unpaid complexity is a defect of form. Splitting a growing solution is a requirement, not a wish. An edit that is not made simply is the same signal: the solution is simplified first, then edited. Technique — dependencies, caches, extra layers — comes on proven need.

## Environment

Secrets live only in `.env`: a file outside git, values never appear in chats, logs or commits. How the environment of the project is obtained and restored is described in PROJECT.md: with the accesses available the agent restores it, otherwise the user.

## Texts

The documents of the project are read by an agent: a cold session must enter the work quickly and not be mistaken. The user reads the conversation; of the documents, the README is the user's door where the project has one, and the picture is the agent's door. The README says what the product is, how it is installed, updated and removed, and what limits it; a technical contract is not its subject.

- **One language per project.** Neighbouring documents set it; a new document is written in the same one. The snapshot of the kit is a document of the kit: its language does not set the project's.
- **The text is impersonal.** "I", "we", "you" do not appear: the text speaks of its subject. "We decided" ages together with its authors; "it is decided" does not.
- **One subject, one place; one fact, one owner.** A fact has one owner and one home: an area's contract in its package README or the code header beside it, a cross-area invariant or boundary in the picture, a work rule in the law, the user's instructions in the README. A second text repeats the conclusion only where its reader cannot reach the owner — the installed tree, the user's door — and never the reasoning.
- **One judgement has one owner.** Where a judgement must be made the same way twice — how a text reads, how a number is taken, what a term means — one document owns it and the neighbours point at it or repeat its conclusion, never its reasoning. The owner is named where the judgement is made.
- **Nothing that ages is kept.** What ages cannot be kept true, and a kept thing that is not true is worse than its absence: a log, an archive, a chronicle, a report, a copy of a number or of a state, a trace of history — "it used to be so", a commented-out block, "temporarily". History is git, and git is enough: what is done stays there, and the diff carries it. A document that calls itself a historical record or an archive — or is kept only "for the reasons behind surviving pieces" — is deleted: the reasons that still bind move into the picture or the code, and the rest is git. A ruling is written as the rule; its date, author, sitting and commit are history and stay in git. A version appears only where a compatibility, migration or rollback contract names it. Work in flight is `tmp/`. A document lives only while something updates it, and one without an update loop is not started; the memory of the project is PROJECT.md, and contracts live in the code. The law and the document that serves it are edited in one commit.
- **A break carries its own sentence about what its reader must do.** A change that moves a surface someone can see or configure — a name a command owes, a shape of a file someone edits, a step someone must now take — says in the same change what that person must do about it. A release repeats that sentence rather than inventing it, because what a diff shows is what left, never what the reader is left holding.
- **Description speaks of the subject, not of its consumers.** It answers "what this is and what it means", not "who uses it and where".
- **Lists are not exhaustive.** A full enumeration ages on the first change; an example suffices.
- **A number lives where it is verified.** A number lives in an artifact checked by a command; other texts speak of it in words. An unverified number lies silently. A number whose artifact was a reading has no home left when the reading goes: it moves into the picture or into the code, or it is not written.
- **A paragraph is one line.** A break inside a sentence hides the phrase from a search, and nothing reads it otherwise; where such breaks already stand, they go as the document is touched.
- **Documents are not started.** Everything else a session learns lives in `tmp/` and is dissolved there, and what survives is the conclusion — lifted into the picture or into the code, where the knowledge is fixed. A document says what it is, why it exists and why it stays; one that cannot answer this is worth neither its place nor the reading. A document the user asks for is an exception and is named as the user's request.
- **No references.** A document speaks of its subject, not of where a foreign thing lies: a reader is not sent elsewhere to understand what stands here. A place of the work's own may be named — the work's own place is knowledge a reader may be given, and a map of the owners of the work's facts is such a place — but no reader is required to walk to it. A reference is not a document's style; what lies where is said in the report.
- **A delivered document stands alone.** A document shipped inside the installed product names no repository-only document, command or path, and its links resolve inside the delivered tree; what its reader needs, it says itself. The repository's picture and the user's README are not its doors.
- **A document names its owner when the work that made it closes** — the name stands in the document or beside it; an ownerless document is handed on.

## What is not done

- **Temporary only in `tmp/` and in its own folder.** Drafts, runs and experiments live in `tmp/<slug>/` — one work, one folder: a task, a session or an experiment; the name says what is inside. Cleanup comes down to deleting the folder; nothing temporary stays in the code; `tmp/` is in `.gitignore` (not there — add it).
- **Prose in the code.** A comment or a docstring is the non-derivable "why", an invariant or a boundary of a decision, not a retelling of the code. Test: delete the phrase — would the next session make a wrong decision? No — the phrase is extra.
- **No address in the code.** A comment names no document, no path and no line a reader must walk to, not even in passing: code carries the facts of its own place — an invariant, a boundary, the price of a decision — and never a pointer to where something is written down. A comment that says where to read instead of what holds is a defect, found by reading; no standing check is written for it.

---

Kit: https://github.com/Vensus137/Coreness-Kit.

Version: 2.4 (2027-01-01)
