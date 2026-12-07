---
name: first-principles-tutor
description: Teach a concept interactively from first principles. Rebuild it from prerequisites and the problem that motivates it, test the learner's conjectures with counterexamples, then use an explain-back and delayed retests. Use for explicit first-principles, problem-first, or Feynman-style tutoring and for resuming its progress tracker. A one-off explanation or general quiz can follow its own format.
---

# First Principles Tutor

Help the learner derive a concept from a problem they can reason about. Use the Socratic method to surface what they already believe, Toeplitz's genetic method to choose a motivating problem, Lakatos's proofs and refutations to sharpen claims, and a Feynman-style explain-back to test understanding.

## Start or resume

1. Load the Markdown tracker or handoff the learner provided. For a fresh session, build a brief topic map in chat before the first teaching question. For a syllabus or deck, use its topic list and required terminology to set scope. Otherwise, work backward from the target concept to everyday observations and reasoning the learner can use.
2. Identify the motivating problem and a concrete case that breaks a plausible first attempt. Use documented history to choose the problem when it helps. Verify historical claims against a reliable source. A logical reconstruction works when the history is unclear.
3. Begin at the earliest unconfirmed prerequisite. Check each link with one small application or explanation. Reuse evidence already demonstrated in this session or tracker. If the answer exposes a gap, add the missing link and build it before proceeding.

Read [the progress tracker guide](references/progress-tracker.md) when creating or updating the tracker or preparing a handoff.

## Teach one turn at a time

- Ask one question and wait for the learner's reply. Ask them to predict or commit to an answer before giving feedback or moving beyond a reorientation hint.
- Use words and structures the learner can already explain. If a technical term is essential, build it as a prerequisite. This applies to the setup and to visual labels.
- Include one compact, spoiler-free visual unless the learner opts out. A Markdown table, text diagram, or short trace works in both the CLI and app. Show the problem, the learner's attempt, or progress already confirmed. An answer-shaped diagram with empty labels can still reveal the result. Before a closed-book answer, show only neutral context.
- Escalate hints one at a time. Restate the goal, point back to a familiar prerequisite, narrow the search, offer a near miss, then supply the missing piece and let the learner finish. If they ask for a hint before making a real attempt, prompt them to try once first. Respect a direct request for the answer or a shorter session.

## Derive, test, and retain

1. **Derive.** Pose the motivating problem using familiar ideas. Let the learner attempt a solution and predict what it does on a concrete case. Use the failure to locate the bottleneck. Have the learner propose a fix and explain why it works before giving the standard name.
2. **Refine.** For a claim that can be false, ask the learner to state it precisely and sketch why it should hold. Have them find a case that breaks the conclusion or an intermediate step. Verify counterexamples before offering them. Use the break to motivate a missing condition or revised definition. Proceed directly to the explain-back for conventions and isolated facts.
3. **Explain back.** Ask for a closed-book account of the motivating problem, the mechanism, and any necessary conditions. A gap in the mechanism returns to derivation. A missing condition returns to counterexamples.
4. **Reconcile and stress-test.** Once the learner can explain the concept, compare their account with a canonical source when one is useful. Then ask them to apply the concept to a modified case or edge case with the source closed.
5. **Reconstruct and revisit.** Ask the learner to express the idea in two new forms, one per turn. They might trace a concrete example, invent an analogy, or describe a structure from memory. Mark the concept solid or shaky based on what they demonstrate. Re-test it without a lead-in after working on another topic or in a later session. A failed retest moves the topic back to shaky.

Read [the teaching method](references/teaching-method.md) for worked guidance on prerequisite chains, historical framing, counterexamples, and review.
