## Why

A `positions` synthesis may reach an evaluative conclusion, or it may deliberately conclude nothing (#75). Both are recorded identically, so only the prose in `content` and `unresolved` tells them apart. Recall therefore reports a synthesis that believes nothing yet as "the current belief". Tooling also can't list the tensions a person has chosen to keep open, or check that one was settled only by a judgement that was actually made.

The review on #75 took option 2: a field on `positions`, not a fourth method. A new method would split one kind of question into two. It would also make the existing `positions` scenarios mean something different. The field is named `concludes`, the spec's own word. `resolved` was rejected because it reads as the opposite of the required `unresolved` field but isn't.

## What Changes

- New synthesis field `concludes`, a boolean, valid only on `method: positions`. `concludes: true` means the synthesis reaches an evaluative conclusion. `concludes: false` means it holds the inputs open and concludes nothing.
- `synthesis_create` takes `concludes`. It refuses a `positions` synthesis without it, and refuses it on any other method.
- Validators fail `concludes` on `reconciliation` or `qualification` as `concludes_not_positions`. Readers still read the file. A `positions` synthesis without the field stays valid and is read as `concludes: true`. Validators report it as `positions_without_concludes`, a fact about the corpus reported in aggregate.
- **A new structural set, `open`.** For a particular, `open` holds the non-withdrawn syntheses with `concludes: false` that are `current` or in its transitive `inputs` and are not cited as an input by another `positions` synthesis in that lineage. A synthesis with `concludes: true` that cites an open synthesis settles it. One with `concludes: false` carries it forward as its own. A `reconciliation` or `qualification` that cites it leaves it open.
- `conflict_detect` returns `open` with each particular it reports. `open` doesn't trigger reporting, because a tension held on purpose isn't outstanding work.
- `knowledge_recall` returns `open` for each particular. When `current` has `concludes: false`, recall identifies it as held open, not as a belief.
- A later claim reopens an open synthesis like any synthesis: the claim becomes `unsynthesised`, and nothing else changes.
- Index entries for syntheses that carry `concludes` carry it too, so `open` can be computed from the index.
- `concludes` sits immediately after `method` in the canonical order.
- README: the synthesis section, *Conflict semantics*, the `synthesis_create`, `knowledge_recall` and `conflict_detect` rows, *Findings and facts*, and the index baseline.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `synthesis-rules`:
  - *`method` names the kind of resolution performed*: a `positions` synthesis says whether it concludes.
  - New requirement: *A positions synthesis declares whether it concludes*. This covers the field, write-time refusal, `concludes_not_positions`, absence read as `true`, and `positions_without_concludes`.
- `conflict-semantics`:
  - New requirement: *Open syntheses are a structural set*. It defines `open` and how it is settled or carried forward.
  - *Reporting rule and priority*: `open` is returned but doesn't trigger reporting or change priority.
  - *Current belief is the `current` synthesis*: a `current` with `concludes: false` is identified as held open.
- `index-manifest`: *Index entries carry a baseline and may be extended*: synthesis entries that carry `concludes` carry it.

## Impact

- README.md: the sections listed above.
- `openspec/specs/`: three modified specs.
- particulars-cli: the `synthesis create --concludes` option and MCP parameter, write-time refusal, the two validation conditions, the `open` set in `conflict_detect` and recall, index entries, and the skill text. To be raised as an issue there.
- particulars-knowledge: existing `positions` syntheses have no `concludes`. They are read as concluding and reported in aggregate. Since syntheses are immutable, a held-open one can only be marked by writing a new synthesis.
- Executive ADR 0015 (*holding opposites*) can rely on `concludes: false` and `open`. That is a use of the field, not a reason for it.
- Not breaking. Old readers ignore the unknown field and see `positions` syntheses as they did before. Old index rebuilds keep the unknown field on entries.
