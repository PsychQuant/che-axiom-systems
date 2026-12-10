# Academic Writing

Axiomatizes the craft of writing **scholarly articles for peer readers in any
discipline** — philosophy, the empirical sciences, mathematics: how the
argument is laid out so that a reader moving through the text in order can
follow and check it.

## Scope and boundaries

| Relation | Domain | Difference |
|----------|--------|------------|
| Child domain (cross-domain principle 7, amended 2026-12-08) | `mathematical-writing` | That domain covers formal mathematical exposition (theorem / remark architecture, symbols). A mathematical article is a scholarly article, so the axioms here apply to it as they stand; that domain holds only narrower rules. Where an axiom here generalizes a more specific one there, it names that axiom by id in a `generalizes` field (a cross-reference, not a derivation). |
| Distinct | `apa7-style` | Formatting and citation style; this domain covers the order and structure of the argument. |
| Distinct | `academic-presentation` | Spoken talks with slides; this domain covers written articles. |
| Distinct | `note-writing` | Private notes for the writer; this domain is addressed to peer readers. |

## Axioms

| ID | Name | One-liner |
|----|------|-----------|
| `A1_no_forward_dependence` | No forward dependence in any scholarly article | Rest only on items already met; a pointer ahead is a roadmap or a promissory note, nothing else. Generalizes `mathematical-writing/A4_reading_order_dependence`. |
| `A2_motivated_by_prefix` | Each element of a scholarly article is called for by what precedes it | An example, a definition, a finding or a quotation arrives only after the reader holds the question it answers. Generalizes `mathematical-writing/A5_motivated_by_prefix`. |
| `A3_literature_at_introduction` | Each object is introduced with its own literature; the broad review comes later | Where an object from prior work first appears, one or two sentences give its source and the property the article relies on; the wider review goes in a later section of its own. |
| `A4_own_results_after_question` | In the Introduction, the article's own results come after the research question | Before the Introduction states the research question it gives what is known, the setting and the gap; what the article itself establishes comes after the question. |
| `A5_gap_stated_before_question` | Before the research question, the literature's gap is stated, not closed by the author's own step | Two duties before the question: take no own step about prior work (join, extension, repair), marked or not; state a known failure of a source's support before the property is relied on, and do not let the question presuppose it. Narrows A3 before the question (recorded on A3 as `narrowed_by`). |
| `A6_technical_detail_where_used` | A technical detail (closed list of six kinds) that the Introduction's core contents (question, gap or failure of support, contributions, and A3's source and key property) do not state or depend on is not stated in the Introduction; where it goes is A1's matter. Exempt: the definition of an object the question names, a minimal set of conditions needed for faithful attribution, citation locators, A5's failure statements | A technical detail (closed list of six kinds) that the Introduction's core (question, gap or failure statements, contributions, A3's attached sentences) does not state or depend on is not stated in the Introduction; if a later section uses it, it is supplied there before that use. Exempt: the definition of the question's object, conditions needed for faithful attribution, citation locators, A5's failure statements |
| `A7_omission_stated_neutrally` | What another work does not do is stated neutrally or as a concession, not as a fault | An omission statement takes one of two forms (closed): neutral or concession, with predicates that describe the work's content only. A specific error (miscitation, a proof step or uncovered case, a wrong value or result) may be stated directly, with its location and evidence. |
| `A8_appendix_read_supplement_lookup` | An appendix is meant to be read; supplementary material is for lookup | A passage on which a claim rests (a proof, a derivation, a procedure whose results are claimed) goes into an appendix; material consulted only to look up or reproduce (code and documentation, reproduction steps, complete tables, data) goes into supplementary material. |
| `A9_cite_work_locator_when_needed` | A work is cited as a whole; a locator is printed only where the reader needs it | Author and year; a locator only for a direct quotation (page), a numbered unit (its number), a chapter or section of a book or monograph-length report (its number), or an unnumbered book passage (page). Every claim is still checked against the full text; where it is supported is recorded outside the printed citation. |
| `A10_no_self_answered_question` | The text states what is needed; it does not ask a question and answer it itself | No direct question in the author's voice that the following sentences answer. The need it raised (A2) is stated as a declarative sentence; deleting the question without a replacement breaks A2. Three kinds of question remain (closed): the research question where the Introduction poses it, a question quoted from a source or from study materials, and a question the article leaves open. Indirect questions and headings are out of scope |
| `A11_bearer_named` | A sentence names what its words are about, unless only one candidate is in view | A relational noun (the bias, the discrimination), a verbal phrase without a subject (written as, after adjustment) and a passive without an agent each have their owner, subject or agent named in the sentence, unless the sentence and the one before it leave exactly one candidate or a stated convention fixes it. Pronouns are left to the house style |
| `A12_forward_pointer_only_when_needed` | A pointer to a later section is written only where the present passage needs it | A forward pointer to a unit beyond the next one is written in the overview, or where deleting it would leave a claim unsupported, a choice unexplained or a raised case untreated. Otherwise the later section says it where it is used |

## Provenance

Seeded on 2026-10-10 at the user's request, in their words:

> 幫我寫在rule裡面與 axiomsystem裡面不能前向引用（所有文章都不適合，除非有例外）

The request arose while removing a forward reference from a philosophy
manuscript (Leibniz on machine-generated proofs, for *Synthese*); A1's
violation and compliant examples are the before and after of that fix.

## Growth path

Seeded with reading-order dependence (A1); A2 (each element called for by what
precedes it), A3 (each object introduced with its own literature, the broad
review later) and A4 (in the Introduction, the article's own results after the
research question) were added on 2026-11-23 at the author's request; A5 (before the
research question, the literature's gap is stated, not closed by the author's own
step) on 2026-12-03; A6 (the Introduction carries no technical detail that only a
later section uses) on 2026-12-04; A7 (omissions of other works stated neutrally),
A8 (appendix versus supplementary material) and A9 (citing the whole work) on
2026-12-08, when this domain also became the parent of `mathematical-writing`; A10 (no question that the text answers itself), A11 (the owner, subject or agent is named unless one candidate is in view) and A12 (a distant forward pointer only where the present passage needs it) on 2026-12-10. Further axioms of article craft
belong here when they hold across disciplines; axioms specific to formal
mathematical exposition stay in `mathematical-writing`.

Follows **SCD2 (add-only)**: axioms accumulate; existing ones are annotated, not
rewritten. Validate structure and cross-domain consistency with `/axiom-validate`.
