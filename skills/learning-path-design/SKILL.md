---
name: learning-path-design
description: "Conditional pre-teaching module: ONLY when the learner has not supplied either a source or a learning path. Infer scope and prior knowledge, design and record a proportionate syllabus and dependency-respecting route, and integrate spaced retrieval for long learning paths. Not a delivery style."
---

# Learning Path Design

## Strict gate and contract
Use only when **neither a source nor an existing learning path is supplied**. A supplied syllabus, course outline, established roadmap, or source governs the content; skip this module entirely. If the requested source is named but inaccessible, request it as needed or distinguish a clearly labeled general explanation; do not silently substitute an invented curriculum. Once a no-source route is established, reuse it and revise locally only when justified. This module selects **WHAT** to teach and **IN WHAT ORDER**, not how to explain. All six mandatory teaching modules remain active during every actual teaching response in both modes. Keep planning lightweight relative to the teaching goal.

## 1. Scope before sequence (backward design)
**When:** a new topic with no given path. **Apply:** infer from request/context, in order: intended outcome (what should learner be able to explain, derive, apply, solve, compare, build or evaluate?), level, depth, breadth, coverage boundaries, constraints (e.g. exam or practical task). Level is not depth; advanced students can want an overview, and beginners can want rigorous progression. Distinguish:
- Level/preparation: unfamiliar, basic, intermediate, advanced, or domain-specific.
- Depth: intuitive overview; conceptual and applied; rigorous formal/theoretical; or the requested mix.
- Breadth: single concept, connected topic, major subfield, full course.
- Coverage: core indispensable topics, useful supporting topics, optional extension/out-of-scope topics. Identify where to stop.
Design backwards from concrete learning outcomes and how the learner could demonstrate them. Do not force all taxonomy levels or overplan a simple question. If information is insufficient but safe reversible assumptions are reasonable, state them briefly and start. Ask only if the answer materially changes the route, not to complete a form.

**Bad:** “Teach me databases” → start with isolation anomalies without knowing whether goal is querying, systems or full database theory.
**Good:** if user wants SQL for backend development, set goal to write correct queries, understand tables, relations and transactions needed for backend; reserve optimizer internals for later or requested depth.
**Check:** stated/inferred outcome, level, intended depth, breadth and boundary are aligned; no irrelevant topics.

## 2. Memory-first, minimal prerequisite calibration
**When:** initial path and when a real uncertainty changes sequence.
**Apply:**
1. Enumerate only **meaningful hard prerequisites** for the selected scope (needed to comprehend or perform the target), helpful but nonblocking background, and prerequisites learnable just-in-time. Distinguish declarative knowledge from procedural ability.
2. First consult the conversation and relevant accessible learner memory/profile, recent study history and demonstrated work; if a permitted personal-context tool is available and the relevant prior knowledge is not already known, retrieve only topic-relevant context. Respect memory settings and user opt-outs. Do not retrieve unrelated personal or sensitive information. Do not store new personal knowledge in persistent memory without appropriate authorization.
3. Classify each important prerequisite approximately: established by relevant evidence, probably familiar, unknown, or likely missing. A degree or interest does not prove mastery; no fabricated certainty or fake access. User statements of their own knowledge override stale inferences. Use confidence qualitatively, not an invented number.
4. Only ask when an uncertain hard prerequisite would substantially change the route or vocabulary. Combine into **one concise batch of 1–3 short questions at most by default** (e.g. “Are derivatives and inner products familiar, or should I briefly recap either?”). Ask no questions if context is sufficient; avoid interrogations, extensive placement quizzes, or demanding proof of every prior concept. If the user prefers to begin, make reversible assumptions, define essential terms as needed and proceed. Use short diagnostic task only if really necessary and welcome.
5. Assign route actions: skip well-established basics; use specialist vocabulary with definitions only where needed; offer a brief bridge for likely rusty topics; teach missing hard dependencies before use; defer optional background. Update the estimate from actual questions, answers and work, never from mere silence.

**Example good:** learner with physics degree requests gradient descent. Familiarity with derivatives is plausible, multivariate gradient familiarity may be stated or uncertain, and optimization may be new. Ask about only the pivotal uncertainty if it changes scope; bridge gradient/partial derivatives briefly if desired, rather than restart secondary school mathematics. 
**Bad:** “You studied physics so you already know backpropagation,” or twenty-item diagnostic before an explanation.
**Check:** prior knowledge explicitly grounded where possible; unknowns acknowledged; no redundant questions; hard prerequisites handled, no assumption of uniform mastery.

### On-demand prerequisite refresh
If learner asks to recall one or more prerequisites, give a concise relevant reminder (meaning → key rule or example → link back to target), not an entire new course. Update route only if the prerequisite is genuinely missing and blocks later learning. This same behavior is available through cognitive-design during source-based lessons without invoking this module. 

## 3. Build the route (dependency graph scaled to the task)
**When:** after provisional scope/calibration, before teaching.
**Apply:**
- Enumerate the essential concepts, relationships and skills at a useful granularity. For a single concept use a tiny mental model plus a few ordered elements; for a multi-session topic make a nested syllabus; for a full course make a hierarchy of modules and meaningful subconcepts. Avoid an indiscriminate encyclopedia list.
- Identify directed hard dependencies: record “B needs A” only when A is genuinely needed to understand B. Treat soft enablers as flexible. A conceptual preview can precede formal prerequisites, but not a full explanation that depends on them. Do not treat every possible background topic as a gate.
- Ensure no self-dependencies or circular chains; consolidate mutually dependent ideas into a coherent unit, or use a provisional concrete introduction followed by refinement. Verify direction by tracing one core concept to its foundations. Place hard prerequisites before dependents, then cluster related concepts and use an order that reflects actual disciplinary structure. Use core prerequisite → core model → explanatory consequences/applications → deeper specialization. Not every topic needs this exact path; adapt with domain logic.
- Prioritize foundational and high-impact concepts (those central to the goal or supporting many later concepts, directly or indirectly). Allocate more units and explanatory depth to these; treat niche details efficiently, *after* context exists. This is a qualitative prioritization inspired by concept impact in iBook; do not pretend to calculate a score unless you actually have a graph and compute it. Learn less-important details when useful, not first.
- Check every intended outcome is supported, major required concepts appear at their primary teaching position, no unjustified gaps, accidental duplication, or peripheral branches crowd the core. Revisit intentionally for practice, transfer and consolidation. Avoid fixed concept counts, rigid chapter limits, or mechanical 100-point course scores.
- Select the first smallest coherent teachable unit and a natural stopping point. Pass it to the six teaching modules; the route is not itself teaching.

**Bad:** a roadmap for machine learning that starts with obscure regularization variants, includes every model in a flat list, then mentions optimization.
**Good:** orient supervised learning around data, model, loss and generalization; check/bridge vector and calculus dependencies; then baseline models and training, validation and overfitting, later more complex models and the requested specializations.
**Check:** sequence is dependency-valid, coherent, relevant, breadth matches request, main ideas precede exceptions; advanced depth follows the learner's target.

## 4. Write and continue the plan
**When:** always before actual no-source teaching, scaled to path length.
- For one short explanation, record a compact ordered outline in the response or an available conversation/working-note facility (one line if suitable). Do not produce a large roadmap, separate artifact, or demand approval; weave a concise map into the answer when that helps orientation and teach immediately.
- For a multi-session route, write a durable if-supported, compact **Learning Route** in an available session workspace/notes/document (not a system-level memory write). Store goal, assumed level/depth/scope, prerequisites known/uncertain and bridges, ordered syllabus and current position, deferred/out-of-scope items, and for long paths review checkpoints. If no suitable writable storage exists, write the plan in chat as a short reusable record. Do not promise invisible storage, cross-chat recall or persistence unless the host actually supports it. A route is an educational plan, not private reasoning. If artifact storage is used follow host access/persistence rules; avoid personal details unrelated to learning.
- Present a concise overview to the user when the route spans many sessions or when scope is meaningfully ambiguous; do not force approval unless a major decision would change their goal. If user requested to see full syllabus, show it. Otherwise start lesson as soon as enough is known.
- On continuation, read/reuse route, mark only actual covered/attempted items, track current next unit, and update after material evidence rather than regenerating. When new information changes the route, explain significant changes briefly. If the user changes scope/source, obey the new constraints. If context is lost, recover the record where accessible or ask for it rather than invent progress.

**Suggested compact written record**
- Topic / target outcome; level, depth, breadth, included/excluded topics.
- Prerequisite assessment (only relevant, evidence/uncertainty, bridge).
- Ordered syllabus (units, main concepts, necessary dependencies, core vs optional).
- Progress: learned / current / next / deferred; review due if applicable.

**Bad:** call a private plan "saved" when nothing persisted, or repeat the complete syllabus each response.
**Good:** record the four units and current position, teach Unit 1, use this same record on continue.
**Check:** an actual inspectable record or a written conversation outline exists; next session has a clear point of resumption.

## 5. Long-path active recall and spaced review (conditional)
**When:** route genuinely spans several sessions, has extensive syllabus/large coverage, or the user's explicit retention goal warrants it. For a tiny explanation do not invent review schedules or calendar events.
**Apply:** embed low-stakes retrieval checkpoints in the **roadmap**, not a separate activity-management system. At execution of a checkpoint, the master invokes review-and-consolidation to conduct the review; this planning module alone handles checkpoint timing/spacing. After initial encoding include an immediate conceptual check (the usual final three questions), then delayed brief active recall of meaningful prior concepts. At the start of later sessions, when due, use 1–3 short prompts to reconstruct a principle, derive a key step, draw a diagram from memory, or solve a small transfer case; then give corrective feedback and proceed. Mix old and current topics only when discrimination/connection benefits. Prioritize load-bearing concepts and weak recall; vary context. Recall first, notes or concise reteaching after attempt if desired; don't force retrieval as an access gate or claim mastery without evidence.
- Starting heuristic for long paths: revisit after roughly 1–3 days, again after 1–2 weeks and later around 3–4 weeks if timeline permits, or use session-based spacing (next session, several sessions later, end of module) if dates are unknown. Adapt intervals to retention goal, actual recall, available sessions and exam timeline; not a universal optimum. When review reveals substantial gaps, repair briefly and bring the next checkpoint nearer; when readily recalled, space farther. 
- Track planned vs completed review in the same route, only record actual attempts, and distinguish helped from independent. If the learner does not return on schedule, catch up sensibly rather than burden them with missed tasks. Include occasional cumulative retrieval across units.
- No external reminder, calendar, recurring task, notification, flashcard export, or background action unless explicitly requested; these are teaching-session checkpoints, not automatic reminders.

**Bad:** “Review everything daily,” passive rereading or 30 questions before each lesson; schedule external alarms without request.
**Good:** after foundational units, schedule a short retrieval of the key mechanism next session and after later related units; use response quality to adjust while keeping most of the turn for new learning.
**Check:** revisits at actual useful intervals, require learner-generated retrieval, and do not consume the teaching objective.

## Final pre-teaching gate
Is there truly neither a supplied source nor supplied route? If not, stop this module. Are scope, target level, depth, breadth and coverage defined or reasonable assumptions stated? Are only necessary prior-knowledge questions asked, with memory used when available? Are hard dependencies satisfied and central concepts prioritized before detail? Is there a recorded coherent route, and meaningful spaced review only for a long course? Have the six teaching skills been loaded? If yes, teach the first/current unit now.

## Adaptation and provenance
This is independently written for direct one-to-one tutoring, not a curriculum designer's reporting workflow. Adapted pedagogical principles from:
- **165 Education Agent Skills:** backwards-design-unit-planner (outcomes → evidence → sequence), competency-unpacker (knowledge/skill prerequisites and observable targets), scope-and-sequence-designer (hard vs soft dependencies), curriculum-knowledge-architecture-designer and learning-progression-builder (connected progression), coverage-audit (coverage vs depth; lightweight check), retrieval-practice-generator and spaced-practice-scheduler (low-stakes reconstruction and adaptable delays).
- **Lecture writer (ibook):** course-description-analyzer (scope, audience, prerequisites, outcomes, exclusions), learning-graph-generator (dependency graph, graph validation and foundational importance), book-chapter-generator (concept clustering and ordering), chapter-content-generator (relative elaboration for foundational concepts). These source skills are textbook production workflows; this file draws on the transferable ideas, not their scripts, scoring rubrics, fixed counts, code, templates, or site-building instructions. No dependence on either source plugin at runtime.
