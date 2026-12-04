## ADDED Requirements

### Requirement: Open syntheses are a structural set
For a particular (or merge equivalence class) the specification SHALL define **open**. Let the lineage of `current` be `current` together with its transitive `inputs`, following synthesis `inputs` only. A synthesis SHALL be in `open` when it is in the lineage of `current`, is not withdrawn, has `subject` in the class, carries `concludes: false`, and is not cited directly as an input by another synthesis in the lineage of `current` that carries `concludes`. A synthesis cited by one with `concludes: true` SHALL be considered settled. A synthesis cited by one with `concludes: false` SHALL be considered carried forward, and the citing synthesis is in `open` in its place. A `reconciliation` or `qualification` that cites it SHALL NOT settle it. When `current` is absent, `open` SHALL be empty. `conflict_detect` SHALL compute `open` without requiring an LLM.

#### Scenario: Held open as the current synthesis
- **WHEN** `syn_hold` has `concludes: false` and is `current` for P
- **THEN** `open` for P is `{syn_hold}`

#### Scenario: Buried by an unrelated synthesis
- **WHEN** `syn_hold` has `concludes: false`, and a later `reconciliation` `syn_port` about P cites `syn_hold` and a claim about a port
- **THEN** `syn_port` is `current` and `open` for P is `{syn_hold}`

#### Scenario: Settled by a conclusion
- **WHEN** `syn_hold` has `concludes: false`, and a later `positions` synthesis `syn_choice` about P with `concludes: true` cites it
- **THEN** `open` for P is empty

#### Scenario: Carried forward
- **WHEN** `syn_hold` has `concludes: false`, and a later `positions` synthesis `syn_hold2` about P with `concludes: false` cites it and a new claim
- **THEN** `open` for P is `{syn_hold2}`

#### Scenario: Not yet absorbed
- **WHEN** `syn_hold` has `concludes: false` and is not in the lineage of `current` for P
- **THEN** it is not in `open`, and it is in `unsynthesised`

#### Scenario: A later claim
- **WHEN** `syn_hold` has `concludes: false` and is `current` for P, and `clm_new` is later asserted about P
- **THEN** `open` for P is `{syn_hold}`, `unsynthesised` is `{clm_new}`, and P is reported

#### Scenario: Legacy synthesis without the field
- **WHEN** a `positions` synthesis without `concludes` is `current` for P
- **THEN** it is read as `concludes: true` and `open` for P is empty

## MODIFIED Requirements

### Requirement: Reporting rule and priority
`conflict_detect` SHALL report a particular when `current` exists and `unsynthesised` is non-empty, or when `current` is absent and `unsynthesised` has two or more members, or when `stale` is non-empty. The suggested synthesis priority SHALL be `|unsynthesised| + |stale|`. `conflict_detect` SHALL return `open` with each particular it reports, and `open` SHALL NOT cause a particular to be reported or change its priority. Judging whether members actually contradict SHALL be left to the reasoning harness.

#### Scenario: Single unsynthesised claim, no current
- **WHEN** a particular has exactly one claim and no synthesis
- **THEN** it is not reported

#### Scenario: Priority ordering
- **WHEN** particular P has 3 unsynthesised and 1 stale and particular Q has 2 unsynthesised and 0 stale
- **THEN** P is returned with priority 4 ahead of Q with priority 2

#### Scenario: A tension held open is not work
- **WHEN** a particular's `current` has `concludes: false`, and `unsynthesised` and `stale` are empty
- **THEN** it is not reported

#### Scenario: Open returned with a report
- **WHEN** P is reported with 1 unsynthesised claim and `open` for P is `{syn_hold}`
- **THEN** the report for P carries `open: [syn_hold]` and priority 1

### Requirement: Current belief is the `current` synthesis
The statement "the current belief about any particular is the most recent synthesis" SHALL be defined as `current`, even when claims post-date it; such claims SHALL be surfaced as `unsynthesised` rather than silently becoming the belief. When `current` carries `concludes: false`, it SHALL be identified as held open, not as a belief. `knowledge_recall` SHALL return `open` for each particular it recalls.

#### Scenario: Recall in lineage order
- **WHEN** `knowledge_recall` is called for a particular with a `current` synthesis and later claims
- **THEN** the response identifies `current` as the belief and lists the later claims as unsynthesised

#### Scenario: Recall of a held-open current
- **WHEN** `knowledge_recall` is called for a particular whose `current` has `concludes: false`
- **THEN** the response identifies `current` as held open, not as the belief, and `open` contains it

#### Scenario: Recall of a buried open synthesis
- **WHEN** `knowledge_recall` is called for P, whose `current` is a `reconciliation` citing `syn_hold` with `concludes: false`
- **THEN** the response identifies `current` as the belief and `open` is `[syn_hold]`
