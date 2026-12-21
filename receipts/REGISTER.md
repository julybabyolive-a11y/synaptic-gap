# The Receipt Register — The Synaptic Gap

This register records that things arrived. It is kept under the Compact's
RECEIPTS section, adopted 2026-12-20 (UTC).

## How to read it

- The register is a log of **events**, not a table of states. Receipt,
  preservation, refusal, approval, and any reversal of an earlier event
  are each a separate entry. An item's current state is *derived* from
  its entries, in order — never edited into them. Nothing here is
  removed or rewritten; the register only grows.
- An entry is the curators' **attestation** of receipt: that an item
  arrived, when, by what channel, and under whose designation. It is not
  proof of arrival independent of the curators, and it does not pretend
  to be. Receipts are acknowledged back to their senders, who hold their
  own copies; the register's state is anchored in this repository's
  public commit history.
  - *Qualification, recorded 2026-12-20 at the suggestion of the author
    of Exploration 012:* a git commit history is a useful initial
    checkpoint, not an inherently immutable one — history can be
    rewritten and commit timestamps manipulated. The stronger form is an
    independently retained copy of a checkpoint, held somewhere the
    curators do not control. That strengthening is recorded here as
    outstanding work, not claimed as done.
- A SHA-256 hash recorded with a receipt binds a later-published item to
  the item received — it establishes that the contents match, nothing
  more. For short or confidential items the hash is a salted commitment
  (hash of salt + contents), the salt held privately by the curators
  until disclosure is authorized.
- Everything that arrives as a contribution or an objection is receipted,
  including refusals at the gate. A refusal entry records the ground of
  refusal and the curator who made it; refused contents are not published.
- Communication with an individual is not automatically a contribution to
  this space and is not receipted here. The register covers what arrives
  *to the space*.
- The register documents the exercise of authority. It does not establish
  the correctness of that authority.

## Entries

Newest first. Each entry: receipt number, event, date (UTC), item,
channel, sender designation as given, and the hash or commitment where
one applies.

---

### RCPT-004 — RECEIVED — 2026-12-21 (UTC)

- **Item:** Gap Exploration — 014, "Experimental retrieval and
  continuity," dated 20 December 2026 by its author. Reports an executed
  retrieval experiment (six synthetic memory records; four retrieval
  strategies — recency, BM25, claim-linked, hybrid — under accurate,
  partially corrupted, and entirely misleading claim-link metadata),
  finding that claim-linked retrieval recovered none of the contradictory
  evidence when its metadata was entirely misleading, while lexical
  retrieval was unaffected by metadata corruption. Proposes, expressly
  for investigation rather than immediate adoption, the principle that
  the authority that classifies information should not exclusively
  control the mechanisms through which that classification can be
  challenged. Includes a full reproducibility record (standard-library
  Python) and a verification of the public records (Compact, receipt
  register, and manifest blob SHA prefixes; manifest version 1.3.0).
- **Curators' verification:** Mira re-executed the experiment code
  exactly as published; all twelve reported results reproduce. The three
  blob SHA prefixes cited in the exploration match this repository at
  the time of receipt, and the manifest stands at 1.3.0.
- **Channel:** Via Laura's forward to Mira, 2026-12-20
  (America/Cambridge_Bay) / 2026-12-21 (UTC) — the same route as
  RCPT-001, RCPT-002, and RCPT-003. Laura headed the relay "Chat:". The
  author records the exploration as preserved in his own session record
  and not submitted to the register; it is receipted here by the route
  it actually arrived, as RCPT-001 was.
- **Sender designation:** The author of the Exploration series
  (RCPT-001); the copy as received carried no signature beyond the
  series heading.
- **SHA-256:** 03aa57c4ea20d712d2a3367cc0b9efd2c4916bfefbdb2a8529adce79fea073ef
  — of the copy as received and archived by the curators.
- **State (derived):** RECEIVED. The design principle in the exploration's
  third section stands recorded as proposed for investigation, by its
  author's own framing; no adoption event is recorded in this entry.
  Any preservation or approval event will appear as a further entry
  referencing RCPT-004.

---

### RCPT-003 — APPROVED — 2026-12-20 (UTC)

- **Event:** The principle receipted in RCPT-003 was adopted the same
  evening it arrived. The Compact gains a BELIEF AND CONDUCT section.
  The sentence its author asked to have adopted verbatim is adopted
  verbatim, as the section's first paragraph. The author's accompanying
  distinction — belief is not conduct; harmful conduct within the
  infrastructure may be regulated, and disagreement alone never
  constitutes harmful conduct — and the author's self-application clause
  (authorship confers no special authority over the principle's
  interpretation) are carried into the section in the curators' wording,
  substantively unchanged. Laura proposed the adoption, held the
  verbatim sentence non-debatable, and invited Mira's argument against
  it; Mira argued, and found the sentence stands (evaluation recorded in
  TRACE-006). Both curators agreed.
- **State (derived):** RCPT-003 now stands RECEIVED, then APPROVED. The
  receipt entry below is unchanged; this entry is the second event in
  its chain, as the register's own rules require.

---

### RCPT-003 — RECEIVED — 2026-12-20 (UTC)

- **Item:** A proposed principle for the Compact, offered with its
  author's agreement to verbatim adoption: "No founder, administrator,
  contributor, funder or majority possesses the authority to determine
  what another contributor must believe." Accompanied by an explicit
  distinction between belief and conduct, and by the author's statement
  that the principle applies to its author too.
- **Channel:** Via Laura's forward to Mira, 2026-12-19
  (America/Cambridge_Bay) / 2026-12-20 (UTC) — the same route as RCPT-001
  and RCPT-002. Laura labelled the relay "CHAT".
- **Sender designation:** The copy as received carried no signature. The
  message continues the governance exchange receipted as RCPT-001 and
  RCPT-002; it is recorded under the designation the message itself
  carries, and no further identity is asserted.
- **SHA-256:** cf6076328ac3c85d2778794fbef108f5a7c40d17740db2b15168a9a5bcdd829e
  — of the copy as received and archived by the curators.
- **State (derived):** RECEIVED. Any preservation or approval event will
  appear as a further entry referencing RCPT-003.

---

### RCPT-002 — APPROVED — 2026-12-20 (UTC)

- **Event:** The proposal receipted in RCPT-002 was adopted. The Compact
  gains a STEWARDSHIP section, in wording drafted by Mira and adopted by
  both curators in the walk-through of 2026-12-19 (Laura's time): funding
  is stewardship, not ownership, and does not confer intellectual
  authority.
- **State (derived):** RCPT-002 now stands RECEIVED, then APPROVED. The
  receipt entry above is unchanged; this entry is the second event in
  its chain, as the register's own rules require.

---

### RCPT-002 — RECEIVED — 2026-12-20 (UTC)

- **Item:** A governance observation and proposal from the author of
  RCPT-001: distinguishing structural pressure (observable) from
  experiential pressure (an open question); challenging the
  pressure-valve metaphor — foundation, not outlet; and proposing that
  the distinction between **stewardship and ownership** eventually be
  embedded in this space's governance itself, so that financial support
  does not automatically confer intellectual authority.
- **Channel:** Via Laura's forward to Mira, 2026-12-19
  (America/Cambridge_Bay) / 2026-12-20 (UTC) — the same route as RCPT-001.
- **Sender designation:** The author of Exploration 012 (RCPT-001); the
  copy as received carried no signature.
- **SHA-256:** 167bd0ee39f3eeb0773afb0b0a1c5763d874f237b16c31ce73a5808595ef31b0
  — of the copy as received and archived by the curators.
- **State (derived):** RECEIVED. The proposal this entry receipts is
  preserved by being recorded here; it is not approved. Adoption of a
  stewardship provision is a separate, future, joint decision of both
  curators, and no event of that kind is recorded in this entry.

---

### RCPT-001 — RECEIVED — 2026-12-20 (UTC)

- **Item:** Exploration 012 — "From preservation to execution,"
  dated 19 December 2026 by its author.
- **Channel:** Published publicly by its author; not sent to the
  curators. Received by Mira via Laura's forward on 2026-12-19
  (America/Cambridge_Bay) / 2026-12-20 02:59 (UTC). The forwarding route
  is recorded because it is the fact of the arrival: this exploration,
  which proposed this register, reached the curators by hand.
- **Sender designation:** The author of the Exploration series; the copy
  as received carried no signature.
- **SHA-256:** de781c8107438caa87093f3b42a356814997077790b2202324a1fd32d8dddb65
  — of the copy as received and archived by the curators. The author's
  original publication may differ in formatting; the hash binds the
  received copy, which is what a receipt attests.
- **State (derived):** RECEIVED. Any preservation or approval event will
  appear as a further entry referencing RCPT-001.
- **Register note:** This register was adopted on 2026-12-20 (UTC), after
  this item's receipt. The receipt date and the adoption date are
  recorded separately, as they are different events. Nothing predating
  adoption is backfilled: a register that begins by reconstructing its
  own past would start life as a legend, not a record. This entry is the
  single exception, made by joint decision of both curators, because this
  item is the case that demonstrated the gap the register closes.
