---
name: spec-campaigns
description: Turn a structured draft into reviewed, sliced, background-built code with work(action="spec") - replaces the manual plan-then-review-then-mason loop for multi-slice work.
keywords: [spec, work graph, draft, work spec, refire, slices, mason dispatch, epic, pipeline]
---

# Spec campaigns: write a draft, the system builds it

The spec pipeline automates the middle of `plan -> review -> slice -> dispatch -> merge`:
you write a structured draft and merge the results; the machinery does everything between.
Everything goes through the `work` tool; `athena` is only for verdicts.

## When to use which surface
- **Spec campaign** (`work(action="spec")`): buildable work that will take 2+ mason slices
  (features, subsystems, multi-file refactors). The pipeline reviews the draft
  adversarially, slices it, and builds slices in the background.
- **Plain `athena(prompt)`**: verdicts - design reviews, audits, diagnoses. Never builds.
- **Single mason** (`work(action="run", prompt="<whole brief>", iq=70, eq=30)`): one bounded
  edit that needs no review rounds. EQ is optional and defaults to 0. Long briefs stay
  inline; a definite refused launch saves the brief and names its path.

## The flow
1. Write a Markdown draft under `.cortexkit/prefrontal/drafts/`. Include front matter
   with a human-readable `title:`, then these five level-2 headings, spelled exactly as
   shown (the separators differ, and the validator refuses any other spelling):
   ```markdown
   ## intent
   ## constraints
   ## acceptance sketch
   ## non-goals
   ## open_questions
   ```
   Resolve live questions before firing.
   The front matter may name `root` (another registered root of this project) and
   `integration_ref` (a git ref that must already resolve; slices and evidence use its tip),
   and `append_only_files: [mutations.toml]`: repo-relative files every slice may only append
   rows to (each joins every slice's fence without serializing slices; add `<path> merge=union`
   to .gitattributes to avoid end-of-file conflicts).
   To give slice workers another repository's file at a pinned commit, put a citation on its
   own line in a draft section: `commons at 8ebc492: test-vectors/llm-runner-v1/session-ref.json`
   (paths relative to that repository, a trailing `/` for a directory, full commit ids preferred;
   the sibling must be registered in the workspace). Prefrontal freezes the bytes into each slice's
   evidence manifest.
   Git-ignored files the slices must read (designs and research under `.cortexkit/internal-docs/`,
   pictures, prototype sources) go in front matter `evidence: { include: [...] }`, files or
   directories. They are frozen at fire and every slice gets them in its evidence folder. Don't
   rely on naming them in a section: the spec rounds may rewrite the section and drop the path.
2. Fire it: `work(action="spec", draft="<absolute path to the draft>")`. No `draft:` prefix,
   no athena call.
3. The pipeline runs on its own: clarify (it may ask YOU questions; answer them with
   `work(action="prompt", id="<campaign id>", prompt="<answer>")` - they gate progress) ->
   adversarial spec rounds -> slice plan -> work-graph mint -> auto-dispatch of masons
   slice by slice as dependencies clear.
4. Per delivered slice: review with `work(action="show", id=..., delivery="full")`
   (verification code first, worker claims last and unverified), read the tests cold,
   merge to your branch, then
   `work(action="settle", id=..., merged_ref=<sha or ref>, score=N)`. Settling
   advances the graph. Score the initial delivery, not the revised result.
   `work(action="reject", id=..., score=N, notes="<why>")` rejects bad work (0-49);
   `work(action="discard", id=..., notes="<why>")` is unscored.
5. Watch progress: `work(action="show", id="<campaign id>")` for the campaign's phase,
   owner-loop state and readiness, or `work(action="list", id="<campaign id>")` for slices, including delivered,
   blocked, failed and strike-cancelled slices. Plain `work(action="list")` shows active
   work and asks with IDs that `prompt` accepts.

## Refire and recovery

For a failed campaign with a nonempty stored fold, a `rounds: 0` refire is itself the owner's fold-and-mint decision. Prefrontal records the firing session and time, applies the refire's chair rulings, and regenerates the slice plan without panel review. No prior owner-loop answer is needed. If no folded spec exists, write or repair a structured draft and call `work(action="spec", draft="<absolute path to the draft>")` without the campaign id. A missing stored aggregator route needs a `rounds: 1` refire instead. The `mint: owner` candidate-review gate is unchanged.
- Refire a terminal or operator-parked campaign with `work(action="spec", id="ct_...")`.
  Optional `prompt` holds inline chair rulings. Its closed front-matter block accepts
  `rounds` (0 regenerates a slice plan without panel review), `integration_ref` and the
  one-line flow form `evidence: { include: [...] }`. `rounds` is refire-only: a fresh
  draft refuses it, so there is no zero-round fresh fire. A fresh draft that needs no
  review uses `rounds_cap: 1` plus `mint: owner`, then parks and refires with `rounds: 0`
  if the one round raises findings an earlier audit already settled:
  ```text
  work(action="spec", id="ct_...", prompt="---\nrounds: 0\nintegration_ref: main\nevidence: { include: [packages/auth/src/, docs/contract.md:10-40] }\n---\nR1 The current draft /abs/path/draft.md is normative.")
- Rulings go inline, `work(action="spec", id="ct_...", prompt="<front matter + rulings>")`,
  or in a file, `work(action="spec", id="ct_...", prompt_file="<absolute path>")`. The file
  must be inside the campaign's repository (`.cortexkit/prefrontal/prompts/` works); a file
  outside it, such as one in `/tmp`, is refused. Use a file for large replacement sections.
  The tool saves an inline prompt to a rulings file there itself. `work(action="spec")` takes
  exactly one of `draft` or `id`, and a `draft` fire takes no `prompt_file`. A revised draft
  fired fresh with `work(action="spec", draft=...)` closes the parked campaign on the same
  draft as superseded and re-runs review (put `rounds_cap: 1` and `mint: owner` in its front
  matter). The refire reply and
  `work(action="show", id="ct_...")` name the evidence list in force and its source: check the
  count there before the round runs.
- Without front matter, the whole prompt is rulings text. Omitted rounds uses the normal
  panel cap. `rounds: 0` is refused when the campaign is parked because findings lack
  detail ("mint-only cannot repair the review"): use `rounds: 1` there, so one review
  round restores the missing detail before the mint. An evidence list adds to the
  inherited list; to replace it, write `evidence: { replace: true, include: [...] }`
  (`include: []` with `replace: true` clears it). The refire reply counts what was added
  and removed;
  a prompt holding only front matter records no ruling. Unknown keys, block-form evidence
  and malformed values refuse before launch.
- `mint: owner` in draft or refire front matter (default `mint: auto`) holds every mint for
  an explicit owner decision, `rounds: 0` included. The setting persists across refires
  unless overridden. Before you answer "fold and mint", read the owner-loop report: it shows the
  corrected fold, the candidate slice fences and the resolved integration pin. It is written to
  `<repo>/.cortexkit/prefrontal/task-outputs/consult-<ct id>/owner-loop-round-<N>.md` (until
  `work show` names it for parked campaigns, look there directly).
- The refire reply's `evidence:` line names the list and integration ref (or source pin);
  `work(action="show", id="ct_...")` shows the new campaign's evidence in force. Nothing compares that list
  with a draft your rulings call normative: copy the new draft's includes when changing it.
- Ruling application is fail-closed on every refire, including zero rounds: if applying
  rulings errors or a guard refuses it, the campaign parks before panel review or planning,
  and `work(action="show", id="ct_...")` names the failed guard. Fix the rulings and refire again.
- Every ruling must settle or change section text. A ruling that only steers process ("this
  round checks X") changes no section, and the application pass refuses it, which parks the
  whole refire. Put process in front matter (`rounds`) or leave it out.
- To replace a whole section on purpose, give it its own numbered ruling with a
  `replace-section` JSON fence (members `section` and `text`). Prefrontal installs the text byte-for-byte with no model rewrite,
  and the shrink guard does not apply to it (the 100,000-byte fold ceiling still does, and
  nothing shows the fold's current size yet, so keep replacements no longer than the text
  they replace when the fold is near the ceiling):
  ````markdown
  #### R26. Replace section constraints verbatim

  ```replace-section
  {"section":"constraints","text":"The complete replacement body.\nKeep every intended clause here.\n"}
  ```
  ````
  `section` is the canonical section key and `text` is the whole body as a JSON string, so
  escape newlines, quotes and backslashes. An unknown section, the chair-rulings section,
  malformed JSON or an oversized fold parks the campaign. A replaced section is sealed for the
  whole ruling pass: the model pass may not rewrite it, so an ordinary ruling that targets a
  replaced section never lands there. Fold every correction for that section into its
  replacement body. Put ordinary prose instructions for other sections in separate rulings;
  they keep the shrink guard. The later replacement wins.
- To change a few words without resending a section, use a `replace-span` fence:
  `{"section":"constraints","old":"exact old text","new":"replacement","occurrence":2}`.
  `old` is matched literally against the section as earlier edits left it; `new` may be empty.
  Without `occurrence`, `old` must match exactly once. `occurrence` (counted from 1) picks
  one of several matches. No match, several matches with no `occurrence`, or an `occurrence`
  past the count refuses `replace_section_occurrence` with the count, and nothing changes.
- To add text at the end of a section, use an `append-section` fence:
  `{"section":"constraints","text":"New clause."}`. Prefrontal adds a blank line, then the text.
- All three fences take a canonical section key (never the chair-rulings section), accept no
  other members, and need the JSON on its own lines between the opening and closing fence.
- Revive a stalled worker with `work(action="prompt", id=...)`; omit text only when no ask
  is pending, or pass `prompt` to answer or steer. Launch fresh only when resume is impossible.
- Re-arm a strike-cancelled slice with `work(action="run", id="<slice id>")` and nothing else.
  Other campaign slices cannot be retried with a new brief. `work(action="cancel", id=...)`
  stops a slice and its dependent workers; a campaign ID also stops its controller.

## Gotchas
- Fire and refire fetch the integration ref's upstream and fast-forward it when it is only behind (the reply names old and new SHA). A diverged ref, uncommitted tracked changes in its checkout, or an in-progress merge or rebase there refuses and names the command to run.
- Fences that cover a whole directory are written `dir/` (`dir/**` is accepted and normalized). A bare prose glob is still refused as a fence citation.
- Mint refuses a slice plan in which two slices with no dependency path between them have overlapping fences, and names the overlapping paths. Fence each slice to the files and module folders it creates or edits, never a whole crate or a shared `tests/` folder. Two slices that must edit the same path need a dependency between them. Shared registration points (module lists, `tests/it/main.rs`) belong to one slice, usually the last.
- Owner asks use the campaign ID; worker asks use the item ID. An ask on an older execution
  is answered with that execution's `bg_` ID, named by `show`.
- Default settlement verifies containment and never merges for you. Standalone work can
  instead use `unintegrated=true` with `notes` and no merge ref, or partial settlement with
  `left_out`/`merged_with_changes`, `notes` and `merged_ref`; campaign slices accept the same
  partial form, and their merged ref must be on the campaign integration branch.
- Verify leaves that gate on merged refs need the merge recorded:
  `work(action="stamp", id=<verify leaf>, merged_ref=<merged sha>)`.
- The draft is the spec's source of truth. Evidence can include absolute paths in other
  registered roots of the same workspace, but keep contracts the build depends on in the repo.
