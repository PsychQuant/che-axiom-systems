# Mathematical Writing

Axiomatizes the craft of producing **formal mathematical prose for readers** —
where mathematical material is placed and how claims are set out (the theorem /
proposition / definition / remark architecture, and the rigor conventions of
exposition).

## Scope and boundaries

| Relation | Domain | Difference |
|----------|--------|------------|
| Sibling (consume ↔ produce) | `mathematical-learning` | Learning concerns *acquiring* mathematics (cognition, prerequisite structure); this domain concerns *setting it out*. Same primitives (theorem, proof, definition), opposite direction. |
| Distinct | `note-writing` | Notes are private, for the writer; this domain is formal exposition addressed to peer readers. |
| Cross-reference (§Cross-Domain Integration) | `logic-and-language` | The `Altitude` primitive (object-level vs meta-level) is the exposition-craft analog of the object-language / metalanguage distinction — related, not identical: here it decides *placement*, there it is a *formal* distinction. |

## Axioms

| ID | Name | One-liner |
|----|------|-----------|
| `A1_altitude_placement` | Statement placement by altitude | Object-level relations earn theorem status; meta-level framework properties belong in remarks; never state the same content in both. |
| `A2_repair_accretion` | Altitude drift under repair | Repair rounds accrete meta-level qualifications inside statements; re-check altitude after repair, and relocate rather than delete. |
| `A3_replacement_precondition` | Re-placement requires the citation set | A statement may not be relocated until what cites it is known; references address containers, not content, and the compiler checks neither. |
| `A4_reading_order_dependence` | Dependence runs backward in reading order | A statement may lean only on what precedes it; a pointer ahead may say where, never use what. |
| `A5_motivated_by_prefix` | Each element is called for by what precedes it | An article is read in order, not checked item by item: a concrete example, a definition or a result arrives only after the reader holds the question it answers. |
| `A6_prior_result_attribution` | A result already in the literature is cited, not claimed as new | Before a result is presented as the manuscript's own, the literature is searched for it; a source that has the result, a part of it, a short step to it, or a statement of it without proof is cited at the statement with what it has; the manuscript claims only what goes beyond every source found, and never cites an unproved source in place of a proof. |
| `A7_equivalence_is_not_identity` | Equivalent is not the same: a comparison names the relation it has established | When two statements, conditions or constructions are compared, the text says which relation holds between them (the same, equivalent under stated conditions, a special case, one implying the other) and how their framings differ; equivalence is never written as sameness, and what one text is said to cover of another is limited to named assertions that the other text is shown to supply. |

## Theorems

| ID | Derives from | One-liner |
|----|--------------|-----------|
| `T1_negative_space_is_meta` | `A1` | A claim that a hypothesis does *not* give a conclusion is meta-level — including its witness — so it belongs in a remark, not in the statement that assumes the hypothesis. |
| `T2_shared_index_different_case` | `A6_prior_result_attribution`, `A7_equivalence_is_not_identity` | When a source has a related index for a different case, the manuscript compares the two at the definition of the index and at each result: the source and its case, the relation between the indices, the relation between the cases, and what it adds; claims about the index follow A6 (what a source has is attributed; what it states is distinguished from what it proves), and the source is said to cover an assertion only where it is shown to supply it. |

## Growth path

Seeded with statement placement (A1); extended with the revision dynamics that
defeat it (A2: repair accretes meta-level material inside statements; A3:
relocation is admissible only once the citation set is known; A4: dependence
may only point backward in reading order, forward pointers being roadmap alone)
and with the negative-space corollary of A1 (T1). Designed to accrete further exposition
axioms as they are articulated — candidates already in practice:

- constructive-over-existential presentation (give the explicit witness, not "there exists");
- avoidance of "obviously" / "clearly" (replace with a two-line proof or a named tactic);
- direction discipline for bounds (upper vs lower — never cite an upper bound to argue a lower one);
- definition-scope hygiene (state the parameter range, not just the family);
- equation numbering for referenced displays.

Follows **SCD2 (add-only)**: axioms accumulate; existing ones are annotated, not
rewritten. Validate structure and cross-domain consistency with `/axiom-validate`.
