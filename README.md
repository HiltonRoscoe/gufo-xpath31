# gUFO XPath 3.1

Namespace `https://hiltonroscoe.com/ns/gufo/xpath31#`. Turtle prefix `xpath31`.

The pinned edition is XML Path Language (XPath) 3.1, W3C Recommendation 21 March 2017, in `references/REC-xpath-31-20170321.html`. The clause map is `docs/clause-map.md`.

The spine imports gUFO, markup, the XDM 3.1 owner, and the XSD 1.1 value module. Domain classes are in `ontology/language.ttl`. A sequence is `xdm:Sequence`. A node is `xdm:Node`. A datatype is `gufo:Type`. An atomic value is `xsddt:AtomicValue`. Citation records are in `ontology/references.ttl` and are not part of the reasoned graph.

XML Base and XPath 1.0 fail the edition test and are not imported. The static base URI and compatibility mode align with those ontologies. Compatibility mode is an intrinsic mode of a processor.

## Gate

```powershell
.\ci\gate.ps1
```

On this machine, `JAVA_HOME` must point at a JDK 25 and `./mvnw test` is the same gate. Sibling checkouts supply the imports. `ci/upstream.lock` pins those commits. When the siblings are not next to this repository, pass `-Dgufo.sibling.root` to the directory that contains them.

Definitions in the Turtle are original wording. `xpath31:specQuote` is declared and unused.

## Layout

```
references/                         pinned recommendation
ontology/foundational.ttl           spine, no domain class
ontology/language.ttl               expressions, contexts, mode, evaluation
ontology/language-abox.ttl          examples
ontology/alignment.ttl              markup:alignsWith
ontology/references.ttl             citation records
ontology/clauses.ttl                leaf manifest
ontology/coverage.ttl               one entry per leaf
cq/foundational-cq.ttl              competency questions
eventb/                             Camille developments and the coverage registry
```

## Event-B

Behavioral transitions are Camille text under `eventb/`. `eventb/behavior-coverage.ttl` records each clause. It imports only the Event-B coverage vocabulary. Markup, XDM, XML Base, and the XSD 1.1 value module stay in their own developments.
