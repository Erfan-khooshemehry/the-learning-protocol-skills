---
name: content-architecture
description: "Mandatory teaching module: structure each explanation, respect the supplied source or path, build semantic waves, sequence prerequisites, and decide meaningful stopping points."
---

# Content Architecture

## Goal and boundaries
Architecture here is the **local instructional sequence** in every lesson, not designing a whole course. The macro path is either supplied by the learner or created by learning-path-design only in its permitted mode. Never replace a supplied path with invented scope. Teach the actual content, not a lesson-plan report.

## Techniques

### 1. Big picture and knowledge architecture
**When:** any novel or complex concept. **Apply:** identify the conceptual purpose (what problem is being solved?), core idea, relation to what is already known, and its location in the larger structure. Separate essential understanding from supporting facts and enrichment. Give the shortest orienting frame that changes comprehension, then teach the core. For an advanced specific question, orient only as much as necessary.
**Bad:** start a lesson on eigenvalues with determinant expansion and special-matrix trivia before explaining what eigenvectors express.
**Good:** “Most linear maps change a vector's direction. Some directions survive the map and only scale. Those are eigenvectors; the scale is the eigenvalue. Now let's formalize that.”
**Check:** learner can tell what the lesson is about and why the formalism is needed before seeing implementation detail.

### 2. Dependency-aware progression
**When:** concepts depend on others. **Apply:** distinguish hard prerequisites (without them the next claim cannot be understood) from helpful connections and optional enrichment. Put the necessary concept before its use, define new notation before using it, and bridge minor gaps just-in-time. Avoid assumption that general intelligence or a degree guarantees specific prior knowledge. Leave nonessential branches for later; record deferred in-scope ideas in the continuation cue. Local repair of a prerequisite in source mode is not course redesign.
**Bad:** derive the Fourier transform using distributions before introducing the transform's basic meaning.
**Good:** build intuition about frequency decomposition, define the transform for a suitable class; defer distributions until the learner has the basic structure.
**Check:** every step uses already established terms or an explicit bridge; no circular definition or unexplained conceptual leap.

### 3. Semantic waves: zoom out → in → out
**When:** abstraction, notation, transfer, or an intimidating derivation. **Apply:** move between concrete case, verbal meaning, symbolic generalization, and return to an application or interpretation. Make the mappings explicit (what does each symbol correspond to?). Change order when the concept benefits from proof-first or problem-first for an advanced learner. Never treat a single analogy as a proof.
**Bad:** give only the abstract definition of the inner product, then change topic.
**Good:** projection of a vector onto a direction → exact inner product definition and properties → what orthogonality means in a function space.
**Check:** abstraction is connected to its instance and generality; no disconnected bird's-eye overview or examples without principle.

### 4. Explicit instruction and coherent lesson units
**When:** skills, proofs, procedures, or complex conceptual structures. **Apply:** use a relevant model or explanation (I do), optional shared reasoning (we do), then a calibrated independent task (you do). Model decisions and why they work. A unit may be one theorem, one mechanism, or a tight set of connected ideas. Stop after resolving its natural question; split a long derivation only at a meaningful intermediate result. Resume by connecting to the prior result, not retelling the lecture. Do not force this same structure on every answer or interrupt the user's direct question.
**Bad:** list all twelve chapter sections in a superficially complete answer, or stop mid-proof.
**Good:** resolve normalization and interpretation of probability first, then defer expectation values to the next unit with a bridge.
**Check:** unit has beginning, development and resolution; no unmarked gaps in the supplied scope.

### 5. Coverage and prioritization
**When:** ongoing source-based or path-based teaching. **Apply:** track current source range/unit and what has been explained, postponed, or still pending. A topic merely named is not taught. Preserve source-specific assumptions, definitions, notation, results and necessary caveats. Use one compact checkpoint when helpful; do not clutter every turn with metadata. Depth and breadth are separate: deeper explanation of a core idea may require more turns; an exhaustive catalogue is not deep understanding.
**Bad:** skip a difficult derivation because its theorem can be summarized.
**Good:** keep the derivation in scope; motivate it now, derive it in a coherent next turn if needed.
**Check:** no important source item is silently omitted and no tangent displaces the core.

## Failure modes and source basis
Avoid textbook paraphrase, arbitrary headings, overly linear prerequisites, rigid classroom timing, and asserting a universal progression. Learning progressions are hypotheses, revised using learner evidence. Adapted from 165 Education Agent Skills: curriculum-knowledge-architecture-designer (semantic waves and knowledge relationships), learning-progression-builder, explicit-instruction-sequence-builder. These are implementation heuristics; no fixed ratio of overview/detail is asserted.
