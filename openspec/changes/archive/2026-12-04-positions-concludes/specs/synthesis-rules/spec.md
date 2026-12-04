## MODIFIED Requirements

### Requirement: `method` names the kind of resolution performed
A synthesis SHALL carry `method` with one of three values: `reconciliation`, where the inputs disagreed about a fact and the synthesis settles it; `qualification`, where the inputs are each true in different contexts; or `positions`, where no evidence settles the disagreement. A `positions` synthesis MAY reach an evaluative conclusion, and SHALL say what would move it. It SHALL declare whether it concludes in `concludes`, as defined in *A positions synthesis declares whether it concludes*. An evaluative conclusion SHALL NOT be recorded as `reconciliation`, which asserts that a factual disagreement was settled.

#### Scenario: Settling a factual disagreement
- **WHEN** two claims give different ports for the same service and a synthesis determines which holds
- **THEN** it records `method: reconciliation`

#### Scenario: Both true in context
- **WHEN** two claims conflict only because they describe different environments
- **THEN** the synthesis records `method: qualification`

#### Scenario: A disagreement evidence cannot settle
- **WHEN** a synthesis reconciles two `held` claims that no evidence would decide between
- **THEN** it records `method: positions`, and its `unresolved` may state that the question is not one evidence closes

#### Scenario: An evaluative conclusion
- **WHEN** a synthesis weighs two `held` claims and concludes that one path is better
- **THEN** it records `method: positions` and `concludes: true`, states what would change the conclusion, and is still `inferred` because it was reached by argument

#### Scenario: Held open on purpose
- **WHEN** a synthesis records two `held` claims that the person keeps in tension without choosing between them
- **THEN** it records `method: positions` and `concludes: false`

#### Scenario: An evaluative conclusion dressed as a settlement
- **WHEN** a synthesis reaches an evaluative conclusion and records `method: reconciliation`
- **THEN** validation fails, because no factual disagreement was settled

#### Scenario: A held claim is not exempt from synthesis
- **WHEN** two conflicting `held` claims are unsynthesised for a particular
- **THEN** `conflict_detect` reports them, and marking them `held` does not remove the need for a synthesis

## ADDED Requirements

### Requirement: A positions synthesis declares whether it concludes
A synthesis MAY carry `concludes`, a boolean. `concludes: true` SHALL mean the synthesis reaches an evaluative conclusion. `concludes: false` SHALL mean it holds its inputs open and concludes nothing. `concludes` SHALL be valid only on a synthesis with `method: positions`. In the canonical field order it SHALL immediately follow `method`.

`synthesis_create` SHALL take a `concludes` parameter. It SHALL fail when the synthesis's `method` is `positions` and `concludes` is not supplied, and SHALL fail when `concludes` is supplied with any other `method`. When it writes a synthesis with `concludes: true` that settles a member of `open` as defined in `conflict-semantics`, its response SHALL name each synthesis settled.

Validators SHALL fail a synthesis carrying `concludes` whose `method` is not `positions`, reporting `concludes_not_positions` as a finding about the object. Readers SHALL NOT refuse to read it. A `concludes` value that is not a boolean SHALL fail validation.

A `positions` synthesis without `concludes` SHALL be valid, and consumers SHALL read it as `concludes: true`. Validators SHALL report it as `positions_without_concludes`, a fact about the corpus as defined in `condition-reporting`, and SHOULD report it in aggregate.

#### Scenario: Writing a held-open synthesis
- **WHEN** `synthesis_create` is called with `method: positions` and `concludes: false`
- **THEN** the written synthesis carries `concludes: false` immediately after `method`

#### Scenario: Omitting the field on a positions synthesis
- **WHEN** `synthesis_create` is called with `method: positions` and no `concludes`
- **THEN** the call fails and nothing is written

#### Scenario: The field on another method
- **WHEN** `synthesis_create` is called with `method: reconciliation` and `concludes: true`
- **THEN** the call fails and nothing is written

#### Scenario: Validating the field on another method
- **WHEN** a synthesis file declares `method: qualification` and `concludes: false`
- **THEN** validation fails, reporting `concludes_not_positions`, and the file is still read

#### Scenario: An existing positions synthesis
- **WHEN** validation runs over a workspace in which twelve `positions` syntheses predate `concludes`
- **THEN** validation passes, each is read as `concludes: true`, and `positions_without_concludes` is reported once with a count of twelve

#### Scenario: Settling an open synthesis on write
- **WHEN** `syn_hold` is in `open` for particular P, and `synthesis_create` writes a `positions` synthesis about P with `concludes: true` citing `syn_hold`
- **THEN** the response names `syn_hold` as settled
