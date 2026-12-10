# Codex skills

| Skill | Use it for |
| --- | --- |
| [First Principles Tutor](.agents/skills/first-principles-tutor/SKILL.md) | Derive a concept from its prerequisites, test it with counterexamples, and record progress in a Markdown tracker that can resume in another chat. |
| [Socratic Tutor](.agents/skills/socratic-tutor/SKILL.md) | Work toward mastery through diagnostic questions, a 0–5 skill map, spaced review, and a final assessment. |
| [iOS Scroll Edge Glass](.agents/skills/ios-scroll-edge-glass/SKILL.md) | Build translucent SwiftUI bars and keep scroll content reachable across safe areas and keyboard changes. |
| [OCaml Performance](.agents/skills/ocaml-performance/SKILL.md) | Measure and reduce OCaml latency, allocation, GC pressure, ctypes overhead, and collection hot-path costs. |
| [Verification](.agents/skills/verification/SKILL.md) | Find implementation bugs with Lean 4 and Veil, then verify fixes against the runtime. |

## Use in Codex

Clone this repository and open it in Codex. The skills live in `.agents/skills`, so Codex can discover them from the repository. Start a tutoring session with a prompt like one of these.

```text
$first-principles-tutor Teach me why binary search works from first principles.
$socratic-tutor Quiz me on SQL joins until I can use them independently.
```

To use a skill across projects, copy its folder from `.agents/skills` into `~/.agents/skills/`. If you already have a skill with the same name, use your existing copy or update it in place to avoid duplicate entries in the selector.

## Sources and licenses

- First Principles Tutor adapts [IshritRai/first-principles-tutor](https://github.com/IshritRai/first-principles-tutor/tree/16d194485b94d4d921011b94e8e21bd0117b4310) for Codex with Markdown progress tracking, copyable handoffs, and inline diagrams. [MIT license](.agents/skills/first-principles-tutor/LICENSE).
- Socratic Tutor comes from [Jane Street's agent skills](https://github.com/janestreet/agent_skills/tree/45a7e47ad18b692e0df94df5619bc38b482f3d51/socratic-tutor). [MIT license](.agents/skills/socratic-tutor/LICENSE.md).
