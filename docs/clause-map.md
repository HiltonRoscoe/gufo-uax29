# Clause-to-phase map

Unicode Standard Annex #29, Unicode Text Segmentation, revision 49, dated 2026-09-01, part of Unicode 18.0.0. The pinned copy is `references/tr29-49.html` (`https://www.unicode.org/reports/tr29/tr29-49.html`). The undated latest URL `https://www.unicode.org/reports/tr29/` is not the pin.

No corrigendum of this revision is pinned. Revision 47 is an earlier edition and is not imported.

## How this ontology refers to others

The queue edge is markup. The spine imports gUFO and markup only. These rows were written before any class.

| Document | Cited edition | Ontology and modeled edition | Test and row |
|---|---|---|---|
| gUFO | gUFO 1.0.0 | `http://purl.org/nemo/gufo#` | Import. Not a reference-table choice. |
| markup | the middle ontology | `https://hiltonroscoe.com/ns/gufo/markup#` | Import. The queue edge. Publication, formal language, constraint, violation, amends, and alignsWith stay there. |
| UAX #29 | revision 49, 2026-09-01, Unicode 18.0.0 | this ontology | The pin. "Latest" is not a dated edition. |
| The Unicode Standard | Version 18.0, `https://www.unicode.org/versions/Unicode18.0/` | none | T4. Citation in the spine A-box. Not an import. |
| UAX #41 | revision 38, 2026-10-01, Unicode 18.0.0, `https://www.unicode.org/reports/tr41/tr41-38.html` | none | T4. The bibliography that dates the other citations. Not an import. |
| UAX #44 and the segmentation property files | UAX #44 Version 18.0, `https://www.unicode.org/reports/tr44/tr44-38.html`; property files for 18.0.0 under `https://www.unicode.org/Public/18.0.0/ucd/auxiliary/` | none | T4. Citation. The rules read those files. Not an import. No character class is declared here. |
| UAX #14 | Version 18.0, `https://www.unicode.org/reports/tr14/tr14-57.html` | none | T4. Line breaking is defined there. Not a segmentation kind. Not an import. |
| UTS #18 | undated latest, `https://www.unicode.org/reports/tr18/` | none | T4. The rules use a simplified form of that syntax. UAX #41 gives no Version 18.0 URL. Not an import. |
| UTS #51 | Version 18.0, `https://www.unicode.org/reports/tr51/tr51-31.html` | none | T4. Emoji sequence identity stays with that standard. Not an import. |
| UTS #35 | undated latest, `https://www.unicode.org/reports/tr35/` | none | T4. A profile may be written in that language. Not an import. |
| CLDR | `http://cldr.unicode.org/` | none | T4. Some profiles are published there. Not an import. |
| UAX #31 | Version 18.0, `https://www.unicode.org/reports/tr31/tr31-45.html` | none | T4. Name validation is not a segmentation kind. Not an import. |
| KS X 1026-1 | the annex does not date an edition | none | T4. An optional Hangul tailoring. Not a segmentation kind. Not an import. |
| UAX #15 | Version 18.0, `https://www.unicode.org/reports/tr15/tr15-58.html` | `https://hiltonroscoe.com/ns/gufo/uax15#` models UAX #15 revision 58, 2026-08-12, Unicode 18.0.0 | T2. Citation in `ontology/references.ttl`. The bibliographic entry has no 2026-08-12 date, so the strings do not match. That module imports `https://hiltonroscoe.com/ns/gufo/citation#`. The spine does not. Not an import of the normalization ontology. Not a subclass. NFD is not redeclared. T3 does not apply: the annex uses NFD and does not say the modeled normalization axioms hold as its own constructs. |
| UTS #10 | Version 18.0, `https://www.unicode.org/reports/tr10/tr10-55.html` | not a queue edge | Further reading for searching and matching. Not incorporated. Not an import. |
| UTS #58 | Version 18.0, `https://www.unicode.org/reports/tr58/tr58-3.html` | not a queue edge | Named for link detection. Not incorporated into default word breaking. Not an import. |
| NamedSequences.txt | Version 18.0.0 | none | See-also example data. Not incorporated. Not an import. |

T1 does not match. This annex is not the grove, XDM, the function library, or serialization.

## Phases

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | None. The spine declares no domain class. |
| P2 | `ontology/segmentation.ttl` | Notation, rule constraints, conformance, grapheme variants, and the three property-value tables are encoded. The ordered rules and the Hangul syllable rewrite are recorded. |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Individuals stay in this namespace, and coverage local names use `Coverage-`.

## Leaf rules

- `1-1-notation` is the boundary symbols and the two text edges. `Any` is a rule-side wildcard and is not a property value.
- `1-2-rule-constraints` is the list of four constraints on the shape of a rule. The prose says three ways and the list has four items. The ontology keeps the four items.
- `2-conformance` is the three segmentation kinds and the two alternatives each kind permits. Line breaking is not a fourth kind.
- `3-grapheme-cluster-boundaries` is the extended and legacy variants. Extended is the default mechanism. Legacy is a declared profile. Both specify the grapheme-cluster kind, and neither variant is that kind.
- `3-1-default-grapheme-cluster-boundary-specification`, `4-1-default-word-boundary-specification`, and `5-1-default-sentence-boundary-specification` are the property-value names. The character lists in the tables are illustrative. The normative assignment is the cited property file.
- `3-1-1-grapheme-cluster-boundary-rules`, `4-1-1-default-word-boundary-rules`, and `5-1-1-sentence-boundary-rules` are recorded. Each rationale names the ordered walk over the Unicode 18.0.0 property file.
- Sections 8, 8.1, and 8.2 are recorded. The rationales name the syllable-type table, the canonical-equivalence pattern, and the filler insertion. Canonical equivalence stays with the T2 citation.
- Sections 4.2, 4.3, 6, 7, acknowledgments, references, modifications, and revision 49 are not leaves of this claim.
- `recorded` needs `nonAxiomatizationRationale`. The rationale names the expressivity limit. It does not use a boilerplate sentence.
- Pin the edition in `references/` before adding a leaf. The gate re-extracts each HTML file there. `ontology/extracted-manifest.txt` is that extraction. `ontology/provisions.tsv` is the requirement rows. This HTML has no uppercase RFC 2119 requirement word, so the provisions table is empty.
- Competency questions live in `cq/`. A negative is `cq:form` `inconsistency` or `disjoint`. An expected count of 0 does not pass.

## Type / token

A segmentation kind, a conformance alternative, a grapheme-cluster variant, a boundary symbol, a boundary status, a text edge, a rule constraint, and a break-property value are abstract individuals. Each class is equivalent to its enumeration. Particular: abstract individual. Stereotype: `gufo:AbstractIndividualType`.

The same property-value token on two break properties is two individuals. The three value classes are pairwise disjoint. `BoundaryStatus` is the two symbols that report whether a break is allowed. Treat-as is a symbol and not a status.

A rule constraint subclasses `markup:Constraint`. No owner axiom of that class is false of the constraint: it is one rule for every subject, and the rule does not itself obtain or fail. The annex that states the rules is an individual of `markup:NormativePublication` in the host role. It is not a new publication kind.

The ordered boundary rules are not an event class. The walk over the character tables is recorded rather than axiomatized.
