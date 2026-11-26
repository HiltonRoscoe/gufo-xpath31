# XPath 3.1 clause map

Pin: XML Path Language (XPath) 3.1, W3C Recommendation 21 March 2017.
Namespace: `https://hiltonroscoe.com/ns/gufo/xpath31#`. Prefix: `xpath31`.

The spine imports gUFO, markup, `https://hiltonroscoe.com/ns/gufo/xdm#` at `0347265648c9e1944aefffd180132b10e2f08540`, and `https://hiltonroscoe.com/ns/gufo/xsddt#values` at `2d5a1163de507439da746c42cb012625c5a865ce`. No domain class is declared on the spine.

## Reference rows

| Document | Cited edition | Modeled edition | Row |
|---|---|---|---|
| XDM 3.1 | XQuery and XPath Data Model 3.1, 21 March 2017 | the same, owner `https://hiltonroscoe.com/ns/gufo/xdm#` | Import. A sequence is `xdm:Sequence`. A node is `xdm:Node`. `xdm:untyped` and `xdm:untypedAtomic` stay there. The static context and the dynamic context were not classes in XDM. |
| XSD 1.1 datatypes | W3C XML Schema Definition Language (XSD) 1.1 Part 2: Datatypes, 5 April 2012 | the same, values module | Import the values module. A datatype is `gufo:Type`. An atomic value is `xsddt:AtomicValue`. |
| XSD 1.0 datatypes and both structures editions | 28 October 2004, or 5 April 2012 structures, implementation-defined | not this import | Citation. No structures import. |
| XML Base | undated latest version | XML Base (Second Edition), 28 January 2009 | T2. Not imported. `xpath31:StaticBaseUri` aligns with `xmlbase:BaseUri`. That quality inheres in one document, element, or external entity. The static base URI is a component of an abstract static context, so the inherence axiom is false of it. |
| XPath 1.0 | the incorporated XPath is 3.1, 21 March 2017 | XPath 1.0, 16 November 1999 | T2. Not imported. An expression aligns with `xpath:Expression`. Compatibility mode aligns with `xpath:XPathLanguage` and is not a subclass of it. A 3.1 result is an XDM sequence. A 1.0 node-set forbids duplicates and holds only nodes. |
| XML 1.0 / XML 1.1 | no earlier than the Third Edition, edition implementation-defined, or XML 1.1 | XML 1.0 Fifth Edition, 26 November 2008, and XML 1.1 (Second Edition), 16 August 2006 | T2. Not imported. An expression is not an element. |
| Namespaces 1.0 / 1.1 | undated, pair implementation-defined | Third Edition, 8 December 2009, and Namespaces 1.1 (Second Edition), 16 August 2006 | T2. Not imported. A statically known namespace aligns with `xmlns:PrefixBinding`. |
| Infoset | XML Information Set (Second Edition), 4 February 2004 | the same | Citation. Construction is XDM's mapping. An XDM node is not a subclass of an information item. |
| Functions and Operators 3.1 | 21 March 2017 | owner `https://hiltonroscoe.com/ns/gufo/xpath-functions#` | Not imported. Calls are classes here. Bodies, constructor functions, and operator tables are recorded. |
| Serialization 3.1 | 21 March 2017 | owner `https://hiltonroscoe.com/ns/gufo/serialization#` | Not imported. |
| Formal Semantics | 14 December 2010 | none | Citation. Judgements are not OWL axioms. |
| RFC 3986 / RFC 3987 | January 2005 | none used here | Citation. The static base URI carries an `xsd:anyURI` literal. No second URI class. |
| ISO/IEC 10646 and Unicode | latest or implementation-defined version | no local text | Recorded with the lexical structure. |

## Where the classes live

Expressions, the static context, the dynamic context, the focus, compatibility mode, the static base URI, and evaluation are classes in `ontology/language.ttl`.

Compatibility mode is an intrinsic mode of `xpath31:XPathProcessor`. It inheres in the processor. The static context refers to it. The context is an abstract individual, so it is not the bearer.

Static analysis, evaluation, atomization, and relative URI resolution are events. Static and dynamic errors are situations. A sequence type is a `gufo:Type` and is not a schema datatype.

The thirteen axes, including the namespace axis, are a closed enumeration. A host may implement a subset. That subset is not a second class.

Non-normative appendices G, H, I, and A.4 are not leaves. Compatibility mode is encoded on normative clause 2.1.1.
