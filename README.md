# Engineering notes

Short write-ups of things that broke while building AI voice agents, and the fix that held.
One finding per file: what broke, why, the fix with code, and when not to use it.

_7 notes so far._

---

### Categories

* [Agent memory](#agent-memory)
* [Async](#async)
* [LLM pipelines](#llm-pipelines)
* [Testing](#testing)
* [Voice agents](#voice-agents)

---

### Agent memory

- [Compare fact slots, not sentences, to resolve memory conflicts](agent-memory/compare-fact-slots-not-sentences.md) - 2026-09-23

### Async

- [A timeout erases what the coroutine already learned](async/a-timeout-erases-what-the-coroutine-already-learned.md) - 2026-12-28

### LLM pipelines

- [Check the field the rule is about, not the proof the model attached](llm-pipelines/check-the-field-the-rule-is-about.md) - 2026-12-28
- [Never let an empty model answer count as a verdict](llm-pipelines/never-let-an-empty-model-answer-count-as-a-verdict.md) - 2026-12-28

### Testing

- [An assert inside a fake can be swallowed by the code under test](testing/an-assert-inside-a-fake-can-be-swallowed.md) - 2026-12-28
- [Feed a check known-bad input before trusting it](testing/feed-a-check-known-bad-input-before-trusting-it.md) - 2026-09-16

### Voice agents

- [Strip only known tags before text-to-speech](voice-agents/strip-only-known-tags-before-text-to-speech.md) - 2026-12-28
