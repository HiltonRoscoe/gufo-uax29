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

This specification stays in OWL. No Event-B context, machine, or coverage registry is added. The ordered rules state a walk over character data, and that walk is recorded rather than axiomatized. `skills/eventb-spec-reading/SKILL.md` is the reading note for a before/after sentence. It does not add a machine.
