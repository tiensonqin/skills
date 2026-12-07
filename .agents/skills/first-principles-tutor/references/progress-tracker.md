# Markdown progress tracker

Keep progress in the current chat by default. If the learner requests a saved tracker, use their chosen local Markdown file or choose a descriptive path and share it. Read an existing file before editing it. Preserve the learner's notes and previous session entries. Use the current chat and a copyable handoff when file access is unavailable.

## Set up the map

For a single concept, list the shortest useful chain of prerequisites and the target concept. For a syllabus, retain the syllabus's names and any exam wording the learner must reproduce. Organize long queues into blocks of related topics. If the source order and prerequisite order differ, explain the choice briefly and let the learner set their preference.

Give each topic a stable identifier, a prerequisite list, and one of four statuses `not started`, `in progress`, `shaky`, or `solid`. Keep the next question or task specific enough for another chat to resume.

```markdown
# Learning tracker

Subject: <subject and scope>
Sources: <references and where the topic list came from>
Preferences: <pace, depth, visuals, and any required wording>
Next: <topic ID and next teaching step>

| ID | Topic | Prerequisites | Status | Last tested |
| --- | --- | --- | --- | --- |
| T1 | <prerequisite> | | not started | |
| T2 | <target> | T1 | not started | |

## Reasoning and review
- <Date, topic, and learning milestone. Include the learner's own attempt or explanation.>
- <Date, topic, new test case, and pass, partial, or fail.>

## Learner notes
<Keep the learner's notes here.>

## Sessions
- <Date, topics covered, unresolved questions, and next step.>
```

## Update progress

Track substantive milestones as they happen. Save the learner's prediction, where it broke, their revised claim, and their explain-back in their own words. Keep tutor corrections and misconceptions distinct from the learner's statements. Add newly discovered prerequisites to the map and revise the next step when it changes.

Record the date and outcome of each test. A good immediate test supports the current status. Delayed recall and transfer confirm it over time. Keep a standing visual opt-out in Preferences. Record dates and outcomes without publishing the planned retest order.

## Hand off or resume

At a stopping point, add a session entry and update the next step. Give the learner a copyable Markdown handoff or the path to the saved tracker. A reusable handoff starts with `Use $first-principles-tutor and resume from this tracker.` Include the scope, preferences, topic map, last-tested dates, reasoning gaps, and next step.

On resumption, use the tracker the learner supplied and preserve its identifiers. If previous topics are available, begin with one to three short unannounced review questions, one per turn. Prefer topics that are shaky or have gone longest without a test. Update the results and continue from the recorded step.
