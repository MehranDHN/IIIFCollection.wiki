# IIIFDexir: The Architecture of Unification

**Weaving Scattered Persian Cultural Heritage into a Linked Knowledge Graph**

**GitHub Repository:** [github.com/MehranDHN/IIIFCollection](https://github.com/MehranDHN/IIICollection)

---

## Introduction

IIIFDexir is an innovative project that unifies fragmented Persian cultural heritage â€” including manuscripts, folios, paintings, ceramics, textiles, and other artifacts dispersed across global institutions into a cohesive, machine-readable, and human-usable **linked knowledge graph** aka **Linked Open Usable Data(LOUD)**.

By combining:
- The **International Image Interoperability Framework (IIIF)**
- **Linked Open Usable Data (LOUD)** and **FAIR** principles
- Rich **RDF/OWL ontologies**
- Formal logic reasoning/inferring
- Controlled vocabularies (Getty AAT/TGN, LCSH, LCTGM, Wikidata, etc.)
- A custom **Family History Knowledge Base (FHKKB)** integration

...
the project transforms scattered digital cultural memory into a living, machine consumable, queryable ecosystem for researchers, curators, and the public.
---

## The Architecture of Unification

**Title:** The Architecture of Unification  
**Subtitle:** Weaving Scattered Persian Digital Cultural Heritage into a Linked Knowledge Graph

The opening section presents the project's vision: bridging the aesthetic beauty of traditional Persian art with cutting-edge semantic technologies. 

The hero visual features a classic Persian miniature painting (likely from a manuscript) overlaid with a glowing, interconnected knowledge graph network. Nodes and edges in cyan and red dynamically link elements of the artwork to digital concepts, symbolizing the unification of heritage and data.

**Core Message:** Technology should serve culture, making fragmented history whole again through intelligent linking.

![The Architecture of Unification](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_1.jpg)

---

## The Fragmentation of Cultural Memory

Over centuries, Persian manuscripts, folios, photographs, maps and artifacts have been dispersed across global institutions. A single volume may have its cover in London, its opening flyleaf in New York, and its core folios in Tehran.

This section addresses the central problem the project solves: **cultural fragmentation**.

**Key Points:**
- Historical dispersion due to wars, trade, colonialism, private collections, and institutional acquisitions.
- Physical reunification is often impossible.
- Digital reunification via semantic linking offers a powerful alternative.

**Visual:** A stylized dark world map with glowing manuscript fragments positioned over different continents (Europe, North America, Middle East, South America), connected by dashed lines and glowing nodes â€” illustrating how pieces of one work now live in different countries.

**Goal of IIIFDexir:** Digitally reassemble these dispersed pieces into meaningful, queryable wholes while preserving provenance and context.

![The Fragmentation of Cultural Memory](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_2.jpg)

---

## The IIIFDexir Interoperability Stack

IIIFDexir acts as a **dynamic catalog**, adhering strictly to **LOUD/FAIR** concepts to ensure machine readability while remaining human-usable via standard viewers like **Mirador**.

The architecture is organized into three layers:

### Top Layer: Dynamic Access
- Hierarchical Arrangement & Catalogs
- Nested Multipart IIIF Collections
- Public accessibility
- Human-friendly UI via **Mirador 3.0** and **OpenSeadragon**

### Middle Layer: Linked Data Paradigm
- Flexible **JSON-LD** & **RDF** Enrichment
- Core data enriched with XML, JSON, and external RDF files via `seeAlso` fields

### Base Layer: Global Standards
- Strict **IIIF Compatibility**
- Full adherence to the International Image Interoperability Framework APIs

This layered "semantic glue" ensures that IIIFDexir is:
- Interoperable with global IIIF infrastructure
- Semantically rich and extensible
- Usable by both humans (via viewers) and machines (via APIs and SPARQL)

![The IIIFDexir Interoperability Stack](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_3.jpg)

---

## Two Approaches to Unification

IIIFDexir categorizes resources structurally to balance **historical reunification** with **topical exploration**.

### 1. Departed Collections (`mdhn:DepartedCollection`)
- **Purpose:** Integrate scattered digital resources unified by *historical significance*, not necessarily by subject.
- **Use Case:** Reassembling a dismantled manuscript from multiple global institutions (e.g., cover from one library, specific folios from another).
- **Mechanism:** Uses the custom property `mdhn:partOf` to link fragments back to their original whole.
- **Visual metaphor:** Multiple institutions pointing arrows toward a central glowing orb.

### 2. Resource Collections (`mdhn:ResourceCollection`)
- **Purpose:** Organize resources by specific subjects with full hierarchical IIIF capabilities.
- **Use Case:** Exploring â€œPersian Architectureâ€ â†’ branching into â€œSafavid Eraâ€ sub-collections and individual Manifests.
- **Visual:* Clean hierarchical tree diagram.

**Why both approaches?**  
Some researchers want to reconstruct *what was once together* (provenance-based). Others want to explore *what belongs together thematically*. IIIFDexir supports both.

![Two Approaches to Unification](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_4.jpg)

---

## Mapping the Knowledge Graph

The underlying **RDF ontology** (implemented in Turtle format) anchors every digital resource to creators, typologies, physical characteristics, and external vocabularies.

**Central Class:** `mdhn:DigitalResource` (typically an IIIF Manifest)

**Key Classes and Properties:**

| Class / Property              | Description                              | Example / Link                  |
|-------------------------------|------------------------------------------|---------------------------------|
| `mdhn:Creator`                | Agent who created the work               | `mdhn:hasCreator`               |
| `mdhn:SubjectSource`          | Subject indexing (LCSH, TGM)             | `mdhn:hasSubject`               |
| `mdhn:Publisher`              | Publishing institution                   | `mdhn:PublishedBy`              |
| `mdhn:ResourceType`           | Type of resource (links to AAT)          | `mdhn:ofType`                   |
| `mdhn:CanvasType`             | Type of canvas                           | `mdhn:hasCanvasType`            |
| `mdhn:folioHasDrawing`        | Boolean flag                             | Data Property                   |
| `mdhn:canvasCount`            | Integer count                            | Data Property                   |

This ontology provides a strong, extensible foundation for semantic search, reasoning, and data integration.

![Mapping the Knowledge Graph](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_5.jpg)

---

## From Linked Data to Formal Reasoning (FOL)

To enable **formal reasoning** and integration with automated theorem proves (such as Vampire or E Prover), the RDF ontology is translated into **First-Order Logic (FOL)** axioms using universal quantifiers for strict type enforcement.

### Classes as Unary Predicates
- `ResourceCollection(x)` -> True if `x` is a collection.
- `DigitalResource(x)` -> True if `x` is a IIIF Manifest.

### Properties as Binary Predicates

**Example 1: `hasResource(x, y)`**
```fol
âˆ€x âˆ€y (hasResource(x, y) â†’ ResourceCollection(x))
âˆ€x âˆ€y (hasResource(x, y) â†” belongsTo(y, x))
```

**Example 2: `hasCreator(x, y)`**
```fol
âˆ€x âˆ€y (hasCreator(x, y) â†’ DigitalResource(x))
âˆ€x âˆ€y (hasCreator(x, y) â†” createResources(y, x))
```

This formal layer allows logical consistency checking, automated inference, and deeper integration with symbolic AI systems.

![From Linked Data to Formal Reasoning](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_6.jpg)

---

## Semantic Enrichment via Controlled Vocabularies

IIIFDexir does not operate in isolation. It programmatically extends and reconciles its data against major global controlled vocabularies and authorized knowledge bases for precision and interoperability.

**Integrated Vocabularies:**

- **Getty AAT** (`mdhn:AATTerm`)  
  Example: `mdhn:aat300027200` (Photograph Album), `mdhn:aat300194434` (Kufic script)

- **Getty TGN** (`mdhn:gettyTGNURI`)  
  Geospatial locations with coordinates (e.g., Isfahan)

- **Library of Congress** (`mdhn:LCSHSubject`, `mdhn:LCTGMSubject`)  
  Topical headings and graphical materials

- **Wikidata** (`mdhn:icWikiDataURL`)  
  Iconography and agent data

- **Schema.org**  and **SKOS**
  General-purpose entity mapping

This multi-vocabulary approach ensures high-precision categorization and seamless linking with the broader semantic web.

![Semantic Enrichment via Controlled Vocabularies](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_8.jpg)

---

## The Agential Network, Integrating FHKKB

Agential data goes far beyond simple string names. By embedding the **Family History Knowledge Base (FHKKB)**, creators and subjects become fully modeled semantic entities within a rich genealogical matrix.

**Key Features:**
- `mdhn:hasAgential` links a Digital Manifest to structured `mdhn:AgentialInfo` (e.g., â€œNaser al-Din Shah Qajarâ€)
- Deep integration with FHKKB properties:
  - `fhkb:hasGrandParent` ., (`fhkb:hasParent` ; `fhkb:hasFather` ; `fhkb:hasParent`)
  - `fhkb:isBrotherOf`
  - `fhkb:hasMother` / `fhkb:hasFather`
- Typed classes: `fhkb:Man`, `fhkb:Woman`, `fhkb:Sibling`

**Power:** Researchers can now ask questions like â€œWhich artists were patronized by relatives of Naser al-Din Shah?â€ or trace artistic lineages across generations.

![The Agential Network, Integrating FHKKB](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_8.jpg)

---

## Precision Targeting, The Content State API

The **IIIF Content State API** enables standard viewers (such as Theseus) to bypass the root manifest and directly target highly specific regions of an image on a particular canvas.

**Example from the slide:**
- **Spatial Target:** `xywh=3357,1820,1745,1042`
- **Encoded Base64 Representation:** `eyJpZCI6Imh0dHBzOi8v...`

**Benefits:**
- Deep linking to exact details (a face, an inscription, a motif)
- Precise scholarly citation
- Efficient sharing of specific views without large file downloads
- Enhanced annotation and collaboration

This is especially valuable for detailed art-historical and paleographic study of Persian miniatures.

![Precision Targeting, The Content State API](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_9.jpg)

---

## The Curation Engine, On-the-Fly Manifest Generator

A flexible **Python script** dynamically combines selected canvases from disparate physical manifests into a single, locally hosted IIIF Presentation API (2.0 or 3.0) manifest.

**Supported Sources:**
- Archive.org Manifests
- Chester Beatty Library Manifests
- Any IIIF-compliant source

**Configurable Parameters:**
- Zero-Based Indexing
- Annotation Normalization
- Custom Metadata Injection

**Output:** A curated local manifest complete with custom canvas labels and a Table of Contents.

**Use Cases:**
- Virtual reunions of dispersed manuscripts
- Thematic exhibitions (e.g., â€œAll known depictions of a specific storyâ€)
- Custom teaching sets or research corpora

![The Curation Engine, On-the-Fly Manifest Generator](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_10.jpg)

---

## Interrogating the Graph, SPARQL Capabilities

Transforming disparate collections into a unified ontology makes complex, multi-dimensional queries instantaneous and powerful.

**Highlighted Query Types:**

- **Query 5: Folio Typology**  
  Instantly surface resources containing specific visual elements using boolean flags such as `mdhn:folioHasDrawing` or `mdhn:folioIsColophon` within targeted collections (e.g., `mdhn:vcol1000111`).

- **Query 6: Geospatial & Type**  
  Find all resources matching a location (e.g., Isfahan via `mdhn:tgn1001228`) and dynamically group results by `mdhn:ofType` (Manuscript, Painting, Ceramic, Textile, etc.).

- **Query 8: Paleographic Filtering**  
  Identify all resources featuring Kufic script (`mdhn:aat300194434`) while explicitly excluding particular sub-collections (e.g., `mdhn:AsarolBaghieOrMs161`).

**Insight Cards** provide at-a-glance visualizations of query results (counts, distributions, etc.).

The knowledge graph becomes a true research instrument.

![Interrogating the Graph, SPARQL Capabilities](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_11.jpg)

---

## The Ecosystem Workflow, From Access to Insight

Building, enriching, and using the IIIFDexir Knowledge Graph follows a clear, repeatable pipeline:

1. **Access & Retrieve** ., Standard IIIF viewers pull JSON-LD manifests.
2. **Parse & Enrich** ., Extraction engine processes `seeAlso` fields and reconciles terms with controlled vocabularies.
3. **Graph Construction** ., JSON-LD is converted into RDF Turtle (`.ttl`) files.
4. **Database Ingestion** ., Compiled Turtle files are loaded into a cloud triplestore (e.g., Ontotext GraphDB).
5. **Analyze & Visualize** ., SPARQL queries extract insights, generate statistics, and power visualizations.

This workflow keeps the graph current, semantically rich, and continuously expanding.

---

## Slide 13: A Woven Tapestry of Knowledge

By bridging the aesthetic richness of Persian heritage with the logical rigor of the semantic web, IIIFDexir transforms fragmented history into a **living, queryable, and continually expanding digital ecosystem**.

**Repository:** [github.com/MehranDHN/IIICollection](https://github.com/MehranDHN/IIICollection)

The project welcomes contributions from:
- Digital humanists and librarians
- Ontology engineers and semantic web developers
- Scholars of Persian art, history, and manuscripts
- IIIF community members

![The Ecosystem Workflow, From Access to Insight](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_12.jpg)

---

## Technical Stack Summary

| Layer                    | Technologies / Standards                          |
|--------------------------|---------------------------------------------------|
| Image Delivery           | IIIF Image & Presentation API (2.0 / 3.0)        |
| Data Format              | JSON-LD, RDF, Turtle                              |
| Querying                 | SPARQL                                            |
| Reasoning                | First-Order Logic (Vampire, E Prover compatible)  |
| Vocabularies             | Getty AAT, TGN, LCSH, Wikidata, Schema.org        |
| Custom Ontology          | `mdhn:` namespace                                 |
| Triplestore              | Ontotext GraphDB (or compatible)                  |
| Viewers & Clients        | Mirador, OpenSeadragon, Theseus                   |
| Curation                 | Custom Python engine                              |


![Technical Stack Summary](https://raw.githubusercontent.com/MehranDHN/Mehrandhn/refs/heads/master/assets/IIIFDexir_Semantic_Unification_-_Slide_13.jpg)

---

## Contributing

We encourage contributions that:
- Add new IIIF manifests and enrich metadata
- Extend the ontology or add new SPARQL query examples
- Improve the curation engine or add new vocabulary mappings
- Document use cases from Persian studies or digital humanities

Please open issues or pull requests on the [GitHub repository](https://github.com/MehranDHN/IIICollection).

---

## Credits & Acknowledgments

This Wiki page was created based on the slide deck **IIIFDexir_Semantic_Unification.pdf**.

**Generated with assistance from:**
- **Grok** (built by xAI) ., content synthesis, structuring, Markdown authoring, and technical clarification.
- **NotebookLM** ., slide analysis and initial summarization support.
- **Ontotext GraphDB** ., as Triple store and GraphDB engine.
- **IIIF** ., International Image Interoperability Framework

**Project Creator:** Mehran DHN  
**Repository:** [github.com/MehranDHN/IIIFCollection](https://github.com/MehranDHN/IIIFCollection)

*Persian heritage deserves to be whole again digitally united, semantically rich, and openly accessible.*

---

*Last updated: May 2026*  
*This documentation is part of the IIIFDexir project and is released under the same open terms as the repository.*