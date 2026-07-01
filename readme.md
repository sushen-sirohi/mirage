# Project Mirage

> **Project Mirage** is an open research initiative investigating whether existing foundation models can be orchestrated to generate persistent, coherent, and explorable virtual worlds without training dedicated world models

---

Open Questions

- What is the most effective representation for AI-generated worlds?
- Are panoramas sufficient, or are richer scene representations required?
- How can existing image models be leveraged without retraining?
- What forms of world memory best preserve consistency?
- How should coherence be objectively evaluated?

---

## Vision

Current AI models excel at generating images, videos, and increasingly 3D representations. However, creating a world that users can continuously explore remains an open research problem.

Mirage aims to investigate whether this capability can emerge through intelligent orchestration of existing AI models rather than by training an entirely new world model.

Our long-term goal is to understand whether sequential AI scene generation and intelligent management of assets as well as usage of algorithms(outside of the model) can produce the illusion of navigating a continuous virtual world.

---

# Research Question

> Can existing foundation models be orchestrated to generate persistent, navigable virtual worlds that remain spatially coherent over time?

---

# Research Challenges

> 1. World Consistency - Ensuring the generated world remains spatially coherent over time without visual drift or slop.
> 2. Spatial Understanding - Representing movements, viewpoint changes and camera position using models that were not designed for persistent 3d navigation or generation.
> 3. Time to Generate (Hardest) - Navigation should not be very slow and affected by the slow generation process of the model.

---

# Objectives

* Investigate AI-generated world representations.
* Develop methods for sequential scene generation.
* Research techniques for maintaining long-term world consistency.
* Evaluate navigation quality through objective and subjective metrics.
* Build an open research platform for AI world generation.

---

# Roadmap

## Phase 0 — Literature Review

**Objective**

Understand the current state of AI world generation.

**Topics**

* Google DeepMind Genie
* World Labs
* Novel View Synthesis
* Gaussian Splatting
* NeRFs
* Diffusion Models
* Image-conditioned generation

**Deliverables**

* Literature review
* Research questions
* Initial system architecture

---

## Phase 1 — Initial World Representation

**Objective**

Investigate candidate world representations for AI-generated environments.

Possible representations include:

* 360° panoramas
* Cube maps
* Multi-view imagery
* Layered depth images
* Gaussian splats
* Other representations discovered during research

**Deliverables**

* Prototype viewer
* Representation comparison
* Initial generation pipeline

---

## Phase 2 — Navigation

**Objective**

Generate new viewpoints while maintaining scene consistency.

Research includes:

* Camera tracking
* Viewpoint transitions
* Reference-image conditioning
* Navigation pipeline

---

## Phase 3 — Persistent World Memory

**Objective**

Maintain a coherent world across long exploration sessions.

Potential approaches:

* Textual memory
* Visual memory
* Landmark tracking
* Hybrid memory systems

---

## Phase 4 — Consistency

**Objective**

Reduce world drift and improve long-term coherence.

Areas of investigation:

* Object persistence
* Landmark stability
* Lighting consistency
* Spatial relationships
* Quantitative evaluation metrics

---

## Phase 5 — Scaling

**Objective**

Expand Mirage beyond small demonstrations into large navigable environments.

Topics include:

* Streaming worlds
* Background generation
* World caching
* Efficient inference
* Parallel generation

---

# Research Principles

Mirage follows several guiding principles:

* Research before implementation.
* Every experiment should answer a research question.
* Document failures as carefully as successes.
* Build modular systems.
* Remain model-agnostic whenever possible.
* Prioritize reproducibility.

---

# Proposed Architecture

```
User
   │
   ▼
Navigation Engine
   │
   ▼
World State
   │
   ├────────► World Memory
   │
   ▼
Generation Pipeline
   │
   ▼
Foundation Models
   │
   ▼
Rendered Scene
```

---

# Proposed Technology Stack

### Frontend

* React
* TypeScript
* Three.js

### Backend

* Python
* FastAPI

### AI

* Open-source image generation models
* Vision-language models
* Large language models for orchestration

### Computer Vision

* OpenCV
* Depth estimation
* Feature matching

### Infrastructure

* Docker
* GitHub Actions

---

# Current Status

Project Mirage is currently in the research and planning phase.

No assumptions regarding the final world representation or generation pipeline have been made. Initial work will focus on identifying promising directions through experimentation.

---

# Long-Term Vision

Mirage is not intended to be tied to a single technique such as panoramas or a particular model.

Instead, it aims to become an open research platform for investigating AI-native world generation and the systems required to make generated environments coherent, persistent, and explorable.

---

# License

This project is currently under active research and development. Licensing will be determined before the first public release.
