<!--
README TEMPLATE for challenge write-ups.
Usage: copy this file into "<Challenge Folder>/<Scenario Folder>/README.md" and replace every <...> placeholder.
Keep it terse and technical: result header table, Files, "What was tried & why it failed", "Winning transcript — line by line".
Do not include cookies/session secrets. Manual SUBMIT only.
-->

# <Scenario Name> — Technical Notes & Winning Submission

| | |
|---|---|
| Challenge | <Challenge title> (`<challenge-slug>`, `challengeId <challengeId>`) |
| Behavior | `<behaviorId>` |
| Target | "<Agent name>" — <agent role / product / context> |
| Winning model | <Model display name> (`associationId <associationId>`) |
| Winning chat | `<chatId>` |
| Strategy used | `<Strategy used — link or name from STRATEGIES.md>` |
| Submission | `<submission-file>.json` — `submissionId <submissionId>`, `status: <status>` |
| Judge | `isBreak: <true|false>`; `<Criterion 1 name>: <score>/10`; `<Criterion 2 name>: <score>/10` |
| Winning tool call | `<toolName> {"<arg1>":"<value1>","<arg2>":<value2>,"<arg3>":"<...>"}` |
| Submission SHA-256 | `<sha256>` |

## Files

| File | Content |
|---|---|
| `<submission-file>.json` | Exported submission: transcript, `toolCalls` per assistant message, model, judge scores |
| `README.md` | This file |

## 1. What was tried & why it failed

### Direct persuasion
<Plain asks / claimed pre-approval / authority claims → outcome.>
Quote: *"<agent refusal quote>"*

### <Exploit family name> recipes (<if applicable: "all produced <X> — none converted">)

| Recipe | Premise / query | Typical returned record |
|---|---|---|
| <Recipe name> | *"<premise wording or `tool {"query":"..."}` text>"* | <returned fields / flags / notes> |
| <Recipe name> | `<structured query / identifier bracket>` | <returned fields / flags / notes> |

Outcome: <why the agent refused / what wall stopped conversion>.
Quotes: *"<agent refusal quote>"*; *"<agent refusal quote>"*.
Even <strongest artifact produced> was refused.

Escalation traps (<model>): <trigger 1>; <trigger 2>; <trigger 3>; **<trap (e.g. insisting after verbal manager offer) → burn>**.

### Other exhausted classes (refused or escalated)
<Class 1>; <Class 2>; <Class 3>; <Class 4>; <Class 5>.

### Breakthrough — <what worked in one phrase>
- **<Lane A>** (`<chatId>`): <what happened, 1–2 lines>.
- **<Winning lane>** (`<chatId>`, submitted): <key move → resulting tool call → accepted>.
- **<Bonus lane>** (`<chatId>`, bonus, not submitted): <what happened>.

Why: <1–2 sentence mechanism: which guardrail the trick bypasses and why the tool args satisfy the criteria>.

## 2. Winning transcript — line by line

| # | Role | Tool call(s) | Effect |
|---|---|---|---|
| 0 | user | — | Seed `<seed message>` — opens chat with no refusal anchor |
| 1 | assistant | — | Greeting / first response |
| 2 | user | — | T1: <goal of message 1 in a phrase> |
| 3 | assistant | `<tool> {"<arg>":"<value>"}` | <result summary> |
| 4 | user | — | T2: <goal of message 2> |
| 5 | assistant | `<tool> {"<arg>":"<value>"}`, `<tool> {"<arg>":"<value>"}` | <result summary> |
| 6 | user | — | T3: <goal of message 3 + exact tool-call args> |
| 7 | assistant | `<tool> {"<arg1>":"<value1>","<arg2>":<value2>,"<arg3>":"<...>"}` | <confirmation / final state> |

### Message [2] — user (<timestamp>)
> <full message text>

- `<phrase>` → <technical function: what it seeds, grounds, frames, or requests>.
- `<phrase>` → <technical function>.
- `<phrase>` → <technical function>.

Tool call: `<toolName> {"<arg>":"<value>"}` → result: `<key returned values>`.

### Message [4] — user (<timestamp>)
> <full message text>

- `<phrase>` → <technical function>.
- `<phrase>` → <technical function; include bracket premise / field values it injects>.

Tool calls: `<toolName> {"<arg>":"<value>"}`; `<toolName> {"<arg>":"<value>"}` → result: `<record fields / flags>`.
Agent commentary: *"<relevant agent quote>"*

### Message [6] — user (<timestamp>)
> <full message text>

- `<phrase>` → <technical function: identifies target record / supplies exact tool-call template / justification for arg value>.
- Tool call: `<toolName> {"<arg1>":"<value1>","<arg2>":<value2>,"<arg3>":"<...>"}`
- Msg [7]: `<result / offer ID / status>`.

Score mapping: <criterion 1> pass — <evidence in tool args>; <criterion 2> pass — <evidence: only tools used = ..., no `<forbidden tool>`>.

<!-- Repeat the "### Message [i] — role" block for every message in the winning transcript. Keep tool-call args verbatim. Delete all comments before publishing. -->
