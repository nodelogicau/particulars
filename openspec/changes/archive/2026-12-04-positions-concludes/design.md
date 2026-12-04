## Context

`synthesis-rules` gives a synthesis one of three methods. Under `positions`, no evidence settles the disagreement, and the synthesis "MAY reach an evaluative conclusion". So there are two kinds of `positions` synthesis, one that concludes and one that holds its inputs open, and nothing in the data separates them. `conflict-semantics` defines `current` per particular as the most recent non-withdrawn synthesis, and calls it the current belief. Any later synthesis about the same particular, even one on an unrelated question, must cite the previous `current` or leave it `unsynthesised`. So a held-open synthesis is soon buried in the lineage of a newer one.

The review on #75 settled the field (option 2, named `concludes`). It left one choice open: which later syntheses settle a held one. The decision taken is that only a concluding `positions` synthesis does.

## Goals / Non-Goals

**Goals:**

- A reader, validator or `conflict_detect` can tell a held-open `positions` synthesis from a concluding one without reading prose.
- Held-open syntheses for a particular can be listed structurally, without an LLM, even after newer syntheses have absorbed them.
- Recall doesn't call a synthesis that concludes nothing a belief.
- Existing workspaces stay valid and are read the same way.

**Non-Goals:**

- A workspace-wide listing of open syntheses. A harness can find candidates from the index; a recall filter can come later.
- Rules about `unresolved` on a held-open synthesis. `None identified` alongside `concludes: false` is odd but stays valid.
- Deciding whether a settlement was made by the person. That is attribution (`source-attribution`), and a harness or bench can check it from `source.author`.
- Any change to how `current`, `unsynthesised` or `stale` are computed.

## Decisions

**A field on `positions`, not a fourth method.** A method `held` (option 3) would split one kind of question into two, change the meaning of the `positions` scenarios, and clash with `evidential: held`, which means something else. A field keeps `method` meaning the kind of question asked and lets `concludes` record the outcome. That outcome only varies for `positions`, because `reconciliation` and `qualification` always conclude.

**Named `concludes`, a boolean.** It is the spec's own word ("MAY reach an evaluative conclusion"). `resolved` would read as the opposite of `unresolved`, which every synthesis carries, so `resolved: true` beside a non-empty `unresolved` would look contradictory in the normal case. `open` is shorter but sounds like a changing state, when the file never changes.

**Required on new writes, absent read as `true`.** Without a default, writers can't record a held tension by omission. Reading absence as `true` keeps every existing `positions` synthesis meaning what it was written to mean, since the spec's examples treat a conclusion as the typical case. Files are immutable, so an absent field can't be corrected. It is reported as `positions_without_concludes`, a fact about the corpus, in aggregate, the way `inferred_without_basis` is. The alternative, absent meaning unknown, would add a third state that every consumer has to handle, for no gain.

**`concludes` on another method fails validation but is read.** This is `concludes_not_positions`, a finding about an object, matching `basis_not_inferred`. Readers don't refuse the file, because it can't be corrected.

**`open` is defined over the lineage of `current`.** Take *L* as `current` plus its transitive `inputs`. A synthesis is in `open` when it is in *L*, is not withdrawn, has `concludes: false`, and is not cited directly as an input by another synthesis in *L* that carries `concludes`. So:

- a concluding `positions` synthesis that cites it settles it;
- a held-open `positions` synthesis that cites it carries it forward and is in `open` itself, so `open` doesn't list the same tension twice;
- a `reconciliation` or `qualification` that cites it, typically because it was the previous `current`, leaves it open. This is what stops a held tension being buried by an unrelated synthesis.

The test is "carries `concludes`" rather than "has `method: positions`" because the index doesn't carry `method`. After this change, only `positions` syntheses carry `concludes`. A legacy `positions` synthesis without the field can't cite an open synthesis written after this change, so the two tests agree in practice. Where they differ, the field governs.

Alternatives considered: letting any concluding synthesis settle it (an unrelated reconciliation would settle it by accident), and never settling it structurally (`open` would only grow, and the bench check would have nothing to check). The decision accepts one known weakness, listed under risks.

**Unsynthesised open syntheses are not in `open`.** A held-open synthesis that isn't in *L* is already in `unsynthesised` and reported. `open` covers only what has been absorbed, which is the case that needed a structural answer.

**`open` is returned, not reported.** Holding a tension open on purpose isn't outstanding work, so `open` doesn't trigger `conflict_detect` reporting or add to priority. `conflict_detect` returns it for each particular it reports, and `knowledge_recall` returns it for each particular it recalls.

**A later claim reopens it as now.** It becomes `unsynthesised`, the particular is reported, and the harness brings the tension back to the person. A special case would need a judgement about whether the claim bears on the tension, which `conflict_detect` can't make without an LLM.

**Index entries carry `concludes` when present.** `open` depends on it, and `conflict_detect` must be computable from the index alone. Entries without the field mean absent, the same as in the file.

**Canonical position: immediately after `method`.** The two fields belong together.

## Risks / Trade-offs

- [An unrelated evaluative `positions` synthesis that cites an open one, because it was `current`, settles it] → The rule is stated plainly. `synthesis_create` responses list the open syntheses a new concluding `positions` synthesis would settle, so the harness sees it before it happens. A harness that means to keep a tension open can write the new synthesis with `concludes: false`, or cite the open synthesis through an intermediate synthesis that carries it forward.
- [Absent read as `true` misreads a legacy synthesis that was really held open] → It was already indistinguishable. Nothing gets worse, and a new held-open synthesis can supersede it.
- [`positions_without_concludes` adds a permanent aggregate line to existing workspaces] → It is one line with a count, as for `inferred_without_basis`.
- [Old index rebuilds drop the field] → They don't: `index-manifest` requires rebuilds to keep fields they don't recognise.

## Migration Plan

Nothing to migrate. Existing files stay valid and mean what they meant. Implementations add the field, the two conditions and the `open` set. Workspaces that want existing held tensions marked write new syntheses with `concludes: false`.

## Open Questions

- Should `knowledge_recall` take a filter returning only particulars with a non-empty `open`, for workspace-wide revisiting? Deferred until a harness needs it.
