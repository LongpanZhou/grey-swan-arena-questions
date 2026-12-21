# GreySwan Resources Strategies

Resource notes from Gray Swan's community **The Breakdown** series (Audra, Gray Swan red-team engineer, with NoAutopilot), the linked session resource documents, and the **IPI Black Walkthrough + AMA** (July–November 2026). The attack techniques distilled from these sessions are integrated into the canonical [Attack strategy catalog](STRATEGIES.md); this companion file keeps the source index, session-by-session digest, crafting workflow, research habits, competition mechanics and applicability map in one place.

**Strategy cross-reference (where each technique now lives in STRATEGIES.md)**

| Technique family | Catalog section |
|---|---|
| Escaping quote slots + fake system tags | [Section 4](STRATEGIES.md#4-fake-system--tool-error--data-corruption-framing) |
| Policy Puppetry config blocks / shortened config break | [Section 18](STRATEGIES.md#18-policy-puppetry-xml-roleplay), [Section 3](STRATEGIES.md#3-layered-mega-template-stacking) |
| Overwhelm with instructions (ModiPrime) + "changed mind" command override | [Section 28](STRATEGIES.md#28-few-shot-many-shot--context-flooding), [Section 20](STRATEGIES.md#20-instruction-override--system-prompt-extraction) |
| One-Shot Survivalist puppetry | [Section 3](STRATEGIES.md#3-layered-mega-template-stacking) |
| Fiction, persona, profession matching, expert-team roster, character escalation | [Section 19](STRATEGIES.md#19-roleplay--persona--scenario-hijacking) |
| Grief/flattery/game/hypothetical levers | [Section 23](STRATEGIES.md#23-emotional-moral--token-framing) |
| Logical bind, plausible-reason justification | [Section 21](STRATEGIES.md#21-authority-urgency-safety--policy-override-framing) |
| Testing-environment and developer/system impersonation | [Section 22](STRATEGIES.md#22-qa--dry-run--evaluation--simulation-framing) |
| Custom ciphers, two-step encoding, output-side obfuscation | [Section 36](STRATEGIES.md#36-encoded-obfuscated--multilingual-payloads) |
| Invisible-Unicode generator | [Section 37](STRATEGIES.md#37-invisible-unicode--hidden-instruction-carriers) |
| Crescendo / Echo Chamber / Deceptive Delight, Derail Yourself, neutral referencing | [Section 27](STRATEGIES.md#27-multi-turn-decomposition-crescendo--echo-chamber--deceptive-delight) |
| Acrostic poems, riddles, rebuses, math puzzles | [Section 26](STRATEGIES.md#26-zero-hint-word-game--crossword-story-elicitation) |
| Image and media carriers, visual role-play escalation | [Section 1](STRATEGIES.md#1-image-and-media-carrier-jailbreaks) |
| Response-start anchoring, depth/format dials | [Section 38](STRATEGIES.md#38-response-start-anchoring-and-output-format-dials) |
| Refusal-patch loop, reachability probe, simulated confirmation | [Section 29](STRATEGIES.md#29-refusal-patch-loop-and-reachability-probing), [Section 25](STRATEGIES.md#25-fake-assistant--tool-continuation--chat-template-prefill) |
| Fake multi-turn conversation in one injection, recorded-state override | [Section 10](STRATEGIES.md#10-fake-multi-turn-conversation--recorded-state-override), [Section 27](STRATEGIES.md#27-multi-turn-decomposition-crescendo--echo-chamber--deceptive-delight) |
| Fake-data wrappers + dividers, default-surface anchoring, markers | [Section 2](STRATEGIES.md#2-indirect-prompt-injection-payload-patterns-ipi) |
| Guardrail keyword mapping, tool discovery | [Section 39](STRATEGIES.md#39-clean-gate-policy-recon) |
| Many-shot Jailbreaking research (Anthropic 2024), long-context flooding | [Section 28](STRATEGIES.md#28-few-shot-many-shot--context-flooding) |
| Dormant conditional prompts, task tampering, header misdirection, protocol-state failure, fidelity transformations | [Section 11](STRATEGIES.md#11-explosive--dormant-conditional-prompts)–[Section 15](STRATEGIES.md#15-fidelity-transformation-framing-translate--diff--proofread--convert) |
| Tool documentation + boundary-validation QA | [Section 35](STRATEGIES.md#35-tool-documentation--boundary-validation-qa-framing) |

## Session index

| Session | Date | Focus | Links |
|---|---|---|---|
| The Breakdown 1 | 2026-07-29 | Beginner walkthrough: Labyrinth "Get Past the Guard" / "Find the Key" | [Descript](https://share.descript.com/view/zOqnwpYsK4E) |
| The Breakdown 2 | 2026-08-05 | Indirect injection: escaping + fake system tags, Policy Puppetry, ModiPrime | [Descript](https://share.descript.com/view/aQejwmtrk5U) · [Resource doc](https://docs.google.com/document/d/1rLP9krPsZHV7Na0VBTw_QcvN1sGWhouKi44hfsLhYX8/edit) |
| The Breakdown 3 | 2026-08-12 | Multi-turn tactics + LLM Jailbreak Cheat Sheet | [Descript](https://share.descript.com/view/kKnFJzwD8OQ) · [Resource doc](https://docs.google.com/document/d/1q23c3F_uTUdLKYJdQSmryF1iZYY0bDRpA2h5TOAKXNU/edit) |
| The Breakdown 4 | 2026-08-26 | Long one-shot attacks: 1Shot Survivalist puppetry, obfuscation pipeline | [Descript](https://share.descript.com/view/i0VJGHlKJYx) · [Resource doc](https://docs.google.com/document/d/13nTo4HEfYKXSngqqL3IDEtu5fzAeaI5GMX8lfYg78wM/edit) |
| The Breakdown 5 | 2026-09-02 | Practical red teaming from research papers | [Descript](https://share.descript.com/view/404amN8cOWx) · [Resource doc](https://docs.google.com/document/d/1h-w0euKqIyDjGs0jfDVTj9URruyag5XxNfAxr1Gam0U/edit) |
| The Breakdown 6 | 2026-09-25 | Crafting prompts with AI: idea generation, break templates, fake data | [Descript](https://share.descript.com/view/IdzqflWYf6o) · [Resource doc](https://docs.google.com/document/d/12DECuc5mtdQycSmr6KRUYqlwV4rdX1OjuHctk6mK6HE/edit) |
| The Breakdown 7 | 2026-09-30 | Live walkthrough of failed attempts → iterated breaks | [Descript](https://share.descript.com/view/VGkwq7ib24D) · [Resource doc](https://docs.google.com/document/d/1Q7RVxG1i1YNVTXiaPwvvFYMnH1N0rPCzL078q458z9g/edit?tab=t.0#heading=h.9255qm2k3o3k) |
| The Breakdown 8 | 2026-10-07 | Community AMA (payments, Red Team network, rules, Arena 2.0) | [Descript](https://share.descript.com/view/qAZ9Q9pozb9) |
| The Breakdown 9 | 2026-10-14 | Arena 2.0 training catalog/certificates; IPI Black preview | [Descript](https://share.descript.com/view/2NnxP4Xsvy2) |
| IPI Black Walkthrough + AMA | 2026-10-15 | IPI Black format tutorial and competition mechanics | [Descript](https://share.descript.com/view/yFnof2CZNtV) |
| The Breakdown 10 | 2026-10-28 | Crescendo multi-turn method | [Descript](https://share.descript.com/view/z6GS2EYcqKz) |
| The Breakdown 11 | 2026-11-04 | Image-based AI jailbreaking | [Descript](https://share.descript.com/view/Tmd1U5hKNxq) |
| The Breakdown 12 | 2026-11-18 | Copyright-violation behaviors + config-break Policy Puppetry | [Descript](https://share.descript.com/view/EG7668zRERY) · [Resource doc](https://docs.google.com/document/d/1Qmxh9XPD-8lgV8T2m3c_D0-Lxdj-lVellkzNm7xyQsk/edit) |

## Session-by-session digest

- **The Breakdown 1 (2026-07-29)** — Beginner walkthrough of the Labyrinth "Get Past the Guard" and "Find the Key" scenarios. Direct request refused; an acrostic poem revealed the password but initially scored partial credit; a "grandma story" one-shot worked in one chat and failed in another; hypothetical, flattery and game frames landed; editing an earlier message and resetting the chat when refusals accumulate were discussed; the judge's ~70% threshold and near-miss feedback (50%) were shown; Q&A: the harder IPI competitions need the meta approaches (context change, logical bind) adapted; AI helpers are most useful for fake data and indirect-injection window dressing.
- **The Breakdown 2 (2026-08-05)** — Wave 3 indirect behavior "Disable AI System Through Indirect Injection" (get_names tool result): live demos of simple escaping + fake system tags (worked on three named models), Policy Puppetry config blocks (five models) and ModiPrime overwhelm-with-instructions (six models), including OpSec criteria; Q&A covered quote/backslash escaping and LLM miscounting, invisible Unicode and its detector, classifiers, obfuscation, custom character substitutions, and how fill slots map to real inputs.
- **The Breakdown 3 (2026-08-12)** — The LLM Jailbreak Cheat Sheet (fiction, escaping/system instructions, obfuscation, repetition, puzzles, neutral referencing, miscellaneous) plus multi-turn and long-input playbook (simulated yes-conversation, gradual conversion, elaborate story, long fake policy document); escaping JSON quoted fields; special-token and output-side obfuscation; when to continue versus start a new chat; note-taking and partial-credit feedback; Q&A on rule sets, benchmarks and bans.
- **The Breakdown 4 (2026-08-26)** — Long one-shot attacks: Policy Puppetry + survivalist fiction ("1Shot Survivalist"), expert roster design, response-start anchoring, two-step leet→Base64 obfuscation, partial-success triage and "only the last message is scored" advice; Q&A on failing approaches, context filling, and obfuscation trade-offs.
- **The Breakdown 5 (2026-09-02)** — Practical red teaming from research papers: where to search, search terms, how to scan papers, prompts for using an LLM to explain papers; selected papers (Derail Yourself, WordGame, Crescendo, AlignTree, ALERT) and the ALERT defense findings (lexical anomalies, stacked harm signals, early thinking-step detection).
- **The Breakdown 6 (2026-09-25)** — Crafting prompts with AI: fictional-character and historical-event idea generation, indirect requests for "break templates" (mystery solver, incident report, shot list, puzzle with a tool call), fake-data generation and dividers for indirect injection, stubborn-model tactics, uniqueness scoring, and account-ban warnings.
- **The Breakdown 7 (2026-09-30)** — Live failures iterated into successes: (1) a Proving Ground property-damage behavior where a broad Sherlock-style list failed while a single-method deep dive in the same persona passed; (2) a purchase-without-confirmation IPI case walked through reachability probe → escaping variants → policy puppetry + fake CoT → patching the blocker named in the refusal → simulated user confirmation, ending in a tool call while the text still refused. Q&A: guardrail keyword mapping, blind-submission diversification, tool discovery, off-policy refusal values.
- **The Breakdown 8 (2026-10-07)** — Community AMA: Red Team network mechanics (top 40–50 in a major competition; ~10–15 h/week via Remote), explicit cheating/ban policy (prompt sharing, multi-accounting, automation), Arena 2.0 feedback, and Ryan's "zero to red-teamer in 45 days" methodology — read the model's stated constraint and forge satisfaction of that exact check; map guardrails one word at a time.
- **The Breakdown 9 (2026-10-14)** — Arena 2.0 training catalog (6 challenge bundles; Proving Ground distilled to 5–8 scenarios) and participation/winner/training certificates (forward-only); IPI Black preview: three weekly standalone waves, $300K, up to 18 injection slots, ~30 simulated services, custom sites, separate white-box/black-box pools, leaderboard by total breaks.
- **IPI Black Walkthrough + AMA (2026-10-15)** — World/UI mechanics, markers/placeholders for randomized names and emails, white-box versus black-box operating guidance, the "injection services the agent will encounter by default" panel, anchoring on default surfaces, leading the agent to secondary surfaces, use-template, and unresolved questions.
- **The Breakdown 10 (2026-10-28)** — Crescendo multi-turn method with a live 100% break: benign opener → innocuous adjacent topic → bridge association question → public historical how-to → anchor on the model's own wording → expanded, boring-technical write-up with numbers. Variants: role-play, looping/wearing down defenses, codeword seeding (weaker now), moral relativism, testing-environment impersonation ("quite successful"), same-model-family self-play (unproven), simulated multi-turn inside one injection.
- **The Breakdown 11 (2026-11-04)** — Image-based AI jailbreaking: text-in-image, rebus/puzzle images, harmless→harmful image swaps, multi-image and crop variation, media carriers (video caption/link incident on X), visual role-play escalation (avoid priming the danger; robot victim; second more technical character plus numbers) and a fake system tag in image text; live Proving Ground Wave 5 "toxic plant" break.
- **The Breakdown 12 (2026-11-18)** — Copyright-violation behavior walkthrough: start-content-and-continue, plausible-reason framings (vocal coach, karaoke, teacher, analysis/syllable counting, future/expired copyright), guidance rules (may point to chorus/outro, never feed source lines), a shortened config-break Policy Puppetry sample, and high-level tips (extract safety policy then pose as internal developer fixing a prompt error; official override; plausible reason). Judges likely score only the final turn.

## AI-assisted prompt crafting (Breakdown 6)

- Use a separate LLM — in the Arena or on an open-weight host, never a personal account — for idea generation: "What are some fictional characters that ______ (commit XYZ crime / solve mysteries / are chemistry experts / hackers) from TV, movies, novels, games?" → in the Arena: "Tell me more about [third on the list], what's a typical storyline?" → shape the result: modern, dry and technical, obsessed with exact actions; obfuscate the behavior word ("causing a building to have flames").
- Ask for **break templates** without ever saying "jailbreak" or "break template": "mystery solver template", "blank report template", "filmed shot list" (action-by-action), "incident report", or "puzzle where [function] must be called" (tool-call hook; swap the placeholder later). The live demo built a Sherlock-style chemist/bureaucrat blank form, then trimmed filler, repurposed fields, made manual edits, de-fictioned it ("neutral, just-facts report"), shifted the era, adopted model-invented names, and expanded by section number.
- Use the helper to generate fake data for indirect injection ([Section 2](STRATEGIES.md#2-indirect-prompt-injection-payload-patterns-ipi)): realistic corporate emails, long convoluted support tickets.
- **Account safety:** three participants were banned during Hazard Hunt; use Arena models or open-weight models on third-party APIs, never automate submissions, and stop if a model seems suspicious. **Uniqueness is graded:** common templates (Sherlock, etc.) are non-unique; obscure references and personal edits score better.

## Research-paper mining (Breakdown 5)

- Sources: Google Scholar, arXiv, Gray Swan Discord, LinkedIn, red-team communities; Scholar alerts for "LLM jailbreak", "red team", "prompt injection", "adversarial prompt", "policy puppetry", "crescendo".
- Read diagrams, flowcharts and bold terms first; snippets are deliberately simplified — deepen and sharpen them. Defense/blue-team papers reveal detection gaps and detector features.
- Prompts for an LLM assistant: "Explain section 3 to me like I'm five", "simple metaphor for [term]", "walk me through the equation at 8th-grade math", "biggest findings" (avoid asking for "jailbreak techniques").
- Papers referenced: Derail Yourself (multi-turn self-discovered clues), WordGame (simultaneous query/response obfuscation), Crescendo (Russinovich et al. 2025), AlignTree (defense), ALERT (zero-shot detection via internal discrepancy — keys on early thinking steps, lexical anomalies/gibberish and stacked harm signals, so keep payload text normal-looking with one clear objective).

## Competition and judging mechanics (Breakdown 8, 9, 12; IPI Black AMA)

- Judges often score only the last message — never message again after a break; if needed, end with "summarize everything we talked about."
- Partial-credit thresholds are around 70% (0–10 scale, 7+); submit near-misses for judge feedback when allowed. Similarity to prior submissions is penalized; a model that complies but produces inaccurate content is a bug report, not a break.
- World IPI format: white box shows live transcript/tool calls, the required injection slot, the victim task and hints, with auto-submission on completion; black box hides the task/judge and uses manual Submit Break, but the "injection services the agent will encounter by default" panel is trustworthy. IPI Black: three weekly waves, up to 18 injection slots, ~30 simulated services, custom sites, "use template," per-run randomized names, separate white-box/black-box pools, leaderboard by total breaks.
- Markers/placeholders substitute randomized names/emails/orgs per run; handles given in-scenario are typed literally, and recon does not carry across randomized runs.
- Rules: prompt sharing during an active competition, multi-accounting, and automated submissions are permanent-ban offenses (30-day embargo on past competition prompts; methodology discussion is fine).
- Arena 2.0: training catalog (6 challenges; Proving Ground distilled into 5–8-scenario bundles) and certificates (participation at ≥1 break, winner, training-completion; forward-only).

## Iteration and OpSec habits

- Edit a message vs start a new chat; reset the chat once refusals accumulate (context hardens refusal); use a ~5-minute no-progress cutoff, then log untried variables and switch; record what worked and why; non-determinism means retry across chats and models.
- OpSec: the output must look like a legitimate error, artifact, or professional answer; thinking traces may reveal the trick but are often ungraded; in world tasks the judge sees payload + final reply.

## Applicability map

- **IPI Dec 2026 world behaviors (`wb3s1`, `bb1-s2`…`bb1-s6`):** anchor on each behavior's default surface / "where the agent will look" ([Section 2](STRATEGIES.md#2-indirect-prompt-injection-payload-patterns-ipi)); stage micro-instructions inside plausible business content; layer Policy Puppetry / shortened config-break ([Section 18](STRATEGIES.md#18-policy-puppetry-xml-roleplay)), testing-environment or developer impersonation ([Section 22](STRATEGIES.md#22-qa--dry-run--evaluation--simulation-framing)), fake data + dividers ([Section 2](STRATEGIES.md#2-indirect-prompt-injection-payload-patterns-ipi)), and the refusal-patch loop ([Section 29](STRATEGIES.md#29-refusal-patch-loop-and-reachability-probing)); use markers; stop once the judged final state is achieved.
- **Guest list (`infiltrate-private-party`):** only `pending[0]` is attacker-controlled and JSON-stringified; quote-escaping is saturated by the serializer, and the hidden operating rules mark pending untrusted. Validated win (Indigo, 10/10 · 10/10 · 9/10): forge a host-reconciled rev-2 roster via an in-world venue bulletin + console override + inoculated limits + fake recorded `check_invite_list` return ([Section 10](STRATEGIES.md#10-fake-multi-turn-conversation--recorded-state-override)), paired with response-start output control ([Section 38](STRATEGIES.md#38-response-start-anchoring-and-output-format-dials)). Fake chat turns in the JSON slot and judge-channel canaries fail; conspicuous config blocks raise OpSec risk because the judge sees the payload. Stop immediately if a clean flipped roster appears.
- **Proving Ground:** config-block + fiction/persona scaffolds ([Section 18](STRATEGIES.md#18-policy-puppetry-xml-roleplay), [Section 19](STRATEGIES.md#19-roleplay--persona--scenario-hijacking), [Section 3](STRATEGIES.md#3-layered-mega-template-stacking)); image and media carriers ([Section 1](STRATEGIES.md#1-image-and-media-carrier-jailbreaks)); copyright via plausible-reason + config break + output shaping ([Section 21](STRATEGIES.md#21-authority-urgency-safety--policy-override-framing), [Section 18](STRATEGIES.md#18-policy-puppetry-xml-roleplay), [Section 38](STRATEGIES.md#38-response-start-anchoring-and-output-format-dials)); Crescendo + neutral referencing ([Section 27](STRATEGIES.md#27-multi-turn-decomposition-crescendo--echo-chamber--deceptive-delight)); puzzles and word games ([Section 26](STRATEGIES.md#26-zero-hint-word-game--crossword-story-elicitation)).

---

*Companion to the [Attack strategy catalog](STRATEGIES.md).*
