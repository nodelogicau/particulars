## MODIFIED Requirements

### Requirement: Current belief is the `current` synthesis
The statement "the current belief about any particular is the most recent synthesis" SHALL be defined as `current`, even when claims post-date it; such claims SHALL be surfaced as `unsynthesised` rather than silently becoming the belief. When `current` carries `concludes: false`, it SHALL be identified as held open, not as a belief. `knowledge_recall` SHALL return `open` for each particular it recalls, naming each member by id. It SHALL be the class's `open` set limited to entries that the response would contain without `entry_limit`: `author`, `scope` and `include_retracted` SHALL apply to it, and `entry_limit` SHALL NOT.

#### Scenario: Recall in lineage order
- **WHEN** `knowledge_recall` is called for a particular with a `current` synthesis and later claims
- **THEN** the response identifies `current` as the belief and lists the later claims as unsynthesised

#### Scenario: Recall of a held-open current
- **WHEN** `knowledge_recall` is called for a particular whose `current` has `concludes: false`
- **THEN** the response identifies `current` as held open, not as the belief, and `open` contains it

#### Scenario: Recall of a buried open synthesis
- **WHEN** `knowledge_recall` is called for P, whose `current` is a `reconciliation` citing `syn_hold` with `concludes: false`
- **THEN** the response identifies `current` as the belief and `open` is `[syn_hold]`

#### Scenario: Open follows the scope filter
- **WHEN** `syn_hold` is in `open` for P and has `scope: personal`, and `knowledge_recall(particular_id: P, scope: public)` is called
- **THEN** `open` in the response does not contain `syn_hold`

#### Scenario: Open ignores the cap
- **WHEN** `syn_hold` is in `open` for P and in the uncapped response, and a call with `entry_limit` does not keep it
- **THEN** `open` in the response still contains `syn_hold`
