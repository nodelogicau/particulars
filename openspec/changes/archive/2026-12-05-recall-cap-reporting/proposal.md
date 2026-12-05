## Why

`entry_limit` can hide two things a caller needs to know were there (#38, comments of 2026-12-05).

- **A held tension.** A held-open synthesis that a later reconciliation cites is neither `current` nor unsynthesised, so the cap drops it first. The spec doesn't say whether the `open` set a recall returns is affected by the cap or by the filters. particulars-cli builds it from the entries it kept, so a capped recall reports `open: []` when the uncapped one shows a held tension.
- **The match a query asked about.** By query, matched entries rank below `current` and unsynthesised entries. A small cap can remove every matched entry from a particular. `omitted` then says only that entries were cut, not that the one the query found was among them.

Both are the harm *Bounding a recall* warns against: an agent misled by what was left out. Neither fix changes which entries the cap keeps.

## What Changes

- In a recall, a particular's `open` is the class's `open` set limited to entries the uncapped response would contain. `author`, `scope` and `include_retracted` apply to it, and `entry_limit` doesn't. `open` names its members by id whether or not the cap kept those entries.
- The cap's list of things it SHALL NOT change gains `open`.
- In recall by query with `entry_limit`, each particular carries `matched_omitted`: the number of entries marked as matched that the cap removed, `0` when it removed none. Like `omitted`, it doesn't count entries the filters removed. Recall by particular doesn't carry it, because nothing there is marked as matched.
- README: *Bounding a recall*, the `knowledge_recall` row, and *Conflict semantics*.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `recall-entry-limit`: *Recall can cap the entries each particular returns* doesn't change `open`, and adds `matched_omitted` by query.
- `conflict-semantics`: *Current belief is the `current` synthesis* says which `open` a recall returns: the class's set, limited by the filters and not by the cap.

## Impact

- README.md: the sections listed above.
- `openspec/specs/`: two modified specs.
- particulars-cli: build `open` from the filtered, uncapped response; add `matched_omitted` to recall by query. To be raised as an issue there.
- Not breaking. A call without `entry_limit` is unchanged. A capped response gains a field and may list `open` ids whose entries it didn't return. A client that assumed every `open` id is among the returned entries has to fetch the rest.
