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
eventb/                           Camille developments and the coverage registry
.github/workflows/eventb.yml      Rodin proof job
tests are under src/test/java
skills/ontology-inconsistency-triage/
skills/ontologize-spec/
skills/eventb-spec-reading/
ci/gate.ps1
```

The segmentation kinds, conformance alternatives, grapheme-cluster variants, boundary symbols, text edges, rule constraints, and break-property values are abstract individuals of closed classes. The ordered boundary walks and the Hangul syllable rewrite are Event-B machines under `eventb/`. The character sequence, the offset, and the property assignment are variables of those machines. Modules of this specification import the spine. Do not add classes to another specification's namespace.

## Event-B

The ordered boundary walks and the Hangul syllable rewrite are Camille developments under `eventb/`. Each development is one context, one abstract machine, and one concrete machine. The concrete machine adds a flag. Its gluing invariant is `phase = <after> ⇔ flag = TRUE`. `.github/workflows/eventb.yml` runs the Rodin job. Rodin XML is not committed. The registry is `eventb/behavior-coverage.ttl`. It imports `https://hiltonroscoe.com/ns/gufo/eventb-coverage#` and does not import the segmentation module. The reasoned modules do not import the registry.

The character sequence, the offset, and the property assignment are variables of each machine. They are machine state. This ontology has no string class and does not import the character database or `https://hiltonroscoe.com/ns/gufo/uax15#`, so the machines introduce those three carriers instead of naming a class from either place. A walk's status is `uax29:BoundaryStatus`: the constants are `break` and `noBreak` and no other. `uax29:treatAs` is not a status. The property assignment is not a copy of `uax29:GraphemeClusterBreakValue`, `uax29:WordBreakValue`, or `uax29:SentenceBreakValue`, so those enumerations stay as they are and stay pairwise disjoint.

Encoded leaves are addressed by classes declared in `https://hiltonroscoe.com/ns/gufo/uax29#segmentation`. That document imports `https://hiltonroscoe.com/ns/gufo/uax29#`, which imports gUFO and markup. It does not import the normalization ontology. A segmentation kind, a conformance alternative, a grapheme-cluster variant, a boundary symbol, a text edge, a rule constraint, and a break-property value stay abstract individuals in OWL. `uax29:specifies` and `uax29:usesAlternative` stay functional links. The spine cites the Unicode Standard, UAX #44 and the 18.0.0 property files, UAX #14, UTS #18, UTS #51, UTS #35, the CLDR, UAX #31, and KS X 1026-1, and imports none of them. UAX #15 is a citation whose modeled edition is not the cited edition. No machine names a normalization form.

| Clause | Reading |
|---|---|
| 1 | Recorded against both module IRIs. The introduction names three kinds of boundary and points line breaking at UAX #14. It assigns no after-state. |
| 1.1 symbols and edges | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#BoundarySymbol; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#BoundarySymbol.` The notation has three symbols. `uax29:BoundaryStatus` is the two symbols that report whether a break is allowed. `uax29:treatAs` is a symbol and not a status. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#BoundaryAnchor; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#BoundaryAnchor.` The two text edges are not symbols. The OWL module keeps both enumerations and the disjointness. |
| 1.1 rule walk | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#BoundaryStatus; class: Transition; claim: scanning, after decided.` The same walk shape is the grapheme, word, and sentence machines. Each reads the character sequence, the offset, and the property assignment, assigns `break` or `noBreak`, and stops. The developments are `eventb/grapheme-walk`, `eventb/word-walk`, and `eventb/sentence-walk`. |
| 1.1 table precedence | `event: none; carrier: none; class: Transition; claim: property assignment.` Higher rows win when a character would match more than one value. That assignment is the property variable of each walk. The machines do not copy the value names and do not import the character database. |
| 1.2 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#RuleConstraint; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#RuleConstraint.` The list has four constraints on the shape of a rule. Each subclasses `markup:Constraint`. The OWL module keeps the enumeration. The constraints do not enable an event in some states and disable it in others. |
| 2 kinds and alternatives | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#SegmentationBoundary; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#SegmentationBoundary.` Three kinds, and no fourth. `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#ConformanceAlternative; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#ConformanceAlternative.` Each kind permits both alternatives. `uax29:permits` is not functional. The OWL module keeps both enumerations. |
| 2 choice | `event: none; carrier: none; class: Undetermined; claim: unresolved.` For each kind the annex tells an implementation to choose the default mechanism or a declared profile. It does not choose which one. A profile may add and remove boundary positions. That choice is not a single after-state. |
| 3 variants | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#GraphemeClusterVariant; class: Classification; claim: functional https://hiltonroscoe.com/ns/gufo/uax29#specifies.` Both variants specify the grapheme-cluster kind. Extended uses the default mechanism. Legacy uses a declared profile and is not a fourth kind. The classes are disjoint. The OWL module keeps the enumeration and the two functional links. |
| 3, tailored clusters | `event: none; carrier: none; class: Undetermined; claim: unresolved.` A tailoring for a locale or a collation contraction is an illustration. The annex does not name one after-state for every tailoring. |
| 3.1, 4.1, 5.1 value names | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#GraphemeClusterBreakValue; class: Classification; claim: enumeration https://hiltonroscoe.com/ns/gufo/uax29#GraphemeClusterBreakValue.` The same shape holds for `uax29:WordBreakValue` and `uax29:SentenceBreakValue`. `Any` is a rule-side wildcard and is not a member. The three classes are pairwise disjoint. The OWL module keeps the enumerations. The character lists in the tables are illustrative. |
| 3.1.1 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#BoundaryStatus; class: Transition; claim: scanning, after decided.` `eventb/grapheme-walk`. The earliest matching grapheme-cluster rule assigns one status, the offset moves to that match, and the phase becomes decided. |
| 4.1.1 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#BoundaryStatus; class: Transition; claim: scanning, after decided.` `eventb/word-walk`. The earliest matching word-boundary rule, including a rule macro, assigns one status, and the walk stops. |
| 5.1.1 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#BoundaryStatus; class: Transition; claim: scanning, after decided.` `eventb/sentence-walk`. The earliest matching sentence-boundary rule, including a rule macro, assigns one status, and the walk stops. |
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
| 8 | `event: none; carrier: https://hiltonroscoe.com/ns/gufo/uax29#BoundaryStatus; class: Transition; claim: scanning, after decided.` `eventb/hangul-walk`. The syllable-type table is that ordered walk. The property variable is the syllable-type assignment. The grapheme-cluster value names stay in OWL and are not copied into the context. |
| 8.1 | Recorded against both module IRIs. `event: none; carrier: none; class: Not imported; claim: not-imported https://hiltonroscoe.com/ns/gufo/uax15#.` A standard Korean syllable is a pattern of syllable-type values, or a sequence that is canonically equivalent. Canonical equivalence is the cited normalization annex, which is not imported. KS X 1026-1 is an optional tailoring and is not a fourth segmentation kind. It has no ontology. |
| 8.2 | `event: none; carrier: none; class: Transition; claim: pending, after rewritten.` `eventb/hangul-rewrite`. Filler insertion replaces the character sequence. The offset and the property assignment are variables the event reads. No normalization form is named. |
| Acknowledgments, references, modifications, revision 49 | Recorded against both module IRIs. These sections name no enabling condition and no after-state. |

The five developments are the passages whose after-state is a boundary status or a rewritten character sequence. The classifications stay in OWL. Tailorings, cut and paste, random access, and the state-machine technique still name no single after-state, or they depend on an ontology this specification does not import. UAX #15 is not imported, and no machine names a normalization form.
