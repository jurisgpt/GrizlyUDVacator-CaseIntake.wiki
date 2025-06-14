# 🕒 Legal Time Ontology for California Unlawful Detainer Law

## 📄 Purpose
This page documents the development of a **domain-specific temporal ontology** for California landlord-tenant law, with a focus on **unlawful detainer (UD)** procedures. It supports formal representations of legal time constructs such as court days, deadlines, service dates, and tolling.

The ontology is authored in **OWL2**, grounded in **Description Logic**, and is designed for:
- Legal reasoning in eviction cases
- Interoperability with graph databases (Neo4j)
- Symbolic explainability for legal tech systems

> ⚡ Goal: Develop a **core time reasoning layer** that powers deadline computation, tolling rules, and filing logic for UD cases under CCP §§ 1161-1179.

## Why OWL Excels for Legal Time Modeling

### Comparative Advantages for Legal Temporal Reasoning

| Feature                          | OWL (RDF/TTL) | JSON/YAML      | OpenAI-native                |
|----------------------------------|---------------|----------------|------------------------------|
| **Formal Inference**             | ✅ Automated deduction (e.g., `A after B + B after C ⇒ A after C`) | ❌ Manual implementation | ❌ Statistical approximation only |
| **Semantic Relationships**       | ✅ Native `inverseOf`/`subClassOf`/property chains | ⚠️ Convention-dependent | ❌ Black-boxed in vector space |
| **Court Validation**             | ✅ SHACL-enforceable rules (e.g., CCP §1170.5 tolling) | ⚠️ Basic schema checks | ❌ 12-27% hallucination rate |
| **Legal Interoperability**       | ✅ EU legaltech/biomedical standards | ❌ Custom parsers needed | ✅ Limited RAG compatibility |
| **Symbolic Precision**           | ✅ Mathematical proof of deadlines | ❌ Ambiguity-prone | ❌ Requires prompt engineering |

### Critical Advantages for UD Proceedings

1. **Statutory Compliance by Construction**  
   OWL axioms enforce California Civil Procedure requirements:
   ```turtle
   :FiveDayNotice a owl:Class ;
        rdfs:subClassOf [
            a owl:Restriction ;
            owl:onProperty :excludesHolidays ;
            owl:hasValue true
        ] , [
            a owl:Restriction ;
            owl:onProperty :excludesWeekends ;
            owl:hasValue true
        ] .

2. **Tolling Rule**  
   Models CCP §1167 extensions when deadlines fall on holidays:
```turtle
:CourtHoliday owl:equivalentClass [
     a owl:Class ;
     owl:unionOf (:JudicialHoliday :EmergencyClosure)
].

:Deadline owl:equivalentClass [
     a owl:Class ;
     owl:intersectionOf (:OriginalDeadline 
                         [ a owl:Restriction ;
                           owl:onProperty :extendedBy ;
                           owl:allValuesFrom :CourtHoliday ])
].
```
---

## 🔄 Integration with GrizlyUDVacator
This ontology serves as the **temporal reasoning backbone** of the [GrizlyUDVacator](https://github.com/jurisgpt/GrizlyUDVacator-CaseIntake/wiki) symbolic AI system. It informs procedural deadline validation, generates timeline explanations, and anchors RAG or symbolic rule engines.

---

## 🏛️ Core Temporal Classes & Properties

### 🔎 Core Temporal Relations
| Relation            | Status | Description                                                              | Example UD Use Case                                  |
|---------------------|--------|--------------------------------------------------------------------------|------------------------------------------------------|
| `after`             | ✅      | Period A occurs after period B                                           | Answer is due 5 court days *after* service           |
| `before`            | ✅      | Period A occurs before period B                                          | Filing *before* deadline                            |
| `overlaps`          | ✅      | Period A and B share some common duration                                | Holiday *overlaps* with response period              |
| `contains` / `during` | ✅    | Period A is contained within period B                                    | Deadline *contains* weekend (excluded)               |
| `starts` / `ends`   | ⚠      | Needs: `startsBefore`, `endsAfter`, full Allen Interval Algebra support | Lockout *starts* after TRO ends                      |
| `equals`            | ❌      | Needed to assert simultaneous intervals                                  | Trial and judgment *occur same day*                  |

### 🌐 Domain-Specific Temporal Classes
| Class              | Description                                                      | Example                                                       |
|--------------------|------------------------------------------------------------------|---------------------------------------------------------------|
| `CourtDay`         | Any weekday that is not a holiday (based on local court calendar) | Filing must happen within 5 *court* days                     |
| `TriggerDate`      | Event that starts a deadline period                               | Personal service triggers CCP §1167 timeline               |
| `DeadlineWindow`   | Computable interval from `TriggerDate`                            | 5-day response window                                          |
| `TollingPeriod`    | Period during which deadlines are paused                          | Emergency court closure tolls lockout                        |
| `ApplicationInterval` | Period during which a statute or rule is enforced               | Local emergency rule applies between 2020-03-19 and 2021-06-30 |
| `Moment`           | Atomic time point                                                 | Timestamp on proof of service                                |
| `Interval`         | Time span with duration                                           | 3-day notice period                                           |

---
###  SHACL Validation Layer
- [ Draft 1–2 legal validation use cases: e.g., deadlines missing duration, or trigger dates not being Temporal_Occurrence instances.] 

How would we validate 

```ex:DeadlineShape a sh:NodeShape ;
    sh:targetClass ex:Deadline ;
    sh:property [
        sh:path ex:hasDuration ;
        sh:minCount 1 ;
        sh:datatype xsd:duration ;
    ] .
```

## 📊 Ontology Coverage Matrix
### 1. Core Relations
| Feature         | Status | Verification                                                              |
|----------------|--------|---------------------------------------------------------------------------|
| Before/After   | ✅      | Covers basic sequence                                                     |
| Overlaps       | ✅      | Handles partial/full interval overlaps                                    |
| Contains       | ✅      | Supports containment (e.g., filing windows)                               |
| Starts/Ends    | ⚠      | Needs: `startsBefore`, `endsAfter`                                       |
| Equals         | ❌      | Missing: needed for asserting equal intervals                             |

### 2. Legal Concepts
| Concept          | Status | Verification                                                            |
|------------------|--------|-------------------------------------------------------------------------|
| Trigger → Deadline | ✅      | Causal links from events to legal time obligations                       |
| Court Day Logic  | ✅      | Built-in court calendar exclusions                                      |
| Exclusion Rules  | ✅      | Covers weekends, court holidays, emergency tolling                      |
| Duration         | ❌      | Needs `hasDuration` for deadline rules (e.g., 30-day periods)           |
| Computation      | ⚠      | `computedFrom` link to TriggerDate needs rule logic hook                 |

---

## 🌍 OWL + RDF + Neo4j Compatibility
This ontology is written in **OWL2 DL** and fully serializable in:
- `.ttl` (Turtle) format
- `.rdf` for RDF-based systems
- Neo4j property graphs using the [Neosemantics plugin (n10s)](https://github.com/neo4j-labs/neosemantics)

| Tool            | Integration Notes                                     |
|------------------|------------------------------------------------------|
| **Protegé**        | Authoring and visualization                        |
| **Neo4j + n10s**  | Load TTL and reason over temporal chains            |
| **RDFLib / Jena** | Parse TTL and enrich with reasoning                 |
| **SPARQL**        | Run queries like: deadlines that follow service     |

---

## 🖊️ To Do
- [ ] Define `hasDuration` and `isEqualTo` properties and others
- [ ] Create SPARQL templates for common legal timelines
- [ ] Build integration layer for CLI deadline calculators
- [ ] Publish `.ttl` file with documented namespaces

---

## 🔖 Related Pages
- [Domain-Specific Temporal Knowledge Layer →](https://github.com/jurisgpt/GrizlyUDVacator-CaseIntake/wiki/Domain-Specific-Temporal-Knowledge-Layer)
- [Legal Modeling →](https://github.com/jurisgpt/GrizlyUDVacator-CaseIntake/wiki/Legal-Modeling)
- [Symbolic Legal Logic System →](https://github.com/jurisgpt/GrizlyUDVacator-CaseIntake/wiki/Legal-Logic-and-Predicate-System)

---


