## Context

`recall-entry-limit` defined the cap before `positions-concludes` added `open`. The cap requirement lists what it SHALL NOT change (`current`, the unsynthesised set, the matched marks), and `open` isn't on that list. *Current belief is the `current` synthesis* says only that recall "SHALL return `open` for each particular it recalls". Nothing says whether the filters or the cap affect it. particulars-cli builds `open` from the entries it kept, so a held-open synthesis in tier 4 makes `open` empty under a small cap.

By query, the cap keeps matched entries in tier 3. With a few unsynthesised entries and a small cap, no matched entry survives. On the dogfood workspace, `timeout` with `entry_limit: 5` returned the particular without the one claim that matched.

## Goals / Non-Goals

**Goals:**

- A capped recall never reports fewer held tensions than an uncapped one with the same filters.
- A capped recall by query says how many matched entries the cap removed.
- What the filters remove stays invisible, as it does for `omitted`.

**Non-Goals:**

- Changing which entries the cap keeps. There is no new tier for `open` and no reserved slot for a match.
- A matched-only mode. particulars-cli's `claim_find` serves that as an extension.
- The order of particulars and the flood of common-word matches (point 2 of #38), and field projection.

## Decisions

**`open` is computed against the uncapped response.** A recall's `open` is the class's `open` set limited to entries the response would contain without `entry_limit`. This uses the same baseline as `omitted` and as the order in *Recall by query*, which counts terms "against each particular's response before the cap applies". So `entry_limit` changes what each particular shows and nothing else, which *Bounding a recall* already promises.

**The filters do apply.** An `open` id outside the caller's `scope` would tell a `public` caller that a `personal` synthesis exists, which is the leak `omitted` was written to avoid. Limiting `open` to what the uncapped response contains covers `scope`, `author` and `include_retracted` with one rule. `include_retracted` has no effect in practice, because `open` never holds a withdrawn synthesis.

**Ids, not entries.** `open` names its members by id. A kept entry is in the response as usual, and a removed one is one `knowledge_recall(particular_id)` away, the same as for `omitted`. The alternative, a tier for `open` between unsynthesised and matched, would change which entries every implementation keeps, all to deliver an entry the id already points to.

**`matched_omitted` is a count, by query only.** It counts entries marked as matched that the cap removed, and is `0` when it removed none. It is carried whenever `entry_limit` is supplied by query, so "no match was cut" can be told apart from "not reported", as with `omitted`. Recall by particular doesn't carry it: it marks nothing as matched, so the count would always be `0`.

Alternatives considered: reserving one slot for the most recent matched entry, which changes the kept set only some of the time and makes the tier order harder to state; and listing the removed matched ids, which costs more and duplicates what one recall by particular returns.

## Risks / Trade-offs

- [A client assumes every `open` id is among the returned entries] → The README says so plainly, and particulars-cli's `open_list` already reports ids independently of recall.
- [`matched_omitted` without the ids still costs a second call] → That's intended. The count is the signal, and the follow-up call is the same one `omitted` already points to.

## Migration Plan

Nothing to migrate. Implementations change how `open` is built and add one field.

## Open Questions

None.
