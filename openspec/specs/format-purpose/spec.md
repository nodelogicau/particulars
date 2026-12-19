# Format Purpose Specification

## Purpose

Defines what the specification states about its own purpose and scope: that DKF is semantic memory that keeps its provenance, with provenance as its distinguishing value and the dialectic as what provenance makes possible; that it is complete on its own; that it is the retrospective layer beside intentions, coupled through shared particular URIs only; and that episodic and procedural memory are outside the format.
## Requirements
### Requirement: The specification states its purpose before its mechanism
The specification SHALL include a *Purpose* section after *The Problem* and before *The Approach*, stating that DKF is semantic memory that keeps its provenance: beliefs about things in the world, each claim recording who asserted it, through which harness, from what, and how it is backed. The section SHALL identify provenance as the format's distinguishing value and SHALL present the dialectic as what provenance makes possible. The section SHALL be non-normative: it SHALL contain no requirement keyword, and no reader, writer, or validator behaviour SHALL depend on it.

#### Scenario: A reader meets the purpose first
- **WHEN** a reader reads the README from the top
- **THEN** they learn that DKF is semantic memory that keeps its provenance before any section describes the dialectic or an object type

#### Scenario: Provenance leads
- **WHEN** a reader asks what sets DKF apart from other agent memory
- **THEN** *Purpose* answers provenance, and *The Approach* connects the dialectic to it

#### Scenario: Purpose is not normative
- **WHEN** the *Purpose* section is searched for MUST, SHALL, SHOULD, or MAY
- **THEN** none is found

### Requirement: The specification states its relationship to intentions
The *Purpose* section SHALL state, before it describes any other format, that DKF is complete on its own and can be adopted without any other format. It SHALL then state that DKF is one of a family of formats each of which stands alone, that DKF is the retrospective layer, what is known, and that intentions is the prospective layer, what a person means to do. It SHALL state that the two are coupled only through the URIs of the particulars they share, that either may cite the other informally, and that neither validates the other. The *References* entry for intentions SHALL point to *Purpose* rather than restate the relationship.

#### Scenario: The relationship in one place
- **WHEN** a reader looks for how DKF relates to intentions
- **THEN** *Purpose* states it, and the *References* entry links there

#### Scenario: No resolved link implied
- **WHEN** a reader reads *Purpose*'s account of the coupling
- **THEN** nothing in it implies that a DKF validator resolves an intentions reference, or the reverse

#### Scenario: Standing alone comes first
- **WHEN** a reader reads *Purpose* from the top
- **THEN** they learn that DKF is complete on its own before any other format is named

### Requirement: The specification states what is outside its scope
The *Purpose* section SHALL state that episodic memory and procedural memory are outside the format: that an event may be a particular with claims made about it while a log of episodes is not the format's job, and that know-how, the habits and practised skills a person exercises rather than recalls, is not the format's job either. It SHALL name the episodes format as where a log of what happened lives, and SHALL state that a claim may cite an episode as its source document, with the episode's id as `document.ref` and the episode's standpoint as `document.author`. It SHALL state that the coupling runs one way: episodes cites nothing in DKF, and no DKF validator resolves an episode reference. It SHALL describe procedural memory as a person's know-how and SHALL NOT define it as how an agent does things. It SHALL state that a harness's own know-how lives in skill files and prompts, and that the conventions document addresses an agent without constraining anything. It SHALL name technes as where a written procedure is kept with its reasons, SHALL call it a profile of Agent Skills and not a format, and SHALL NOT say that it holds habits. It SHALL state that a skill may name the DKF claims it rests on, and that this coupling also runs one way: DKF defines no field for a skill, and no DKF validator checks one. It SHALL point to the Forgetting whitepaper for why the family models memory as several kinds, and the *References* section SHALL list the whitepaper, the episodes format and the technes profile. Neither section SHALL call episodes or technes a draft, since each has declared a version.

#### Scenario: An event recorded as knowledge
- **WHEN** a reader wants to record that a certificate was renewed on a given day
- **THEN** *Purpose* tells them the event may be a particular with a claim about it, that DKF is not a log of episodes, and that such a log lives in the episodes format

#### Scenario: A claim citing an episode
- **WHEN** a reader wants a claim to rest on something said in a recorded conversation
- **THEN** *Purpose* tells them the claim may cite the episode as its source document, with the episode id as `document.ref` and its standpoint as `document.author`

#### Scenario: The coupling runs one way
- **WHEN** a reader reads how DKF relates to episodes
- **THEN** nothing in it implies that episodes cites DKF, or that a DKF validator resolves an episode reference

#### Scenario: Procedural memory described for the person
- **WHEN** a reader reads how *Purpose* describes procedural memory
- **THEN** it is described as a person's know-how, habits and practised skills, and not as how an agent does things

#### Scenario: A procedure for an agent
- **WHEN** a reader asks whether DKF stores how an agent should perform a task
- **THEN** *Purpose* tells them that is a harness's own know-how, held in skill files and prompts outside the format

#### Scenario: A procedure that rests on a claim
- **WHEN** a reader wants a written procedure to keep the reasons behind it
- **THEN** *Purpose* points them to technes, a profile of Agent Skills in which a skill names the claims it rests on

#### Scenario: No skill is checked
- **WHEN** a reader reads how DKF relates to technes
- **THEN** nothing in it implies that a DKF object has a field for a skill, or that a DKF validator checks one

#### Scenario: Habits are not written procedures
- **WHEN** a reader reads what technes covers
- **THEN** it is written procedures, and nothing says that a person's habits are kept there

#### Scenario: The fuller argument
- **WHEN** a reader wants to know why the family models memory as several kinds
- **THEN** *Purpose* links the Forgetting whitepaper, and *References* lists it

