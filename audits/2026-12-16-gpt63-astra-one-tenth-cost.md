# Audit: OpenAI says GPT-6.3 Astra beats Fable on Terminal-Bench 4.1 "at one-tenth of Fable's cost per task"

## The claim

> On Terminal-Bench 4.1, GPT‑6.3 Astra scores higher than both Gemini 4 Neon and Claude Fable 5.2, at one-tenth of Fable’s cost per task.

**Source:** [OpenAI, Introducing GPT-6.3 Astra, December 11, 2026](https://openai.com/index/introducing-gpt-6-3-astra/)
**Who:** OpenAI, in the opening paragraphs of its GPT-6.3 Astra launch post, directly above a nine-row benchmark table comparing GPT-6.3 Astra with Claude Opus 5.5, Claude Fable 5.2, and Gemini 4 Neon. The release date of December 11, 2026 is reported by independent coverage of the launch. ([ANTM](https://www.antm.ai/articles/gpt-6-3-astra-launch-benchmarks-cost-per-task-persistent-mode-system-card-read))

## Steelman

Cost per task is arguably the right number for a buyer to care about. Two models can list at the same price per token and still produce very different bills if one spends far fewer tokens reasoning, calling tools, and retrying on the way to a finished task. OpenAI also printed the full comparison table next to the claim, including the two rows where Astra does not lead, which is more checkable than a bare headline. ([OpenAI launch post](https://openai.com/index/introducing-gpt-6-3-astra/)) On the strongest fair reading, the claim is narrow and specific: on one named agentic coding benchmark, Astra scored higher than the two named rivals while costing about a tenth as much per task as Fable 5.2.

## What was demonstrated

- OpenAI's own table backs the headline as printed: GPT-6.3 Astra at 67.3% and $4.40 per task on Terminal-Bench 4.1, against Claude Fable 5.2 at 65.8% and $49.98 and Gemini 4 Neon at 61.2% and $5.82. ([OpenAI launch post](https://openai.com/index/introducing-gpt-6-3-astra/))
- The cost ratio is real arithmetic, not rounding up: $4.40 against $49.98 is a ratio of 0.088, and using the Terminal-Bench leaderboard's own Astra cost figure of $5.01 the ratio is 0.100, exactly one-tenth. ([sxz.io scoreboard check](https://sxz.io/openai-gpt-6-3-astra-launch-table-scoreboards-terminal-bench-lead-medium-effort-persistent-mode/))
- The headline holds beyond OpenAI's table. An independent re-read of the public scoreboards behind the launch table on December 14 found the Terminal-Bench 4.1 headline true on all four scoreboards that carry the benchmark, with Astra's lead over Fable 5.2 ranging from 1.5 points in OpenAI's table to 2.4 on tbench.ai, 4.5 on Artificial Analysis, and 5.5 on the Vals Index. ([sxz.io scoreboard check](https://sxz.io/openai-gpt-6-3-astra-launch-table-scoreboards-terminal-bench-lead-medium-effort-persistent-mode/))
- Most of the surrounding table reproduces from public sources: five of the nine rows match public scoreboards on every score, and every competitor figure that could be matched to a public page equals the printed figure. ([sxz.io scoreboard check](https://sxz.io/openai-gpt-6-3-astra-launch-table-scoreboards-terminal-bench-lead-medium-effort-persistent-mode/))
- Astra leads seven of the nine rows in the table, so the broader "new frontier" framing has real support even though it is not a clean sweep. ([OpenAI launch post](https://openai.com/index/introducing-gpt-6-3-astra/))

## What was claimed but not shown

- A clean model-versus-model comparison. On the Terminal-Bench leaderboard the three vendors' models ran in three different agent harnesses: Astra in OpenAI's Codex, Fable 5.2 in Claude Code, and Gemini 4 Neon in Antigravity CLI. The result compares products as much as models, and the launch post does not say so. ([sxz.io scoreboard check](https://sxz.io/openai-gpt-6-3-astra-launch-table-scoreboards-terminal-bench-lead-medium-effort-persistent-mode/))
- A statistically solid score lead. On tbench.ai's own 95% intervals, Astra's lead over Fable 5.2 is 1.3 standard errors (p = 0.18), so the 1.5-point printed margin sits inside the noise band of the benchmark itself. A larger trial count, or repeated runs under one harness, would close this gap. ([sxz.io scoreboard check](https://sxz.io/openai-gpt-6-3-astra-launch-table-scoreboards-terminal-bench-lead-medium-effort-persistent-mode/))
- That one-tenth is a price cut. It is not. OpenAI lists GPT-6.3 Astra at $8 per million input tokens, $0.40 for cached input, and $40 for output, unchanged from GPT-6.2 Astra, and Fable 5.2's standard list price is the same $8 and $40. The cost-per-task gap therefore comes from tokens consumed per task, caching, or effort settings, none of which the headline mentions. ([OpenAI launch post](https://openai.com/index/introducing-gpt-6-3-astra/)) ([ANTM](https://www.antm.ai/articles/gpt-6-3-astra-launch-benchmarks-cost-per-task-persistent-mode-system-card-read))
- That Astra is simply the cheapest option. In OpenAI's own table, Gemini 4 Neon is cheaper per task than Astra in four of the seven rows that list both costs, including the Vals Index at $7.36 against Astra's $15.94. ([sxz.io scoreboard check](https://sxz.io/openai-gpt-6-3-astra-launch-table-scoreboards-terminal-bench-lead-medium-effort-persistent-mode/)) Fable 5.2 also still leads two rows, the AA Intelligence Index at 64.8 against 64.0 and FrontierCode-AA 2.0 at 48.8% against 48.4%. ([OpenAI launch post](https://openai.com/index/introducing-gpt-6-3-astra/))
- Why some of Astra's own cells differ from the scoreboards. The table gives Astra 67.3% and $4.40 on Terminal-Bench 4.1 where tbench.ai shows 68.2% and $5.01, and $15.94 on the Vals Index where Vals lists $19.70, a figure that would put Astra above Fable 5.2 on cost for that row. Neither page explains the difference. ([sxz.io scoreboard check](https://sxz.io/openai-gpt-6-3-astra-launch-table-scoreboards-terminal-bench-lead-medium-effort-persistent-mode/)) ([ANTM](https://www.antm.ai/articles/gpt-6-3-astra-launch-benchmarks-cost-per-task-persistent-mode-system-card-read))

## Receipts

- [OpenAI launch post: the claim, the nine-row table, and unchanged $8 / $0.40 / $40 token prices](https://openai.com/index/introducing-gpt-6-3-astra/)
- [sxz.io: independent re-read of the public scoreboards behind the table, December 14](https://sxz.io/openai-gpt-6-3-astra-launch-table-scoreboards-terminal-bench-lead-medium-effort-persistent-mode/)
- [ANTM: launch table read against benchmark owners' pages, including the Vals cost discrepancy](https://www.antm.ai/articles/gpt-6-3-astra-launch-benchmarks-cost-per-task-persistent-mode-system-card-read)
- [explainx.ai: launch summary noting the table does not back "highest scores and lowest cost" on every row](https://explainx.ai/blog/openai-gpt-6-3-astra-launch-pricing-benchmarks-december-2026)
- [Silicon Report: Astra ahead on seven of nine tests, Fable 5.2 holding two by under a point each](https://www.siliconreport.com/gpt-6-3-astra-vs-claude-fable-5-2-gemini-4)

## Verdict

**Mostly true**

The narrow headline holds up better than most launch claims: the score lead and the one-tenth cost ratio both reproduce on public scoreboards that OpenAI does not control, and the printed ratio of 0.088 is if anything conservative. What keeps this from Confirmed is everything the headline compresses away. The models ran in different agent harnesses, the score margin is inside the benchmark's own noise band, the token price did not change, and a cheaper rival sits in the same table. The claim is accurate about one benchmark row and easy to misread as a general statement about price and superiority.

## Why it matters

Cost per task is becoming the headline metric of frontier model launches, and this audit shows both why that is progress and where it can mislead. It is progress because a model that finishes the same work on a tenth of the tokens really is cheaper to run, whatever the price card says. It misleads when the ratio depends on the harness, the effort setting, and how verbose the rival model happens to be on that benchmark, none of which travel with the headline. The practical lesson is the boring one: measure tokens per completed task on your own workload, in your own harness, before treating any vendor's one-tenth as your one-tenth.
