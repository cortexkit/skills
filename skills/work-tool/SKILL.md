---
name: work-tool
description: Exact rules of the work tool beyond its short description - retries and continuation, provider refusals, campaign re-arms and addenda, partial and cancelled-slice settles, restamps after history rewrites, and checkout options.
keywords: [work tool, retry, continue_from, re-arm, addendum, settle, partial settle, left_out, merged_with_changes, restamp, commit_map, rescore, stamp, integrate, unblock, retry_refused_provider, attach, allow_paths, sibling]
---

# The work tool in detail

The tool's own description covers the everyday calls. This page holds the rules you need only now and then. A refusal always names its remedy, so read it before you look here.

## Retrying an item

`run` with an open item's id retries its original brief. A `prompt` on the retry is appended as an addendum, and `iq` defaults to the last demand. An id-only retry re-sends an undelivered brief unchanged.

Whether a retry continues the previous attempt or starts fresh:
- **Continues:** an attempt that ended in error, failure or interruption; a completed attempt whose latest declaration is blocked with no commit (a commitless report); and attempts stopped automatically (`output_contract_missing`, `declared_uncommitted`, `provider_quota_exhausted`, stalled).
- **Starts fresh:** an attempt you or an unknown cause cancelled (its files are preserved), and an ordinary completed or rejected attempt. Exception: a completed delivery whose commit is still only on its task branch continues from its tip with the original review base. A delivery already in the integration ref starts fresh.
- **Continue on purpose:** `continue_from=<bg_ id>` continues that execution's saved work, even one you cancelled. Only heads hosted on a runner can use it. On a plugin host, cancelling ends the conversation and keeps only the files, under `refs/alfonso/reclaimed/<bg_ id>`.
- **Base on a retry:** a `base` starts fresh from that base (which becomes the review base) when the attempt made no commits past its dispatch base. When it did, the call is refused with `retry_base_ignored_with_commits`.
- A settled or discarded item is finished, and `run` refuses its id. Mint a new item with `run`, `prompt` and `iq`.

The reply's first line names the decision (continue or fresh), the previous execution and its declaration, the preserved tip or ref, the review base and any skipped paths.

To unstick a held worker, try `resume` or `prompt` before `cancel`.

## Provider policy refusals

A provider that refuses on policy grounds is excluded from the item's retries. To allow it again for one execution, retry with `retry_refused_provider: true` and a new, nonblank `prompt`. That prompt replaces the original brief. The execution records who allowed each provider again and when. A new refusal is recorded as usual.

## Checkout options on run

- `base`: the commit or branch the worker starts from. Name it explicitly; don't write "on top of origin/main" in the brief.
- `root`: an absolute registered project root, for multi-root projects.
- `file_fence`: the paths the worker may change; a trailing `/` includes new files.
- `allow_paths`: absolute paths outside the repository to pre-approve, `mode` read (default) or write. `sibling: true` must name a separate top-level checkout; remote build jobs get it read-only. Credential and module-data folders can't be approved; the refusal names the rule. Retries keep the last list unless you send a new one.
- `attach`: git-ignored files in the repository to copy into the checkout (tracked files are already there). At most 20 files, 64 MiB each and 128 MiB per launch, shared with internal documents the brief names. Retries keep the last list unless you send a new one.
- `service_tier`: `standard`, `fast` or `ultrafast`, only when the user asks; faster tiers use quota several times faster.
- `model`: leave it unset so routing picks the cheapest adequate model. Pin `provider/model` or `provider/model:variant` only when the user names one or a refusal asks for a pin. A pin is admitted or refused, never substituted.

## Campaigns

- **Fire and refire:** `spec` with an absolute `draft` path fires a campaign. `spec` with the campaign id refires it; add `draft` to replace its stored sections word for word. Rulings go in `prompt`, or in `prompt_file` (an absolute path, read at refire). Front matter details: knowhow `spec-campaigns`.
- **Model per slice:** a draft's or refire's front matter may set `model`, `iq` and `eq` for every implementation slice. Before a slice's first dispatch, the owner may also set them with `prompt` on that slice.
- **Addenda on pending slices:** `prompt` on a pending slice with no live execution and no open slice question stores an addendum; only the campaign owner may. Addenda add up in order, show in `work show`, and follow the brief at every dispatch, re-arms included. They override brief lines they contradict. A slice with a live or delivered execution is steered like any worker.
- **Re-arm:** `run` with a slice id re-arms an owner-cancelled, strike-cancelled or infrastructure-failed slice while the campaign is open. It may carry `prompt` (a retry addendum), `continue_from` (an execution of that slice), or `model`, `iq` and `eq` for the next dispatch. It records a re-arm event and names the restored slices. Slices cancelled by your cascade return to pending with their original dependencies. Closed campaigns refuse with a refire remedy; only the owner can re-arm.
- **Integration branch:** a campaign lands on one branch. Set `integration_ref` in the draft, or change it with `integrate` (campaign id plus an existing local branch, never a SHA). Changing it requires every settled slice's merged ref to be on the new branch. Every settle must land there, and dependent slices start at its tip.
- **File-overlap waits:** a slice also waits for an earlier slice whose file fence overlaps its own; `work show` lists each such wait. `unblock` with a slice id drops those waits and keeps the plan's own dependencies. Owner only, before the slice starts.
- `pause` and `resume` with a campaign id hold and continue the whole campaign.

## Settling

- **Normal:** `settle` with `score` (0-100) and `merged_ref` checks that the delivery is contained in that ref; it doesn't merge. Score the first delivery.
- **Partial:** name `left_out` (delivered paths that aren't at `merged_ref`) and `merged_with_changes` (paths you merged by hand); `notes` are required. Every other delivered path must be contained. `left_out` may also name internal documents (under `.cortexkit/internal-docs/` or `.cortexkit/scripts/`) that settle should not copy to the main checkout; those alone never make a settle partial.
- **Not merged:** `unintegrated: true` with `notes` and no `merged_ref`.
- **Unscored:** `unscored: true` with `notes` settles merged work whose first delivery can't be judged any more. Routing learns nothing from it.
- **Cancelled campaign slice done elsewhere:** the owner settles it with `merged_ref` and `notes`. With `replaced_by` naming another item, that item's delivery must be contained at `merged_ref`; without it, the completion is recorded as owner-attested. The cancelled worker is never scored.
- **Which delivery:** the latest delivering execution is the delivery. When empty failed or cancelled retries follow several commit deliveries, `show` and `settle` by item refuse and name them; use a `bg_` id to pick one.

## Correcting a settled record

- `stamp` records a `merged_ref`. `restamp` corrects it, with `notes`.
- `restamp` on an item can also record it as accepted without merging (`unintegrated: true`) or merged at a ref, with `merged_with_changes` and `left_out`. The score stays; the correction shows in the item's history.
- `restamp` with a campaign id moves every settled slice to one squashed commit. Every slice must be finished, and only the owner may do it.
- After a history rewrite: `restamp` with `root` and `commit_map` (git filter-repo's commit-map file) moves every settled item you own in that repository whose commit the map names to its rewritten commit. A commit the map drops, or a new commit no local branch reaches, records the item as accepted without merging. Items whose commit the map doesn't name are left alone and listed under `notInMap`; items whose commit a local branch still holds are `alreadyCurrent`. Running the same map again changes nothing. To move one item to a rebased commit, a plain `restamp` with `merged_ref` is simpler.
- `rescore` replaces a score (0-100) with `notes`; only the owner may, and the old score stays in the history.

## Ids

Items are `wi_`, executions `bg_` (they resolve to their item for `prompt`, `show`, `run` and `cancel`), campaigns and slices have their own ids, and sidekick handles are `sk_<32 hex>` or `wi_sk_<32 hex>`. Aliases resolve to items; an ambiguous alias is refused with the candidates. `prompt` follows the item's latest execution unless the `bg_` worker you named is paused. Sessions that aren't primary can only `show` or `wait` on their own research handles.
