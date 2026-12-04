## 1. README

- [x] 1.1 In the `DSYNTHESIS` section, after the `method` table, add `concludes`:
  - a boolean, valid only on `positions`, placed immediately after `method` in the canonical order;
  - `true` reaches an evaluative conclusion, `false` holds the inputs open and concludes nothing;
  - a short example of a held-open synthesis;
  - absent is read as `true`;
  - why it is a field and not a method, and why it isn't named `resolved` or `held`.
- [x] 1.2 Update the paragraph saying a `positions` synthesis "may still take a position" so that it says the synthesis records which in `concludes`.
- [x] 1.3 In *Conflict semantics*, define `open` over the lineage of `current`. State that only a citing synthesis with `concludes: true` settles an open one, that one with `concludes: false` carries it forward, and that a reconciliation or qualification leaves it open. Say that `open` doesn't trigger reporting, that a later claim reopens it as for any synthesis, and that a `current` with `concludes: false` is held open, not the belief.
- [x] 1.4 In the tool tables:
  - `synthesis_create` takes `concludes`, which is required with `method: positions` and refused otherwise, and the response names any open synthesis it settles;
  - `conflict_detect` returns `open`;
  - `knowledge_recall` returns `open` and identifies a held-open `current`.
- [x] 1.5 In *Findings and facts*, add `concludes_not_positions` as a finding about an object and `positions_without_concludes` as a fact about the corpus.
- [x] 1.6 In the index baseline, say that synthesis entries carrying `concludes` carry it.

## 2. Delta specs

- [x] 2.1 Confirm each MODIFIED block is the main-spec requirement verbatim apart from the intended edits and added scenarios, by diffing against `openspec/specs/<capability>/spec.md`.
- [x] 2.2 Run `openspec validate positions-concludes --strict` and fix anything it reports.

## 3. Close out

- [x] 3.1 Verify each scenario in the delta specs is answered by a normative sentence in README.md.
- [x] 3.2 Open an issue on particulars-cli for the implementation (nodelogicau/particulars-cli#37):
  - `synthesis create --concludes` and the MCP parameter;
  - write-time refusal, and naming settled open syntheses in the response;
  - `concludes_not_positions` and `positions_without_concludes` in validate;
  - the `open` set in `conflict_detect` and `knowledge_recall`;
  - index entries carrying `concludes`;
  - the skill text.
- [x] 3.3 Comment on #75 linking the change, and close it when the change is archived. Commented 2026-12-05; closing happens at archive.
- [x] 3.4 Comment on nodelogicau/executive#6 that ADR 0015 can rely on `concludes: false` and `open`. Commented 2026-12-05.
- [x] 3.5 Record in particulars-knowledge when the change is merged: a `positions` synthesis says whether it concludes, and held-open syntheses form the `open` set (#75). Recorded 2026-12-05 as clm_01a24152-4922-7d23-b015-b694fbcbc927, merged in particulars-knowledge#53.
