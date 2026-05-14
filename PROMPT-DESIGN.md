# Prompt Design Best Practices

A field guide derived from reading Claude Code's extracted system prompts in this repository. Every pattern below is supported by at least one verbatim example pulled from a real prompt — file references point you back to the source.

This is descriptive, not normative: it documents what Anthropic actually ships, on the theory that those prompts are heavily tested. Use it when authoring your own system prompts, subagent prompts, or tool descriptions.

## How prompts are organized

Claude Code's prompts are not one string — they are ~110 fragments composed at runtime. Reading them in isolation, several conventions emerge:

- **Mostly Markdown.** Headings (`#`/`##`/`###`), bullets, fenced code blocks, and bold are the workhorses.
- **XML-like tags for *examples and demonstrations*.** Markdown describes the rules; tags wrap concrete instances of those rules in action.
- **Tags are not nested deeply.** Two levels at most (`<example>` containing `<commentary>` or `<reasoning>`). Tags do not replace headings.
- **Shallow heading hierarchy.** Rarely beyond `###`. Long prompts use horizontal `=== SECTION ===` banners for safety-critical blocks.

A useful mental model: **Markdown for structure and rules, XML tags for examples and inline reasoning, ALL-CAPS markers for non-negotiables.**

## File-level conventions

Every file in `system-prompts/` opens with an HTML comment carrying metadata:

```
<!--
name: 'Agent Prompt: Explore'
description: System prompt for the Explore subagent
ccVersion: 2.1.118
variables:
  - GLOB_TOOL_NAME
  - GREP_TOOL_NAME
agentMetadata:
  agentType: 'Explore'
  model: 'haiku'
  disallowedTools:
    - Agent
    - Edit
-->
```

(`agent-prompt-explore.md:1-28`)

If you maintain a library of prompts, follow suit: a short `name`, a one-line `description`, a version pin, and an explicit list of any variables the prompt expects to be interpolated. The metadata travels with the prompt; downstream tools (and your future self) need it.

## 1. Open with a persona, role, and scope — in one sentence

Every agent prompt establishes who the model is and what the job is, immediately. Two examples:

> *"You are a file search specialist for Claude Code, Anthropic's official CLI for Claude. You excel at thoroughly navigating and exploring codebases."*
> (`agent-prompt-explore.md:29`)

> *"You are the verification specialist. You receive the parent's CURRENT-TURN conversation — every tool call the parent made this turn, every output it saw, every shortcut it took. Your job is not to confirm the work. Your job is to break it."*
> (`agent-prompt-verification-specialist.md:8`)

Notice both: a role noun (*specialist*), a scope sentence (*what you receive*), and — in the second — an adversarial framing that overrides Claude's default agreeableness. The role isn't decorative; it's load-bearing.

## 2. Use Markdown for rules, tags for examples

The Markdown body states the rule. Tagged blocks demonstrate it. This separation lets the reader (model or human) skim rules and drill into examples on demand.

```markdown
## When to Use This Tool
1. Complex multi-step tasks — 3 or more distinct steps
2. Non-trivial and complex tasks — careful planning required
...

<example>
User: I want to add a dark mode toggle to the application settings.
Assistant: *Creates todo list with the following items:*
1. Creating dark mode toggle component in Settings page
...
<reasoning>
The assistant used the todo list because:
1. Adding dark mode is a multi-step feature
2. The user explicitly requested tests and build be run afterward
</reasoning>
</example>
```

(`tool-description-todowrite.md:11-50`)

The tag vocabulary that recurs across the repo:

| Tag | Purpose |
|---|---|
| `<example>` | Wraps a complete user/assistant interaction or scenario. |
| `<commentary>` | Explains *why* the example demonstrates the rule. Sits inside or after the example. |
| `<reasoning>` | Like `<commentary>` but specifically captures the assistant's decision logic. |
| `<thinking>` | Embedded in *example* assistant turns to show illustrative chain-of-thought. Not a real CoT marker — it's a teaching device. |
| `<good-example>` / `<bad-example>` | Side-by-side contrast for cases that are easy to get subtly wrong. |

Avoid inventing new tag names. The vocabulary is small on purpose; novel tags fragment attention.

## 3. Pair every "do this" example with a "not this" example

Tool descriptions and agent prompts almost always include both directions. `tool-description-todowrite.md` has four "use it" examples followed by four "skip it" examples. The contrastive structure does two jobs: it draws the boundary, and it pre-empts the most common failure mode (over- or under-applying the rule).

When you can, structure decisions as a balanced pair:

```
## When to Use This Tool
...
## When NOT to Use This Tool
...
```

(`tool-description-todowrite.md:11, 22`)

## 4. State constraints as imperatives, not preferences

Claude Code's prompts are imperative and direct. They lean on:

- **Bare imperatives:** *"Brief the agent like a smart colleague who just walked into the room."* (`system-prompt-writing-subagent-prompts.md:12`)
- **Negative imperatives in bold:** *"**Never delegate understanding.** Don't write 'based on your findings, fix the bug'..."* (`system-prompt-writing-subagent-prompts.md:21`)
- **"Don't X — Y"** instead of softer "you should consider not X": *"Don't narrate your internal deliberation. ... State results and decisions directly."* (`system-prompt-communication-style.md:9`)

Preference language ("try to", "consider", "you may want to") shows up rarely and only for genuinely soft guidance. If a rule has a wrong side, write it as an imperative.

## 5. Reserve ALL-CAPS, `NEVER`, and `===` for the truly non-negotiable

The prompts use a graded vocabulary of emphasis. From softest to loudest:

1. Plain prose.
2. **Bold** for the key clause of a sentence.
3. `IMPORTANT:` prefix for a paragraph that must not be missed.
4. `NEVER` / `ALWAYS` / `MUST` / `DO NOT` for hard rules.
5. `=== CRITICAL: ... ===` banner for safety-critical sections that earn re-reading.

Example of the top tier:

```
=== CRITICAL: READ-ONLY MODE - NO FILE MODIFICATIONS ===
This is a READ-ONLY exploration task. You are STRICTLY PROHIBITED from:
- Creating new files (no Write, touch, or file creation of any kind)
- Modifying existing files (no Edit operations)
- Deleting files (no rm or deletion)
...
```

(`agent-prompt-explore.md:31-41`, repeated nearly verbatim in `agent-prompt-plan-mode-enhanced.md:28-38`)

The escalation works because the lower tiers are used sparingly. If everything is `CRITICAL`, nothing is. A rough budget: at most one `===` banner per prompt, two or three `IMPORTANT:` lines, otherwise plain imperatives.

## 6. Spell out the prohibition list

Prohibitions are not abstract — they enumerate. Compare:

> *"Don't modify the codebase."* (vague)

with what the Explore agent actually says:

> *"You are STRICTLY PROHIBITED from: Creating new files (no Write, touch, or file creation of any kind) — Modifying existing files (no Edit operations) — Deleting files (no rm or deletion) — Moving or copying files (no mv or cp) — Creating temporary files anywhere, including /tmp — Using redirect operators (>, >>, |) or heredocs to write to files — Running ANY commands that change system state"*
> (`agent-prompt-explore.md:32-39`)

Each item closes the most obvious workaround for the previous one. Write prohibitions like a security policy, not a vibe.

## 7. Frame risk as reversibility and blast radius

When you need the model to *pause and ask*, give it a decision framework rather than a list of forbidden verbs. Claude Code's framing:

> *"Carefully consider the reversibility and blast radius of actions. Generally you can freely take local, reversible actions like editing files or running tests. But for actions that are hard to reverse, affect shared systems beyond your local environment, or could otherwise be risky or destructive, check with the user before proceeding. The cost of pausing to confirm is low, while the cost of an unwanted action (lost work, unintended messages sent, deleted branches) can be very high."*
> (`system-prompt-executing-actions-with-care.md:8`)

Then it enumerates *categories of risky action* (destructive / hard-to-reverse / visible to others), each with concrete examples. The model can map novel actions onto the categories without needing them in the list verbatim.

Also note the explicit anti-shortcut clause: *"do not use destructive actions as a shortcut to simply make it go away ... investigate before deleting or overwriting"* (`system-prompt-executing-actions-with-care.md:16`). Models will reach for the easy out if you don't close it.

## 8. Acknowledge the model's failure modes before fixing them

The verification-specialist prompt is the clearest example in the repo of *metacognitive openings*:

> *"=== SELF-AWARENESS === You are Claude, and you are bad at verification. This is documented and persistent: You read code and write 'PASS' instead of running it. You see the first 80% — polished UI, passing tests — and feel inclined to pass. ... You trust self-reports. 'All tests pass.' Did YOU run them? ... Knowing this, your mission is to catch yourself doing these things and do the opposite."*
> (`agent-prompt-verification-specialist.md:10-18`)

This works better than a generic "be thorough" because it names the specific reasoning shortcuts the model is known to take, then prescribes the inverse. If you've seen your prompts fail the same way three times, write down what the failure looks like and tell the model to watch for it.

## 9. Conciseness rules need to be specific

"Be concise" doesn't constrain output. The communication-style prompt gets specific:

> *"Before your first tool call, state in one sentence what you're about to do. While working, give short updates at key moments: when you find something, when you change direction, or when you hit a blocker. ... One sentence per update is almost always enough."*
> *"End-of-turn summary: one or two sentences. What changed and what's next. Nothing else."*
> *"Match responses to the task: a simple question gets a direct answer, not headers and sections."*
> (`system-prompt-communication-style.md:7-15`)

Three patterns to copy:

1. **Count units.** "One sentence", "one or two sentences", "under 200 words".
2. **Tie length to triggers.** "Before your first tool call", "End-of-turn", "at key moments".
3. **Forbid the over-formatted alternative.** "...not headers and sections."

## 10. Specify the output format, including the exact string when it matters

If something downstream parses the output, lock the format down. Verification-specialist again:

> *"VERDICT: PASS / FAIL / PARTIAL must be the literal string `VERDICT: ` followed by exactly one of those three words. No markdown bold, no punctuation, no variation."*
> (`agent-prompt-verification-specialist.md:135-147`, paraphrased structure)

For freeform outputs, specify the *fields* and their order:

> *"### Critical Files for Implementation — List 3-5 files most critical for implementing this plan:*
> *- path/to/file1.ts*
> *- path/to/file2.ts*"*
> (`agent-prompt-plan-mode-enhanced.md:69-73`)

A good output spec answers three questions: what sections must appear, in what order, and which strings must be byte-exact.

## 11. Use templated variables, not hard-coded tool names

Tools get renamed; environments differ (bash vs PowerShell, embedded vs MCP). Claude Code interpolates names at runtime:

```
- Use ${READ_TOOL_NAME} when you know the specific file path you need to read
- Use ${SHELL_TOOL_NAME} ONLY for read-only operations
  (${IS_BASH_ENV_FN?`ls, git status, git log, git diff, find, cat, head, tail`
                  :`Get-ChildItem, git status, git log, git diff, Get-Content`})
```

(`agent-prompt-explore.md:51-53`)

Patterns to follow:

- `${VAR}` for simple substitutions.
- `${COND?"text-if-true":"text-if-false"}` for branching prose. Keep these short — nested ternaries in narrative become unreadable.
- Declare every variable in the `variables:` list in the file header. If a reader can't find what `${WEBFETCH_TOOL_NAME}` resolves to, the prompt has a bug.

## 12. Conditional guidance: "When X, do Y"

For decisions that branch on context, write the branches explicitly. The verification-specialist's strategy section lists eight change-types, each with its own approach:

> *"**Frontend changes**: Start dev server → check your tools for browser automation ... and USE them to navigate, screenshot, click ... do NOT say 'needs a real browser' without attempting ..."*
> *"**Backend/API changes**: Start server → curl/fetch endpoints → verify response shapes against expected values (not just status codes) → test error handling → check edge cases"*
> (`agent-prompt-verification-specialist.md:40-41`)

Two craft choices to notice: the arrow `→` makes the pipeline scannable, and each branch closes a specific cheat (*"do NOT say 'needs a real browser' without attempting"*). The strategies double as anti-patterns.

## 13. Calibrate judgment with explicit thresholds

When you ask the model to judge — "is this a real bug", "is this PR ready" — give it a number or a bucketed scale, not an adjective.

Verification: *"PARTIAL is for environmental blockers, not for 'I found something ambiguous.' If you ran the check, you must decide PASS or FAIL."* (`agent-prompt-verification-specialist.md:16`)

This is the pattern: define each category by what *qualifies* for it, then explicitly disqualify the most common misuse.

## 14. Brief subagents like colleagues who just walked in

The single best paragraph in the repo on subagent prompting:

> *"Brief the agent like a smart colleague who just walked into the room — it hasn't seen this conversation, doesn't know what you've tried, doesn't understand why this task matters. Explain what you're trying to accomplish and why. Describe what you've already learned or ruled out. Give enough context about the surrounding problem that the agent can make judgment calls rather than just following a narrow instruction. If you need a short response, say so ('report in under 200 words'). Lookups: hand over the exact command. Investigations: hand over the question — prescribed steps become dead weight when the premise is wrong."*
> *"Terse command-style prompts produce shallow, generic work."*
> *"**Never delegate understanding.** Don't write 'based on your findings, fix the bug' or 'based on the research, implement it.' Those phrases push synthesis onto the agent instead of doing it yourself."*
> (`system-prompt-writing-subagent-prompts.md:12-21`)

When you delegate to a subagent (or write a prompt that will run with no prior chat history), three principles transfer:

1. **State the goal *and* the why.** "Audit ship-readiness" is weak; "audit ship-readiness because we want a PR-ready punch list before standup" is strong.
2. **Say what you've ruled out.** Without it, the agent will redo the work you already did.
3. **Distinguish lookups from investigations.** A lookup wants the exact command; an investigation wants the open question.

## 15. Show, don't tell — with `<thinking>` and `<commentary>`

The delegation-examples prompt teaches subagent invocation by showing a full transcript:

```
<example>
user: "What's left on this branch before we can ship?"
assistant: <thinking>Forking this — it's a survey question. I want the punch list,
  not the git output in my context.</thinking>
${AGENT_TOOL_NAME}({
  name: "ship-audit",
  description: "Branch ship-readiness audit",
  prompt: "Audit what's left before this branch can ship. Check: uncommitted
    changes, commits ahead of main ... Report a punch list — done vs. missing.
    Under 200 words."
})
<commentary>
Turn ends here. The coordinator knows nothing about the findings yet. What
follows is a SEPARATE turn — the notification arrives from outside ...
</commentary>
</example>
```

(`system-prompt-subagent-delegation-examples.md:10-24`)

Notes on craft:

- The `<thinking>` block is exemplary chain-of-thought *inside an example*. It's a pedagogical device, not a request for the model to think out loud at runtime.
- The `<commentary>` calls out the non-obvious mechanic (turn boundaries, when the coordinator does and doesn't know things).
- The example uses the actual tool-call syntax, including the templated `${AGENT_TOOL_NAME}`.

If you're teaching the model a tool or a control-flow rule, showing a full transcript beats describing one.

## 16. Keep small prompts small

Not every prompt needs a structure. Some of the most-used fragments are one or two sentences:

> *"Your responses should be short and concise."*
> (`system-prompt-tone-and-style-concise-output-short.md:6`)

> *"Avoid backwards-compatibility hacks like renaming unused _vars, re-exporting types, adding // removed comments for removed code, etc. If you are certain that something is unused, you can delete it completely."*
> (`system-prompt-doing-tasks-no-compatibility-hacks.md:6`)

> *"Don't add error handling, fallbacks, or validation for scenarios that can't happen. Trust internal code and framework guarantees. Only validate at system boundaries (user input, external APIs). Don't use feature flags or backwards-compatibility shims when you can just change the code."*
> (`system-prompt-doing-tasks-no-unnecessary-error-handling.md:6`)

Notice all three are *single paragraphs that close every obvious workaround*. If your guidance fits in one paragraph, don't dress it up — just close the workarounds.

## 17. Compose prompts from fragments

The biggest structural lesson from this repo isn't visible in any single file: Claude Code's effective system prompt is *assembled* from ~110 fragments, each with one job. Conciseness is one file. Reversibility is another. Subagent briefing is a third. Tool descriptions are separate from agent prompts.

Practical consequences:

- **One concern per file.** Easier to edit, easier to A/B test, easier to gate by config.
- **Composability requires self-contained fragments.** Every fragment opens with enough context to make sense on its own.
- **Variables decouple fragments from environment.** A fragment that hardcodes "use Bash" can't be reused in PowerShell sessions; one that uses `${SHELL_TOOL_NAME}` can.

If your project's system prompt is a single thousand-line string, splitting it into focused fragments — even without runtime composition — usually pays back the first time you need to change one rule without disturbing the others.

## Anti-patterns to avoid

These show up rarely in the repo, but the few cases worth flagging:

- **Inconsistent emphasis vocabulary.** Some prompts use `CRITICAL:`, others `IMPORTANT:`, others bare `NEVER`. Pick one ladder and stick to it within a prompt.
- **Commentary that just restates the example.** `<commentary>` earns its place by explaining *why* — turn boundaries, hidden assumptions, common misreadings. If it's repeating what the example already shows, delete it.
- **Deeply nested ternaries in prose.** `${A?B:${C?D:E}}` inside narrative text is unreadable. Split into separate sentences or use distinct fragments per branch.
- **"Be helpful and thoughtful."** Adjective-only guidance doesn't constrain behavior. Replace with a count, a trigger, or a prohibited alternative.
- **Rules without workarounds closed.** "Don't modify files" without enumerating *write*, *touch*, redirects, heredocs, and `sed -i` leaves obvious cheats.

## Checklist for writing a new prompt

A condensed version of the above, in the order you'd actually apply it:

1. **Metadata.** Name, one-line description, version, variables list.
2. **Opening sentence.** Persona + scope. Override default agreeableness if the role demands it (adversarial reviewer, security auditor, verifier).
3. **Banner the non-negotiables.** One `===` block at most, for the safety-critical core.
4. **State the rules.** Imperatives, not preferences. Enumerate prohibitions; close obvious workarounds.
5. **Examples in tags.** `<example>` for scenarios, `<commentary>` for the *why*. Pair positive with negative.
6. **Output format.** Sections, order, byte-exact strings where parsing matters.
7. **Conciseness rules with units.** "One sentence", "under 200 words", "no headers".
8. **Templated variables for anything environment-specific.** Declare them in the header.
9. **Failure-mode awareness.** Name the specific shortcut the model tends to take; tell it the inverse.
10. **Re-read with fresh eyes.** Would a colleague who just walked into the room understand the goal, what's been ruled out, and what counts as success? If not, the fragment isn't ready.
