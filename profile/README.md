![Open Engineering Podcast](../assets/hero-banner.png)

# Open Engineering Podcast

> Turning knowledge into conversations, and conversations into reusable experiences.

## Introduction

**Open Engineering Podcast** is an ecosystem for the systematic creation, analysis, composition, and publication of podcasts.

It transforms written knowledge into engaging audio and audiovisual conversations by applying the principles of [Open Engineering](https://github.com/open-engineering-ecosystem).

Rather than producing every podcast from scratch, we extract, define, and reuse the fundamental building blocks that make podcasts informative, engaging, and memorable.

A podcast is not merely a recording.

**It is an engineered experience.**

## Vision

We envision a world in which knowledge can be transformed into meaningful conversations through reusable, composable, and reproducible building blocks.

Imagine providing a technical memorandum, an architectural decision record, a scientific paper, or a collection of documentation and having it transformed into a conversation between two virtual podcast hosts.

The hosts explore the subject, challenge assumptions, introduce metaphors, explain complex concepts, and help listeners develop a deeper understanding.

Eventually, these hosts may appear as lifelike digital characters within a virtual podcast studio.

## Mission

Our mission is to make podcast production:

- Composable
- Reusable
- Reproducible
- Explainable
- Extensible
- Accessible
- Engaging
- Independent of individual technology providers

We achieve this by separating knowledge, conversational patterns, characters, voices, performances, and production technologies into independently reusable components.

## From Content to Conversation

Open Engineering Podcast distinguishes between **what is being communicated** and **how it is being communicated**.

For example, a memorandum about software architecture and a memorandum about robotics may contain entirely different knowledge while sharing the same conversational structure.

A successful podcast pattern can therefore be extracted once and applied many times.

```mermaid
flowchart TD
    A[Reference Source Material] --> C[Podcast Pattern Extraction Engine]
    B[Reference Podcast Recording] --> C
    C --> D[Reusable Podcast Pattern]
    E[New Source Material] --> F[Podcast Composition Engine]
    D --> F
    F --> G[Podcast Script]
    G --> H[Voice Performance]
    G --> I[Character Performance]
    H --> J[Audio Podcast]
    H --> K[Audiovisual Podcast]
    I --> K
```

## Open Engineering Anatomy

Open Engineering Podcast adopts the compositional anatomy of the Open Engineering Ecosystem.

| Building Block | Responsibility | Examples |
|---|---|---|
| Brick | Represents an individual reusable building block | Question, statement, metaphor, pause, voice characteristic |
| Capsule | Groups related bricks into a meaningful capability or definition | Character, dialogue, narrative, voice, cinematography |
| Assembly | Composes capsules into a coordinated experience | Podcast episode, interview, debate |
| Product | Delivers a complete experience to an audience | Podcast series, educational podcast, audiovisual podcast |

### Podcast Bricks

Podcast Bricks represent the fundamental ingredients from which podcast experiences are composed.

Examples include:

- Question Brick
- Answer Brick
- Statement Brick
- Argument Brick
- Counterargument Brick
- Metaphor Brick
- Analogy Brick
- Explanation Brick
- Transition Brick
- Humour Brick
- Reflection Brick
- Pause Brick
- Voice Brick
- Character Brick
- Sound Effect Brick
- Camera Shot Brick

Each Brick should have a clearly defined responsibility and contract.

### Podcast Capsules

Podcast Capsules combine related Bricks into reusable units.

| Capsule | Responsibility |
|---|---|
| Knowledge Capsule | Represents the knowledge to be communicated |
| Character Capsule | Defines the identity and personality of a host or guest |
| Voice Capsule | Defines vocal characteristics and delivery |
| Dialogue Capsule | Represents conversational exchanges |
| Narrative Capsule | Defines the progression of a conversation |
| Podcast Pattern Capsule | Defines a reusable conversational structure |
| Performance Capsule | Coordinates timing, expression, and delivery |
| Sound Design Capsule | Defines music, ambience, and sound effects |
| Cinematography Capsule | Defines the visual presentation |
| Studio Capsule | Defines the podcast environment |

### Podcast Assemblies

Podcast Assemblies coordinate multiple Capsules into complete conversational experiences.

Examples include:

- Interview Assembly
- Debate Assembly
- Educational Podcast Assembly
- Technical Deep Dive Assembly
- Storytelling Assembly
- Audio Podcast Episode Assembly
- Audiovisual Podcast Episode Assembly

An Assembly defines how its Capsules collaborate without unnecessarily duplicating their implementations.

### Podcast Products

Podcast Products are complete experiences delivered to an audience.

Examples include:

- Open Engineering Podcast Series
- Software Architecture Podcast
- Code Smell Detectives Podcast
- Agility Games Podcast
- Robotics Podcast
- Interactive Educational Podcast
- Virtual Studio Podcast

A Podcast Product may contain multiple episode Assemblies, sharing recurring characters, voices, conversational patterns, and production assets.

## Composition Example

```mermaid
flowchart TD
    P[Podcast Series Product]

    P --> E1[Episode 01 Assembly]
    P --> E2[Episode 02 Assembly]

    E1 --> K1[Knowledge Capsule A]
    E2 --> K2[Knowledge Capsule B]

    E1 --> PC[Podcast Pattern Capsule]
    E2 --> PC

    E1 --> H1[Host A Character Capsule]
    E2 --> H1

    E1 --> H2[Host B Character Capsule]
    E2 --> H2

    PC --> Q[Question Brick]
    PC --> M[Metaphor Brick]
    PC --> C[Counterargument Brick]
    PC --> R[Reflection Brick]
```

The knowledge changes between episodes, while the conversational pattern and characters remain reusable.

## Podcast Pattern Extraction Engine

A central capability of Open Engineering Podcast is the proposed **Podcast Pattern Extraction Engine**.

Given both the original source material and a corresponding podcast recording, the engine should identify how written knowledge has been transformed into spoken conversation.

### Extraction Dimensions

| Dimension | Examples |
|---|---|
| Structure | Opening, introduction, exploration, conclusion |
| Conversation | Turn-taking, questions, responses, interruptions |
| Narrative | Curiosity, tension, discovery, resolution |
| Rhetoric | Analogies, metaphors, contrasts, repetition |
| Knowledge | Source concepts, explanations, relationships |
| Performance | Pacing, emphasis, pauses, emotional delivery |
| Characters | Roles, personalities, conversational dynamics |
| Audio | Timing, ambience, transitions, sound effects |

The extracted pattern should distinguish between:

- Content-specific information
- Reusable conversational structures
- Character-specific behaviour
- Production-specific characteristics
- Inferred creative decisions
- Verifiable source evidence

The resulting pattern becomes a reusable asset rather than remaining hidden within a recording.

## Podcast Composition Engine

The proposed Podcast Composition Engine applies reusable podcast patterns to new knowledge.

Its responsibilities include:

1. Ingesting source material.
2. Identifying concepts and relationships.
3. Selecting an appropriate podcast pattern.
4. Assigning conversational roles.
5. Composing dialogue.
6. Validating factual consistency.
7. Generating performance instructions.
8. Preparing the podcast for production.

The engine should preserve traceability between statements made during a podcast and the source material from which they originate.

## Podcast Factory

The Podcast Factory is responsible for producing distributable podcast artifacts from validated definitions and Assemblies.

```mermaid
flowchart LR
    A[Source Material] --> B[Extraction]
    B --> C[Composition]
    C --> D[Validation]
    D --> E[Performance]
    E --> F[Rendering]
    F --> G[Quality Assurance]
    G --> H[Release]
```

Potential release artifacts include:

- Podcast scripts
- Transcripts
- Audio recordings
- Video recordings
- Subtitle files
- Podcast pattern definitions
- Episode manifests
- Source references
- Production metadata
- RSS feeds

Production workflows may be automated through CI/CD pipelines and versioned releases.

## Virtual Podcast Studio

Open Engineering Podcast aims to extend beyond audio-only production.

A future Virtual Podcast Studio could feature recurring digital characters who appear to share a physical environment.

These characters would be capable of:

- Speaking naturally
- Listening attentively
- Maintaining eye contact
- Expressing emotions
- Gesturing appropriately
- Reacting to other speakers
- Interacting with their surroundings

The studio may additionally support:

- Multiple virtual cameras
- Cinematic lighting
- Spatial audio
- Lip synchronization
- Facial animation
- Character animation
- Automated camera switching
- Real-time rendering

The virtual studio should reuse capabilities from the wider Open Engineering Ecosystem wherever possible.

## Relationship to Open Engineering

Open Engineering Podcast is a specialized ecosystem within the wider Open Engineering initiative.

It aims to build upon shared capabilities rather than implement every production technology independently.

| Open Engineering Capability | Application |
|---|---|
| Core Bricks | Reusable building blocks |
| Core Capsules | Capability composition |
| Core Assemblies | Experience composition |
| Core Products | Product lifecycle management |
| Core Extraction Engines | Pattern and knowledge extraction |
| Core Factories | Artifact production and release |
| Character | Podcast host identities |
| Story | Narrative progression |
| Voice | Speech and vocal performance |
| Animation | Character movement and expression |
| Cinematography | Camera placement and visual storytelling |
| Illumination | Studio lighting |
| Score | Musical composition |
| Memory | Conversational continuity |
| Documentation | Source knowledge and traceability |

The guiding principle is:

> Do not build what can be assembled.

## Proof of Concept

### Software Architecture for Daily Life

An initial reference podcast explores how principles of software architecture can be applied to everyday life.

The reference materials consist of:

- An original written memorandum
- A corresponding audio podcast generated using Google NotebookLM
- Two conversational hosts
- Explanations of architectural concepts through everyday examples

This reference provides a starting point for investigating the relationship between source knowledge and podcast performance.

The objective is not to reproduce the original recording verbatim, but to extract an abstract, reusable conversational pattern that can be applied to different subject matter.

## Proposed Repository Structure

The following repositories represent potential responsibilities within this organization.

| Repository | Responsibility |
|---|---|
| `.github` | Organization profile and documentation |
| `podcast-bricks` | Podcast-specific Brick definitions |
| `podcast-capsules` | Reusable Podcast Capsules |
| `podcast-assemblies` | Podcast Assembly definitions |
| `podcast-products` | Podcast Product definitions |
| `podcast-patterns` | Reusable conversational patterns |
| `podcast-extraction-engine` | Podcast pattern extraction |
| `podcast-composition-engine` | Podcast script composition |
| `podcast-factory` | Automated podcast production |
| `podcast-studio` | Virtual podcast studio |
| `podcast-examples` | Reference materials and demonstrations |

Shared implementations should reside in their appropriate Open Engineering repositories.

## Roadmap

### Phase 1 — Understand

- Collect reference podcasts and source documents.
- Transcribe and annotate reference recordings.
- Identify conversational patterns.
- Define Podcast Bricks and Capsules.
- Establish source traceability.

### Phase 2 — Compose

- Implement podcast pattern definitions.
- Develop the Podcast Pattern Extraction Engine.
- Develop the Podcast Composition Engine.
- Generate scripts from new source material.
- Evaluate conversational quality.

### Phase 3 — Produce

- Integrate text-to-speech technologies.
- Introduce reusable podcast host characters.
- Coordinate voice performances.
- Automate audio production.
- Publish versioned podcast releases.

### Phase 4 — Visualize

- Introduce lifelike digital characters.
- Implement facial animation and lip synchronization.
- Create a reusable virtual podcast studio.
- Integrate cinematography and illumination.
- Produce audiovisual podcast episodes.

### Phase 5 — Interact

- Enable audience participation.
- Support interactive conversations.
- Introduce adaptive explanations.
- Personalize educational experiences.
- Explore real-time podcast performances.

## Design Principles

Open Engineering Podcast embraces the following principles:

- **Composition over duplication** — assemble existing capabilities wherever possible.
- **Separation of concerns** — distinguish knowledge, narrative, performance, and production.
- **Pattern over imitation** — extract reusable structures rather than copy individual performances.
- **Technology independence** — avoid unnecessary dependence on individual AI providers.
- **Reproducibility** — version definitions, dependencies, and production artifacts.
- **Traceability** — connect generated statements to their original sources.
- **Human oversight** — validate factual accuracy and creative quality.
- **Responsible synthesis** — respect copyright, consent, voice rights, and character likeness.
- **Transparency** — disclose synthetic voices and digitally generated performances.

## References

### Open Engineering

- [Open Engineering Ecosystem](https://github.com/open-engineering-ecosystem)
- [Open Engineering Podcast](https://github.com/open-engineering-podcast)
- [Open Engineering Factory](https://github.com/open-engineering-factory)

### Podcast Generation

- [Google NotebookLM](https://notebooklm.google.com/)
- [Podcast Namespace](https://podcastindex.org/namespace/1.0)
- [RSS 2.0 Specification](https://www.rssboard.org/rss-specification)

### Speech and Audio

- [OpenAI Whisper](https://github.com/openai/whisper)
- [Speech Synthesis Markup Language — W3C](https://www.w3.org/TR/speech-synthesis11/)
- [FFmpeg](https://ffmpeg.org/)
- [Web Audio API — W3C](https://www.w3.org/TR/webaudio/)

### Virtual Characters and Studios

- [Babylon.js](https://www.babylonjs.com/)
- [Blender](https://www.blender.org/)
- [glTF — Khronos Group](https://www.khronos.org/gltf/)
- [VRM — Virtual Reality Model](https://vrm.dev/en/)

### Architecture and Engineering

- [The C4 Model](https://c4model.com/)
- [LikeC4](https://likec4.dev/)
- [Semantic Versioning](https://semver.org/)
- [GitHub Actions](https://github.com/features/actions)

## Project Status

**Concept and research phase.**

Open Engineering Podcast is an evolving initiative. Its architecture, extraction engines, production workflows, and virtual studio capabilities are subject to experimentation and refinement.

## Contributing

Contributions are welcome in areas such as:

- Podcast pattern analysis
- Knowledge extraction
- Conversational design
- Artificial intelligence
- Software engineering
- Voice synthesis
- Audio engineering
- Character design
- Animation
- Cinematography
- Educational storytelling

## Philosophy

Knowledge deserves more than storage.

It deserves to be explored, questioned, discussed, understood, and shared.

Open Engineering Podcast brings knowledge to life by transforming it into conversations that can be engineered, assembled, experienced, and remembered.

---

**Open Engineering Podcast**

*Extract the pattern. Assemble the conversation. Bring knowledge to life.*
