# Health-RI Metadata Vocabulary

[![Official validation and publication](https://github.com/Health-RI/health-ri-metadata-vocabulary/actions/workflows/publish.yml/badge.svg?branch=main)](https://github.com/Health-RI/health-ri-metadata-vocabulary/actions/workflows/publish.yml)
[![Vocabulary version](https://img.shields.io/badge/dynamic/yaml?url=https%3A%2F%2Fraw.githubusercontent.com%2FHealth-RI%2Fhealth-ri-metadata-vocabulary%2Frefs%2Fheads%2Fmain%2FCITATION.cff&query=%24.version&label=vocabulary&prefix=v&color=blue)](https://w3id.org/health-ri/metadata-vocabulary/ttl)
[![License: CC BY 4.0](https://img.shields.io/badge/license-CC_BY_4.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)
[![Documentation](https://img.shields.io/badge/docs-vocabulary-blue)](https://w3id.org/health-ri/metadata-vocabulary/spec)
[![Persistent identifier: w3id](https://img.shields.io/badge/PID-w3id-orange)](https://w3id.org/health-ri/metadata-vocabulary)
[![RDF: Turtle](https://img.shields.io/badge/RDF-Turtle-005A9C)](https://w3id.org/health-ri/metadata-vocabulary/ttl)
[![SHACL: non-normative](https://img.shields.io/badge/SHACL-non--normative-6f42c1)](https://w3id.org/health-ri/metadata-vocabulary/shacl)
[![Cite this vocabulary](https://img.shields.io/badge/citation-CFF-blue)](https://github.com/Health-RI/health-ri-metadata-vocabulary/blob/main/CITATION.cff)

Health-RI-specific RDF terms for describing health datasets at metadata and catalogue level. This vocabulary complements reused standards; it is not a complete metadata schema, a disease terminology, or the broader Semantic Interoperability Initiative.

| Item | Value |
| --- | --- |
| Preferred prefix | `hri` |
| Namespace | `https://w3id.org/health-ri/metadata-vocabulary#` |
| Vocabulary IRI | `https://w3id.org/health-ri/metadata-vocabulary` |
| Versioning | Whole-vocabulary Semantic Versioning, current release `0.7.0` |
| License | [CC BY 4.0](LICENSE) |
| Official repository | [Health-RI/health-ri-metadata-vocabulary](https://github.com/Health-RI/health-ri-metadata-vocabulary) |
| Official documentation | [Persistent documentation link](https://w3id.org/health-ri/metadata-vocabulary/spec) |

<!-- omit from toc -->
## Table of contents

- [Access](#access)
- [Normative status](#normative-status)
- [Vocabulary terms](#vocabulary-terms)
  - [Health condition of interest](#health-condition-of-interest)
  - [Anatomical location covered](#anatomical-location-covered)
- [Validation](#validation)
- [Persistent identifiers (PIDs) and redirects](#persistent-identifiers-pids-and-redirects)
  - [Main links](#main-links)
  - [Versioned links](#versioned-links)
  - [Supported aliases](#supported-aliases)
  - [Content negotiation and term IRIs](#content-negotiation-and-term-iris)
- [Discovering examples and validation shapes](#discovering-examples-and-validation-shapes)
- [Development and publication](#development-and-publication)
  - [Build and preview](#build-and-preview)
  - [Release consistency](#release-consistency)
- [Attribution and provenance](#attribution-and-provenance)

## Access

- [Latest Turtle vocabulary](vocabulary/latest/health-ri-metadata-vocabulary.ttl)
- [Versioned Turtle and archived HTML](vocabulary/versioned/)
- [Latest PyLODE HTML](vocabulary/latest/index.html)
- [SHACL validation](validation/health-ri-metadata-shapes.ttl)
- [Health-condition example](examples/health-condition-of-interest.ttl)
- [Anatomical-coverage example](examples/anatomical-location-covered.ttl)
- [Changelog](CHANGELOG.md), [citation metadata](CITATION.cff), and [maintenance](MAINTAINING.md)

## Normative status

For each release, the versioned vocabulary Turtle file is the sole normative specification of the Health-RI Metadata Vocabulary. The accompanying examples, SHACL shapes, and generated HTML documentation are non-normative supporting resources. They illustrate usage and provide suggested validation checks; they do not introduce or override vocabulary requirements. In case of discrepancy, the versioned vocabulary Turtle file takes precedence.

The `vocabulary/latest/` Turtle file is a copy of the latest versioned vocabulary. Applying the supporting SHACL shapes is optional unless a separate application profile requires them. Validation reports describe conformance to those shapes; they are not a complete assessment of conformity to the vocabulary.

## Vocabulary terms

Both properties describe datasets as a whole and are optional and repeatable (`0..*`). Their RDF/OWL axioms express semantics; the accompanying non-normative SHACL shapes provide separate validation checks.

### Health condition of interest

`hri:healthConditionOfInterest` relates a dataset to an identified concept representing a disease, disorder, or clinical condition that the dataset as a whole concerns at metadata or catalogue level.

It is an `owl:ObjectProperty` with `rdfs:domain dcat:Dataset` and `rdfs:range skos:Concept`. These axioms entail typing; they are not data-validation constraints. When used, the separate non-normative SHACL shape requires a Dataset subject and IRI-valued Concept objects with SNOMED CT, WHO ICD-10, ICD-11, or ORDO ORPHAcode identifier patterns. No minimum or maximum count is imposed (`0..*`). No new clinical class is introduced.

```turtle
@prefix hri: <https://w3id.org/health-ri/metadata-vocabulary#> .
@prefix dcat: <http://www.w3.org/ns/dcat#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

<https://example.org/dataset/1> a dcat:Dataset ;
    hri:healthConditionOfInterest <http://snomed.info/id/22298006> .
<http://snomed.info/id/22298006> a skos:Concept .
```

This describes dataset-level aboutness. It does not assert diagnoses for individual patients, records, samples, or observations, or enumerate all diagnoses in the data. Values must identify suitable SNOMED CT, ICD-10, ICD-11, or ORPHAcode concepts. SHACL checks the SNOMED CT, WHO ICD-10, ICD-11, or ORDO ORPHAcode identifier format, with an optional release year for ICD-10. This lightweight check does not verify existence, activity status, or clinical suitability; invented identifiers matching the patterns also pass. The example is not a complete HealthDCAT-AP record.

For ICD-11, the shape accepts any entity type whose IRI starts with `http://id.who.int/icd/release/11/` and has a non-empty suffix. It does not restrict classification or require any further suffix structure:

```turtle
[ sh:pattern "^http://id[.]who[.]int/icd/release/11/.+$" ]
```

The [health-condition usage example](examples/health-condition-of-interest.ttl) includes an ICD-11 dataset concerning acute myocardial infarction, unspecified, using the identifier published in [WHO's example](https://icd.who.int/docs/doris/en/json-format/#icd-11-example).

The Concept typing is the Health-RI metadata convention; it does not claim that external terminology publishers natively use SKOS. Where an external IRI is also an OWL class, its use here is as a concept individual (OWL 2 punning when applicable), not as an assertion that the dataset has an instance of that disease class.

### Anatomical location covered

`hri:anatomicalLocationCovered` relates a dataset to an anatomical class describing its aggregate anatomical coverage. Use is optional and repeatable (`0..*`). It does not pair a body site with a particular modality, data category, sample, or record within a mixed dataset.

The property is an `owl:ObjectProperty` with `rdfs:domain dcat:Dataset` and `rdfs:range skos:Concept`:

```turtle
@prefix hri: <https://w3id.org/health-ri/metadata-vocabulary#> .
@prefix dcat: <http://www.w3.org/ns/dcat#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

hri:anatomicalLocationCovered a owl:ObjectProperty ;
    rdfs:domain dcat:Dataset ;
    rdfs:range skos:Concept .
```

The normative vocabulary annotations require SNOMED CT anatomical class IRIs that identify **91723000 |Anatomical structure (body structure)|** or one of its subclasses. The `skos:Concept` range provides metadata-level concept typing under RDFS semantics; it does **not** establish that a value is a valid SNOMED CT concept or a member of the anatomical hierarchy. SNOMED CT terminology data remains authoritative for that classification. Using `hri:anatomicalLocationCovered` does not itself assert or entail an `rdfs:subClassOf` relationship, so an inappropriate or unknown value does not become anatomical merely because the property is used.

The [example](examples/anatomical-location-covered.ttl) links directly to `http://snomed.info/id/39607008` (Lung structure) and contains usage data only; terminology hierarchy evidence is supplied separately during validation. The accompanying non-normative SHACL shape requires Dataset subjects, SNOMED CT IRIs, and a zero-or-more-step `rdfs:subClassOf` path to Anatomical structure. This accepts the root, direct subclasses, and indirect subclasses when supported by the trusted hierarchy.

The Health-RI Metadata Vocabulary defines the meaning of the relation. Normative terminology-binding and conformance policy for a concrete Health-RI Metadata Schema/profile belongs to that application/profile layer, while SNOMED CT remains authoritative for concept classification. The validation infrastructure operationalizes the binding against separately trusted SNOMED CT hierarchy evidence.

For release history and compatibility notes, see [CHANGELOG.md](CHANGELOG.md) and [MAINTAINING.md](MAINTAINING.md).

## Validation

Install the dependencies using the [local setup instructions](#build-and-preview) before running validation.

For anatomical validation against terminology evidence, run:

```sh
python scripts/validate.py metadata.ttl --snomed-hierarchy trusted-snomed-hierarchy.ttl
```

The hierarchy input must be a trusted RDF export from the SNOMED CT edition and release selected by the validator operator. It must contain named-class `rdfs:subClassOf` edges sufficient to reach `http://snomed.info/id/91723000`. A complete relevant hierarchy or a complete subset covering the submitted values is suitable. An RF2 distribution or an OWL axiom export is not directly equivalent to this input: prepare the named-class hierarchy first. Record the edition, release date, and export provenance with the validation results.

The command removes submitted `rdfs:subClassOf` statements and copies subclass edges only from that separate trusted input. It performs no vocabulary imports or OWL/RDFS inference. Thus a subclass assertion supplied by the metadata author cannot itself make a value pass, and vocabulary inference is not used to manufacture terminology membership. The operator is responsible for the trustworthiness of the hierarchy file; the command cannot authenticate its source or detect invented facts in that file. This checks hierarchy membership, not concept activity status or clinical appropriateness. The root itself is permitted without a subclass edge.

Supply the original metadata, before inference. Health-condition values still require explicit `skos:Concept` typing in the submitted metadata. Anatomical values need not include an explicit `skos:Concept` type triple: the vocabulary range supplies that semantic typing when RDFS/OWL reasoning is applied, while the anatomical SHACL checks remain focused on IRI syntax and trusted hierarchy evidence. The command returns exit code 0 for conformance, 1 for violations, and 2 for input or execution errors.

The build validates the anatomical example through the same trusted-evidence path as the production validation command, using a separate test hierarchy fixture. The usage example itself contains no subclass assertions. A generic SHACL engine can use the shapes directly, but only checks the graph it is given: use the separate-input command above when submitted hierarchy claims must not be trusted.

## Persistent identifiers (PIDs) and redirects

Use the **w3id links** when citing or sharing resources: their destinations can be maintained without changing the identifiers. Repository-relative links in [Access](#access) remain useful when browsing a fork or a local checkout.

The tables describe the rules in [the Health-RI w3id configuration](https://github.com/perma-id/w3id.org/blob/master/ids/health-ri/.htaccess), including [PR #6792](https://github.com/perma-id/w3id.org/pull/6792) and the [deployed redirect changes in PR #7371](https://github.com/perma-id/w3id.org/pull/7371). A configured redirect does not guarantee that its target is already published: official files must be merged into the Health-RI repository and the HTML documentation must be deployed to Pages.

### Main links

All paths below use the base `https://w3id.org/health-ri/metadata-vocabulary`. Turtle destinations are raw files; the SHACL shapes and examples are non-normative.

| Resource | PID | Redirect destination |
| --- | --- | --- |
| Vocabulary identifier | [Base IRI](https://w3id.org/health-ri/metadata-vocabulary) | Latest Turtle or HTML, selected by the request's `Accept` header (see below). |
| Latest vocabulary Turtle | [/ttl](https://w3id.org/health-ri/metadata-vocabulary/ttl) | [Latest Turtle file](https://raw.githubusercontent.com/Health-RI/health-ri-metadata-vocabulary/main/vocabulary/latest/health-ri-metadata-vocabulary.ttl) in the official repository. |
| Latest documentation | [/spec](https://w3id.org/health-ri/metadata-vocabulary/spec) | [Rendered documentation](https://health-ri.github.io/health-ri-metadata-vocabulary/) on GitHub Pages. Use this PID for the repository's **Website** field. |
| Repository | [/git](https://w3id.org/health-ri/metadata-vocabulary/git) | [Official GitHub repository](https://github.com/Health-RI/health-ri-metadata-vocabulary). |
| Validation shapes | [/shacl](https://w3id.org/health-ri/metadata-vocabulary/shacl) | [SHACL Turtle file](https://raw.githubusercontent.com/Health-RI/health-ri-metadata-vocabulary/main/validation/health-ri-metadata-shapes.ttl). |
| Default example | [/example](https://w3id.org/health-ri/metadata-vocabulary/example) | [Health-condition example](https://raw.githubusercontent.com/Health-RI/health-ri-metadata-vocabulary/main/examples/health-condition-of-interest.ttl). |
| Health-condition example | [/example/health-condition-of-interest](https://w3id.org/health-ri/metadata-vocabulary/example/health-condition-of-interest) | [Health-condition Turtle file](https://raw.githubusercontent.com/Health-RI/health-ri-metadata-vocabulary/main/examples/health-condition-of-interest.ttl). |
| Anatomical-coverage example | [/example/anatomical-location-covered](https://w3id.org/health-ri/metadata-vocabulary/example/anatomical-location-covered) | [Anatomical-coverage Turtle file](https://raw.githubusercontent.com/Health-RI/health-ri-metadata-vocabulary/main/examples/anatomical-location-covered.ttl). |
| Examples directory | [/examples](https://w3id.org/health-ri/metadata-vocabulary/examples) | [Examples folder in the official repository](https://github.com/Health-RI/health-ri-metadata-vocabulary/tree/main/examples). |

### Versioned links

Replace `X.Y.Z` with an existing release number, such as `0.6.0`. Versioned Turtle files and archived HTML are immutable repository snapshots. Unversioned links follow the latest content.

| PID path after the base | Purpose and destination |
| --- | --- |
| `/vX.Y.Z` | Identifies a release and selects that release’s Turtle or archived HTML using the `Accept` header. Example: [v0.6.0](https://w3id.org/health-ri/metadata-vocabulary/v0.6.0). |
| `/vX.Y.Z/ttl` | Raw official file `vocabulary/versioned/health-ri-metadata-vocabulary-vX.Y.Z.ttl`. Example: [v0.6.0 Turtle](https://w3id.org/health-ri/metadata-vocabulary/v0.6.0/ttl). |
| `/vX.Y.Z/spec` | Archived HTML for that release. Example: [v0.6.0 PID](https://w3id.org/health-ri/metadata-vocabulary/v0.6.0/spec) and [v0.6.0 on GitHub Pages](https://health-ri.github.io/health-ri-metadata-vocabulary/versioned/health-ri-metadata-vocabulary-v0.6.0.html). |

The version pattern accepts numeric `X.Y.Z` values; it does not check that a release exists. Shapes and examples have no versioned PID routes in this configuration. They are maintained supporting artifacts whose `dcterms:references` identifies the vocabulary release they accompany.

### Supported aliases

These aliases do not identify additional resources. Prefer the main links above.

| Alias path after the base | Equivalent path or behaviour |
| --- | --- |
| `/specification`, `/doc`, `/docs`, `/documentation` | `/spec` |
| `/repo` | `/git` |
| `/latest`, `/current` | Same `Accept`-based selection as the base IRI, with an HTTP `302` redirect. |
| `/latest/{suffix}`, `/current/{suffix}` | Same destination as `/{suffix}`. Supported suffixes are `ttl`, `shacl`, `example` (default Turtle file), `examples` (examples directory), `spec`, `specification`, `doc`, `docs`, and `documentation`. |
| `/example/{name}.ttl`, `/examples/{name}`, `/examples/{name}.ttl` | `/example/{name}`; all redirect to `examples/{name}.ttl` in the official repository |
| `/vX.Y.Z/specification`, `/vX.Y.Z/doc`, `/vX.Y.Z/docs`, `/vX.Y.Z/documentation` | `/vX.Y.Z/spec` |

All listed routes also accept a trailing slash. Named example routes require a corresponding file in `examples/`; a matching name alone does not create a file. The latest/current aliases apply only to the suffixes listed above, not to every route (for example, there is no defined `/latest/example/{name}` alias).

### Content negotiation and term IRIs

For the base IRI and `/vX.Y.Z`, the redirect rules inspect the HTTP `Accept` header:

| Request | Selected representation |
| --- | --- |
| Header contains `text/turtle` | Turtle |
| Otherwise contains `text/html` or `application/xhtml+xml` | HTML documentation |
| Otherwise, including no header or `*/*` | Turtle |

These rules use fixed precedence, not media-type quality-value ranking: if both Turtle and HTML are mentioned, Turtle wins. Use explicit `/ttl` or `/spec` links when you want a predictable representation. Negotiation uses HTTP **303**; aliases and redirects to destination files/pages use HTTP **302**.

The term namespace is `https://w3id.org/health-ri/metadata-vocabulary#`. The current term IRIs are:

- [`hri:healthConditionOfInterest`](https://w3id.org/health-ri/metadata-vocabulary#healthConditionOfInterest)
- [`hri:anatomicalLocationCovered`](https://w3id.org/health-ri/metadata-vocabulary#anatomicalLocationCovered)

Term IRIs stay unversioned. The fragment after `#` is not sent to the server; the base IRI is resolved, and a browser can use the preserved fragment to locate the term in the latest HTML documentation. Use a versioned vocabulary PID when citing a particular release.

## Discovering examples and validation shapes

The vocabulary links to its usage examples with [`vann:example`](https://vocab.org/vann/#example) and to the suggested shapes with [`sh:suggestedShapesGraph`](https://www.w3.org/ns/shacl#suggestedShapesGraph). Each supporting Turtle file repeats the same vocabulary-to-artifact statement; this is the same relationship in another document, not an inverse property. Their PIDs and destinations are listed in [Main links](#main-links).

Examples identify themselves as `foaf:Document`, with `foaf:primaryTopic` identifying the demonstrated vocabulary property rather than the fictional dataset. The shapes graph is identified as `owl:Ontology`, matching the declared range of `sh:suggestedShapesGraph`; this graph-level metadata neither makes the shapes normative nor makes their constraints OWL axioms.

`sh:suggestedShapesGraph` is an extension defined in the W3C SHACL vocabulary, rather than in the body of the 2017 Recommendation. It is a discovery hint, not a guarantee that validators automatically fetch or apply the shapes. The validation commands supply the shapes explicitly; no `owl:imports` dependency is added for these links.

Supporting files describe their own purpose, attribution, publisher, license, format, language, modification date, primary topic, repository, and accompanying vocabulary release. These annotations describe the artifact rather than its example dataset. The files remain mutable and unversioned; `dcterms:references` records the vocabulary release they accompany, as checked during the [release build](#release-consistency).

## Development and publication

### Build and preview

Use Python 3.12 in a virtual environment:

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install -r scripts/requirements.txt
python scripts/build.py
python -m unittest discover -s scripts/tests -v
cffconvert --validate
python -m http.server --directory vocabulary/latest 8000
```

The build reads `vocabulary/versioned/health-ri-metadata-vocabulary-vX.Y.Z.ttl`, selects the highest numeric `X.Y.Z` version, and copies it to `vocabulary/latest/health-ri-metadata-vocabulary.ttl`. PyLODE creates the matching versioned `.html` snapshot and copies it to `vocabulary/latest/index.html`. GitHub Pages serves the current specification at the site root and each archived HTML snapshot under `/versioned/`. No separate tracked `docs` directory or generated `site` copy is needed. On Windows, activate with `.venv\Scripts\Activate.ps1` in PowerShell.

### Release consistency

The publication build uses the highest numerically numbered versioned Turtle file as its source of truth. After generation it verifies the latest Turtle, latest HTML's explicit version fields, and `CITATION.cff` version, release date, and URL.

Before generating outputs, the build requires every example's document-level `dcterms:references` and the shapes graph's corresponding reference to identify that same vocabulary release. Missing, outdated, or conflicting vocabulary release references stop publication with a compatibility-review message. These references are not automatically rewritten: review the examples and shapes, then update their references explicitly. They identify the release the files accompany, not independent versions of the supporting files. The normal example SHACL checks also run; they do not replace the compatibility review.

For release creation, versioning policy, workflow configuration, and publication to GitHub Pages, see [MAINTAINING.md](MAINTAINING.md).

## Attribution and provenance

Cite the specific whole-vocabulary version using [CITATION.cff](CITATION.cff). The authors are [Ana Konrad](https://orcid.org/0009-0002-3089-9558), [Hannah Neikes](https://orcid.org/0000-0001-8306-0380), [Niek van Ulzen](https://orcid.org/0000-0003-0771-3516), and [Pedro Paulo F. Barcelos](https://orcid.org/0000-0003-2736-7817). Health-RI is the publisher. The four authors are creators of the vocabulary and the SHACL file. Pedro Paulo F. Barcelos is the sole creator of both usage examples. Each creator is identified by ORCID and name.

The release infrastructure is informed by the [Health-RI Mapping Vocabulary](https://github.com/Health-RI/semantic-interoperability/tree/main/vocabulary) and its latest/versioned and PyLODE patterns. The scripts here are a separate, smaller implementation. Metadata design uses OWL, Dublin Core, DCAT, VANN, FOAF, SKOS, MOD, and Schema.org. `owl:imports` references the SKOS ontology because the health-condition property uses `skos:Concept` and both properties use SKOS annotations. It does not import the Semantic Interoperability Initiative's semiotics ontology.

All original repository content is licensed under [CC BY 4.0](LICENSE). External terminology references and third-party dependencies retain their own licensing conditions.
