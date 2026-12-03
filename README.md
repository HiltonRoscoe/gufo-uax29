# gUFO-Unicode Text Segmentation

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/uax29#`. Turtle prefix `uax29`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness. Add them here only when this specification needs them.

## Edition

Unicode Standard Annex #29, Unicode Text Segmentation, revision 49, dated 2026-09-01, part of Unicode 18.0.0. The pinned copy is `references/tr29-49.html`. The undated latest URL is not the pin.

The spine cites the Unicode Standard, Version 18.0, UAX #41 revision 38, UAX #44 with the 18.0.0 segmentation property files, UAX #14, UTS #18, UTS #51, UTS #35, the CLDR, UAX #31, and KS X 1026-1. None of those is imported. UAX #15 is a citation record in `ontology/references.ttl`: the bibliographic entry is Version 18.0 at `tr15-58.html`, and the normalization ontology models revision 58 dated 2026-08-12. The strings do not match, so the spine does not import `https://hiltonroscoe.com/ns/gufo/uax15#`. NFD is not redeclared here.

The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. `gufo-harness-html` is already a test dependency. A PDF edition adds `com.hiltonroscoe.gufo:gufo-harness-pdf` and is not part of that comparison.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the use-rules audit, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/segmentation-cq.ttl` are the question list. A negative is an inconsistency probe or an asserted disjointness. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import. `ontology/references.ttl` is not in the reasoner file list.

Definitions in the Turtle are original wording. `uax29:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/tr29-49.html          pinned UAX #29 revision 49
ontology/foundational.ttl        Phase 1 spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl   citation individuals for the pin and the T4 works
ontology/references.ttl          T2 citation of UAX #15. Not loaded by the gate
ontology/segmentation.ttl        Phase 2. Closed sets of the annex
ontology/segmentation-abox.ttl   no further individual; an extra member is a probe
ontology/clauses.ttl             leaves of this claim
ontology/coverage.ttl            one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv          requirement rows from that extraction
cq/                              competency-question catalogs the gate executes
docs/clause-map.md               clause to phase map
tests are under src/test/java
skills/ontology-inconsistency-triage/
skills/ontologize-spec/
ci/gate.ps1
```

The segmentation kinds, conformance alternatives, grapheme-cluster variants, boundary symbols, text edges, rule constraints, and break-property values are abstract individuals of closed classes. The ordered boundary rules and the Hangul syllable rewrite are recorded: they walk the Unicode 18.0.0 property files. Modules of this specification import the spine. Do not add classes to another specification's namespace.

## Event-B

This specification stays in OWL. No Event-B context, machine, or coverage registry is added. Revision 49 states behavior, and none of it passes the refinement check in `skills/eventb-spec-reading/SKILL.md`.

Encoded leaves are addressed by classes declared in `https://hiltonroscoe.com/ns/gufo/uax29#segmentation`. That document imports `https://hiltonroscoe.com/ns/gufo/uax29#`, which imports gUFO and markup. It does not import the normalization ontology, and the character database has no ontology in this repository. A recorded leaf addresses no term. No class carries that leaf's clause number, so each of those sentences is recorded against both module IRIs. The procedure stops there. It does not pick the segmentation module in order to reach `uax29:BoundaryStatus`.

A segmentation kind, a conformance alternative, a grapheme-cluster variant, a boundary symbol, a text edge, a rule constraint, and a break-property value are abstract individuals. The module states each class as an abstract-individual type equivalent to its enumeration. `uax29:specifies` and `uax29:usesAlternative` are functional links. The spine cites the Unicode Standard, UAX #44 and the 18.0.0 property files, UAX #14, UTS #18, UTS #51, UTS #35, the CLDR, UAX #31, and KS X 1026-1, and imports none of them. UAX #15 is a citation whose modeled edition is not the cited edition. A coded character, a string, an offset, and a property assignment are outside the closure.

| Clause | Reading |
|---|---|
| 1 | Recorded against both module IRIs. The introduction names three kinds of boundary and points line breaking at UAX #14. It assigns no after-state. |
| 1.1 symbols and edges | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#BoundarySymbol; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#BoundarySymbol.` The notation has three symbols. `uax29:BoundaryStatus` is the two symbols that report whether a break is allowed. `uax29:treatAs` is a symbol and not a status. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#BoundaryAnchor; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#BoundaryAnchor.` The two text edges are not symbols. The OWL module keeps both enumerations and the disjointness. |
| 1.1 rule walk | `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` Rules are applied from top to bottom. The first match assigns one boundary status at an offset and the walk stops. The status names are in the closure. The produced value is that status at an offset in a character sequence. The sequence and the property assignment come from the cited character database, which is not imported. |
| 1.1 table precedence | `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` Higher rows win when a character would match more than one value. The value names are in the closure. The character they are assigned to is not. |
| 1.2 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#RuleConstraint; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#RuleConstraint.` The list has four constraints on the shape of a rule. Each subclasses `markup:Constraint`. The OWL module keeps the enumeration. The constraints do not enable an event in some states and disable it in others. |
| 2 kinds and alternatives | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#SegmentationBoundary; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#SegmentationBoundary.` Three kinds, and no fourth. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#ConformanceAlternative; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#ConformanceAlternative.` Each kind permits both alternatives. `uax29:permits` is not functional. The OWL module keeps both enumerations. |
| 2 choice | `event: none; carrier: none; class: Undetermined; claim: unresolved.` For each kind the annex tells an implementation to choose the default mechanism or a declared profile. It does not choose which one. A profile may add and remove boundary positions. That choice is not a single after-state. |
| 3 variants | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#GraphemeClusterVariant; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/uax29#specifies.` Both variants specify the grapheme-cluster kind. Extended uses the default mechanism. Legacy uses a declared profile and is not a fourth kind. The classes are disjoint. The OWL module keeps the enumeration and the two functional links. |
| 3, tailored clusters | `event: none; carrier: none; class: Undetermined; claim: unresolved.` A tailoring for a locale or a collation contraction is an illustration. The annex does not name one after-state for every tailoring. |
| 3.1, 4.1, 5.1 value names | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#GraphemeClusterBreakValue; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#GraphemeClusterBreakValue.` The same shape holds for `uax29:WordBreakValue` and `uax29:SentenceBreakValue`. `Any` is a rule-side wildcard and is not a member. The three classes are pairwise disjoint. The OWL module keeps the enumerations. The character lists in the tables are illustrative. |
| 3.1.1, 4.1.1, 5.1.1 | Recorded against both module IRIs. `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` Each table is an ordered walk. The first match assigns break or no break at an offset and the walk stops. Macros in the word and sentence tables are part of that walk. The status names are in the closure. The walk reads the Unicode 18.0.0 property files, which are not imported. |
| 4, cut and paste, proximity | Recorded against both module IRIs. `event: none; carrier: none; class: Undetermined; claim: unresolved.` Intelligent cut and paste and proximity tests are uses an implementation may make of word boundaries. The annex does not require one of them, and it says different implementations may count different characters as significant. |
| 4.2 | Recorded against both module IRIs. `event: none; carrier: none; class: Undetermined; claim: unresolved.` Hyphen, apostrophe, colon, identifier, script, and dictionary tailorings are profiles. The annex does not choose one. |
| 4.3 | Recorded against both module IRIs. `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` Name validation is not a segmentation kind. The basic character set and the script test point at UAX #31 and at normalization forms. Neither ontology is imported. The annex says the set can be narrowed and does not choose one narrowed set. |
| 5 | Recorded against both module IRIs. The opening says plain text does not decide every sentence boundary. The default rules remain the walk in 5.1.1. No separate after-state is named here. |
| 6 | Recorded against both module IRIs. The section introduces techniques. It names no new after-state. |
| 6.1 | Recorded against both module IRIs. `event: none; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uax15#.` The specifications are stated on NFD text. The same boundary positions in canonically equivalent text may use different offsets. NFD is the cited normalization annex. This ontology does not import it and does not redeclare a normalization form. |
| 6.2 | Recorded against both module IRIs. `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` Replacing an ignore rule with explicit no-break rules is a rewrite of the rule text. The annex says the two forms are equivalent. The rules still match property values from the character database, which is not imported. |
| 6.3 | Recorded against both module IRIs. `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` A regular expression or a state machine recognizes the same boundaries as the rules. The expression is a simplified form of UTS #18, which is not imported. The annex does not require the state machine. |
| 6.4 | Recorded against both module IRIs. `event: none; carrier: none; class: Undetermined; claim: unresolved.` Random access may back up to a safe starting point and then scan forward. The annex describes that technique and an iterator that caches it. It does not require one safe-point rule set, and it does not name the safe rules. |
| 6.5 | Recorded against both module IRIs. `event: none; carrier: none; class: Undetermined; claim: unresolved.` A tailoring may remap property values, halt the state machine for an exception value, or call a dictionary break such as Thai. The annex does not choose one customization. |
| 7 | Recorded against both module IRIs. The charts and the test-rule numbering illustrate the boundary rules. They add no separate after-state. |
| 8 | Recorded against both module IRIs. `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` The Hangul no-break table is a relation on syllable-type values. Those values are names in the closure. The jamo they classify are in the character database, which is not imported. |
| 8.1 | Recorded against both module IRIs. `event: none; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uax15#.` A standard Korean syllable is a pattern of syllable-type values, or a sequence that is canonically equivalent. Canonical equivalence is the cited normalization annex, which is not imported. KS X 1026-1 is an optional tailoring and is not a fourth segmentation kind. It has no ontology. |
| 8.2 | Recorded against both module IRIs. `event: none; carrier: none; class: Not imported; claim: not-imported, no ontology IRI.` Filler insertion rewrites a jamo sequence into standard syllables. The produced value is a character sequence. No string class is in the closure. |
| Acknowledgments, references, modifications, revision 49 | Recorded against both module IRIs. These sections name no enabling condition and no after-state. |

The enumerations and the two functional links are the only passages whose carriers are inside the closure, and they are state-independent. Every passage that changes a value, or that enables a later step only in some states, either names no single after-state or produces a character sequence, an offset, or a property assignment that this ontology does not import. There is no abstract machine and no refinement. No proof obligation is generated.
