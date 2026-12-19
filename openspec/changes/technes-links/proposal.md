## Why

The README calls [episodes](https://github.com/nodelogicau/episodes) a draft in two places, but it has declared `episodes/0.1`. It also says procedural memory "could get a specification of its own". It now has a profile: [technes](https://github.com/nodelogicau/technes), which has declared `technes/0.1` and in which a skill names the claims it rests on. The footer of particulars.fyi lists the family without it. [Forgetting §9](https://forgetting.fyi/#procedural) has already taken technes up. Raised as #81.

## What Changes

- **README, *Purpose*:** episodes is the family's format for episodic memory, no longer a draft. The "could get a specification of its own" sentence is replaced by:

  > Written procedures have a profile of their own, [technes](https://github.com/nodelogicau/technes), a profile of Agent Skills in which a skill names the claims it rests on. That coupling also runs one way: DKF defines no field for a skill, and no DKF validator checks one.

- **README, *Ecosystem*:** drop "draft" from the episodes entry, add technes and technes.fyi, and say Forgetting belongs to none of the family rather than to "neither format".
- **The page:** the footer's family line gains "how things are done at technes.fyi", between episodes.fyi and forgetting.fyi. No new section, and the five-part narrative is unchanged.
- **No format version.** The text is informative. No file is read differently and no file stops validating.

Two limits on the wording:

- technes is a profile of Agent Skills, not a format, so it is not called one.
- *Purpose* describes know-how as what a person exercises rather than recalls. technes keeps written procedures, so the text does not say habits are kept there.

## Capabilities

### New Capabilities

_None._

### Modified Capabilities
- `format-purpose`: *The specification states what is outside its scope* names technes and its one-way coupling, in place of leaving procedural memory open for a separate specification, and does not call a declared sibling a draft.
- `landing-page`: *Sibling formats are linked once, in the footer* covers technes.fyi.

## Impact

- `README.md`: *Purpose* (the out-of-scope paragraph) and *Ecosystem* in References.
- `docs/index.html`: the footer.
- `openspec/specs/format-purpose` and `openspec/specs/landing-page`: one requirement modified in each.
- Implementations: none.
