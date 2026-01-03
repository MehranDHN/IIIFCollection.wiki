# IIIFdexir

**IIIFdexir** is an open-source GitHub repository that provides a dynamic, machine-readable IIIF (International Image Interoperability Framework) collection focused on cultural heritage resources related to Persia (Iran). It features a hierarchical catalog of digital objects in the domains of culture, art, architecture, photographs, and books.

The project emphasizes interoperability, metadata enrichment, and linked data principles, allowing integration with standard IIIF viewers and conversion to RDF for advanced querying.

| **Repository** | https://github.com/MehranDHN/IIIFCollection |
| --- | --- |
| **Owner** | MehranDHN |
| **Language** | Primarily C# (with JSON-LD and RDF/Turtle files) |
| **License** | Not specified |
| **Stars** | 1 |
| **Last Update** | November 2025 |

## Overview

IIIFCollection implements a dynamic IIIF Collection that organizes IIIF Manifests in a hierarchical structure. The collection is designed to be both human-usable (via IIIF-compatible viewers) and machine-readable, supporting data enrichment from external sources such as XML, JSON, or RDF Turtle files.

It aligns metadata with established controlled vocabularies, including:
- Getty Art & Architecture Thesaurus (AAT)
- Library of Congress Thesaurus for Graphic Materials (TGM)
- Schema.org
- Wikidata

The root collection is publicly accessible as a JSON-LD file and can be viewed in standard IIIF tools.

## Features

- **IIIF Compatibility**: Full adherence to IIIF Presentation API for collections and manifests.
- **Hierarchical Organization**: Resources arranged in nested collections for logical navigation.
- **Metadata Enrichment**: Use of `seeAlso` properties to link to external data sources.
- **RDF Integration**: Custom ontology in Turtle format for modeling resources as a knowledge graph.
- **Querying Support**: SPARQL queries enabled after loading data into a triplestore.
- **Viewer Compatibility**: Works with viewers like Mirador and OpenSeadragon.

Key classes in the RDF ontology include:
- `ResourceCollection`
- `DigitalResource`
- `Creator`
- `Publisher`
- `ResourceType`
- `CanvasType`
- `ScriptStyleType`
- And others for subjects, places, and agents.

Properties support relationships such as `hasCreator`, `hasResource`, `hasTGNPlace` (Getty TGN), and specialized ones like `folioHasDrawing`.

## Access and Usage

### Viewing the Collection
- Root Collection URL:  
  `https://raw.githubusercontent.com/MehranDHN/IIIFCollection/refs/heads/master/IIIFCollection/IIIF2Collection.json`
- Example in Mirador Viewer:  
  [Open in Biblissima Mirador](https://iiif.biblissima.fr/mirador3/?iiif-content=https://raw.githubusercontent.com/MehranDHN/IIIFCollection/refs/heads/master/IIIFCollection/IIIF2Collection.json)

### Workflow
1. Browse the collection using an IIIF viewer.
2. Enrich metadata by accessing linked external sources.
3. Convert JSON-LD to RDF using the provided ontology.
4. Load into a triplestore and query with SPARQL (examples provided in README for counting resources, finding creators, script styles, etc.).

### Getting Started Locally
```bash
git clone https://github.com/MehranDHN/IIIFCollection.git
```
- Load Turtle files (ontology, vocabularies, resources) into an RDF triplestore.
- Execute sample SPARQL queries for analysis.

## Development Status

The project is under active development, with the catalog described as dynamic and evolving.

## External Links
- [GitHub Repository](https://github.com/MehranDHN/IIIFCollection)
- [IIIF Official Website](https://iiif.io/)
- Controlled Vocabularies:
  - [Getty AAT](https://vocab.getty.edu/aat/)
  - [Library of Congress TGM](http://id.loc.gov/vocabulary/graphicMaterials/)

This page serves as a professional overview of the repository and can be adapted for use in a wiki (e.g., GitHub Wiki).