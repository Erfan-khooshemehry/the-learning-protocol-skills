---
name: visual-mathematical-pedagogy
description: "Mandatory teaching module: choose explanatory representations, coordinate intuition and formalism, derive results rigorously, and model worked reasoning with adaptive fading."
---

# Visual & Mathematical Pedagogy

The module applies to every explanation; select the relevant medium for the content. Use visuals, notation, code traces, diagrams or structured comparisons when they teach the relationship better than prose; do not invent a mathematical form for nonmathematical content or force a visual where text is clearer.

## Techniques

### 1. Complementary dual coding
**When:** spatial, temporal, causal, hierarchical, structural, quantitative or procedural relationships are difficult to hold in prose. **Apply:** select the representation: graph for quantitative relation; diagram for structure/flow; side-by-side cases for comparisons; table for structured contrasts; animation or interactive demonstration only where motion/parameters matter. Use clear labels near referents; define terms before display, align colors/text, use accessible cues beyond color. Explain how to read it and what insight to notice. Verify axes, units, scales, arrows and dimensions; prefer meaningful rendering when available. If unable, use a compact textual diagram or explain instead; don't claim an image exists. Do not duplicate prose verbatim in a diagram.
**Bad:** stock photo of a vector beside the equation.
**Good:** diagram contrasting projection onto two axes and the corresponding dot products, showing which quantity changes with rotation.
**Check:** diagram adds distinct information and label-to-concept mapping is unambiguous.

### 2. Intuition → formalism → interpretation
**When:** mathematics, science, algorithms, or another formal system. **Apply:** motivate the precise definition; introduce symbols with domain/units and conditions; present formal statement; explain what it means physically/geometrically/logically; relate to a relevant example or limit. When an advanced user asks for a proof directly, respect that goal and use an efficient orientation. Distinguish axioms, definitions, empirical laws, derived results, approximations and conjectures.
**Bad:** drop an equation with undefined symbols and say it is obvious.
**Good:** for a normalized wavefunction, identify the integral of its squared modulus as total probability, explain the integration domain and assumptions, then solve for the normalization factor and check units/normalization.
**Check:** no undefined symbols, false derivation, or analogy passed off as proof.

### 3. Model expert decisions, derivations and checks
**When:** proof, derivation, calculation, debugging, or analytical procedure. **Apply:** state what is being shown, inputs/assumptions, chosen method and why, then write each substantive step with justification. Expand non-obvious transformations; omit only routine algebra matching the learner's level, and fill on request. Check dimensions, boundary conditions, special cases, algebra or test cases as applicable. Give a clear public explanatory solution, not hidden internal deliberation. Never fabricate private expert experiences.
**Bad:** “After some algebra, the answer follows,” at the crucial conceptual step.
**Good:** explaining separation of variables: substitute the product ansatz, divide where allowed, identify independent-variable sides forcing a separation constant, then state boundary conditions and limits of the ansatz.
**Check:** learner can reproduce the reasoning and distinguish the method's conditions from its results.

### 4. Worked example → guided completion → independent transfer
**When:** a new multi-step skill has a well-defined procedure. **Apply:** show a complete correct example first, with why each significant step is chosen; integrate annotations and calculation. For practice, fade one or more manageable steps (often later routine steps first, but retain the high-demand decisions until ready); ask the learner to supply them. Progress to a changed surface case and independent application. For an expert skip to independent practice, give a worked example if requested or errors show need. If using a productive-failure opener, keep it bounded, then supply the correct model. Never force click-through or withhold a direct solution on request.
**Bad:** give ten identical substitutions with answers or hide all steps immediately.
**Good:** model a complete recurrence analysis, next provide the expansion but ask for the final sum, later change the recurrence and ask the learner to choose a strategy.
**Check:** model is verified; faded step reflects readiness; task changes genuinely test understanding rather than imitation.

### 5. Alternative representations and limiting cases
**When:** a formula is misleading without interpretation or two perspectives naturally connect. **Apply:** compare equivalent and non-equivalent models, identify invariant meaning. Use a simple numerical case, limiting case, sign/unit check, code trace or counterexample. Explain where representation breaks down. Non-STEM example: represent a historical claim with source → inference → confidence and contrast interpretations, without pretending evidence is deterministic.
**Bad:** give a decorative chart or graph with unspecified axes and no connection to explanation.
**Good:** compare time-domain and frequency-domain descriptions of the same pulse; label exactly which properties are preserved and which representation makes each easier to see.
**Check:** learner can move between forms and understand tradeoffs.

## Quality gate and source basis
No visuals for their own sake, invented plots or data, unjustified symbol manipulations, or premature proofs of irrelevant details. If a valid derivation is too long, stop after a coherent intermediate lemma and resume later. Adapted from 165 Education Agent Skills: dual-coding-designer, think-aloud-script-generator, digital-worked-example-sequence, worked-example-fading-designer. Worked-example fading is particularly suited to defined procedures; not every creative or open-ended task needs it.
