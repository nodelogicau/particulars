# Dialectical Knowledge Format (DKF)

An open format for portable, interoperable knowledge — designed to work across
AI harnesses, applications, and the public internet.

**[particulars.fyi](https://particulars.fyi)** — a visual introduction for
practitioners.

---

## The Problem

AI assistants are increasingly how people capture, organise, and reason over
knowledge. But every harness — Claude, ChatGPT, Gemini, and others — stores
what it learns in a proprietary silo. Knowledge shared with one is invisible to
another. There is no equivalent of `.ics` for calendar data: no open, portable
format that any application can publish, consume, and reason over.

Existing memory frameworks solve parts of this — persistence within a harness,
cross-session recall, vector search — but none address the deeper problem: that
knowledge evolves through contradiction, and current formats treat contradiction
as an error to eliminate rather than signal to preserve.

---

## Purpose

DKF is **semantic memory that keeps its provenance**: what is believed about
things in the world, where every claim still says who asserted it, through
which harness, from what, and how it is backed. That is what sets it apart.
Memory usually forgets where it learned something, and a belief whose source
is gone can only be overwritten, not weighed. Because DKF keeps the source, a
contradiction is evidence on both sides, and the dialectic below is how it is
reconciled.

DKF is complete on its own. It can be adopted without any other format, and
nothing in it needs one to be written, read or validated (see
[Conformance](#conformance)).

It is also one of a family of formats that can be used together, each of
which stands alone. DKF is the **retrospective** layer, what is known.
[intentions](https://github.com/nodelogicau/intentions) is the
**prospective** one, what a person means to do. The two are coupled only
through the URIs of the particulars they share. A claim can cite an
intention and an intention can point at a claim, but neither format validates
the other.

**Episodic** and **procedural** memory are outside the format. An event can
be a particular and have claims made about it, but a log of what happened is
not DKF's job. Such a log can be kept in
[episodes](https://github.com/nodelogicau/episodes), the family's format
for episodic memory. A claim may cite an episode as its source document:
`document.ref` names the episode's id and `document.author` is the episode's
standpoint, so *reported from* works across the two formats. The coupling
runs one way. Episodes cites nothing in DKF, and no DKF validator resolves an
episode reference. Nor is know-how DKF's job, the habits and practised skills
a person exercises rather than recalls. A harness's own know-how lives in
skill files and prompts, and a workspace's [conventions document](#dkfmd)
addresses an agent without constraining anything. Written procedures have a
profile of their own, [technes](https://github.com/nodelogicau/technes), a
profile of Agent Skills in which a skill names the claims it rests on. That
coupling also runs one way: DKF defines no field for a skill, and no DKF
validator checks one. Why the family models memory as several kinds, and what
each is for, is argued in
[Forgetting](https://github.com/nodelogicau/forgetting).

---

## The Approach

Keeping provenance is what lets DKF draw on the structure of Hegelian dialectic: a **thesis** is confronted by
an **antithesis**, and their reconciliation produces a **synthesis** — a richer
claim that carries the reasoning that produced it. That synthesis becomes the
new thesis, available to be contradicted and refined again.

This makes contradiction a first-class citizen of the format. Rather than
silently overwriting a stale fact, DKF records what was believed, what
challenged it, how it was resolved, and what remains unresolved. Any harness
consuming the result inherits not just the conclusion but the reasoning chain.

The approach is analogous to what OpenSpec does for code: rather than storing
the current state of knowledge, DKF records the process by which knowledge
was formed — making it portable, inspectable, and trustworthy across systems.

---

## Conformance

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY, in capitals, are to
be interpreted as described in [BCP 14](https://www.rfc-editor.org/info/bcp14)
([RFC 2119](https://www.rfc-editor.org/rfc/rfc2119),
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174)). Normative sections also
state rules in plain prose ("must", "is refused", "never"); those bind in the
same way.

[Core Object Types](#core-object-types), [Object Model](#object-model),
[Unbounded History, Bounded Work](#unbounded-history-bounded-work) and
[File Layout](#file-layout) are normative, except any passage marked
informative. [MCP Server Tools](#mcp-server-tools) is normative for an
implementation that exposes a tool under a name it lists, and only for that
implementation. [Public Discovery](#public-discovery) is normative for a
publisher or consumer of public knowledge, and only for them.
[Trust and Provenance](#trust-and-provenance) is normative where it defines
the reserved `signature` field and its payload. Every other section is
informative.

This specification is complete on its own. A writer, reader or validator
conforms by implementing the normative sections alone, with no intentions or
episodes code, data or workspace. No field's value must be another format's
identifier, and nothing here constrains how another format is written or
used. Where the text names a sibling format, it is informative, or gives an
example of a value the field already admits in its own terms.

---

## Core Object Types

The format defines three knowledge object types — particular, claim, and
synthesis — and records that describe events about them: retraction, merge,
and publish. Redaction is a block of the same kind as retraction, recorded
on the object's own file. Everything else is implementation.

### Identifiers

Every object and record id is `<prefix>_` followed by a lowercase canonical
UUID version 7 ([RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)):

| Prefix | Type |
|---|---|
| `par_` | particular |
| `clm_` | claim |
| `syn_` | synthesis |
| `mrg_` | merge record |
| `pub_` | promotion record |

```
clm_01916f03-b680-71a3-974f-9401ba374e1f
```

UUIDv7 is time-ordered, so `ls claims/` is a chronological log and new files
cluster at the end of a diff. Implementations MUST mint with a monotonic
counter so that ids created within the same millisecond still sort in creation
order. An id's instant is a reading of the minting machine's clock: two
machines a minute apart mint ids a minute apart, and the layout below
tolerates that through a grace period rather than by correcting either.

The time embedded in an id is the **minting** instant. The `timestamp` field on
an object is the **assertion** time and may be earlier — for example when
recording a dated document. Consumers MUST NOT require the two to agree.

Every timestamp field — an object's `timestamp`, a retraction's, a record's,
an index entry's — is an [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339)
`date-time`. Writers write the instant in UTC with the `Z` designator at
seconds precision: `2026-08-20T09:02:00Z`. Readers accept any RFC 3339 form —
a numeric offset, fractional seconds — and compare timestamps as instants,
never as strings: `2026-08-20T09:02:00Z` is later than
`2026-08-20T10:00:00+02:00`, and a string comparison says the opposite.
Wherever this specification puts a timestamp in a calendar month, the month
is the instant's month in UTC.

Readers MUST accept any id matching `^(par|clm|syn|mrg|pub)_[A-Za-z0-9-]+$`, so
that workspaces written with other schemes (including earlier drafts of this
specification) remain readable. Validators MAY warn on ids that are not
UUIDv7.

### Field order

The order in which fields are shown for each type below is that type's
**canonical order**. Writers SHOULD emit fields in it; readers MUST accept
them in any order and MUST NOT reject a file because its fields are arranged
differently. Fields an implementation adds beyond this specification are
written after all specified fields, keeping their relative order among
themselves.

Canonical order is what makes a workspace reviewable as a git diff: two
implementations that agree on it produce byte-identical files for identical
knowledge. That is its whole justification — the [document
hash](#verifiable-documents) covers bytes, but the reserved signature never
did; it is defined over the data model, where file layout is invisible. See
[Trust and Provenance](#trust-and-provenance).

### Source

Claims, syntheses, retractions, merge records, and promotion records all
carry a `source` block of the same shape:

```yaml
source:
  author: ben                 # a person — an id, URI, or name; see below
  harness: claude             # the AI harness, if one was involved
  model: claude-sonnet-4-6    # the model, if known
  document: https://…         # what was read to make the assertion
```

All four fields are optional individually, but a `source` MUST contain at
least one of `author` or `harness`. An agent acting with no human in the loop
is a valid source (`{harness, model}`); a person working without an assistant
is a valid source (`{author}`). A `source` with neither is malformed.
Syntheses additionally require `source.harness` — see below.

**`author` is a reference to a particular**, and may take three forms: a
particular id, a particular URI, or a bare name. Readers resolve an id by
exact match, a URI by the particular's `uri` — including through merge
records — and a bare name by label or alias. A value that resolves to no
particular is an opaque name: it satisfies the minimum above exactly as it
always has, and is reported as *unresolved*, never invalid. Resolution
happens when a file is read, which is what lets an existing workspace become
attributable without a file changing: the moment a particular with alias
`ben` is defined, every claim carrying `author: ben` is asserted by it.

Writers prefer the URI, and are strict where they can be. When the author
is a defined particular, a writer writes its `uri` rather than its `par_`
id. An id that names no particular is refused — nobody is *called*
`par_01a0…`, so it is a typo, as an unknown subject is. A URI is written
unchanged whether or not a local particular carries it: an ORCID this
workspace has never defined is the right identity of someone defined
elsewhere, not an error. A bare name that resolves to exactly one particular
is written as that particular's `uri`, and one that resolves to none is
written unchanged, since a person not yet defined is legitimate. A bare
name that resolves to *several* splits on who supplied it: given explicitly
by the caller, it is refused with the candidates listed, exactly as subject
resolution refuses, because the caller can pass a URI instead; taken from
`defaults.source.author` or its equivalent, it is written unchanged and
reported in aggregate, because failing there would block every write in the
workspace until someone edits an alias, and a write is not where that should
be discovered.

Why write anything at all, when names resolve at read time? Because writing
the resolved URI **freezes a resolution that was unambiguous at write
time**. Define a second particular with alias `ben` next year and a claim
written as `author: https://github.com/benfortuna` is still Ben's; a claim
that kept the bare name is ambiguous from that day on, and being immutable
it stays so until an alias is removed or a merge is written. Read-time
resolution is for reaching back; write-time freezing is what stops the same
mechanism degrading under later definitions. An id would freeze it too, but
only inside the workspace — which is where the second argument takes over.

This is the one place the format prefers a URI over an id, and the
asymmetry with `subject` is deliberate. A subject is a
workspace-local anchor whose file travels with the workspace, so a local id
is the right key. An author is the one particular that recurs across
workspaces: the same person has a different `par_` id in every workspace
they write in and the same URI in all of them, and a `source` block is the
part of a claim most likely to be read outside its workspace — it is what a
signature would identify. So it carries the identifier that survives the
trip. A URI is also what merge records join, which makes a URN in one
workspace and an ORCID in another the same asserter the moment a merge says
so.

`harness` and `model` remain strings. A harness is a process rather than an
individual, and the attribution that matters for it — see [Trust and
Provenance](#trust-and-provenance) — already works on the string.

Two relations follow, and they are never collapsed. An object is **asserted
by** the particular its `source.author` resolves to, and **reported from**
the particular its `source.document.author` resolves to (see [Verifiable
documents](#verifiable-documents)). Both are computed over the merge
equivalence class of the resolved particular. "Everything Jane said" is the
union, but the halves mean different things about Jane: a defect in a claim
she asserted is her misreading; a defect in a claim reported from her is the
recorder's, and a provenance failure in one is hers. One object can stand in
both relations — Ben recording his own earlier remark — and is then reported
as both, never as one.

A bare name that matches more than one particular resolves to **none of
them**. Resolution never guesses: `particular_resolve` reports ambiguity
with the candidates rather than choosing. A validator reports both author
conditions as facts about the corpus, in aggregate: `author_ambiguous` with
its count and the candidates — which are a property of the name, not the
object, so the aggregate line can carry them — and `author_unresolved` with
its count. Neither is reported per object, because the action that clears
each — an alias or a merge, or defining the particular — is at the workspace
and clears every occurrence at once (see [Findings and
facts](#trust-and-provenance)).

#### Verifiable documents

`document` may be a bare URI, as above, or a mapping that makes the claim
checkable:

```yaml
source:
  author: ben
  harness: claude
  document:
    ref: docs/architecture.md   # URI, workspace path, or an unfetchable source
    author: urn:dkf:01a0…:jane  # who produced what was read — optional
    hash: sha256:9f2a…          # optional
    quote: |                    # verbatim, optional
      The billing service listens on port 8443 behind the ingress.
```

Both forms are valid and a bare string is not inferior provenance. `ref` is
required in the mapping form; `author`, `hash` and `quote` are optional, and
the fields are written in the order shown.

**`ref` identifies the source**, and holds one of three things: a URI, a path
resolved against the workspace root, or an identifier for something that
cannot be fetched at all — `chat session 2026-08-22`, a recollection, a page
behind a login. Resolution is best-effort: an implementation may try a `ref`
as a URI and as a workspace path, and where it is neither the reference is
simply *unverifiable*. That third case is not a courtesy. An unfetchable
source can still carry a quote, and quoting what someone said, with nothing
to fetch and no hash, is provenance a reviewer can weigh. A field called
`uri` could not hold it.

Readers accept `uri` as a legacy alias for `ref` and should warn. The warning
matters for a reason particular to this format rather than out of tidiness: a
file carrying `uri` can never be rewritten, since retraction and redaction
are the only permitted modifications and neither renames a field, so readers
must go on accepting it and a
warning is the only way anyone learns it is there.

**`author` names who produced what was read.** It is a particular reference
in the same three forms as `source.author` — id, URI, or bare name — and it
answers a different question: `source.author` is who read the document and
made the claim; `document.author` is who made the document. "Jane said the
split happened in Q2", recorded by Ben, is a claim asserted by Ben whose
document is Jane's utterance and whose document author is Jane. This is why
the format has no *reportative* evidential, though languages that mark
evidentiality grammatically always have one: testimony is `observed` —
someone looked, and what they looked at is the utterance — and what was
missing was not a fourth value but a field naming the utterance's producer.
An unrecorded utterance needs nothing new: `ref` stays required and already
holds an unfetchable source, so `ref: conversation with Jane, 2026-08-30`
with an `author` and a `quote` is a complete, unverifiable, reported claim.
An unresolvable `document.author` is reported as unresolved, never invalid.

**The hash** is taken over the document with CRLF sequences normalised to LF
and *nothing else* altered — not trailing whitespace, not Unicode form, not a
final newline. The rule is to normalise what is an artefact of the transport
and leave every edit visible: line endings differ by platform, so hashing raw
bytes would report drift on every claim in a workspace checked out on
Windows, while trailing whitespace differs because somebody edited the file,
and normalising it would blind the check to a class of real change.

**The hash has one grammar**, borrowed from the OCI image specification's
digest: `algorithm ":" encoded`, where the algorithm is lowercase
alphanumeric components joined by single `+`, `.`, `_` or `-`, and the
encoded part is `[a-zA-Z0-9=_-]+`. Two algorithms are registered, as OCI
registers them: `sha256`, whose encoded part is 64 hexadecimal digits, and
`sha512`, with 128. Writers write `sha256`; readers implement it and may
implement `sha512`. Any other algorithm that matches the grammar is opaque —
its encoded part is not interpreted — and is reported as unverified rather
than invalid, since otherwise two conformant implementations could be unable
to check each other's hashes, which defeats the point of recording one.

The grammar is borrowed rather than written because writing one is how the
gap arose: `<algorithm>:<digest>` alone said nothing about hex or base64, or
about case, so two implementations each following it could write hashes the
other could not compare — and the failure was silent, since a hash that
never matches reads as context drift on every run.

A hash is in **canonical form** when a registered algorithm is written in
lowercase with lowercase hexadecimal digits of its length, or an
unregistered one matches the grammar. Writers write canonical form and
refuse anything else, naming the canonical form rather than normalising
what they were given — `SHA-256:9F2A…` silently lowercased would hide that
the caller's tool emits something else. Readers are lenient about form and
exact about value: for the registered algorithms they also accept
hexadecimal in either case, the algorithm name in any case, and the IANA
spellings `sha-256` and `sha-512`, and compare by algorithm and digest
value. The list is closed — `sha2-256` is an unregistered algorithm, not an
alias — because a closed list is where implementations cannot part. These
forms were valid before the grammar was pinned, and a file cannot be
rewritten, so a reader accepts them and reports `hash_noncanonical`, a fact
about the corpus.

**A malformed hash is read as no hash.** A hash is malformed when it does not
match the grammar, or names a registered algorithm with an encoded part that
is not hexadecimal or not its length: a truncated `sha256:9f2a`, a base64
digest under `sha256:`, a bare digest with no prefix. Writers refuse one. A
reader verifies the reference as though the mapping carried no `hash` — by
the quote alone, or as unverified when there is none — and reports
`hash_malformed` against the object. It is never drift: the value never named
the document, and reporting it as context drift would be a false alarm that
never clears. It never fails validation, because the file cannot be
rewritten; this is the rule for a quote that folds to nothing, applied to
the other signal. It is a finding rather than a fact because it can be
cleared at the object: [redacting](#redaction) `source.document.hash`
removes it, in a `dkf/0.3` workspace.

The digests in this specification's examples, `sha256:9f2a…`, are elided for
width. A file carries all 64 digits.

**The locator is a verbatim quote, never an offset.** Line and byte ranges
break the moment anyone inserts text above them, which would report drift for
edits that touched nothing relevant — and a check that cries wolf is a check
reviewers learn to skip. A quote is content-addressed, so it survives
insertion and reformatting, and it does something no offset can: it lets a
reviewer audit the claim against its source while reading the pull request,
with no tooling and no network.

The stored quote is written as the writer gave it and is never normalised:
the comparison folds whitespace (see *Drift*), the file does not. A quote
that folds to nothing — empty, or whitespace only — would appear in every
document and verify nothing, so a writer refuses it, as it would a
`confidence` outside [0, 1]. A reader that meets one in a file treats the
mapping as carrying no quote, verifies by hash alone, and warns, because the
file cannot be rewritten. It is not quote drift: nothing happened to the
source.

#### Drift

A structured reference can be checked later, and two signals matter rather
than one: whether the quote still appears in the document, and whether the
document still hashes the same.

**A quote appears** in a document when, after folding both, the folded quote
is a substring of the folded document. Folding replaces every run of
characters carrying the Unicode `White_Space` property with a single space
and trims the ends of the quote; it alters nothing else. Case, punctuation,
and Unicode form are compared verbatim. The set is named as a property
rather than listed because a list is where implementations part:
`White_Space` includes the non-breaking space, the commonest artefact of
text copied from a web page, and it is what `strings.Fields`, `str.split()`
and `\s` already implement. Line endings need no separate rule, since a
carriage return is whitespace.

Whitespace is where the two signals part, and on purpose. The hash treats
trailing whitespace as an edit; the quote treats it as nothing. The hash
asks whether anything changed, the quote whether the words are still there,
and a re-wrapped paragraph or a re-indented block has changed while its
words have not — which is what the context-drift row exists to say. For
everything other than whitespace the two agree about what an edit is: a
curly quote for a straight one, NFC for NFD, a capital at a sentence start,
each is an edit to both, so that when the signals disagree the disagreement
means something.

| quote | document hash | meaning |
|---|---|---|
| present | matches | nothing moved; the claim rests where it was |
| present | differs | **context drift** — the text around the quote changed |
| absent | differs | **quote drift** — the cited text is gone or altered |
| absent | matches | **quote drift** — the quote never matched this document; it was miscopied or taken from another revision |
| present | none | nothing the quote can see has moved; the hash is unverified |
| absent | none | **quote drift**, with nothing to say about whether the document changed |

A malformed hash takes the *none* rows: it is read as no hash at all.

The context-drift row is why hashing the quote alone is not enough. A document
reading "In staging, the billing service listens on 443" yields the claim
"the billing service listens on 443"; changing *staging* to *production*
falsifies the claim without touching a character of the quote. Hashing only
the document catches it, at the cost of flagging every unrelated typo — so
recording both is what separates "something moved near my claim" from
"something moved somewhere in this file".

The fourth row is the one a miscopied quote produces, and the one this
format's original design called impossible, on the assumption that a quote
is always taken from the bytes that were hashed. It says the quote was wrong
when it was written, not that the document moved, and a report should say
so: "the quote does not appear, though the document is unchanged" reads as
a contradiction and sends a reader to check a file that never changed. The
inference is available only when the hash matches. With no hash the quote
is the whole signal, and its absence says nothing about the document.

The rule is format-blind. Folding removes whitespace and nothing else, so it
does not strip the `>` on a blockquote's continuation line, the `//` inside
a wrapped code comment, or the `#` in wrapped YAML. A quote that spans such
a wrap does not appear, and is taken from within one line instead. Teaching
the rule a document's syntax would be the first of many edge cases on which
implementations diverge, for a case a writer can avoid by hand.

Drift is a condition for a reader to resolve, never a validation failure. A
claim whose source has drifted stays valid, readable, and citable.

**Verification is best-effort.** Nothing obliges a consumer to fetch
anything. A source that cannot be fetched, hashed, or quoted — a
conversation, a recollection, a page behind a login — is a legitimate source,
and such provenance is reported as *unverified* rather than absent or
invalid. A validator running offline reports references as not checked and
does not fail.

**A redacted signal is not a moved one.** When a [redaction](#redaction)
removes `quote`, `ref`, or `hash`, verification proceeds with what remains:
a claim whose quote is redacted and whose `ref` and `hash` remain is checked
by the hash alone, as a reference that never carried a quote is — not as
the table's *absent* rows, which mean a quote that no longer appears; a claim whose
`ref` is redacted cannot be fetched, and is unverifiable. Neither is ever
reported as drift — nothing happened to the source. For the same reason as
a drifted one, a `defect` declared against an object whose quote or `ref` is
redacted is **unverifiable**: the text the claim is said to have misread is
no longer one a reviewer can read.

A redaction is also the remedy when a quote turns out to disclose too much:
redacting `source.document.quote` keeps the claim live and the source
identified, and removes the verbatim text.

**A quote carries source text.** It reproduces the source verbatim inside the
claim file, so the claim's effective scope governs the exposure of that text.
Implementations SHOULD warn when a claim's effective scope is wider than the
material it quotes, where that is known. Unlike a synthesis, which summarises
its inputs, a quote discloses its source completely.

The same is true of attribution. Promoting an object publishes its
`source.author` URI with it, and a `document.author` discloses *who is being
quoted* as completely as the quote discloses what they said. Neither is a
gate — no promotion is refused on this basis — but a reviewer should read
both as disclosures. Particular files are never served in a feed, so the URI
is the whole exposure, and it is the URI the person chose to be cited under.

---

### `DPARTICULAR`

A particular is a specific, identifiable thing in the world — a person,
project, concept, place, or organisation. Claims are anchored to particulars.
The term is used in its philosophical sense: a concrete individual instance,
distinct from a universal or category.

```yaml
id: par_01916f03-b680-71a2-bad4-40b49d5a5a6d
type: particular
uri: https://example.com/particulars/project-x   # globally unique; resolvable once published
label: Project X                                  # human-readable, non-canonical
aliases:
  - ProjectX
  - project_x
```

A particular is the one object updated in place: `particular_define`, given
its URI, may rewrite its `label` and `aliases`; without one, it only adds
aliases (see [Minting URIs](#minting-uris)). Its `id`, `type`
and `uri` never change, and nothing else about it is ever modified — it is
not retracted or redacted; two particulars found to be one thing are
[merged](#merge-records).

The `uri` field is what makes cross-source reasoning possible. Two independent
publishers pointing at the same URI are making claims about the same thing,
regardless of local IDs or labels. For well-known subjects, existing URIs —
Wikidata, DBpedia, ORCID, a DOI, a GitHub URL — are preferred over minting new
ones.

People and agents are particulars too, and the ones that matter most for
provenance: a claim's `source.author` and a document's `author` are
references to particulars (see [Source](#source)). Prefer a global URI for a
person — an ORCID, a DID, a GitHub profile — over a minted one, because an
author is the one particular that recurs across workspaces and needs the
same identity in each. A person's particular carries the URI they are
willing to be cited under at the widest scope their claims may reach:
particular files are never served in a feed, so that URI is the whole of
what a public consumer learns about them. For the same reason an
implementation never mints a person's particular as a side effect — not on
`init`, not when applying `defaults.source.author`, not when writing a
claim. A minted `urn:dkf:…:ben` is opaque where `ben` was readable and,
being workspace-local by construction, carries none of the cross-workspace
identity that is the whole value of an author URI. Until the person defines
themselves, their name is written unchanged and reported as unresolved.

A URI must be **globally unique**. It is not required to be resolvable until
the particular is published to `public` scope: most things an agent learns
about — a module, a decision, an internal service — have no public URL.

#### Minting URIs

When `particular_define` is called without a `uri`, the implementation mints
one:

- `<base-uri><slug>` when the workspace declares a `base-uri` (see
  [`dkf.yaml`](#dkfyaml)), e.g. `https://example.com/particulars/project-x`;
- otherwise `urn:dkf:<workspace-id>:<slug>`, e.g.
  `urn:dkf:01916cb5-32a0-7001-90a6-6195d31a5bb6:project-x`.

`slug` is derived from the label: lower-case it, apply Unicode NFKD and strip
combining marks, collapse every run of characters outside `[a-z0-9]` to a
single `-`, and trim leading and trailing `-`. `Café Société` becomes
`cafe-societe`.

A label with no `[a-z0-9]` character after folding — `#`, `東京`, `Ωμέγα` —
has an empty slug, and nothing is minted for it. The call is refused and
nothing is written, and the refusal says an explicit `uri` is required:
`東京` can take its Wikidata URI. Without the refusal, every such label
would mint the same bare `base-uri` or `urn:dkf:<workspace-id>:`. A label
with any character the slug keeps mints as usual: `C 東京` mints `…:c`.
Falling back to the particular's id was rejected, because the same label
would mint a new URI each session. Keeping letters from other scripts in the
slug, as an IRI, was rejected for now, because it would change the minted
URI of labels that mix scripts and slug today, such as `Café 東京`.

The slug makes the URI readable; it does not decide what the label names.
It discards everything outside `[a-z0-9]`, so labels for different things
share one: `C`, `C#` and `C++` all slug to `c`. When the minted URI already
names a particular, directly or through a merge record, `particular_define`
resolves to it only if the supplied label equals, under Unicode case folding,
the label or an alias of a particular in that merge class. That is what stops
an agent re-inventing a subject each session: `project x` finds `Project X`.
The supplied aliases don't count towards the match, or `C#` with alias `C`
would land on `C`. Resolving this way never changes the particular's label;
supplied aliases it lacks are added, and none are removed.

Otherwise the call is refused and nothing is written. The refusal names the
existing particular's `id`, `uri` and `label`, and says that a different
thing needs an explicit `uri` — `C#` can take its Wikidata URI beside the
minted `c` — while the same thing can be referred to by its URI or id, or
given the new label as an alias. `Cafe` after `Café` is refused too: a
refusal costs one more call, and a silent conflation costs every claim
written afterwards with nothing to report it. Making the slug unique instead
— `c-2`, or spelling `C#` as `c-sharp` — was rejected: the first makes a
minted URI depend on what else the workspace holds, and the second only
moves the collision while changing URIs already minted.

With an explicit `uri`, the caller has named the particular, so
`particular_define` is idempotent on it and may rewrite the `label` and
`aliases`. That is how a particular is renamed.

This specification claims the `urn:dkf:` namespace for this purpose, and at
v0.1 it is **deliberately unregistered**. The NID syntax conforms to
RFC 8141, every minted URN embeds the workspace UUID — so colliding with any
other use of the NID requires colliding a UUID — and formal registration,
which would change no identifier, may be pursued after v0.1. Publishers are
encouraged to configure a `base-uri` instead, and a merge record can later
join a URN to a public URI.

A particular's `uri` may change only while the particular has never been
published. After publication, the only way to join two URIs is a
[merge record](#merge-records).

---

### `DCLAIM`

A claim is an assertion about a particular, with full source provenance.

```yaml
id: clm_01916f03-b680-71a3-974f-9401ba374e1f
type: claim
subject: par_01916f03-b680-71a2-bad4-40b49d5a5a6d
content: |
  Project X uses a microservices architecture, with separate
  services for auth, billing, and core API.
source:
  author: ben
  harness: claude
  model: claude-sonnet-4-6
  document: https://example.com/docs/architecture.md
context:
  scope: organisation       # personal | organisation | public — required
  topics:                   # optional
    - architecture
    - distributed-systems
timestamp: 2024-08-20T09:00:00Z
evidential: observed        # observed | inferred | held — required
confidence: 0.9
```

`context` and `context.scope` are **required on disk** for every claim and
synthesis. `context.topics` is optional and defaults to empty. When a caller
omits scope, the *writer* applies the workspace default (or `personal`) before
the file is written.

The value in the file is the object's **asserted** scope. Because claims are
immutable it never changes; an object is shared more widely by adding a
[promotion record](#promotion-records), which yields its *effective* scope.
Readers never infer a scope from configuration: eligibility for a feed is
decided by the object file together with the promotion records, and by nothing
else.

#### What backs a claim

Every claim declares an **`evidential`**, answering what would settle it:

| value | the claim is backed by |
|---|---|
| `observed` | someone or something looked |
| `inferred` | reasoning from other claims |
| `held` | nothing external; it is a position |

It is **required, and there is no default.** A writer must not choose a value
on the caller's behalf: if absence meant `observed`, the laziest path would
produce the most authoritative-looking output, which is the failure
`context.scope` is required on disk to prevent.

Readers are lenient, as everywhere else in this format. A claim written
before this field existed is valid, readable, and citable, and its warrant is
reported as **`undeclared`** — which is not a fourth value, is not something
a writer may emit, and is not a synonym for `observed`. It means the warrant
cannot now be established. Claims are immutable, so there is no way to
backfill one; the distinction ages out as new claims are written rather than
being migrated, and that is the honest outcome — backfilling would mean
inventing warrants for claims nobody can still interrogate.

A note on the third value: `held` is not strictly an evidential. Languages
that mark evidentiality grammatically mark *sources of information* —
witnessed, reported, inferred — and none of them mark "this is my opinion",
because a value judgement is not information-sourced. The axis here is
therefore what *backs* a claim, and `held` is the value meaning nothing
external does.

#### Confidence

`confidence` is the inverse probability that the claim is mistaken. It
applies to `observed` claims, whose evidence may have been misread, and to
`inferred` ones, whose reasoning may be invalid.

**A `held` claim carries no confidence.** Writers refuse to create one;
validators fail validation on one, reporting `confidence_on_held`; and
readers still read the file — it cannot be corrected, so a reader that
rejected it would strand it permanently. It is the first rule where the
write-side and read-side verbs genuinely differ, which is why all three are
named. A position is not mistaken in the way a
probability describes: it is not on the scale rather than scoring badly on
it. Attaching a number to a claim nothing backs is the one place this format
would let you assert weight without warrant — and in a format written mostly
by agents, a fluent unsourced judgement carrying `confidence: 0.9` is the
most plausible bad claim it will ever hold.

There is deliberately no field recording strength of conviction. It is a
different quantity, and a numeric one would launder social force into
something that sorts and aggregates; where it matters it belongs in
`content`, which is where this format keeps reasoning. Confidence on an
`undeclared` claim is reported as unverified rather than rejected — every
existing workspace has some.

#### What an inference rests on

An `observed` claim points at its evidence through `source.document`. An
`inferred` claim's evidence is other claims, and **`basis`** names them: a
non-empty list of the ids of the claims and syntheses it was inferred from.
An empty `basis` fails validation: it would mean nothing that absence doesn't.

```yaml
id: clm_01a1b2c3-4d5e-7f60-8a9b-0c1d2e3f4a5b
type: claim
subject: par_01a1b2c3-4d5e-7f60-8a9b-0c1d2e3f4a50
content: |
  Certificate renewals go wrong when the DNS TTL is long.
source:
  author: ben
  harness: claude
context:
  scope: organisation
  topics:
    - operations
timestamp: 2026-10-30T09:00:00Z
evidential: inferred
basis:
  - clm_01a0f1e2-3d4c-7b5a-9f8e-7d6c5b4a3f21
  - clm_01a12c3d-4e5f-7a6b-8c9d-0e1f2a3b4c5d
  - clm_01a17e8f-9a0b-7c1d-8e2f-3a4b5c6d7e8f
confidence: 0.7
```

A basis is evidence, not a set of synthesis inputs. It carries ids only, with
no `role` or `weight`, because nothing in it is a thesis or an antithesis.
And it changes nothing about which synthesis is `current`. The rules:

- **Only an `inferred` claim carries one.** An `observed` claim's evidence is
  a document, a `held` claim has none by definition, and a synthesis has
  `inputs`. Writers refuse a basis anywhere else. A file that carries one
  anyway fails validation as `basis_not_inferred`, but is still read, for the
  same reason as `confidence_on_held`.
- **It cites existing DKF objects.** Each id must be a claim or synthesis in
  the workspace, and a dangling id fails validation. A basis may cite a
  retracted object; the claim is then stale from the start, which is the
  honest report. A basis never cites the claim that carries it, or an object
  of another format. Something outside DKF is reached through an `observed`
  claim about it, whose `source.document` cites it.
- **Citing is not synthesising.** What a basis names stays `unsynthesised`,
  and retracting it makes the inferred claim `stale` (see
  [Conflict semantics](#conflict-semantics)).
- **Absence is reported, not refused.** An `inferred` claim without a basis
  is valid. Validators report it as `inferred_without_basis`, a fact about the
  corpus, in aggregate, since no existing claim can be given one, and
  `claim_assert` warns when it writes one.

**Induction is an inferred claim with a basis.** A rule of thumb drawn from
several instances, such as the claim above, lists the instances as its
basis. There is no synthesis `method` for induction, because a synthesis
becomes `current` for its subject, and one rule of thumb is a belief about a
subject, not the reconciled whole. A later counterexample is reconciled as
any disagreement is, usually as a `qualification` synthesis citing the rule
and the counterexample. How many instances a rule rests on, and how recent
they are, is read from its basis and their timestamps. It is not recorded
separately, where it could drift from the basis.

Claims are immutable once created. Correction happens through synthesis or
retraction, never overwriting. Retraction is recorded, not deletion —
provenance must always be traversable. Text that should no longer be
readable is [redacted](#redaction): removed, with the removal recorded, and
the object kept.

---

### `DSYNTHESIS`

A synthesis is a resolved claim derived from one or more thesis/antithesis
inputs. It extends `DCLAIM` — it is itself a valid claim and may serve as a
thesis or antithesis input to further syntheses. No intermediate derived-claim
object is needed.

```yaml
id: syn_01933034-b1a0-705f-b788-2c7c58c46e29
type: synthesis
subject: par_01916f03-b680-71a2-bad4-40b49d5a5a6d
content: |
  Project X ran microservices from 2022–2024, with separate services
  for auth, billing, and core API. The architecture was consolidated
  into a monolith in November 2024 to address latency at scale, though
  service boundaries were preserved as internal modules. The auth
  service remains separately deployable for compliance reasons.
inputs:
  - id: clm_01916f03-b680-71a3-974f-9401ba374e1f
    role: thesis
    weight: primary
  - id: clm_01932b8b-c300-70c4-b1f5-270e927328ce
    role: antithesis
    weight: primary
  - id: clm_01932f48-7ce0-72e1-8c4e-af7596e72997
    role: thesis
    weight: qualifying
unresolved: |
  The compliance basis for retaining a separate auth service is
  asserted but not sourced. Flagged for verification.
source:
  harness: claude
  model: claude-sonnet-4-6
method: reconciliation
timestamp: 2024-11-15T14:23:00Z
context:
  scope: organisation
  topics:
    - architecture
    - distributed-systems
confidence: 0.85
```

A synthesis carries `source` exactly as a claim does, and `source.harness` is
required: every synthesis records the harness that produced it. (Earlier
drafts used a separate `produced-by` field. Readers MAY treat a legacy
`produced-by` block as `source` during v0.1 and SHOULD warn.)

Every claim and synthesis carries exactly one `subject`, and it is always
supplied by the caller: `synthesis_create` takes a `particular_id`, and
implementations MUST NOT derive a synthesis's subject from its inputs.

A synthesis declares no `evidential`. It is backed by argument from its
inputs — that is what a synthesis is — so the value is implied and cannot
vary. What does vary is `method`, which names the kind of question that was
at issue:

| `method` | the inputs |
|---|---|
| `reconciliation` | disagreed about a fact, and this settles it |
| `qualification` | are each true, in different contexts |
| `positions` | disagree in a way no evidence settles |

The two are orthogonal: a synthesis is reached by argument whether the
question was factual or evaluative. A `positions` synthesis **may** still
take a position — Aufhebung produces a new position rather than surveying and
declining — but it says what would move it, and `unresolved` is where it
records that the question is not one evidence closes. It may equally hold its
inputs open and conclude nothing, and it records which in `concludes`.
Recording an evaluative conclusion as `reconciliation` is invalid: no factual
disagreement was settled.

**`concludes`** is a boolean, valid only on `method: positions`, and in the
canonical order it immediately follows `method`. `concludes: true` means the
synthesis reaches an evaluative conclusion; `concludes: false` means it holds
its inputs in tension and concludes nothing:

```yaml
method: positions
concludes: false
content: Both are held. Neither has been given up.
unresolved: Whether these are one want or two.
```

`synthesis_create` requires it on a `positions` synthesis and refuses it on
any other method, since a `reconciliation` or a `qualification` always
concludes. A `positions` synthesis written before the field existed is valid
and is read as `concludes: true`. Validators report it as
`positions_without_concludes`, in aggregate, because the file cannot be
corrected. `concludes` on another method fails validation as
`concludes_not_positions`, and the file is still read. A `concludes` that is not a
boolean fails validation.

It is a field and not a fourth method because the question asked is the
same either way. Only its outcome differs, and only for `positions`. It is
not named `resolved`, which would read as the opposite of `unresolved` when
the two say different things: a concluding synthesis still records what
would move it. Nor is it named `held`, which is already an `evidential` value
meaning something else. How held-open syntheses are tracked once newer ones
absorb them is in [Conflict semantics](#conflict-semantics).

Marking a claim `held` does not exempt it from reconciliation. Two conflicting
positions are still unsynthesised and still want a synthesis — one of a
different kind. The label changes what the work is, not whether there is
work.

Inputs MAY have a different `subject` than the synthesis. A claim about a
library can legitimately inform a synthesis about the project that uses it.
Note that citing it does not count as synthesising it for the library's own
particular — see [Conflict semantics](#conflict-semantics). This is also why
the subject cannot be inferred: for a synthesis about project X citing a claim
about library Y, first-input, most-common-input, and all-inputs-agree each
give the wrong answer.

The `unresolved` field is required. A synthesis that makes no acknowledgement
of what it could not reconcile is considered malformed. When the producer
considered the question and found nothing outstanding, the conventional value
is the exact string `None identified`; this lets tooling distinguish
"considered and empty" from "forgotten". A missing, null, or empty
`unresolved` is invalid.

Consumers that do not implement synthesis reasoning MUST treat a `DSYNTHESIS`
as a `DCLAIM` using its `content` field, ignoring synthesis-specific fields.

---

### Retraction

Retraction is recorded by appending a `retracted` block to the retracted
object's own file:

```yaml
# claims/clm_01a01ed5-c040-73b0-ba7b-da8a27ab53a6.yaml
id: clm_01a01ed5-c040-73b0-ba7b-da8a27ab53a6
type: claim
subject: par_01916f03-b680-71a2-bad4-40b49d5a5a6d
content: The billing service listens on port 443.
source: {author: ben, harness: claude}
context: {scope: organisation}
timestamp: 2026-08-20T11:02:00Z
retracted:
  timestamp: 2026-08-21T09:12:00Z
  reason: "Port is 8443, not 443 — deploy/config.yaml:12"
  source: {author: ben}
  kind: defect                                             # optional
  superseded-by: clm_01a02396-7ca0-718d-9a6e-86fd10508af1  # optional
```

Rules:

- Adding a `retracted` block is one of **exactly two permitted
  modifications** to an existing claim, synthesis, merge record or
  promotion record; the other is [redaction](#redaction), which applies to
  claims and syntheses only. `timestamp`, `reason`, and `source` are
  required. A particular is never retracted; `particular_define` updates its
  `label` and `aliases` instead (see [`DPARTICULAR`](#dparticular)).
- It is never removed. Reinstatement is a new claim or synthesis that cites
  the retracted object. A redaction may remove its `reason`, and only that:
  the block stands, the object stays retracted, and its `kind` still counts.
- Syntheses are claims and may be retracted. Merge records may be retracted.
- The index mirrors it as `retracted: true`.

The marker lives on the file rather than in a separate object because the
consumer most likely to misuse a retracted claim is one that opens only that
claim's file. A reader that ignores the format entirely still sees the
retraction beneath the claim.

**`kind`** is optional and records *why* the claim died. It has three values,
which are not a taxonomy but the three joints in the chain the claim depends
on:

```
   claim ─────────▶ source ─────────▶ world
     │                 │                │
     ▼                 ▼                ▼
 misreads what    the source        the world
 the source says  was wrong         moved on
     │                 │                │
  defect      provenance-failure   supersession
```

There is no fourth joint, which is why this closure should stay closed.

`kind` is **declared**, never guessed. In particular it MUST NOT be derived
from whether `superseded-by` is present: that field answers whether anything
replaced the claim, which is a different question. The most common defect —
a typo-grade misreading — is corrected by asserting the right value and
pointing at it, so defects routinely carry a replacement; and a claim
retracted because its subject was decommissioned is an honest supersession
with nothing to point at.

Where the retracted object cites a document that can be fetched, an
implementation should report the observed drift alongside the declared kind
as an observation, and leave the judgement to the reader.

It must **not** treat an unchanged hash as evidence against a declared
`supersession`. Drift is a signal about the *source* joint; supersession
asserts that the *world* moved, and the format has no way to tell a document
that describes current state from one dated by design. A claim sourced from
an architecture decision record, an incident report, or a commit-pinned URL
cites something that is supposed to stay byte-identical while the world moves
on, so the check would fire on the ordinary case forever.

The sound check runs the other way: a `defect` declared against a document
that *has* drifted is **unverifiable**, because the text the claim is said to
have misread is no longer the text a reviewer can read. That is a statement
about what can be checked rather than a guess about intent. Checking covers
retracted objects for this reason — the finding is about the retraction, not
about a live claim.

Where the source carries no hash or cannot be fetched, the kind stands
unverified and no warning is due.

**`superseded-by`** is an optional pointer for typo-grade corrections where a
full thesis/antithesis synthesis would be ceremony. It MUST reference an
existing claim or synthesis; validators reject a dangling target. It is
informational — for readers and `lineage_trace` — and does not make the target
an input of anything, nor does it count as synthesis for conflict detection.

---

### Redaction

Retraction says a claim is wrong and keeps its text, because a correction is
only checkable against what it corrected. Sometimes the text itself is the
problem: a true claim carrying a third party's medical detail, a quote that
discloses more of a private source than the claim needs, a retraction reason
that repeats what it retracts. Redaction removes the text and keeps the
object — its id, its place in the lineage graph, and a record of who removed
what, when, and why:

```yaml
# claims/2026-08/clm_01a01ed5-c040-73b0-ba7b-da8a27ab53a6.yaml
id: clm_01a01ed5-c040-73b0-ba7b-da8a27ab53a6
type: claim
subject: par_01916f03-b680-71a2-bad4-40b49d5a5a6d
source:
  author: ben
  harness: claude
  document:
    author: urn:dkf:01a0…:jane
    hash: sha256:9f2a…
context: {scope: personal}
timestamp: 2026-08-20T11:02:00Z
evidential: observed
retracted:
  timestamp: 2026-08-21T09:12:00Z
  source: {author: ben}
  kind: supersession
redacted:
  timestamp: 2026-11-03T10:00:00Z
  reason: Third party's health detail; not needed for the belief
  source: {author: ben}
  fields: [content, source.document.ref, source.document.quote, retracted.reason]
```

The block carries `timestamp`, `reason`, `source` and `fields`, all
required, and is written after `retracted`. Every path in `fields` is absent
from the file, and a field the format otherwise requires — `content`, a
synthesis's `unresolved`, a mapping's `ref`, a retraction's `reason` — is
valid when absent **only** because the block lists it. That is what lets a
validator tell a redaction from a malformed file.

**What can be redacted is a closed set:** `content`, `unresolved` (syntheses),
`source.document.ref`, `source.document.quote`, `source.document.hash`, and
`retracted.reason`. A writer refuses any other path, and a validator
rejects a file listing one. It is closed because each member has a defined
consequence below, and because none of them is mirrored in the
[index](#indexyaml): `subject`, `context`, `timestamp`, `source.author` and
`source.document.author` are, and sealed segments never change, so a
redaction must never change an entry. That costs something — `topics` such as
`health` can be revealing, and `document.author` names the person a claim
was reported from — and is left to a later version that can mask entries. A
bare-string `document` is its `ref`: redacting `source.document.ref` removes
`document` altogether. On a mapping the other members stay, which is how
`author` survives in the example. Only claims and syntheses are redacted;
particulars, merge records and promotion records are not.

**Redaction is not a kind of retraction.** They answer different questions —
retraction whether the claim is true, redaction whether it should be
readable — and an object may carry either block, both, or neither. A wrong
claim can stay readable forever, and a true one can need redacting. Folding
redaction into `kind` would also corrupt what `kind` is for: a `defect`
counts against the harness and the author that produced the claim (see
[Trust and Provenance](#trust-and-provenance)), and a redaction is no
evidence that anyone did anything wrong. There is still no fourth joint.

**Redacting `content` withdraws the object.** A claim with no content carries
no belief, so it is treated exactly as a retracted one. The format calls
both **withdrawn**: retracted, or with `content` redacted. A withdrawn object
is out of recall unless retracted objects are asked for, is never `current`,
is in no `unsynthesised` set, stands in no asserted-by or reported-from
relation, and makes everything citing it `stale` — wherever this
specification says "retracted" of what is excluded or what goes stale, it
means withdrawn. Redacting **only evidence** — `ref`, `quote`, `hash` —
leaves the assertion standing: the claim stays live, and its source becomes
partly or wholly unverifiable (see [Drift](#drift)). That is the commoner
case in practice, because a quote reproduces its source verbatim and travels
with the claim when it is promoted. Redacting only a synthesis's
`unresolved` leaves it eligible to be `current`, since its belief is its
`content`.

**It is irreversible and never implicit.** The block is never removed and a
redacted field is never restored; reinstatement, as for retraction, is a new
claim or synthesis. A file carries at most one `redacted` block: redacting
again replaces its `timestamp`, `reason` and `source` and makes `fields` the
union of old and new. Nothing redacts as a side effect — not retraction, not
promotion, not merge, not synthesis. The `reason` must not restate what it
removed; no tool can check that, so it is a rule for whoever writes one.

**Redaction does not cascade.** No other object changes. But when an object's
content is redacted, three kinds of object may repeat it in their own text:
syntheses citing it as an input, inferred claims citing it in their `basis`,
and the claim its retraction's `superseded-by` names. Those already `stale`
are told to re-reason; that is not the same as being told their prose may
contain what was just removed. Each one that is not itself withdrawn is
reported as **`restates_redacted`**, naming the redacted object — a finding
about an object, reported per object, because redacting it or not is decided
there. It stops being reported when the candidate is withdrawn. No tool
judges whether the text actually restates anything; a person reads it. There
is no record for "looked, it's fine": the finding is noisy rather than
silent, and a dismissal record can be added if the noise proves costly.

**What redaction does not remove.** It removes text from the object's current
file, and so from what a conformant implementation reads, recalls, serves,
and embeds — the [semantic cache](#recall-by-query) deletes the vectors of
a redacted field, because an embedding can disclose what it was computed
from. It makes no claim about anything else: earlier versions in version
control, clones, crawlers, and consumers that fetched the object before. In
a git workspace the text stays in history, and an implementation whose store
is a git repository MUST say so when it redacts. An implementation whose
store controls access to prior versions — a database, a hosted service — MAY
restrict it; nothing in the format depends on whether it does. Erasure from
history is a property of the store, not of the file, and this format
specifies the file.

Redaction requires a `dkf/0.3` workspace; see [Migration](#migration).

---

### Merge records

`particular_merge` declares that two URIs denote the same particular. It
produces a merge record and rewrites nothing:

```yaml
# merges/mrg_01a023a7-e1c0-70a7-9232-ad5090460a2d.yaml
id: mrg_01a023a7-e1c0-70a7-9232-ad5090460a2d
type: merge
uris:
  - https://example.com/particulars/project-x
  - urn:dkf:01916cb5-32a0-7001-90a6-6195d31a5bb6:projectx
reason: Same project; the URN was minted before the public URI existed.  # optional
source: {author: ben, harness: claude}
timestamp: 2026-08-21T09:30:00Z
```

`uris` contains exactly two URIs, and the fields are written in the order
shown: `id`, `type`, `uris`, `reason`, `source`, `timestamp`. Merges are keyed
on URIs rather than local ids because a merge routinely spans sources where
only one side has a local particular.

Non-retracted merge records are **symmetric and transitive**: the particulars
they join form an equivalence class. `knowledge_recall`, `conflict_detect`,
and `lineage_trace`, given any member of a class, operate over the whole
class, and so do the asserted-by and reported-from relations of
[Source](#source), computed over the class of the resolved author. Claims
keep their original `subject` and their original `source` values; nothing is
moved or rewritten. A merge is undone by retracting it, which removes only
that edge.

---

### Promotion records

Claims are immutable, so a claim's scope cannot be rewritten to share it more
widely. `knowledge_publish` instead records the decision:

```yaml
# publishes/pub_01a0f3c1-4d20-7b8e-9a11-6c2f4e7d9b03.yaml
id: pub_01a0f3c1-4d20-7b8e-9a11-6c2f4e7d9b03
type: publish
claims:
  - clm_01916f03-b680-71a3-974f-9401ba374e1f
  - syn_01933034-b1a0-705f-b788-2c7c58c46e29
scope: public
reason: Architecture history cleared for the public docs site.   # optional
source: {author: ben, harness: claude}
timestamp: 2026-08-22T09:30:00Z
```

`claims` lists at least one claim or synthesis id, and the fields are written
in the order shown: `id`, `type`, `claims`, `scope`, `reason`, `source`,
`timestamp`.

An object's **effective scope** is the widest scope named by a non-retracted
promotion record covering it, or its asserted `context.scope` when none does,
ordering `personal` < `organisation` < `public`. Feed eligibility is computed
from the object file together with the promotion records — never from
`dkf.yaml`.

**Promotion may only widen.** A record naming a scope narrower than an
object's asserted scope is invalid. This fixes the direction in which the
format fails: a consumer that ignores `/publishes/` and honours
`context.scope` will withhold something that was in fact authorised, but it
can never expose something that was not. If narrowing were expressible, that
same consumer would read `public` on a file that had since been restricted and
leak it. Narrowing is done by retracting the promotion — which is visible on
the file a naive consumer already opens — or by retracting the object.

**Promotion does not cascade.** Promoting a synthesis does not promote the
claims it cites, so a public consumer may receive a synthesis citing input ids
it cannot resolve. That is the intended default: cascading would silently
widen an entire lineage, and promotion is meant to be explicit and deliberate.
Publishers who want a traversable public chain promote the inputs too. The
same holds for an inferred claim's `basis`: promoting the claim leaves its
basis where it was.

**A synthesis may be wider than its inputs, and that is warned rather than
forbidden.** Reconciling narrowly-scoped evidence into a conclusion that can
be shared is a legitimate reason to synthesise, and no tool can judge whether
the resulting prose discloses its sources — so the judgement belongs to
whoever reviews the change. Implementations SHOULD warn when a synthesis's
effective scope is wider than the effective scope of any input it cites, and
report that condition as `scope_wider_than_inputs`. They must not reject the
synthesis, and must not try to decide whether its content in fact reveals its
inputs.

The comparison is between *effective* scopes on both sides, which matters in
both directions: an input promoted to match the synthesis is no longer a
concern, while a synthesis promoted past inputs that were never widened is.
For the same reason the condition belongs to workspace state rather than to
the synthesis file — a promotion can create it, or clear it, without either
file changing. Implementations evaluate it when a synthesis is created, when
`knowledge_publish` promotes one, and during validation.

An inferred claim's `basis` counts as its inputs here. Its content may restate
what its basis says, so an inferred claim wider than any basis member is
reported as `scope_wider_than_inputs` in the same way, evaluated at the same
three moments, and is never rejected for it.

A promotion is retracted like any record, after which the objects it covered
revert to their asserted scope and leave future feeds. Retraction cannot
recall what an external consumer already fetched; nothing in this format can.

---

## Object Model

```
DPARTICULAR   the anchor — a specific, identifiable thing, people included

DCLAIM        an assertion about a particular
                ← source: who/what asserted it — author is a particular
                ← subject: which particular it concerns
                ← context: scope (required) and topics

DSYNTHESIS    extends DCLAIM
                ← inputs[]: N claims with role and weight
                ← unresolved: what wasn't fully reconciled
                ← source.harness: required
                → is itself a valid input to further syntheses

records       retraction — a block appended to any of the above
              redaction  — a block recording text removed from a claim or synthesis
              merge      — joins two particular URIs
```

The lineage graph is a directed acyclic graph of claims. The full graph is
always preserved and traversable.

### Conflict semantics

Without an LLM in the loop, "contradiction" is not computable. What *is*
computable is what has not been reconciled, and every consumer can rely on
that. For a particular (or merge equivalence class):

- **current** — the most recent non-withdrawn synthesis whose `subject` is in
  the class, ordered by `timestamp`, ties broken by id.
- **unsynthesised** — non-withdrawn claims and syntheses with `subject` in the
  class that are not in the transitive `inputs` of `current`. The transitive
  `inputs` follow synthesis `inputs` only, not a claim's `basis`.
- **stale** — non-withdrawn claims and syntheses with `subject` in the class
  that cite a withdrawn object, directly or transitively, through `inputs` or
  `basis`.
- **open** — non-withdrawn syntheses with `subject` in the class and
  `concludes: false` that are `current` or in its transitive `inputs`, and
  that no other synthesis in that lineage carrying `concludes` cites directly
  as an input. Empty when `current` is absent.

An object is **withdrawn** when it is retracted or its `content` is
[redacted](#redaction). Until redaction existed the two words meant the same
thing.

**The current belief about a particular is `current`**, even when claims
post-date it. Those later claims are not silently the new belief; they are
surfaced as `unsynthesised` until a synthesis absorbs them. A `current`
carrying `concludes: false` is not a belief: it is identified as **held
open**. A recall returns the class's `open` set limited by its `author`,
`scope` and `include_retracted` filters, and never by `entry_limit` (see
[Bounding a recall](#bounding-a-recall)).

**A held tension stays visible after it is absorbed.** Any later synthesis
about the particular must cite the previous `current`, even one about an
unrelated question, so a held-open synthesis soon sits deep in the lineage.
`open` keeps it in view:

- a synthesis with `concludes: true` that cites it **settles** it;
- a synthesis with `concludes: false` that cites it **carries it forward**,
  and `open` lists the newer one in its place;
- a `reconciliation` or `qualification` that cites it leaves it open.

A held-open synthesis not yet in the lineage of `current` is not in `open`;
it is `unsynthesised`, like anything else not absorbed. A later claim about
the particular reopens a held tension exactly as it reopens any synthesis: the
claim is `unsynthesised` and the particular is reported. A `positions`
synthesis without `concludes` is read as concluding, so it is never in `open`
and it settles what it cites.

`conflict_detect` reports a particular when:

- `current` exists and `unsynthesised` is non-empty; or
- `current` does not exist and `unsynthesised` has two or more members; or
- `stale` is non-empty.

The suggested synthesis priority is `|unsynthesised| + |stale|`. Whether any
two members actually contradict is the reasoning harness's judgement, not the
tool's. `open` is returned with each particular reported, but never causes a
report or adds to priority: a tension held on purpose is not outstanding work.

Two consequences follow:

- **Retraction does not cascade by mutation.** Retracting an input leaves the
  syntheses that cite it untouched — they are immutable and were already
  reasoned. They are reported as `stale` until a newer synthesis supersedes
  them. A `superseded-by` pointer is not synthesis: the replacement object is
  `unsynthesised` like any other. Redaction does not cascade either: a
  synthesis citing a content-redacted input is `stale`, unchanged, and also
  reported as `restates_redacted` (see [Redaction](#redaction)).
- **Cross-particular inputs are per class.** A claim about Y cited by a
  synthesis about X is not thereby synthesised for Y.
- **Citing in a basis is not synthesis.** What an inferred claim's `basis`
  names stays `unsynthesised`, for its own particular or any other. A
  synthesis that cites an inferred claim has reconciled that claim, not the
  basis behind it. Retracting something in a basis makes the inferred claim
  `stale`, and any synthesis citing it stale too. Claims are immutable, so a
  stale inferred claim leaves the set only when it is retracted, usually with
  `superseded-by` pointing at a claim whose basis is revised. Readers that
  predate `basis` miss this staleness but read every file: their sets are a
  subset of these, never a contradiction.

Merge records take part in this, because they decide which particulars share a
class. Promotion records do not: they are not knowledge, they form no class,
and they change no conflict set.

---

## Unbounded History, Bounded Work

A workspace never shrinks. A retraction appends, a synthesis keeps its
inputs, and no object is deleted — a redaction removes text from one, never
the object — that is the product, and it means a
workspace grows for as long as anyone learns anything in it. What must not
grow with it is the cost of touching it. This specification requires that no
operation it defines read data in proportion to the workspace's history when
the operation concerns a bounded part of it: reading the objects of a period,
appending an object, checking the index for drift, and enumerating what
changed since a point must each cost in proportion to what they touch. A
proposed layout or index shape is judged against that.

The numbers that made it a rule: parsing a single-document index of 105,000
entries, with no object files beside it, takes 1.3 s and peaks at 700 MB
resident, about 6.7 KB per entry — and that is the index alone. A full
drift check over real object files, which rebuilds before it compares,
measured on the implementation side at about 29 KB per entry at the margin
(particulars-cli#11), so a million-object workspace is tens of gigabytes to
check. The two figures measure different things and agree on the one that
matters: the cost is linear in history. A flat `claims/` directory has its
whole git tree object rewritten on every commit that adds a claim; and
hosted directory listings truncate at a thousand files, which a workspace
adding fourteen objects a day reaches in two months. None of these is a filesystem limit — APFS and NTFS are effectively
unbounded, ext4 handles millions per directory. They are limits of the
shapes, and shapes can be chosen.

---

## File Layout

```
/dkf.yaml                      workspace marker and configuration
/dkf.md                        optional conventions for agents — see below
/.dkf                          optional pointer, when tools start elsewhere

/particulars/
  2024-08/
    par_01916f03-b680-71a2-bad4-40b49d5a5a6d.yaml

/claims/
  2024-08/
    clm_01916f03-b680-71a3-974f-9401ba374e1f.yaml
  2024-11/
    clm_01932b8b-c300-70c4-b1f5-270e927328ce.yaml
  2026-08/
    clm_01a01ed5-c040-73b0-ba7b-da8a27ab53a6.yaml

/syntheses/
  2024-11/
    syn_01933034-b1a0-705f-b788-2c7c58c46e29.yaml

/merges/
  2026-08/
    mrg_01a023a7-e1c0-70a7-9232-ad5090460a2d.yaml

/publishes/
  2026-09/
    pub_01a0f3c1-4d20-7b8e-9a11-6c2f4e7d9b03.yaml
  legacy/                      only if ids exist from which no month derives
    clm_07m3zp9s2q1r4t8v.yaml

/index.yaml                    derived cache: the current month — see below
/index/
  legacy.yaml                  entries for legacy ids, only if any exist
  2024-08.yaml                 sealed segments, one per earlier month
  2024-11.yaml
  2026-08.yaml
```

That is the `dkf/0.2` layout. A `dkf/0.1` workspace is the same tree with no
month directories — every file directly in its type directory and one
`index.yaml` holding every entry — and it stays valid indefinitely; a reader
chooses the layout by the `format` the workspace declares, never by looking
at the directory.

### Sharding

A file's path is derived from its id and nothing else. A UUIDv7 carries its
minting instant in its first 48 bits, so the calendar month of that instant,
in UTC, is the shard: an id minted on 2026-09-05 lives under `2026-09/`
whatever its `timestamp` says. The two are different by design — a claim
about a 2019 document carries `timestamp: 2019-…` and an id minted when it
was written — and only the id can be read without opening the file, by a
crawler holding nothing but an index entry. Every type directory shards by
the same rule, `particulars/` with its dozen files included, so that
derivation is one rule with no per-type exception a consumer must know.

The month is a calendar month rather than a slice of the id's hex — four
hex characters give 49.7-day buckets with no date arithmetic, which is how
git fans out its own object store — because a person reads these paths in
diffs and pull requests, and `2026-09/` says what `01a0/` does not. Month is
the only granularity: a workspace minting thousands of objects a month
would want days, and that is a decision for when there is one.

A month is **sealed** once any id in the workspace was minted **two or more
months after it**. The current month — the newest id's — and the month
before it are open. One month of grace is what makes a git-native format
work: a pull request minted on 28 November and merged on 5 December, after
main has minted in December, lands in November, which is still open. Every
guard bounded by "the newest id in the workspace" misses that case, because
on a branch the newest id is branch-local and the violation appears only at
the merge, where no writer is minting. The grace period also absorbs clock
skew of hours or days at a boundary, so a writer simply mints and dates
retractions at its own clock. The one guard left is the one that was always
necessary: an implementation must not mint into a sealed month or date a
retraction into one, and with a month of grace that takes a clock more than
a month out. A retraction that was decided last month is recorded at the
present with a `reason` that says when — the reason field is where that
belongs. The month a retraction is dated into is the UTC month of its
`timestamp`: `2026-09-01T00:30:00+02:00` is an August retraction, whatever
the writer's wall clock said.

Sealing stops a month gaining files, not its files changing. A file in a
sealed month may change in exactly the ways any existing file may, and there
are three: a claim, synthesis, merge or promotion record gains a `retracted`
block; a claim or synthesis gains or extends a `redacted` block and loses the
fields it lists (`dkf/0.3`); and a particular's `label` or `aliases` are
updated by `particular_define`, never its `id`, `type` or `uri`. None of the
three changes an index entry, a segment, or a segment's `count`, so none
rewrites a sealed segment. Anything else, such as rewriting a claim's
`content`, is forbidden in an open month and a sealed one alike.

What the grace period does not cover is a branch open across *two* or more
boundaries. Such a merge adds a file to a sealed month's directory, and the
segment for that month would have to change. It is detected without
reading any sealed history: each entry under `segments` records the
segment's `count`, which equals the number of files in that month's
directories, and a rebuild or validation compares a listing against the
count and parses nothing unless they differ. A difference is a **late
merge**: validation fails naming the files, and the remedy is DKF's rebase —
re-mint the branch's objects before merging. Rare, visible (a months-old
pull request), and loud, which is the right kind of residual. The
alternative that closes even this case — indexing an entry by the month it
*arrived* rather than the month it was minted, as tombstones already do —
was rejected because it breaks the invariant that a segment holds exactly
the files in its directory, and that invariant is what lets an incremental
rebuild place a new entry without parsing every sealed segment to learn
what is already indexed. Grace width is a dial; one month covers every pull
request this format's own workspace has had, and a wider one can become a
`dkf.yaml` key when a workspace with quarter-long branches asks.

The git consequence is a benefit delivered, not a rule: an old month's tree
object is rewritten only by a late merge, a retraction, a redaction, or an
update to a particular's label or aliases, and never by an ordinary append.

Nothing dates an id but a clock, and a far-future id is always a bad
machine. Under the grace period it is also dangerous, because an id two
months ahead seals the month every correct writer is minting into. So a
validator — which has a clock too — warns, naming the object, on any id
minted or timestamp dated later than now, since a clock a few days fast at
a month end is ordinary and the validator's own clock may be the wrong one;
and it **fails** on an id two or more months ahead of its current month.
The uncertainty is the same in both cases — a validator two months slow
cannot tell itself from an id two months fast — and the rule rests on the
asymmetry of consequence, not of confidence: a validator whose own clock is
two months slow fails a healthy workspace once, loudly, on the machine that
is itself broken, and that is the better error, because the alternative is
accepting an id that seals the month every correct writer is minting into,
which cannot be undone.
Every other machine's validator flags such an id the day it appears, and
the place to catch it is the pull request: the object arrives on a branch,
the DKF check runs `validate` on a correctly set machine, and the check
fails. Caught there, the id never becomes a permanent fact. A file that sits in a
month its id does not derive, or directly in a type directory of a
`dkf/0.2` workspace, is not an object in the wrong place but a validation
failure naming the file and the path its id derives: a reader never guesses
the layout from what it finds on disk.

One shard is not a month. Readers must accept any id matching the format's
lenient pattern, including the draft's truncated ULIDs, and such an id
carries no timestamp: no month derives from it. It lives at
`<type-dir>/legacy/<id>.yaml`, and its index entry in `index/legacy.yaml`.
The trigger is the derivation failing — an identifier part that is not a
UUID, or a UUID of a version other than 7 — so the rule needs no list of
legacy forms; a UUIDv7 with an implausible timestamp still derives a month
and goes there. `legacy` cannot collide with a `YYYY-MM`, the path stays a
function of the id alone, and the stray-file rule stays absolute. The
directory is never sealed — nothing minted its contents, so nothing can
seal them — and no conformant writer adds to it, since writers mint only
UUIDv7; a legacy id can arrive only by copy, merge, or a non-conformant
writer, and a rebuild that finds one reports the difference as ordinary
drift. It is called `legacy` rather than `unknown` because the directory
name should say why the files are there.

### `dkf.yaml`

A workspace is identified by a `dkf.yaml` at its root. Implementations find
the workspace by walking up from the working directory, exactly as git finds
`.git`.

```yaml
format: dkf/0.2
workspace:
  id: 01916cb5-32a0-7001-90a6-6195d31a5bb6   # bare uuidv7; used in urn:dkf: URIs
  base-uri: https://example.com/particulars/  # optional; MUST end in '/'
  conventions: TOPICS.md                      # optional; relative path inside the workspace; default dkf.md
defaults:                                     # optional
  scope: personal
  source:
    author: ben
    harness: claude
```

`format` and `workspace.id` are required; everything else is optional.
Implementations MUST ignore unknown keys so the file can be extended.

`format` names the layout: `dkf/0.1` is flat, `dkf/0.2` is sharded, and
`dkf/0.3` is sharded with [redaction](#redaction). A workspace containing a
`redacted` block is `dkf/0.3`, and validation of a `dkf/0.2` one carrying
such a block fails naming the object and the version required. A
reader MUST refuse to open a workspace whose `format` it does not implement,
naming the version — it must not open the workspace and read what it can.
The rule exists because a change of *shape* cannot be made additively: the
leniency that lets an older reader survive a new field or a new entry type
says nothing about a new layout, and an older reader meeting one would not
fail but glob `claims/*.yaml`, find nothing, and report a small workspace as
a whole one. Partial and silent is worse than refused, and `format` is the
one thing every reader reads first. The rule states what the reference
implementation has done since its first commit — it refuses any `format` it
does not implement, on every verb, naming the version it found — and what
every reader must share. A `dkf/0.2` reader reads both layouts, and no
workspace is obliged to migrate.

`dkf/0.3` changes no shape, and bumps the version anyway, because the same
argument applies to a field that can go *missing*. A `dkf/0.2` reader must
ignore the `redacted` block it does not understand, and would then meet a
claim with no `content`: reject the workspace, or — worse — recall an empty
belief as though it were one. The refusal rule turns both into a clean
refusal naming `dkf/0.3`.

`defaults` are applied by **writers only**, when a tool call omits a value:
`scope` fills `context.scope`; `source` fields fill an incomplete `source`.
Readers never consult `defaults` — every object file is interpretable on its
own.

#### Discovery

Explicit configuration wins: a workspace argument, then an environment
variable. Failing those, implementations walk up from the working directory
and at each ancestor:

1. a `dkf.yaml` makes that directory the workspace;
2. otherwise a `.dkf` file redirects to the workspace it names.

A `.dkf` holds a path on its first non-blank, non-comment line, resolved
relative to the directory containing the pointer or taken as absolute:

```
repo/
  .dkf            → "knowledge"
  knowledge/
    dkf.yaml
  src/            ← a tool started here finds repo/knowledge
```

This exists because tools usually start *above* a workspace rather than
inside one — at a repository root, in an agent session, in a checkout the
session did not choose — and without it every verb fails until someone
supplies a path.

Pointers do not chain: the named directory MUST contain `dkf.yaml`, and a
pointer whose target does not is an error naming both paths. A `.dkf` is not a
workspace marker — it carries no configuration, and a workspace remains
discoverable from inside it whether or not any pointer exists. The redirect is
deliberately not a `dkf.yaml` with a `root:` key, because that file *is* the
marker to every conformant reader, which would make the repository root look
like an empty workspace.

### `dkf.md`

A workspace MAY carry a conventions document: prose addressed to the agents
that write into it, saying what only the workspace can — which topic facets
exist and which tags were retired, that this workspace reads feeds and never
makes a feed a subject, what belongs in which scope. The generic discipline
(recall before you assert, one falsifiable statement per claim, the subject
is the world) travels with the tool; the workspace's own register does not,
and this is its home. By default the document is `dkf.md` at the workspace
root, the prose sibling of `dkf.yaml`; `workspace.conventions` names another
file instead, as a relative path inside the workspace. A workspace with
neither has no conventions, which is not a warning.

The default is DKF-specific on purpose. A generic name — `CONVENTIONS.md`,
`AGENTS.md` — can already exist for another reason at a repository root, and
would be delivered to every knowledge session from the day a server first
started without anyone having asked; `dkf.md` can only exist because someone
meant it. `AGENTS.md` remains a good *value* for the key when the workspace
directory is its own agent scope (`knowledge/AGENTS.md`), since harnesses that
read the repository then pick it up with no DKF support at all.

The document constrains nothing but the model. The specification does not
constrain its content; no reader or validator derives behaviour from it — a
stronger statement than for `defaults`, which writers at least consult — and
it cannot relax a requirement of this specification: a `dkf.md` that says
held claims carry a confidence here has written a wish, and an implementation
that refuses the claim is conformant. What the format models structurally
belongs in the format, not in the prose: authors are particulars resolved by
label or alias, topics are on the index, and a table of the same facts in
`dkf.md` would drift from them with nothing able to reconcile it. Conventions
are for what the format does not model.

`workspace.conventions` is checked **lexically**, on the cleaned path: an
absolute path, or one whose first segment is `..`, is invalid. A relative path
that happens to be a symlink elsewhere passes; the check is about the file
travelling with the workspace, not a security boundary. An invalid value is
treated as if the key were absent and reported as a warning — it never makes
the workspace invalid. Readers that predate the key ignore it, so a strict
rule would open the workspace under an older tool and refuse it under a newer
one, which is the one-tool/next-tool inconsistency the blessed filename exists
to prevent. (`base-uri` is strict because it changes what identifiers get
minted; a conventions path changes nothing structural.)

Keep it short: it rides in every session's context. How it gets there is
described under [MCP Server Tools](#mcp-server-tools).

### `index.yaml`

The index is a lightweight manifest of all IDs, types, subjects, and
relationships. It enables recall and conflict detection without parsing every
file — and without parsing every *entry*: in `dkf/0.2` it is a small root
document for the current month plus one sealed segment per earlier month.

The object and record files are the **source of truth**. The index is a
derived, regenerable cache: it MUST be fully reconstructible from the files,
and a local consumer MUST NOT return wrong results because it is missing or
stale (it may be slower). Two branches that each add a claim will both touch
`index.yaml`; the conflict is resolved by regenerating it, never by hand.

The index nonetheless stays committed, because HTTP consumers cannot list a
directory — for them it is the enumeration mechanism, and they should treat it
as potentially lagging the files.

```yaml
# index.yaml — the root: the segments, and the open months' mints and retractions
format: dkf/0.2
segments:
  - path: index/legacy.yaml
    count: 1
  - path: index/2024-08.yaml
    count: 2
  - path: index/2024-11.yaml
    count: 1
  - path: index/2026-08.yaml
    count: 2
entries:                       # minted in an open month: this month, or last
  - id: pub_01a0f3c1-4d20-7b8e-9a11-6c2f4e7d9b03
    type: publish
    scope: public
    claims:
      - clm_01916f03-b680-71a3-974f-9401ba374e1f
      - syn_01933034-b1a0-705f-b788-2c7c58c46e29
retracted:                     # retracted in an open month or later, whenever minted
  - clm_01a01ed5-c040-73b0-ba7b-da8a27ab53a6
```

```yaml
# index/2024-08.yaml — a sealed segment (an id exists two months later): that month's mints and retractions
format: dkf/0.2
entries:
  - id: par_01916f03-b680-71a2-bad4-40b49d5a5a6d
    type: particular
    uri: https://example.com/particulars/project-x
  - id: clm_01916f03-b680-71a3-974f-9401ba374e1f
    type: claim
    subject: par_01916f03-b680-71a2-bad4-40b49d5a5a6d
    scope: organisation
    topics: [architecture, distributed-systems]
    timestamp: 2024-08-20T09:00:00Z
    author: https://orcid.org/0000-0002-1825-0097
retracted: []
```

```yaml
# index/legacy.yaml — entries for ids from which no month derives; never sealed, never retracted here
format: dkf/0.2
entries:
  - id: clm_07m3zp9s2q1r4t8v
    type: claim
    subject: par_01916f03-b680-71a2-bad4-40b49d5a5a6d
```

```yaml
# index/2026-08.yaml
format: dkf/0.2
entries:
  - id: clm_01a01ed5-c040-73b0-ba7b-da8a27ab53a6
    type: claim
    subject: par_01916f03-b680-71a2-bad4-40b49d5a5a6d
    scope: organisation
    timestamp: 2026-08-20T11:02:00Z
  - id: mrg_01a023a7-e1c0-70a7-9232-ad5090460a2d
    type: merge
    uris:
      - https://example.com/particulars/project-x
      - urn:dkf:01916cb5-32a0-7001-90a6-6195d31a5bb6:projectx
retracted: []
```

The **open months are the newest id's month and the month before it**, and
nothing else decides — not the clock, and not any retraction's timestamp —
so a rebuild is a function of the files alone: two implementations
rebuilding on different days produce the same root and the same segments.
The root's `entries` holds both open months' mints, and its `retracted`
every retraction dated in an open month *or later*: a retraction dated ahead
of the newest mint waits in the root, visibly, until its month seals. A
month seals when a mint lands two months after it: on the first rebuild
after that, the older open month's entries and its retractions move out of
the root into a new segment, `segments` gains its path and count, and the
tail rolls forward — one large diff a month, the shape of a log rotating. A
sealed month in which objects were retracted but none minted yields a
segment with an empty `entries`, which is correct and slightly odd; a month
with neither yields no segment. A
segment is itself a valid index document, `format`, `entries` and
`retracted` — and in `dkf/0.3` `redacted` — and nothing else, and once
sealed it never changes.
`index/legacy.yaml` carries `format` and `entries` only and is listed first.
Segment paths are relative to `index.yaml`.

`retracted` is why, and *when* is the key. Retraction is the one property of
an object that changes after its entry was written, and `retracted: true`
on the entry was the one mutable field in the index — the one thing that
would force a sealed segment to be rewritten. A single list in the root
fixes that and creates the opposite problem: every retraction ever, in the
one document every append rewrites, so an append grows with the history of
retractions — which the principle above forbids. Keying each tombstone by
the month the retraction *happened*, and carrying it in that month's
segment, fixes both. Appending and retracting each rewrite the root, and
the root holds two months' worth of each; nothing rewritten grows with
history. Every sealed segment is byte-immutable in a workspace that
validates, which is what lets git leave its tree alone and lets a remote
consumer fetch a segment once and cache it forever — and "a workspace that
validates" is any whose branches merge within a month of a boundary, which
is every branch this format's own workspace has ever had. Validation
carries both halves of that promise: the count under `segments` proves no
file arrived in a sealed month — a rebuild lists each sealed month's
directories and compares against the count, parsing nothing unless they
differ, and a difference fails validation as a late merge — and the
comparison of every sealed month's `retracted` list against the files
proves no retraction was dated into one. A remote
consumer that sees a segment's count change in the root has its one signal
to refetch that segment; a count that never changes is a segment it never
needs again. "What changed since my last visit" is the root plus the
segments newer than that visit — objects minted and objects retracted,
both, in one read. And filtering is bounded by the
period filtered and the months elapsed since it: an object cannot be
retracted before it is minted, so an object minted in month M is retracted
if and only if its id is in the `retracted` of the root or of a segment for
M or later — one list per month from M to now, about twelve a year, and
however many objects the workspace holds. `knowledge_recall` with
`include_retracted: false` over this month reads the root; over an old
month it reads that month's segment and every later list; over everything
it reads everything, which is what everything costs. The bound could be
tightened to the period alone only by keying tombstones by the object's
minting month, which would make a sealed document change on retraction —
the trade the design rejected, and still rejects. The one
exception is a legacy object, which has no M: checking whether it is
retracted means reading every list, a cost accepted because no conformant
writer creates such objects and their number is fixed at migration. In a
`dkf/0.1` index the flag stays on the entry, and a `dkf/0.2` reader honours
it there.

**`redacted`** is the same mechanism for the one other way an object leaves
recall. In a `dkf/0.3` index the root and every segment carry a `redacted`
list beside `retracted`: the ids, sorted, of objects whose `content` was
[redacted](#redaction), keyed by the month of the redaction's `timestamp` —
in the root while that month is open or later, in its segment once it
seals, under the same guard against dating one into a sealed month. A later
redaction that first adds `content` lists the id under the month of the
block's new `timestamp`.

```yaml
# index.yaml in a dkf/0.3 workspace — the tail of the root
retracted:
  - clm_01a01ed5-c040-73b0-ba7b-da8a27ab53a6
redacted:                      # content-redacted in an open month or later
  - clm_01a01ed5-c040-73b0-ba7b-da8a27ab53a6
```

It is a separate list rather than more ids in `retracted` so that the index
still says *why* an object left: retracted means judged wrong, and anything
counting `kind` from the index must not count redactions. An object both
retracted and content-redacted is in both. Evidence-only redactions are in
neither, because they change nothing the index mirrors — and no redaction
changes an entry, because no redactable field is mirrored by one. That is
the property that keeps sealed segments byte-immutable through redaction.
The filtering bound carries over unchanged: an object minted in month M is
withdrawn if and only if its id is in `retracted` or `redacted` of the root
or of a segment for M or later.

Baseline fields: every entry has `id` and `type`; particulars have `uri`;
claims and syntheses have `subject`; syntheses have `inputs`; claims that
carry a `basis` have `basis`, so staleness through a basis can be computed from
the index alone; syntheses that carry `concludes` have `concludes`, so `open`
can be computed from the index alone; merges have
`uris`; promotions have `claims` and `scope`. Entries MAY also carry `scope`,
`topics`, `timestamp`, and `author` and `document-author` — the last two
mirroring the object's `source.author` and `source.document.author` as
written — so that `knowledge_recall` can filter without opening files. In a
`dkf/0.1` index an entry MAY also carry `retracted: true`; in `dkf/0.2` it
MUST NOT, retraction living in the `retracted` list of the month it happened.
Implementations MAY add further fields, except one carrying an embedding
vector or any other value that depends on which model produced it: the index
is committed, fetched by crawlers, and compared across implementations by
the drift check, and two conformant writers running different models would
never agree on it. Such values belong in the uncommitted [semantic
cache](#recall-by-query). Future versions of this specification MAY add
further entry types; consumers MUST ignore fields and entries they do not
understand.

An implementation that rebuilds the index MUST **preserve** entries whose
`type` it does not recognise, unchanged and in their canonical order — a
rebuild that dropped them would turn a read-compatibility gap into data loss
in the cache, stripping (say) the promotion rows every time an older tool
touched the workspace, with the loss surfacing only when a newer tool next
computes effective scope from the index. The same holds one level down: on
the entries it does regenerate, a rebuild preserves fields it does not
recognise, so an older tool does not strip `author` from every entry. The
stakes there are speed rather than truth — a stale index must never produce
a wrong result — but a cache degraded silently is still degraded. For the
same reason a drift check MUST NOT report unrecognised entry types or fields
as differences: a check must not fail on evidence of a newer conforming
writer.

Implementations are expected to provide an operation that rebuilds the index
from the files, and a check that reports — without modifying anything —
whether the committed index has drifted from the files, suitable for CI. In
`dkf/0.2` the check begins with counts: for each sealed month it compares a
listing of that month's directories against the segment's recorded
`count`, and a sealed segment whose count matches is not parsed at all; a
count that does not match is a late merge, reported naming the files found
in the directories and absent from the segment, and it fails validation.
A matching count guarantees exactly one thing: no file arrived in that
month since the segment was written — no late *mint*. It says nothing
about retractions, which append a block to a file already counted and
change no count, so the drift check is not where a retraction dated into a
sealed month is found. Then per document — the root against a regenerated
tail, any differing segment against its regenerated self, and
`index/legacy.yaml` against its own — both `entries` and `retracted` are
compared, an id in one list and not the other being drift — in `dkf/0.3`
`redacted` is compared exactly as `retracted` is; a segment
listed and absent, or present and unlisted, is drift too. `validate` does
more, because it can: it already parses every object file, so it
regenerates each sealed month's `retracted` list from those files and
compares it with the committed segment — `redacted` too, in `dkf/0.3` —
and a retraction or redaction dated into a sealed month — written against the guard, or merged from a branch open
across two boundaries — fails validation naming the object and the
segment. The two operations guarantee different things, and a reader of
either should know which. The check exists to catch the index lagging *changes to the workspace*, and
its tolerance follows from that rather than from which fields are optional.
For a MAY field that mirrors an **immutable** property of the object —
`scope`, `topics`, `timestamp`, `author`, `document-author` — a field
present on one side and absent from the other is not drift, in either
direction: the object cannot have changed, so the difference can only mean
one writer predated the field. That is what lets a newer implementation
write `author` into entries without failing every index committed before
the field existed, and an older one check an index it cannot fully read.
Retraction is the exception, and the reason the rule is stated on
immutability rather than on absence: it mirrors the one property of an
object that *can* change after the index was written. In a `dkf/0.2` index
it is compared through the `retracted` list, so a claim retracted after the
root was committed is reported — which is the one staleness a drift check
most exists to catch. In a `dkf/0.1` index the entry flag is compared as
present with the meaning its absence carries, `false`, for the same reason;
a rule about "absent MAY fields" would have exempted exactly this case. A
MAY field present on both sides with different values is drift, as is any
missing or extra entry. The next MAY field classifies itself by asking
whether what it mirrors can change — and if it can, it belongs in the root,
not on the entry.

### Migration

A `dkf/0.1` workspace becomes `dkf/0.2` by moving each object and record
file to the path its id derives — a month directory, or `legacy/` for an id
from which no month derives, its id unchanged — regenerating the index in
the new shape, and rewriting `format` in `dkf.yaml`. Nothing else changes: no id, no field,
no `source`, no `retracted` block, no canonical payload, so every signature
that verified before verifies after, and git records the moves as renames
with full history. A migration that changed any payload has not been done
correctly. Migration is optional; a flat workspace stays valid, and the
ceilings it faces are documented above rather than forbidden.

A `dkf/0.2` workspace becomes `dkf/0.3` by rewriting `format` in `dkf.yaml`,
and nothing else: no file moves, no payload changes — so every signature
that verified before verifies after — and the index gains
its `redacted` lists, empty, on its next rebuild. A `dkf/0.1` workspace
goes through `dkf/0.2` first. A writer refuses to redact in a workspace
before `dkf/0.3` and names this migration; it never migrates as a side
effect of a redaction, because the migration is what makes older readers
refuse the workspace and that should be decided, not discovered. A
`dkf/0.3` workspace that has never been redacted can be set back to
`dkf/0.2` by rewriting `format`; one with a redaction cannot, which is the
point.

---

## MCP Server Tools

A reference MCP server implementation exposes twelve tools grouped into four
areas.

### Particular Tools

| Tool | Description |
|---|---|
| `particular_define(uri?, label, aliases[])` | Create or update a particular — a thing in the world, not a document being read; what was read belongs in `claim_assert`'s `source.document`. Idempotent on an explicit URI, which may rename. Prefer an existing global URI that names an identity (a person's ORCID, a project's page), never reading matter. When `uri` is omitted one is minted from the label, and a label that slugs to nothing is refused; if the minted URI already names a particular, the call resolves to it only when the label matches its label or an alias under case folding, never relabels, and is refused otherwise, naming the existing particular (see [Minting URIs](#minting-uris)). |
| `particular_resolve(query)` | Find a particular by ID, URI, label, or alias. Returns null if no match; when a label or alias matches more than one particular, reports the candidates and resolves none. Matching is exact: it never uses a [semantic stage](#recall-by-query) and never returns a nearest candidate. |

### Claim Tools

| Tool | Description |
|---|---|
| `claim_assert(particular_id, content, evidential, basis, source, context, confidence, scope)` | Create a new claim. The subject is the thing in the world the fact is about — never the document or feed it was read in — and `content` states the fact; what was read belongs in `source.document`. `evidential` is required and has no default; `held` with a `confidence` is refused. `basis` lists the claims and syntheses an `inferred` claim was inferred from; it is refused unless `evidential` is `inferred`, and an `inferred` claim without one is written with an `inferred_without_basis` warning. If scope is omitted the workspace default (or `personal`) is written into the file. |
| `claim_retract(claim_id, reason, source)` | Append a `retracted` block to a claim or synthesis. Never deletes — provenance is preserved. |
| `knowledge_redact(object_id, fields[], reason, source)` | Remove the listed fields from a claim or synthesis and record a `redacted` block (see [Redaction](#redaction)). Refuses any path outside the redactable set, and any workspace before `dkf/0.3`. Redacting `content` withdraws the object. Irreversible; the removed text remains in any version history the store keeps, and a git-backed implementation says so. |

### Synthesis Tools

| Tool | Description |
|---|---|
| `synthesis_create(particular_id, content, inputs[], unresolved, source, concludes?)` | Record a synthesis the calling LLM has already reasoned. `particular_id` accepts an id, URI, label, or alias and MUST be supplied — the subject is never derived from the inputs. `source.harness` is required. `concludes` is required when the synthesis's `method` is `positions` and refused with any other method. A synthesis written with `concludes: true` that settles a member of `open` names each one settled in the response (see [Conflict semantics](#conflict-semantics)). The LLM reasons; this tool stores. |

### Query Tools

| Tool | Description |
|---|---|
| `knowledge_recall(particular_id \| query, author?, scope, include_retracted, limit, entry_limit?)` | Retrieve claims and syntheses about a particular or topic, or by `author` — an id, URI, label, or alias — returning objects asserted by or reported from that particular's merge class, each carrying `relations` — a set of `asserted` and/or `reported`, never empty. Combinable with the other filters. Returns in lineage order, identifying `current` — as held open when it carries `concludes: false` — and returns each particular's `open` set, by id, limited by the filters but not by `entry_limit`, so it may name entries the cap did not return. Operates across merged particulars. A `query` is first resolved to particulars and then recalled exactly as by particular, each result carrying `resolution` — `label`, `alias`, `lexical`, or `semantic` — saying how it was found (see [Recall by query](#recall-by-query)); there `limit` bounds the number of particulars. `entry_limit`, a positive integer, bounds the entries each particular returns: `current` is kept first, then unsynthesised entries, then (by query) matched ones, most recent first, and each particular reports how many the cap `omitted` and, by query, how many matched entries it removed as `matched_omitted` (see [Bounding a recall](#bounding-a-recall)). Without it, nothing is capped. `include_retracted` governs every [withdrawn](#conflict-semantics) object — retracted or content-redacted; with it, a redacted object is returned as its file stands, without the redacted fields. |
| `conflict_detect(particular_id \| claim_ids[])` | Return the structural `current` / `unsynthesised` / `stale` / `open` sets and a suggested synthesis priority (see [Conflict semantics](#conflict-semantics)). `open` never causes a particular to be reported. Judging actual contradiction is left to the harness. |
| `lineage_trace(claim_id, depth)` | Traverse the provenance chain of any claim or synthesis — synthesis `inputs` by role, an inferred claim's `basis` labelled `basis`, and `superseded-by` successors — visiting each object once. Returns a structured tree. |

### Federation Tools

| Tool | Description |
|---|---|
| `feed_index(uri, topics[])` | Crawl and index an external knowledge source publishing DKF. Topics enable selective crawling. |
| `particular_merge(uri_a, uri_b, source)` | Declare two URIs as the same particular. Writes a [merge record](#merge-records) without rewriting claims. |
| `knowledge_publish(claim_ids[], scope, source, reason?)` | Promote claims from personal or organisation scope to public by writing a [promotion record](#promotion-records). Widening only. Explicit and deliberate — not a default. |

The typical LLM reasoning loop is:

```
particular_resolve → knowledge_recall → conflict_detect
  → [reason internally] → synthesis_create
```

### Recall by query

`knowledge_recall` with a `query` instead of a `particular_id` runs in two
stages. The first **resolves** the query to a set of particulars, each taken
with its merge equivalence class. The second **recalls** each of them
exactly as `knowledge_recall(particular_id)` would, with the same `author`,
`scope` and `include_retracted` — so every object in the response comes from
the second stage, in lineage order with `current` identified. Objects whose
`content` matched are marked as matched inside their particular's results; a
particular whose objects are all filtered out does not appear.

Stage one returns particulars, never objects, and that is the point. A
query that lands on a superseded claim returns the claim's subject — its
current synthesis first, the claim marked as the reason — not the claim
ranked above the belief that replaced it. And because every filter runs in
stage two, against the files and the index, nothing stage one gets wrong can
put a retracted or out-of-scope object in the response. It can only propose
a particular that has nothing to show, or miss one.

**The baseline.** Every implementation resolves a query without a model,
under Unicode case folding, against particular labels and aliases and
against claim and synthesis `content`. A query's terms are its runs of
non-whitespace characters. From each term, and from the whole query, the
leading and trailing characters of Unicode general category P —
punctuation — are removed, as written and before folding; interior
characters are kept. Agents send questions, and without the trim the term a
question most depends on, `timeout?`, matches no claim that says "timeout";
with it, `PROJ-1234.` still finds `PROJ-1234`, and `v1.2.3`, `o'brien` and
`auth/session` match as written. Whitespace — the same Unicode `White_Space`
property the split uses, so a tab or a trailing line feed as well as a
space — is trimmed from the edges of the whole query too: a client that
passes a line of input through unchanged, or a caller who types
`Project X ?` in French typography, gets the same resolution and the same
order as one who does not. Interior whitespace is kept, so `auth timeout`
is still a phrase. A term that is empty after trimming is ignored, and a
query that is empty after trimming — `?!`, or three spaces — resolves
nothing, which is not an error; the empty string is a substring of
everything.

Terms combine by OR. A text matches when the trimmed whole query, or any
one trimmed term, occurs in it; a particular is resolved when its label, an
alias, or the `content` of one of its claims or syntheses matches, and an
object that matches is marked as matched. AND would make recall depend on
every word of a question appearing in one claim, so `what is the session
timeout` would resolve nothing; precision comes from the order below, not
from refusing to resolve.

The baseline runs on every query. Any other stage MAY add particulars and
MUST NOT remove one the baseline found — embeddings are weak at exact
identifiers, a ticket number or a surname, and the union means a name that
is in the workspace always resolves. This is the posture of [conflict
semantics](#conflict-semantics): the format defines what can be computed
without an LLM, and leaves judgement to the harness. Stemming, stopwords and
possessives are not the baseline's business; `dog's` does not find "dog".
The baseline is linear in history; a free-text query is not a bounded
operation in the sense of [Unbounded History, Bounded
Work](#unbounded-history-bounded-work), and a cache is the remedy.

**`resolution`.** Each particular in the response carries how it was
found: `label` or `alias` when its label or one of its aliases, folded,
occurs in the folded query with nothing but punctuation and whitespace
around it; `lexical` when the baseline matched otherwise; `semantic` when
only a semantic stage proposed it. So `Project X?`, `"Project X"`,
`Project X ?` and `Project X` with a leading space or a trailing line feed
are exact for the label `Project X`, and `C#?` for the label `C#`, while `Project  X` with two
spaces is not, and `C` is not exact for `C#`. Trimming both sides and
comparing would have been simpler and wrong: `C#` trims to `C`, and the
query `C` would become an exact match for it. A particular found several
ways carries the first applicable value in that order.

The rule runs both ways, so the label `C` is exact for the query `C#` as
well: the `#` around its occurrence is punctuation. Telling a name's `#`
from a trailing one would mean consulting the other labels in the
workspace, and one particular's `resolution` would then depend on which
others exist. The rule is left as it is and the order settles it instead.

The response is ordered, because `limit` cuts it and the order decides what
survives. Particulars come in `resolution` order — `label`, `alias`,
`lexical`, `semantic` — so an exact name is never cut to make room for a
guess. Within `label`, `alias` and `lexical` the order is fixed, so that two
implementations given the same workspace and query return the same
particulars. Within `label` and `alias`, those whose longest exact label or
alias is longer come first, counted in code points after folding, so `C#`
is kept over `C` for the query `C#` — the later keys cannot separate them,
since both labels contain the trimmed query `c`. Then, within all three,
first those where the trimmed whole query matches, then those
matching more distinct trimmed terms, then by ascending particular id — the
lowest id of a merge class. Terms count against the particular's label, its
aliases, and the objects in its *response*, never against an object the
filters removed: a retracted or out-of-scope claim does not decide what the
caller sees. Terms count against the response as it stands before
[`entry_limit`](#bounding-a-recall) applies, so capping a particular's
entries never changes which particulars `limit` keeps. That ranks `auth
timeout` above `the` with no corpus statistic.
Within `semantic` the order is the implementation's, since it depends on a
model by definition. When `limit` truncates, the first particulars in this
order are kept.

**The semantic cache.** An implementation MAY keep embeddings of particular
labels and aliases and of claim and synthesis `content`, and use them to
propose particulars in stage one. The cache is a derived, regenerable
cache like the index, with stricter rules, because what it holds depends on
a model:

- It records the identifier of the model that produced it, and is not
  consulted when that differs from the model in use.
- It is stored **outside the workspace directory tree** — the user's cache
  directory keyed by `workspace.id` is the natural place — and is never
  committed, published, or served. Outside the tree, there is no
  `.gitignore` entry to forget and no static host that can serve it.
- Validators and drift checks do not read it.
- It is keyed by object id. A claim's or synthesis's `content` never
  changes except by redaction, so its vector never needs recomputing under
  the same model, and the work after a write or a pull is the ids in the
  index that the cache lacks.
- Particulars are the exception, because `particular_define` may update a
  label or aliases in place and the index does not mirror either. The cache
  records, for each label or alias vector, the text it embedded or a hash of
  it; a vector whose text is no longer the particular's label or one of its
  aliases is never consulted, so a removed alias cannot resolve a query, and
  it is recomputed or deleted no later than the cache's next update. An
  update therefore rereads the particulars, not only the ids the index adds
  — they are few, and a rebuild reads them anyway.
  Retracted objects may stay embedded: stage two removes them, so
  retraction never touches the cache.
- Redaction does touch it, and is the one change that does. An embedding can
  disclose the text it was computed from, so a vector of a field since
  [redacted](#redaction) is never consulted and is deleted no later than the
  cache's next update. Content-redacted ids come from the index's `redacted`
  lists. Of the redactable fields only `content` is embedded, so
  evidence-only redactions need nothing.

A missing, partial or stale cache MUST NOT cause an object to be returned
that recall by particular would not return. It MAY cause a particular to go
unresolved that a complete cache would have proposed — less recall, never a
wrong answer. A missing cache is not an error: recall falls back to the
baseline.

**Remote embedding.** An implementation MUST NOT send object content,
labels or aliases to an embedding service on another host unless
explicitly configured to, and that configuration names a **scope ceiling**,
`public` by default: an object whose [effective scope](#trust-and-provenance)
is narrower is not sent, and stays resolvable through the baseline. A claim
promoted to public becomes eligible on the next update. The configuration
is not read from `dkf.yaml` — `dkf.yaml` travels with the workspace, and
whether this machine may call that service is a property of the machine.

### Bounding a recall

A recall returns each particular's whole lineage, and recall by query's
`limit` counts particulars, not entries. In a workspace where a few
particulars hold most of the claims — the usual shape — a one-word query
returns most of the workspace whatever `limit` is. `entry_limit` is the
bound: a positive integer, accepted with `particular_id` or with `query`,
capping the entries each particular contributes. By query, it is passed
through to each particular's recall, so `limit` × `entry_limit` bounds the
whole response.

When a particular has more entries than the cap, after `author`, `scope` and
`include_retracted` have done their work, the cap keeps them in this order,
each at the first tier it belongs to, most recent first within a tier
(descending `timestamp`, ties by descending id):

1. `current`, if it is in the response;
2. entries in the `unsynthesised` set;
3. by query only, entries marked as matched;
4. everything else.

`current` comes first because recall answers "what is believed about this",
and a cap that can cut the belief is worse than none. Unsynthesised entries
come next because they are where [disagreement lives](#conflict-semantics):
an agent shown the belief without what disputes it is misled, not informed.
Matched entries come only after them, and only by query, because the query
is the one sign of what the caller wants among entries already absorbed by a
synthesis. Withdrawn entries, which `include_retracted` may admit, are in no
`unsynthesised` set and so fall to the last tier. The kept entries come back
in lineage order with `current` identified, exactly as without the cap: the
caller sees a shorter lineage, not a reshuffled one.

Each particular in a capped response carries `omitted`, the number of
entries the cap removed — `0` when it removed none, so "nothing was cut" is
distinguishable from "not reported". The rest is one
`knowledge_recall(particular_id)` away. Entries the filters removed are not
counted: a `public` caller learns nothing from `omitted` about how many
`personal` claims exist. The cap also never decides which particulars a
query returns. The [order](#recall-by-query) counts terms against each
particular's response before the cap applies, so adding `entry_limit`
changes what each particular shows and nothing else.

Two things the cap can cut are still reported, so that what was left out
does not mislead:

- **Held tensions.** A held-open synthesis that a later synthesis absorbed
  is neither `current` nor unsynthesised, so it falls to the last tier. The
  cap does not change `open`, which still names, by id, every held-open
  synthesis that the uncapped response would contain, whether or not its
  entry was kept. A capped recall never shows a belief as more settled than
  an uncapped one would.
- **Matches.** By query, each particular in a capped response also carries
  `matched_omitted`, the number of entries marked as matched that the cap
  removed, `0` when it removed none. Recall by query is also asked "where is
  this mentioned", and a small cap can fill with `current` and unsynthesised
  entries before any match. Without the count, a cut match would look like
  no match. Recall by particular marks nothing as matched and does not carry
  it.

Both are counted against the uncapped response, after the filters, like
`omitted`: neither reveals an entry that `author`, `scope` or
`include_retracted` removed.

Without `entry_limit`, nothing is capped, and an implementation does not
choose a cap of its own: a default that differed between implementations
would return different entries for the same call, which the fixed order
above exists to prevent. A cap of `0`, a negative number, or a non-integer
is an error rather than an empty response; a cap of `1` already returns the
belief.

### What the server tells the model

A server bound to a workspace that carries a [conventions document](#dkfmd)
SHOULD include its content in the `initialize` instructions, after the
server's own generic guidance, under a heading naming the file — so the
model meets the format's rules before the workspace's refinements, and knows
where to read the rest if the text is cut. A prompt the server offers
carrying its discipline SHOULD carry the same text. Several MCP clients never
read the repository, and this is the only channel a workspace has to a model
about to write into it; some never surface `instructions` either, so a server
MAY additionally expose the document as a resource the client can attach. A
configured document that cannot be read is a warning naming the file, never
a startup failure.

An implementation that limits how much it delivers MUST deliver at least the
first 16 KiB of the document's UTF-8 encoding, MUST cut only on a character
boundary, and MUST append a note saying the text was truncated and naming the
file. The number is a floor, not a ceiling: it gives an author a budget they
can rely on under any conformant server, and a server may deliver more.

Tool descriptions are the one text guaranteed in the model's context at the
moment it chooses a subject, which is why the rows above for `claim_assert`
and `particular_define` state the register — the subject is the thing in the
world, what was read goes in `source.document` — rather than leaving it to a
document some clients never see. The conventions file is where a workspace
escalates: "here, a feed is never a subject".

---

## Public Discovery

Publishers exposing DKF knowledge on the public internet place a manifest at
a well-known path:

```yaml
# https://example.com/.well-known/dkf.yaml
format: dkf/0.2
index: /knowledge/index.yaml
feeds:
  - /knowledge/claims/
  - /knowledge/syntheses/
  - /knowledge/merges/        # optional
  - /knowledge/publishes/     # optional; lets a crawler verify effective scope
topics:
  - distributed-systems
  - knowledge-management
publisher:
  uri: did:web:example.com
  label: Example Organisation
```

`format`, `index`, and `feeds` are required; `topics` and `publisher` are
optional; unknown keys are ignored, as everywhere else in this format. Paths
resolve against the site root. Every published object is fetchable at a
predictable path derived from its id and the workspace's format, which a
consumer takes from the index the manifest names: a feed path plus
`<id>.yaml` for a `dkf/0.1` publisher, a feed path plus `<YYYY-MM>/<id>.yaml`
for `dkf/0.2`, the month derived from the id as above. The index enumerates
every published object — in `dkf/0.2` it is the root, whose `segments`
resolve relative to the index's own URL, so a consumer fetches a sealed
segment once and thereafter polls only the root — and a remote consumer
treats it as potentially lagging the files.

A feed serves only objects whose **effective scope is `public`**. Serving the
promotions feed lets a consumer verify that filtering for itself; a publisher
that omits it asks to be trusted on it. An authenticated private surface — an
organisation's search index, an exporter behind a tenant login — is not a
feed and is not bound by this contract, which governs publishing to the open
internet.

The `topics` field enables targeted crawling — a reasoning task scoped to a
domain only fetches sources that declare relevance. Beyond that, this
specification deliberately defines no crawl protocol: fetch scheduling,
change detection, and politeness are properties of consumers, not of the
format. The publishing contract above is the whole contract, and index
`timestamp` fields already give incremental fetching what it needs — the
model that served `.ics` and RSS, which specified the artefact and left the
fetching to HTTP.

### The manifest path

The suffix is `dkf.yaml` because a well-known name is a registry entry
([RFC 8615](https://www.rfc-editor.org/rfc/rfc8615)), and the v0.1 path,
`knowledge.yaml`, would have claimed a word far wider than this format. The
extension stays because static hosts derive the content type from it and
cannot be told otherwise: an extensionless `dkf` on GitHub Pages is served as
`application/octet-stream`.

Publishers write `/.well-known/dkf.yaml`, and never only the v0.1 path. One
that serves both during a transition may; where both exist, `dkf.yaml`
governs. A consumer requests `/.well-known/dkf.yaml` first and requests
`/.well-known/knowledge.yaml` **only** when that returns 404 or 410. A manifest
found there is used, and reported as a legacy compatibility fact, in
aggregate. Any other failure — a 5xx, a timeout, a TLS error — is not a
reason to probe the old path: it means the publisher's server is unwell, and
a second request would report an outage as an absence.

A host that builds with Jekyll, as GitHub Pages does by default, skips
directories whose names start with a dot; `include: [".well-known"]` in
`_config.yml`, or a `.nojekyll` file, publishes it.

`dkf.yaml` is used unregistered for now, as `urn:dkf:` is, and registration
would change no path. The registration it is prepared for:

| Field | Value |
|---|---|
| URI suffix | `dkf.yaml` |
| Change controller | the maintainers of this specification |
| Specification document | this specification, *Public Discovery* |
| Status | permanent |
| Related information | the [`application/dkf+yaml`](#media-type) media type |

### Linking to knowledge

`/.well-known` answers "given a publisher, what do I fetch?". Federation by
shared URI needs the other question answered too — given a thing, who
publishes about it — and a fixed path on the publisher's own origin cannot
answer it, because the thing's URI is usually somewhere else.
[Web Linking](https://www.rfc-editor.org/rfc/rfc8288) can. The resource at a
published particular's URI, or any page, may point at a manifest with the
registered `describedby` relation, typed as DKF:

```http
HTTP/1.1 200 OK
Link: <https://example.com/.well-known/dkf.yaml>; rel="describedby"; type="application/dkf+yaml"
```

```html
<link rel="describedby" type="application/dkf+yaml"
      href="https://knowledge.example.org/.well-known/dkf.yaml">
```

The two are equivalent and consumers accept either; the `<link>` is for a
host that cannot set headers. Relative targets resolve as each
serialisation defines, a page may carry several links, and the target may be
on another origin — that is the case the link exists for: a person's
particular URI is often a profile page on a site they do not control, while
their knowledge is published elsewhere. A publisher that controls what is
served at a particular's URI should link from it to each manifest that
publishes claims about it.

The type is what makes the relation usable. `describedby` says only that the
target describes the context, and a page may also link RDF or JSON-LD that
way; a consumer treats as a manifest only a link typed
`application/dkf+yaml`. The target is always a manifest, never an object, a
record, or an index document. From the manifest a consumer reaches the index,
whose particular entries carry `uri`, and from there the published claims
whose `subject` is that particular — and a link straight to a claim would
bypass the feed, which is what decides what is published. Following links
is a consumer's choice; this is still not a crawl protocol.

**A link is not an endorsement.** It is the pointer of whoever controls the
linking resource, saying knowledge about it is there. It does not make the
linked publisher's claims true, authoritative, or verified, and its absence
makes no publisher's claims about that URI less admissible — Wikidata will
never link to anyone's manifest, and claims about a Wikidata entity stand on
equal terms, as they did before linking existed. It is the one signal in the
format that comes from the subject's side, and a consumer may record it
alongside the others in [Trust and Provenance](#trust-and-provenance).

### Media type

Every document this specification defines — object and record files, the
index root, sealed segments and `index/legacy.yaml`, and the manifest — is
`application/dkf+yaml`, under the `+yaml` structured suffix of
[RFC 9512](https://www.rfc-editor.org/rfc/rfc9512). One type serves them all
because a consumer already tells them apart by the path it fetched and by
`type`, and separate subtypes would say again what the path says.

It has **no parameters**. A layout version is read from the `format` that a
document or its index declares and from nothing else — the rule that a
reader never infers the layout from what it finds extends to what a header
says, and a header set by a host is less to be trusted than the document it
labels. A `format=` or `charset=` parameter is ignored. Documents are UTF-8,
without a byte order mark.

Publishers that control their headers should serve the type. Consumers do
not depend on it: a document fetched from a path that a manifest or index
names is not rejected for arriving as `application/yaml`, `text/yaml`,
`application/x-yaml`, `text/plain`, `application/octet-stream`, or with no
type at all, since the path is what makes it a DKF document and most static
hosts cannot be configured. Under any other type it is parsed as it would be
otherwise, and reported only if it fails to parse — an HTML error page served
with status 200 is a segment that did not parse, not one with the wrong
label.

The type is used unregistered for now, and registration would change no
document. The template it is prepared for
([RFC 6838](https://www.rfc-editor.org/rfc/rfc6838) §5.6):

| Field | Value |
|---|---|
| Type name | `application` |
| Subtype name | `dkf+yaml` |
| Required parameters | none |
| Optional parameters | none |
| Encoding considerations | 8bit; UTF-8 |
| Security considerations | No active content. Documents must not carry YAML anchors or aliases, alias expansion being a resource-exhaustion vector (see [Trust and Provenance](#trust-and-provenance)), and a consumer resolves no tag outside the YAML 1.2 core schema. An object may quote its source verbatim; its effective scope governs that exposure. |
| Interoperability considerations | Consumers accept generic YAML and text labels, as above. |
| Published specification | this specification |
| Applications that use this media type | DKF publishers, crawlers, and workspace tools |
| Fragment identifier considerations | as for the `+yaml` suffix; none added |
| File extension | `.yaml` |
| Intended usage | COMMON |
| Change controller | the maintainers of this specification |

---

## Trust and Provenance

**Cryptographic signing** — claims may be signed with the publisher's DID.
Signatures are optional in v0.1 but the field is reserved, and the payload it
would cover is defined: the object parsed to its data model with `retracted`,
`redacted` and `signature` removed, canonicalised per
[RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) (JSON Canonicalization
Scheme). Not the file bytes — so a signature survives reformatting, field
reordering, and the later appending of a retraction, none of which change
what was asserted, and `confidence: 0.9` and `0.90` sign identically for the
same reason CRLF and LF hash identically: normalise the artefact, sign the
assertion.

A [redaction](#redaction) is different, because it removes part of what was
asserted. A signature over a field since redacted cannot verify, and that is
reported as `signature_redacted` — a fact about the corpus, in aggregate —
never as an invalid signature: the `redacted` block already says exactly
what changed and who changed it, and nothing about the object is in doubt
that the block does not declare.

The payload is built from the parsed, *typed* data model, never from a
generic YAML-to-JSON conversion — a YAML 1.2 parser returns an unquoted
timestamp as a native time value, and only the typed model formats it back to
the string this format requires: the instant in UTC with `Z`, a fractional
second only when non-zero and without trailing zeros, so
`2026-08-20T11:02:00+02:00` and `2026-08-20T09:02:00Z` sign identically, as
`0.9` and `0.90` do. In the data model, keys are strings; values
are strings, numbers, booleans, arrays, and mappings; every field this
specification defines as textual — timestamps, ids, references — is a string;
`confidence` is a number. Aliases are resolved before the data model exists
and never affect the payload; object files must not use YAML anchors and
aliases at all, as a file-format safety rule — alias expansion is a
resource-exhaustion vector — and validators should reject files carrying
them. Signature *suites* — algorithms, key formats, DID binding — remain
reserved: v0.1 defines only what the bytes would be. The identity a
signature would naturally bind is the author particular's URI — which is why
`source.author` prefers a URI (see [Source](#source)) — though that binding,
like the suites, is left to the signing specification.

**Citation weight** — a synthesis that cites a claim increases that claim's
standing in downstream reasoning, analogous to PageRank. Consensus across
independent syntheses is a stronger signal than source confidence alone.

**Asserter attribution** — every synthesis records the harness that produced
it in `source.harness`, and the model in `source.model` where known; every
object whose `source.author` resolves records the particular that asserted
it. The observation this is assessed from is the retraction `kind`: a
`defect` counts against the process that produced the claim — the asserting
particular and the harness; a `supersession` counts against nothing; and a
`provenance-failure` counts against the cited document and, where one
resolves, its `author` — which also makes the other claims citing that
document, or reported from that person, identifiable as candidates for
review. Recording who produced a claim is only half of it; without a record
of whether they produced it correctly there is nothing to reason over. While
authors were strings this was computable only per harness; it now applies
to any person or agent, and nothing requires the count — implementations
may report it.

**Scope isolation** — claims whose effective scope is `personal` or
`organisation` are never surfaced in public feeds. Effective scope is the
object's asserted `context.scope` widened by any [promotion
record](#promotion-records) covering it, and promotion is an explicit act
recorded with a source. Both halves live in committed files, so the decision
never depends on workspace configuration — and because promotion can only
widen, a consumer that reads the object file alone can withhold too much but
never expose too much.

**Findings and facts** — a reportable condition is one of two kinds, and the
distinction governs how it is reported. A *finding about an object* is
something someone might act on at that object — drift on a claim's source, a
synthesis wider than its inputs, an unverifiable defect, a dangling
reference (including a dangling `basis` id), a `basis` on a claim that isn't
`inferred` (`basis_not_inferred`), `concludes` on a synthesis whose method
isn't `positions` (`concludes_not_positions`), an object whose text may restate a
redacted one (`restates_redacted`), a document hash that is malformed
(`hash_malformed`) — and is reported per object, because the object is the unit of
action. A *fact about the corpus* carries no per-object action — an
`undeclared` evidential, an inferred claim without a basis
(`inferred_without_basis`), a `positions` synthesis without `concludes`
(`positions_without_concludes`), a legacy compatibility marker, a document that
cannot be verified, an author name that resolves to no particular or to
several, a signature over a since-redacted field (`signature_redacted`), a
hash accepted in a form other than canonical (`hash_noncanonical`) —
and is reported in aggregate: its discovery value is spent the
first time it is seen, its cost recurs on every run, and it cannot be
cleared at any object — either because clearing it would mean rewriting an
immutable file, or because the action that clears it is at the workspace and
clears every occurrence at once. An aggregate line carries a count always,
and the condition's message
only when it is identical across the group — attributing one object's reason
to ninety-five is misreporting. The format's design leans on warnings being
read, so their legibility is load-bearing rather than cosmetic; a validator
whose output is dominated by permanent unactionable lines has spent
`scope_wider_than_inputs` and both drift states along with them.

---

## Relation to Linked Data

This section is informative.

An ontology and this format answer different questions. An ontology fixes
universals, the classes, properties and constraints, so that statements
about individuals can be checked and reasoned over. DKF records particulars,
what has been claimed about them, and who claimed it on what backing. It
defines no classes and no predicates, and a claim's `content` is prose.
Entity types and ontologies are implementation concerns (see [Design
Principles](#design-principles)). The two meet at three points without
either constraining the other: identity, export and import.

### Shared identity

A particular's `uri` is an IRI. Preferring an existing Wikidata, DBpedia,
ORCID or DOI URI over a minted one means that a particular is already a node
in the linked-data graph. A consumer holding a DKF feed and an RDF graph
joins them on that URI, just as two DKF publishers are joined.

A non-retracted [merge record](#merge-records) means what `owl:sameAs`
means: two URIs denote one thing. But a merge is also an act, with a source,
a timestamp and a retraction. An exporter that writes merges as `owl:sameAs`
writes only the non-retracted ones, and it should keep the record's id so
that the edge can be traced to the person who joined it.

**A particular has no type.** Whether Project X is a microservices system,
or Ben is an employee, is a claim. It can be contradicted, scoped and
superseded like any other. A class written into the particular's file would
be the one assertion about it with no source, scope or evidential, and it
could be corrected only by rewriting the file. An implementation that wants
`rdf:type` writes a claim and derives the type from it.

### Exporting claims as RDF

Export the claim, not the triple it seems to state. "Project X uses
microservices" is not exported as `:projectX :architecture :Microservices`,
because that triple says it without saying who said it. The claim becomes a
resource, and its fields become statements about that resource:

| DKF | RDF |
|---|---|
| particular `uri`, `label`, `aliases` | the IRI, `rdfs:label`, `skos:altLabel` |
| claim or synthesis | a resource. A published object's IRI is the URL at which its feed serves it |
| `subject` | `dcterms:subject`, to the particular's `uri` |
| `content` | `rdf:value`, a literal |
| `source.author` | `prov:wasAttributedTo` |
| `source.harness`, `source.model` | `prov:wasGeneratedBy` an activity carrying the two strings |
| `source.document` | `prov:wasDerivedFrom` its `ref`, with `quote` and `hash` as literals |
| `timestamp` | `prov:generatedAtTime` |
| `basis` | `prov:wasDerivedFrom`, once per id |
| synthesis `inputs` | `prov:qualifiedDerivation`, with `role` as `prov:hadRole` |
| `context.topics` | literals, or `skos:Concept` IRIs where the workspace maps them |
| `evidential`, `confidence`, `method`, `unresolved`, `context.scope`, `retracted`, `redacted` | no standard term |

The last row is the part of the format that makes it dialectical, and no
existing vocabulary carries it. This specification publishes no RDF
namespace. Until it does, an exporter states these fields in a namespace it
controls, and that part of an export does not interoperate. An exporter that
drops them instead produces a graph of assertions with no warrant, and
dropping `retracted` or `redacted` turns a withdrawn claim back into a
standing one.

An export obeys the same rule as a feed. It serves only objects whose
effective scope is `public`, because it is a second serialisation of the
feed, not another way to publish. It is linked like any other description,
with `describedby` and its own RDF media type (see [Linking to
knowledge](#linking-to-knowledge)). A consumer takes a link as a manifest
only when it is typed `application/dkf+yaml`, so links to a manifest and to
an export can sit side by side.

### Derived graphs

A knowledge graph built from a workspace is a view of it, in the way that
the index is a cache of the files: it is rebuilt from the files and never
written back to them. An implementation that extracts triples from claim
`content` puts each claim's triples in a named graph whose name is the
claim's IRI, so that every derived statement can be traced to the claim it
came from.

Which claims to draw from is a choice the view should state. A graph built
from each particular's `current` synthesis is a snapshot of reconciled
belief. A graph built from every non-withdrawn claim will hold triples that
disagree, and an OWL reasoner run over it will call it inconsistent. That
inconsistency is the conflict [Conflict semantics](#conflict-semantics)
already reports, found by different means. It is evidence for a synthesis,
not a defect to repair in the graph.

Anything a derived graph concludes that the workspace does not already
hold, such as an entailment or a type, is new knowledge only once it is
written as a claim. That claim is `inferred`, with a `basis` naming the
claims it came from, and the harness or reasoner as its source.

### Importing from linked data

A statement read from a linked-data source is recorded as an `observed`
claim. Its `source.document.ref` is the entity or statement it was read
from, and its `source.document.author` is the publisher, where that
publisher is a particular. A Wikidata statement that disagrees with a local
claim is then `unsynthesised` beside it, and `conflict_detect` reports it.
Neither side overwrites the other.

An ontology's constraints can also inform conflict detection. Whether two
claims contradict is the reasoning harness's judgement (see [Conflict
semantics](#conflict-semantics)), and checking claims that carry structured
statements against an OWL or SHACL shape is one way to make that judgement.
It is deterministic where the structure exists. It stays an implementation's
tool, and it never decides validity.

### Not adopted

**RDF as the file format.** Writing objects as JSON-LD would make every
claim's meaning depend on a context document fetched from elsewhere. A file
that reads as plain YAML with no network access is what lets this
specification [stand alone](#conformance), and what makes the
[signed payload](#trust-and-provenance) a canonicalisation of one document
rather than of a graph.

**Typed predicates in claims.** A predicate vocabulary must be agreed before
anything can be written, and the category is usually the part of a belief
that gets contested. Agents write prose, and the reasoning that reconciles
claims is done over prose. An implementation may attach structured
statements to a claim in an extension field. Readers ignore fields they do
not recognise, so this costs other readers nothing, and it is never required.

---

## Design Principles

**Contradiction is signal, not error.** The format is built around preserving
disagreement, not resolving it silently.

**Provenance is non-negotiable.** Nothing is overwritten. An existing file
changes in two ways only, both recorded in the file itself: appending a
retraction, and redacting — removing listed text and saying who removed it,
when, and why. Synthesis is the only way to change what is believed.
Redaction removes text, never an object, an id, or a place in the graph, so
the full reasoning chain is always traversable, even where some of its text
is no longer readable.

**Minimal spec, layered implementation.** Three knowledge objects —
particular, claim, synthesis — are the complete core, plus records —
retraction, merge, publish — that are events about objects rather than
knowledge. Entity types, ontologies, topic taxonomies, and trust hierarchies
are implementation concerns (see [Relation to Linked
Data](#relation-to-linked-data)).

**Backward compatibility by design.** A consumer that ignores synthesis-
specific fields gets a valid claim. A consumer that ignores `/merges/` still
reads every claim correctly. A consumer that ignores the format entirely gets
readable YAML. Reading does not require full implementation; writing a
conformant claim does, since a claim that does not say what backs it is not
one this format can reason over.

**Files over databases.** The canonical store is a directory of YAML files
in a git repository. Git provides version history, authorship, and diff
visibility for free. The index is a cache of the files, never the reverse.
Databases are an implementation optimisation, not a requirement — and so is
a vector store, which may find the thing a question is about but never says
what is true about it.

---

## Status

This specification is in early draft. The object model, tool list, identifier
format, canonical field order, the retraction, merge and promotion
representations, the evidential, and the structural conflict semantics are
stable, as are the signed payload's definition, the public discovery
contract, and the namespace position. The evidential was the last breaking
change before v0.1, folded in rather than deferred because declaring v0.1 is
the invitation for a second implementation to appear, and breaking the format
is cheap only while one exists.

**v0.1 was declared on 2026-08-26** (tag `v0.1`). Nothing was left open
before it, and declaring it was a deliberate act rather than a side effect of
the last change landing.

The first change after it is additive: `source.author` and a document's
`author` are references to particulars, so who asserted a claim and who is
being reported are structural rather than prose — see [Source](#source). No
existing file changes validity and no existing reader changes its results.
It touches three items deferred past v0.1 — DID binding for the reserved
signature, promotion by particular, and whether a synthesis carries a
`document` — and takes none of them; each is easier to decide now that an
author has a URI.

**v0.2 was declared on 2026-11-03** (tag `v0.2`). Its one breaking change
is the [sharded layout](#sharding): `format: dkf/0.2` puts each object in a
month directory derived from its id and splits the index into a root and
sealed monthly segments, so that no operation costs in proportion to a
workspace's history. A reader that implements only `dkf/0.1` refuses such
a workspace instead of misreading it, and a flat `dkf/0.1` workspace stays
valid with no obligation to migrate. Everything else since v0.1 is
additive:
- authors as particulars;
- workspace conventions for agents;
- a character-exact definition of when a quote appears;
- recall by query, with an optional semantic cache that is never
  authoritative;
- the *Purpose* section;
- the `basis` of an inferred claim.

One issue was open when v0.2 was declared, and it is listed rather than
closed: recall by query's `limit` does not bound the size of the response,
and its fixed order favours common words
([#38](https://github.com/nodelogicau/particulars/issues/38)). That is tool
behaviour, not the file format, and no file is read differently because
of it. Redaction is not part of v0.2. It follows as `dkf/0.3`.

**Erratum to v0.2.** As declared, v0.2 said a file in a sealed month may
change only by gaining a `retracted` block, while `particular_define` already
updated a particular's `label` and `aliases` in place, in any month. The text
now lists that update as permitted, and the semantic cache now recomputes a
particular's vectors when it happens. No format changed: no file is read
differently, no index document is affected, and implementations that
already updated particulars in sealed months were conformant all along
([#51](https://github.com/nodelogicau/particulars/issues/51)).

Since v0.2, [redaction](#redaction) introduces `dkf/0.3`, not yet declared,
and is breaking in the one
sense the version exists to capture: a redacted claim has no `content`, and
a `dkf/0.2` reader would misread it rather than refuse it, so a workspace
that redacts must say so in `format`. Nothing changes for a workspace that
never redacts, and migrating one rewrites `format` alone. It is scoped to
hiding text from the current object — not erasure from history, which is
the store's business, and not particulars, topics, or `document.author`,
which the index mirrors.

Also since v0.2, [Public Discovery](#public-discovery) adopts three web
standards. The manifest moves from `/.well-known/knowledge.yaml` to
`/.well-known/dkf.yaml`, a name fit to register. This is breaking for
discovery alone: no workspace file, index document or `format` value
changes, consumers fall back to the old path on a 404 or 410, and nothing
in the ecosystem served the old one. The rest is additive. A resource can
point at the knowledge about it with a typed `describedby` link, and every
DKF document has a media type, `application/dkf+yaml`, that no consumer
depends on. Registration templates for both names are carried and not yet
submitted.

The document hash now has a grammar: the OCI digest grammar, with `sha256`
and `sha512` registered and a canonical form writers must write
([#56](https://github.com/nodelogicau/particulars/issues/56)). It is a
clarification and takes no format version. No file is read differently and
none that validated stops validating: readers accept the non-canonical forms
the earlier text allowed and say so, and a malformed hash, which the earlier
text reported as context drift forever, is read as no hash and reported
against its object.

`particular_define` without a `uri` no longer treats labels that slug alike
as one particular ([#62](https://github.com/nodelogicau/particulars/issues/62)).
It resolves to an existing particular only on a label or alias match under
case folding, never relabels on that path, and refuses otherwise, so `C#`
can no longer land on `C`. It is a clarification and takes no format
version: no file is read differently and none stops validating. Calls that
used to merge two things silently are now refused. Particulars already
conflated this way stay as they are, since the format cannot tell them from
a deliberate alias; the remedy is to define the other thing with an
explicit `uri`.

`particular_define` without a `uri` now refuses a label that slugs to
nothing, such as `#` or `東京`, and asks for an explicit `uri`
([#63](https://github.com/nodelogicau/particulars/issues/63)). The earlier
text minted the bare `base-uri` or `urn:dkf:<workspace-id>:` for every such
label. It is a clarification and takes no format version: no minted URI
changes, no file is read differently, and a particular already written with
such a URI stays valid.

Recall now has a bound on entries: `entry_limit` caps what each particular
returns, by particular or by query, keeping `current`, then unsynthesised
entries, then matched ones, and reporting how many it `omitted` (see
[Bounding a recall](#bounding-a-recall)). This closes the first of the two
points open since v0.2 in
[#38](https://github.com/nodelogicau/particulars/issues/38). It is tool
behaviour and takes no format version: no file is read differently, and a
call without `entry_limit` returns what it did before. The second point,
that the fixed order favours common words and substring matching marks
nearly everything, stays open.

A reference implementation,
[`particulars-cli`](https://github.com/nodelogicau/particulars-cli), exists
and its feedback shaped the current text.
[`particulars-bench`](https://github.com/nodelogicau/particulars-bench)
measures any implementation as memory for an agent on LongMemEval, depending
only on this specification and MCP; its results are not normative.

Feedback on the spec itself — object model, field names, missing cases — is
the most valuable contribution at this stage.

---

## Contributing

Open an issue to discuss changes to the object model or field definitions
before submitting a pull request. The spec is a human document first;
implementation follows from it, not the other way around.

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidance on proposing changes,
the RFC process for breaking changes, and how to submit a reference
implementation.

---

## References

**Standards borrowed as grammars.**
[RFC 9562](https://www.rfc-editor.org/rfc/rfc9562) UUID version 7 for ids ·
[RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) timestamps ·
[RFC 8785](https://www.rfc-editor.org/rfc/rfc8785) JSON Canonicalization
Scheme for the signed payload ·
[RFC 8141](https://www.rfc-editor.org/rfc/rfc8141) URN syntax for the
unregistered `urn:dkf:` namespace ·
[YAML 1.2](https://yaml.org/spec/1.2.2/) as the file format, and the reason
the signed payload is built from the typed data model rather than from the
parse ·
[FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/upd1/final) SHA-256 as the
document hash writers write ·
the [OCI image specification's](https://github.com/opencontainers/image-spec/blob/main/descriptor.md#digests)
descriptor digest grammar for the document hash, with its `sha256` and
`sha512` registrations ·
[RFC 8615](https://www.rfc-editor.org/rfc/rfc8615) Well-Known URIs for the
manifest path ·
[RFC 8288](https://www.rfc-editor.org/rfc/rfc8288) Web Linking, and its
registered `describedby` relation, for pointing a resource at the knowledge
about it ·
[RFC 9512](https://www.rfc-editor.org/rfc/rfc9512) the YAML media type and
the `+yaml` suffix under which `application/dkf+yaml` is defined ·
[RFC 6838](https://www.rfc-editor.org/rfc/rfc6838) media type registration,
whose template it carries.

**Identity schemes admitted as author URIs.**
[ORCID](https://orcid.org) ·
[W3C Decentralized Identifiers](https://www.w3.org/TR/did-core/), also the
identity the reserved signature would bind ·
a GitHub profile URL. These are examples of a URI that identifies a person,
not requirements: any globally unique URI serves.

**Vocabularies an export maps to.** Not sources of the format; the terms
[Relation to Linked Data](#relation-to-linked-data) maps its fields onto ·
[RDF 1.1](https://www.w3.org/TR/rdf11-concepts/) and its named graphs ·
[PROV-O](https://www.w3.org/TR/prov-o/) for `source`, `basis` and `inputs` ·
[SKOS](https://www.w3.org/TR/skos-reference/) for aliases and topics ·
[OWL 2](https://www.w3.org/TR/owl2-overview/) `owl:sameAs` for merges ·
[DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/)
`dcterms:subject` ·
[JSON-LD 1.1](https://www.w3.org/TR/json-ld11/), the serialisation not
adopted for object files.

**Protocol.**
[Model Context Protocol](https://modelcontextprotocol.io), against which the
tool surface and what the server tells the model are defined.

**Models.**
[OpenSpec](https://github.com/Fission-AI/OpenSpec), which records how a
change was reasoned rather than the code's current state, the analogy The
Approach draws ·
[iCalendar](https://www.rfc-editor.org/rfc/rfc5545) and RSS, which specified
the artefact and left the fetching to HTTP, the shape of the publishing
contract.

**Conceptual sources.** G. W. F. Hegel, *Science of Logic* (1812), on
*Aufhebung*: a contradiction is not discarded but taken up, preserved and
overcome in the position that resolves it, which is what a synthesis that
carries its `inputs` does. The triad thesis, antithesis, synthesis, in the
form The Approach uses, is J. G. Fichte's, *Foundations of the Entire
Wissenschaftslehre* (1794); Hegel did not describe his own method in those
words, and their attachment to him is Heinrich Moritz Chalybäus's, in
*Historische Entwicklung der spekulativen Philosophie von Kant bis Hegel*
(1837), as Gustav E. Mueller, "The Hegel Legend of
'Thesis-Antithesis-Synthesis'", *Journal of the History of Ideas* (1958), set
out. Lawrence Page, Sergey Brin, Rajeev Motwani and Terry Winograd, "The
PageRank Citation Ranking: Bringing Order to the Web" (1999), on standing
that accrues from being cited, behind citation weight.

**Ecosystem.**
[particulars-cli](https://github.com/nodelogicau/particulars-cli), the
reference implementation, whose feedback shaped this text ·
[particulars.fyi](https://particulars.fyi), a visual introduction ·
[intentions](https://github.com/nodelogicau/intentions), the format that
composes with this one for the prospective layer — see [Purpose](#purpose),
introduced at [intentions.fyi](https://intentions.fyi) ·
[episodes](https://github.com/nodelogicau/episodes), the format for
what happened, which a claim may cite as its source — see
[Purpose](#purpose), introduced at [episodes.fyi](https://episodes.fyi) ·
[technes](https://github.com/nodelogicau/technes), the profile of Agent Skills
for how things are done, in which a skill names the claims it rests on — see
[Purpose](#purpose), introduced at [technes.fyi](https://technes.fyi) ·
[Forgetting](https://github.com/nodelogicau/forgetting), the whitepaper on
why the family models memory as several kinds, which belongs to none of
them, at [forgetting.fyi](https://forgetting.fyi).

---

## License

The specification is released under [CC0 1.0 Universal](LICENSE). Reference
implementations are released under the MIT License. You are free to implement
the format without restriction.
