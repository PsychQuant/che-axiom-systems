# Cross-Domain Principles

These principles govern ALL axiomatization systems. Every domain must comply.

## Principles

### 1. Domain Independence
Each axiomatization system is self-contained with well-defined boundaries. Knowledge and proficiency in one domain are not necessarily related to or transferable to another domain. Mastery in one domain does not automatically confer competence in another, even when superficial similarities exist.

### 2. Cross-Domain Integration
Systems may reference each other through explicit interfaces when concepts overlap.

### 3. Consistency Requirement
No axiom in one domain may contradict axioms in another domain.

### 4. Ontological Clarity
Each domain must clearly define its primitive terms and entities.

### 5. Methodological Transparency
The methods of derivation and proof within each domain must be explicitly stated.

### 6. Meta-Language Consistency
The meta-language used to articulate a domain's axiomatization should be consistent with the domain's subject matter. Domains focusing on culturally-specific concepts should employ terminology and structural elements from that culture's linguistic and conceptual frameworks.

### 7. Subordination
A domain may declare at most one parent domain in its manifest (`parent`). The parent must itself be a top-level domain: subordination is one level deep. A parent domain states the scope it shares with its children and the convention by which they cite each other; it holds no axioms of its own.

Children of the same parent may cite each other's entries in `derives_from`, written `<domain>:<entry>` — the entry is a YAML id, or the full heading of a markdown domain. This is the explicit interface of principle 2. Derivation across domains that do not share a parent is not permitted; such domains may still refer to each other in prose.

Principle 1 still holds within a parent. A child is answerable for what it asserts, and citing a sibling's entry does not confer the sibling's competence on it.

**Amendment (2026-12-08, #54): parents that hold axioms.** The three paragraphs above stand as written; this amendment narrows one clause and extends the citation interface. Narrowed: the clause "it holds no axioms of its own" now describes only the first of the two kinds of parent below; it no longer forbids a parent of the second kind. A parent domain is of exactly one of these two kinds. The list is closed: no third kind may be added because it resembles one of these.

1. *Scope-only parent.* It states the scope its children share and the convention by which they cite each other, and it holds no axioms. A parent is of this kind if and only if its entry points contain no axiom, theorem or rule. `mathematical-education` is of this kind.
2. *Parent that holds axioms.* It holds axioms of its own, and its subject contains the subject of each child: whatever a child is about, the parent is also about (a mathematical article is a scholarly article). The parent's axioms apply to the subject of every child as they stand, without restatement in the child. A child adds only rules narrower than its parent's: rules about a part of the parent's subject, or rules that impose a condition the parent does not. No axiom of a child may contradict an axiom of its parent (principle 3). Inheritance runs downward only: a child's rules do not apply to the rest of the parent's subject. `academic-writing` is of this kind, and `mathematical-writing` is its child.

Citation. A child may cite an entry of its own parent in `derives_from`, written `<parent>:<entry>` exactly as for a sibling; this extends the explicit interface above. A parent does not cite its children in `derives_from`, because a narrower rule cannot ground a wider one. Siblings may still cite each other, and every other derivation across domains remains prohibited. A field other than `derives_from` that names an entry of another domain (such as `generalizes`) is a cross-reference in prose, not a derivation, and this principle places no constraint on it.

Subordination stays one level deep for both kinds: a parent of either kind is a top-level domain. Principle 1 holds between a child and a parent that holds axioms as it holds between siblings: a child is answerable for its own rules, and an inherited axiom is cited as the parent's, labelled with the parent's domain.

## Revision Rules

### SCD2 (Add Only)
Axioms and principles are strictly cumulative and monotonically increasing. New axioms and principles may be added, but existing ones cannot be modified or removed. This ensures stability and backward compatibility across all axiomatization systems.

### Domain Expansion
While domains themselves are fixed, their scope may be expanded through the addition of new axioms and principles that extend rather than alter the conceptual foundation.

### Annotation Permissibility
Existing axioms and principles may be annotated with additional clarifications, formalizations, or cross-references, provided these annotations do not change the original meaning.
