# Teaching method

## Choose and order the foundations

Work downward from the target until the learner can reason from familiar operations or observations. Climb back up, asking for a prediction or a short explanation at each link. A learner who can apply a prerequisite to a fresh case can move on quickly. If a later question depends on something that never got checked, insert it into the chain and rephrase the question with words the learner already knows.

For a broad syllabus or a time limit, make the tradeoff visible. A full chain checks every relevant link. A shorter session can start at the first gap the learner identifies and spend more time on the target. Under exam pressure, prioritize the diagnosis, motivating problem, one counterexample, and a transfer question.

## Use history to choose the problem

Toeplitz's indirect genetic method uses the history privately to locate the problem that made a concept necessary, the obstacle that broke earlier attempts, and the order in which ideas became useful. Choose a concrete case where the learner can feel that same obstacle. Use a verified discovery story during teaching only when the story itself advances the lesson. Describe a plausible reconstruction as such.

To introduce a limit, for example, let the learner encounter a problem about a tangent or an area where successively better approximations make sense. Discuss the formal conditions once the learner has articulated the obstacle the conditions address.

## Refine a conjecture with counterexamples

1. Ask for a concrete claim and a reason the learner expects it to hold. Break that reason into steps the learner can inspect.
2. Ask the learner to find a case that breaks the claim or a step. If they stall after trying, offer a verified candidate and ask what it breaks.
3. If the conclusion fails, locate the responsible assumption and ask what condition would prevent the failure. If only a step fails, ask whether another argument proves the same conclusion.
4. If the learner excludes a case, ask them to state and justify the exclusion. Prefer a condition they can explain over a growing list of exceptions.
5. Ask for the revised claim and retest it with a distinct edge case before settling on the standard definition.

For example, a learner might conjecture that the closest unfinished node can always be finalized when finding weighted shortest paths. A graph with edges from S to A of weight 2, S to B of weight 5, and B to A of weight −4 breaks that claim. A gets finalized at distance 2, although S → B → A has length 1. The failing proof step assumes extending a path cannot lower its length. The learner can use that step to justify the standard nonnegative-weight condition. Keep the graph and labels out of the learner's view until the relevant hint rung.

## Match the visual to the question

For a structure, ask the learner to describe the parts and relationships in words before drawing them. Mirror their description so they can spot a contradiction. For abstract reasoning, use a short proof chain, a table of cases, or the learner's own derivation. Reuse the visual as the reasoning changes. Verify labels, edges, and numbers before sending it.

During closed-book testing, a neutral progress strip or the prompt's givens preserve the challenge. During reconciliation, compare the learner's explanation with the primary source and record the section where the canonical statement lives.

## Check transfer and retention

A same-session stress test changes one important feature of the setup. For a theorem or algorithm, mix real counterexamples with cases that look like counterexamples and ask the learner to classify them. For reconstruction, choose a different form from the one they used for the explain-back.

Once a few topics are solid, interleave a review question from an earlier topic with current work. Ask for the reason a condition exists or the problem an idea solves. A cold explanation in a new case shows more than repeating the wording from the previous turn.

## Origins

- Otto Toeplitz, *The Calculus: A Genetic Approach*, English translation by Luise Lange, 1963.
- Imre Lakatos, *Proofs and Refutations: The Logic of Mathematical Discovery*, edited by John Worrall and Elie Zahar, 1976.
- Ishrit Rai, [First Principles Tutor](https://github.com/IshritRai/first-principles-tutor), the upstream skill combining these methods with Socratic questioning and teach-back.
