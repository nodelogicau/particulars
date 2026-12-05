# Conflict Semantics Specification

## Purpose

Defines the structural, LLM-free baseline that `conflict_detect` computes — `current`, `unsynthesised`, and `stale` — the reporting rule and priority, and how retraction, supersession, and cross-particular inputs interact with it.
## Requirements
### Requirement: Structural conflict sets are defined per particular
For a particular (or merge equivalence class) the specification SHALL define: **current** — the most recent non-retracted synthesis with `subject` in the class, ordered by `timestamp` then id; **unsynthesised** — non-retracted claims and syntheses with `subject` in the class that are not in the transitive `inputs` of `current`, where the transitive `inputs` follow synthesis `inputs` only and not `basis`; **stale** — non-retracted claims and syntheses with `subject` in the class that cite, directly or transitively through `inputs` and `basis`, a retracted object. `conflict_detect` SHALL compute and return these sets without requiring an LLM.

#### Scenario: Claim after the latest synthesis
- **WHEN** a synthesis `syn_1` covers `clm_1` and `clm_2`, and `clm_3` is later asserted about the same particular
- **THEN** `current` is `syn_1` and `unsynthesised` is `{clm_3}`

#### Scenario: No synthesis yet
- **WHEN** a particular has claims `clm_1` and `clm_2` and no synthesis
- **THEN** `current` is absent and `unsynthesised` is `{clm_1, clm_2}`

#### Scenario: Retracted input
- **WHEN** `clm_1` is retracted after `syn_1` cited it
- **THEN** `syn_1` is in `stale` and its file is unchanged

#### Scenario: Retracted basis member
- **WHEN** `clm_rule` declares `inferred` with `basis: [clm_a, clm_b]`, and `clm_a` is retracted
- **THEN** `clm_rule` is in `stale` for its particular and its file is unchanged

#### Scenario: Staleness through a rule
- **WHEN** `syn_1` cites `clm_rule` as an input, and a member of `clm_rule`'s basis is retracted
- **THEN** both `clm_rule` and `syn_1` are in `stale` for their particulars

#### Scenario: Leaving the stale set
- **WHEN** a stale inferred claim is retracted with `superseded-by` pointing at a claim with a revised basis
- **THEN** it is no longer in `stale`, and its replacement is `unsynthesised` like any other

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

### Requirement: Retraction does not cascade by mutation
Retracting an input SHALL NOT modify any synthesis that cites it. Affected syntheses SHALL be reported as `stale` until a newer synthesis supersedes them. A `superseded-by` pointer SHALL NOT count as synthesis; the replacement object is `unsynthesised` like any other.

#### Scenario: Supersession is not synthesis
- **WHEN** `clm_1` is retracted with `superseded-by: clm_9`
- **THEN** `clm_9` appears in `unsynthesised` for its particular

### Requirement: Cross-particular inputs do not synthesise the other particular
A claim about particular Y cited as an input by a synthesis about particular X SHALL NOT thereby be considered synthesised for Y.

#### Scenario: Library claim informing a project synthesis
- **WHEN** `clm_lib` (subject Y) is an input to `syn_proj` (subject X)
- **THEN** `clm_lib` remains in Y's `unsynthesised` set

### Requirement: Citing in a basis does not synthesise
An object named in a claim's `basis` SHALL NOT thereby be considered synthesised, for its own particular or any other. A synthesis that cites an inferred claim as an input SHALL be considered to synthesise that claim and SHALL NOT be considered to synthesise its basis.

#### Scenario: Instances of a rule about the same subject
- **WHEN** `clm_rule` about particular P lists `clm_a` and `clm_b`, also about P, in its basis, and P has no synthesis
- **THEN** `unsynthesised` for P is `{clm_rule, clm_a, clm_b}`

#### Scenario: A synthesis over a rule
- **WHEN** the current synthesis for P cites `clm_rule` as an input but not `clm_a` or `clm_b`
- **THEN** `clm_rule` is synthesised for P, and `clm_a` and `clm_b` remain `unsynthesised`

### Requirement: Promotion records are not knowledge
Publish records SHALL NOT affect `current`, `unsynthesised`, or `stale`, SHALL NOT be reported by `conflict_detect`, and SHALL NOT form equivalence classes as merge records do.

#### Scenario: Promoting a claim changes no conflict set
- **WHEN** a claim covered by the `current` synthesis is promoted to `public`
- **THEN** the particular's conflict sets are unchanged and it is not reported

#### Scenario: A promotion is never unsynthesised
- **WHEN** a workspace contains promotion records that no synthesis cites
- **THEN** they do not appear in any `unsynthesised` set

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

