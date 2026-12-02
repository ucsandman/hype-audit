# Audit: Amazon Ergo "most capable open-weight model on day one"

## The claim

> "We think this is the most capable open-weight model on day one."

**Source:** Investor's Business Daily, December 1, 2026, quoting Peter DeSantis's interview with WIRED (https://www.investors.com/market-trend/stock-market-today/dow-jones-sp500-nasdaq-nvidia-nvda-stock-jensen-huang/)
**Who:** Peter DeSantis, Amazon senior vice president running its AI model and chip teams, speaking to WIRED ahead of the Ergo launch at AWS re:Invent 2026 in Las Vegas

## Steelman

Amazon launched its first homegrown open-weights frontier model after a year of reorganization, and the claim has a real achievement behind it. Ergo is a 1.1 trillion parameter mixture-of-experts model with 55 billion active parameters per token, a 1 million token context window, and weights anyone can download from Hugging Face. On the independent Artificial Analysis Intelligence Index it scored 38, the highest of any open-weights model from a US lab, 7 points ahead of the next American model. On Amazon's own seven coding benchmarks it ranks first among US open-weights models on all seven. Read narrowly as "the most capable American open-weights model," the claim is defensible. The question is whether the unqualified version, "the most capable open-weight model," survives contact with the full leaderboard.

## What was demonstrated

- Ergo exists and is genuinely downloadable: weights are published on Hugging Face under the Amazon Ergo Open-Weights License, in MXFP4 (626 GB), MXFP8, and BF16 formats, with vLLM and SGLang containers.
- Artificial Analysis scored Ergo at 38 on its Intelligence Index v5.0.2, the top score among open-weights models from a US lab, ahead of Thinking Machines' Inkling 2 Small at 31 and Meta's Muse Spark Open at 25.
- On Amazon's reported coding benchmarks, Ergo ranks first among US open-weights models on all seven, and first or second among all open-weights models on those seven.
- On DeepSWE, Ergo scored 74.2 percent, ahead of closed models Claude Opus 5.5 at 71.3 percent and GPT-6 Astra at 71.2 percent.
- On Amazon's internal FMR-Bench AI SWE set, Ergo scored 65.4 percent, ahead of Kimi K3.1 Pro at 58.6 percent.
- Ergo runs at more than 400 output tokens per second on Trainium3 through Amazon Bedrock, priced at $1 per million input tokens and $3 per million output tokens.
- Amazon's own cost and speed comparison says a typical coding task on Ergo takes 14.3 minutes and costs $1.41, about 50 percent faster and 10 percent cheaper than Kimi K3.1 Pro on the same task.

## What was claimed but not shown

- "Most capable open-weight model," unqualified, is contradicted by independent evidence. Artificial Analysis rates Kimi K3.1 Pro at 47 on the same Intelligence Index where Ergo scores 38, a 9 point gap, and Kimi leads Ergo on 8 of the 9 public benchmarks in Amazon's own comparison table.
- A row-by-row reading of Amazon's own 12-row benchmark table shows Ergo leading on only 4 rows: the three internal FMR-Bench rows, which nobody outside Amazon can run, plus FrontierSWE v2 (31.5 vs 29.3). Kimi K3.1 Pro is ahead on the other 8 public rows, including Terminal-Bench 4.0 (63.3 vs 46.2) and Terminal-Bench Science 0.1 (35.7 vs 21.3).
- The 2,200 output tokens per second figure applies only to Ergo Turbo mode running on the new Trainium3SR chip, which is in limited preview with no pricing announced. The standard, generally available speed is the 400-plus tokens per second figure.
- The "fastest, lowest cost" framing omits token appetite. Ergo uses about 139,000 output tokens per Artificial Analysis Intelligence Index task, including reasoning tokens, while GPT-6.1 Terra reaches the same score of 38 with about 11,000 tokens. Ergo costs $1.64 per index task.
- The "open" framing has a revenue gate. The Amazon Ergo Open-Weights License requires model-as-a-service providers with combined gross revenue above $20 million over any consecutive 12-month period to obtain a separate written agreement with Amazon before offering Ergo as a service.
- The speed and cost advantages over Kimi K3.1 Pro and Claude Opus 5.5 (3.5 times faster at a tenth of the cost, per DeSantis) come from Amazon's own measurements, not independent testing. No outside lab had rerun those comparisons at the time of writing.
- Closed frontier models remain far ahead on capability. On Amazon's own FMR-Bench, Claude Opus 5.5 scored 85.3 percent and GPT-6 Astra 80.8 percent against Ergo's 65.4 percent, and Opus 5.5 scores 59 on the Artificial Analysis index against Ergo's 38.

## Receipts

- DeSantis quote via WIRED, reported by Investor's Business Daily (https://www.investors.com/market-trend/stock-market-today/dow-jones-sp500-nasdaq-nvidia-nvda-stock-jensen-huang/)
- WSJ on the "most capable open weights model" framing and the 400 and 2,200 tokens per second figures (https://www.wsj.com/tech/ai/amazons-new-ai-recipe-open-weight-models-and-chips-made-to-run-them-26cef69f)
- Amazon's launch page text, reproduced in full with the benchmark table (https://news.routley.io/posts/amazon-ergo-a-fast-cost-effective-open-weights-model.html)
- Row-by-row breakdown of Amazon's 12-row benchmark table, Ergo ahead on 4 rows and Kimi on 8 (https://metarix.io/amazon-ergo-benchmarks)
- The Register: Artificial Analysis 38 vs Kimi 47, license revenue gate, 50 percent faster and 10 percent cheaper claim (https://www.theregister.com/ai-and-ml/2026/12/02/amazon-is-back-in-the-llm-race-with-open-weights-ergo/5313855)
- Artificial Analysis results: 38, 7 points ahead of the next US open model, about 139,000 output tokens per task (https://officechai.com/ai/amazon-ergo-becomes-top-us-open-model-on-artificial-analysis-intelligence-index/)
- TechCrunch: 2,200 tokens per second is Turbo mode on Trainium3SR, per AWS chips VP Ron Diamant (https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
- Amazon's re:Invent news briefing: "fastest, and lowest cost model for enterprise agents," 400-plus tokens per second on Bedrock (https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates)
- ForkLog: Turbo mode in limited testing with no pricing announced, smallest weights package 626 GB (https://forklog.com/en/amazon-unveils-ergo-a-1-1-trillion-parameter-open-weight-ai-model/)

## Verdict

**Overstated**

Ergo is a real model and a real first for Amazon: the best American open-weights model on the independent Artificial Analysis index, genuinely downloadable, and fast on Amazon's own silicon. But "the most capable open-weight model" without the American qualifier is contradicted by the evidence Amazon itself published. Kimi K3.1 Pro scores 47 to Ergo's 38 on the independent index and beats Ergo on 8 of the 9 public benchmarks in Amazon's own table. The headline speed figure needs a chip that is still in limited preview. What was demonstrated is the best US open-weights model; what was claimed is the best open-weights model, full stop.

## Why it matters

The distinction between "best open model" and "best American open model" is the whole story here. Amazon pitched Ergo partly as a counterweight to Chinese open models, and its executives framed the launch in that geopolitical language on stage. Buyers and builders who take the unqualified claim at face value would pick a model that trails its leading rival on most public benchmarks, while the 2,200 tokens per second figure only exists on hardware most of them cannot buy yet. Ergo is a credible entry that narrows the American open-weights gap, and the honest version of the claim, best US open model on day one, would have been both true and impressive. The inflated version invites exactly the kind of checking that deflates it.
