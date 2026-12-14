# ChatCAD

**Describe it. Draw it.**

*LLM-free, SVM-powered conversational CAD for parametric engineering design.*

![Status](https://img.shields.io/badge/status-planning-orange) ![Python](https://img.shields.io/badge/language-Python-blue) ![LLM](https://img.shields.io/badge/LLM-not%20required-green)

ChatCAD is a proposed open-source CAD platform that aims to convert natural language commands into precise, editable 2D drawings and 3D parametric models using classical natural language processing, support vector machines, symbolic reasoning and computational geometry — without requiring large language models.

> **Project status:** Architecture and research planning. The components, examples and performance targets described below are proposed, not implemented or measured yet.

## Vision

Instead of requiring users to learn complex CAD commands, ChatCAD aims to learn how users describe engineering designs. The first release will focus on Turkish text commands for mechanical design, with English and optional offline voice input planned later.

## Design principles

- No LLM or external inference API required at runtime.
- CPU-friendly classical machine learning and deterministic geometry.
- Explicit parameters, units, constraints and editable feature history.
- Ask for clarification when a command is incomplete, ambiguous or unsupported.
- Validate geometry before committing a modification; preserve undo/redo history.
- Offline-first operation and interoperability with standard engineering formats.

## Example interaction

| User command (Turkish) | Expected operation |
| --- | --- |
| 100 mm uzunluğunda, 60 mm genişliğinde ve 5 mm kalınlığında bir plaka oluştur. | Create a rectangular solid plate. |
| Ortasına 20 mm çapında boydan boya bir delik aç. | Cut a centered through-hole. |
| Dört köşesine, delik merkezleri iki kenardan da 10 mm uzaklıkta olacak şekilde, 8 mm çapında boydan boya delikler aç. | Cut four corner holes. |
| Merkezdeki deliğin çapını 25 mm yap. | Update the existing feature and regenerate the solid. |

## Architecture

```mermaid
flowchart TD
    A[Text input / optional offline speech recognition] --> B[NLP preprocessing]
    B --> C[SVM intent and entity classifiers]
    B --> D[Parameter and unit extraction]
    C --> E[Semantic parser and context resolver]
    D --> E
    E --> F[Typed CAD DSL / feature graph]
    F --> G[Schema and constraint validation]
    G -->|Ambiguous or invalid| H[Clarification / error]
    H --> A
    G -->|Valid| I[Geometry engine: CadQuery / OCCT]
    I --> J[Geometry and topology validation]
    J -->|Valid| K[Commit feature history]
    J -->|Invalid| H
    K --> L[2D / 3D viewport and export]
    K --> E
```

### 1. Natural language understanding

Use Turkish normalization, morphology, technical dictionaries, tokenization and word/character n-grams. Start with TF-IDF and `LinearSVC` from scikit-learn. Split compound commands into clauses before classification; reject unsupported or low-confidence inputs using thresholds tuned on held-out data.

| Classifier | Responsibility | Example labels |
| --- | --- | --- |
| Intent | User action | CREATE, UPDATE, DELETE, QUERY |
| Entity | Geometry type | LINE, CIRCLE, RECTANGLE, PLATE, CYLINDER |
| Operation | Modeling operation | EXTRUDE, CUT, FILLET, REVOLVE |
| Relation | Spatial or geometric relation | CENTER, PARALLEL, TANGENT, INSIDE |

SVM classifiers do not generate CAD geometry. A symbolic parser combines predictions with extracted parameters and validated geometry operations. Multiple entities and operations in one utterance require structured parsing, not simply four independent labels.

### 2. Parameter extraction

Use regular expressions, typed grammars, technical dictionaries, morphology and optionally a CRF sequence tagger. Resolve units, numeric ranges, decimal separators, counts, diameter versus radius, distances and coordinate references. Normalize lengths to millimeters internally. Never silently invent required dimensions.

### 3. CAD domain-specific language (DSL)

A typed JSON intermediate representation separates language understanding from geometry execution. The following is a proposed schema example:

```json
{
  "version": "0.1",
  "units": "mm",
  "operations": [
    {
      "id": "plate_001",
      "action": "CREATE",
      "object": "PLATE",
      "parameters": {"length": 100, "width": 60, "thickness": 5}
    },
    {
      "id": "hole_001",
      "action": "CUT",
      "object": "HOLE",
      "target": "plate_001",
      "parameters": {"diameter": 20, "position": "CENTER", "depth": "THROUGH"}
    },
    {
      "id": "corner_holes_001",
      "action": "CUT",
      "object": "HOLE_PATTERN",
      "target": "plate_001",
      "parameters": {
        "diameter": 8,
        "count": 4,
        "pattern": "RECTANGULAR_CORNERS",
        "edge_offset_x": 10,
        "edge_offset_y": 10,
        "depth": "THROUGH"
      }
    }
  ]
}
```

Validate this representation with Pydantic/JSON Schema, then compile only allowlisted operations into CAD engine calls. Do not execute arbitrary user-generated code.

### 4. Context and semantic engine

Maintain stable entity identifiers, named features, selection state, parameters, workplanes and a dependency graph. Resolve references such as “bunun”, “önceki”, “ortasına” and “son çizdiğin” against the active model. Request clarification when multiple targets match. Regenerate dependent features after edits and handle invalid topology references explicitly.

### 5. Geometry knowledge and constraint engine

Represent geometric concepts and relations in a symbolic knowledge graph. Example constraints:

| Relation | Mathematical representation |
| --- | --- |
| Parallel | Cross product of direction vectors equals zero |
| Perpendicular | Dot product equals zero |
| Concentric | Centers coincide |
| External circle tangency | Distance between centers equals sum of radii |
| Midpoint | Average of endpoint coordinates |
| Symmetry | Reflection across a specified axis or plane |

Use nonzero direction vectors, numerical tolerances, and a solver capable of detecting inconsistent or underconstrained sketches. Validate solid topology, hole intersections, bounds and Boolean operation results. Geometric validity alone does not establish manufacturability or structural safety.

### 6. Geometry execution and visualization

Use CadQuery and OpenCASCADE for exact B-rep solid geometry, with a separate tessellation pipeline for Three.js visualization. Use ezdxf for 2D export. Proposed output formats: STEP, DXF, STL and SVG. Evaluate SolveSpace or another appropriate constraint solver before selecting a production dependency, including license compatibility.

## Technology stack

| Layer | Proposed technology |
| --- | --- |
| Frontend | React, TypeScript |
| Viewport | Three.js, SVG/Canvas |
| API | FastAPI, Pydantic |
| ML | scikit-learn, TF-IDF, LinearSVC |
| NLP | Zemberek, rule-based parsing, optional CRF |
| Speech (optional) | Vosk, subject to Turkish model evaluation |
| CAD kernel | CadQuery, OpenCASCADE |
| 2D formats | ezdxf |
| Mathematics | NumPy, SciPy, SymPy |
| Knowledge graph | NetworkX |
| Persistence | Local project files first; PostgreSQL for multi-user deployment |
| Deployment | Docker, optional Redis where justified |
| Testing | pytest, geometry regression tests |

## Proposed repository structure

```text
ChatCAD/
├── apps/
│   ├── web/
│   └── api/
├── engines/
│   ├── nlp/
│   ├── svm/
│   ├── parameter/
│   ├── semantic/
│   ├── context/
│   ├── ontology/
│   ├── constraint/
│   ├── geometry/
│   └── validation/
├── cad_dsl/
│   ├── schemas/
│   ├── parser/
│   └── compiler/
├── datasets/
│   ├── raw/
│   ├── synthetic/
│   ├── training/
│   └── evaluation/
├── training/
├── models/
├── tests/
├── benchmarks/
├── infrastructure/
└── docs/
```

## Dataset strategy

Generate controlled variations using templates, technical synonyms, morphology and randomized valid dimensions. Include ambiguous, unsupported and invalid requests as negative examples. Use separate, manually reviewed real-user commands for final evaluation; split by template family to avoid leakage.

| Category | Proposed examples |
| --- | ---: |
| 2D geometry | 2,500 |
| 3D solid modeling | 2,000 |
| Feature editing | 1,500 |
| Geometric relations | 1,500 |
| Contextual commands | 1,500 |
| Invalid and ambiguous commands | 1,000 |
| **Total** | **10,000** |

Track intent/entity macro-F1, parameter exact match, full DSL exact match, geometry correctness, invalid-command rejection, clarification rate and end-to-end latency. Compare rule-only, SVM-only where applicable, and hybrid symbolic/SVM approaches through ablation experiments.

## MVP roadmap

Indicative ten-week plan; timing is provisional and depends on engineering capacity and validation results.

- [ ] **Weeks 1–2:** Define CAD DSL, build dataset generator, train baseline classifiers, implement parameter extraction and end-to-end parser tests.
- [ ] **Weeks 3–4:** Build 2D primitives, validation and basic viewport; export DXF/SVG.
- [ ] **Weeks 5–6:** Add solid modeling, extrude, cut, revolve, fillet, STEP export and geometry tests.
- [ ] **Weeks 7–8:** Add context, feature history, undo/redo, constraint solver integration and compound commands.
- [ ] **Weeks 9–10:** Integrate the UI, optional offline speech, benchmarks and release documentation.

## Initial engineering targets

These are goals, not current capabilities or benchmark results.

| Metric | Target |
| --- | --- |
| Runtime LLM dependency | None |
| LLM API cost | $0 |
| Supported commands | 50+ defined command types |
| Intent classification | ≥95% on an independent in-domain test set |
| Text NLP latency | <100 ms on specified CPU hardware (excluding CAD execution and speech) |
| Offline operation | All core modeling features |

## Research direction

ChatCAD explores hybrid symbolic and classical machine-learning approaches to natural-language CAD. Future research may compare the pipeline with LLM-based systems on semantic accuracy, geometry correctness, latency, energy use, resource consumption and reproducibility. Runtime LLM independence is a design objective, not a claim of superiority over all LLM systems.

## Getting started

The first implementation is planned. Installation and execution instructions will be added when a runnable baseline is available.

## References and dependencies

- [scikit-learn](https://scikit-learn.org/)
- [CadQuery](https://github.com/CadQuery/cadquery)
- [OpenCASCADE](https://github.com/Open-Cascade-SAS/OCCT)
- [SolveSpace](https://github.com/solvespace/solvespace)
- [Zemberek NLP](https://github.com/ahmetaa/zemberek-nlp)
- [ezdxf](https://github.com/mozman/ezdxf)
- [Three.js](https://github.com/mrdoob/three.js)
- [Vosk](https://github.com/alphacep/vosk-api)

## License

Apache-2.0 is the proposed project license, subject to maintainer approval and dependency license review. Public repository visibility does not itself grant an open-source license.

## Maintainer

[Poyraz Alkan](https://github.com/PoyrazAlkan65)
