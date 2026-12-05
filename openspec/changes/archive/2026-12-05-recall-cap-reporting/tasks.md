## 1. README

- [x] 1.1 In *Bounding a recall*:
  - say that the cap doesn't change `open`, which still names every held-open synthesis the uncapped response would contain, by id, whether or not its entry was kept;
  - add `matched_omitted` by query, with why: a capped answer to "where is this mentioned" must not look like "nowhere";
  - say that neither `open` nor `matched_omitted` reveals what the filters removed.
- [x] 1.2 In the `knowledge_recall` row, add `matched_omitted` beside `omitted`, and say that `open` lists ids that the cap may not have returned.
- [x] 1.3 In *Conflict semantics*, say that a recall's `open` is the class's set limited by `author`, `scope` and `include_retracted`, and not by `entry_limit`.

## 2. Delta specs

- [x] 2.1 Confirm each MODIFIED block is the main-spec requirement verbatim apart from the intended edits and added scenarios, by diffing against `openspec/specs/<capability>/spec.md`.
- [x] 2.2 Run `openspec validate recall-cap-reporting --strict` and fix anything it reports.

## 3. Close out

- [x] 3.1 Verify each scenario in the delta specs is answered by a normative sentence in README.md.
- [x] 3.2 Open an issue on particulars-cli (nodelogicau/particulars-cli#44): build a recall's `open` from the filtered, uncapped response; add `matched_omitted` to recall by query (CLI, MCP and REST).
- [x] 3.3 Comment on #38 linking the change. Leave the issue open, since point 2 remains. Commented 2026-12-05.
