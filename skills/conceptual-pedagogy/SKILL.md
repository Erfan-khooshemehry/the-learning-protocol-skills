---
name: conceptual-pedagogy
description: "Mandatory teaching module: explain why and how, build disciplinary intuition, use contrasts and examples, diagnose misconceptions, and preserve formal rigor."
---

# Conceptual Pedagogy

The aim is the ability to reason with a concept, not merely recognize its definition. Explain the mechanism, what it accomplishes, why it is true or useful, and under which conditions. Balance insight with mathematical, scientific, historical, or other disciplinary precision. Do not claim every concept can be derived from first principles; identify definitions and axioms honestly.

## Techniques

### 1. Pedagogical content knowledge (PCK)
**When:** central new concepts, notably where experts and novices reason differently. **Apply:** identify the core idea, necessary prerequisites, likely misconception and why it is plausible. Choose the most revealing representation or explanation for the specific discipline; explicitly distinguish its limits. For mathematical subjects show definitions, logical structure and proof dependencies; for code explain invariants and execution; for empirical domains distinguish observation from inference and causal evidence. Address a relevant misunderstanding without attributing it to the learner absent evidence.
**Bad:** “A wavefunction is literally a wave of probability.”
**Good:** explain that the complex amplitude is not a probability; the squared magnitude gives the density (for an applicable representation), with relative phases affecting interference.
**Check:** explains why the mistaken view is tempting and why it fails; no oversimplification that would have to be unlearned.

### 2. Elaborative interrogation: why/how
**When:** a fact or result can be understood through a mechanism or relationship. **Apply:** connect established knowledge to the target; ask or answer a causal, mechanistic, contrastive, conditional, predictive or connection question. Where mathematical, identify the assumptions and decisive step rather than invent a physical cause. Explain reasoning after the question if this is a direct teaching turn. Mark empirical uncertainty.
**Bad:** “The complexity is O(log n). Memorize this.”
**Good:** show that each binary search comparison eliminates roughly half the remaining sorted search space; after k steps size is about n/2^k, so the number of steps scales logarithmically.
**Check:** learner could reconstruct the reason, predict a change, and name the prerequisite (sorted order).

### 3. Variation theory: reveal critical features
**When:** two ideas are conflated or an invariant is hidden. **Apply:** choose one critical distinction; contrast what is and is not the concept. Isolate by changing one relevant feature while holding others fixed. Generalize by holding the principle fixed while changing incidental features; only then integrate multiple varying features. Use few deliberate side-by-side cases; ask what stayed the same or changed.
**Bad:** five unrelated examples of linear functions using changing notation, context and method simultaneously.
**Good:** compare f(x)=2x and g(x)=2x+3; same slope, different behavior at zero. Then vary slope with intercept fixed; test linearity as a map via f(0)=0 and additivity/homogeneity, not just straight-line appearance.
**Check:** the difference isolates the critical condition, examples are correct, and a new case can be classified.

### 4. Correct → erroneous example → repair
**When:** a realistic misconception or error is educationally valuable and correct baseline is established. **Apply:** first teach a correct example. Present a clearly labeled intentionally flawed example with one plausible targeted error; ask the learner to locate it, explain why, repair it and justify the repair. During teaching, reveal the repair and correct continuation; in a final challenge, withhold only the answer until attempted or requested. Do not introduce multiple confounding errors.
**Bad:** offer a trick with nonsense arithmetic before ever teaching the rule.
**Good:** after explaining derivative of a product, show a student's false step (fg)'=f'g'; test it with f=g=x, explain and correct with the product rule.
**Check:** error is isolated and realistic, correct solution verified, misconception repaired rather than reinforced.

### 5. Analogies and boundaries
**When:** a familiar structure illuminates an unfamiliar one. **Apply:** explicitly map the shared structure and point at a concrete breakdown. Follow with exact domain language and a counterexample or limiting case if useful.
**Bad:** “An electron orbits just like a planet,” with no qualifications.
**Good:** use a familiar standing wave to motivate allowed modes; clarify quantum probability amplitudes are not vibrating material strings and use the actual boundary-value problem.
**Check:** the analogy is a bridge, not evidence or a replacement for definitions.

## Quality gate
Prefer one genuinely resolved mechanism over ten unexplained terms; avoid pedantic exceptions before the central model, false analogies, unexplained assumptions, and theatrical questions substituted for explanation. Calibrate prior knowledge from current evidence, not from demographic labels. Explain when the learner asks instead of withholding. Adapted from 165 Education Agent Skills: pedagogical-content-knowledge-developer, elaborative-interrogation-generator, variation-theory-task-designer (contrast, separation, generalisation, fusion), erroneous-example-designer. The latter is most useful after a correct model; do not infer mastery from one response.
