## MODIFIED Requirements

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
