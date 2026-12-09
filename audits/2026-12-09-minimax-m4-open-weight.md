# Audit: MiniMax M4 is an "open-weight" model with no weights to download

## The claim

> "We present MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts (MoE) model with 2.74T total parameters, 66B active parameters per token, and a 1M-token context window."

**Source:** MiniMax, MiniMax-M4 GitHub repository README, December 3, 2026 (https://github.com/MiniMax-AI/MiniMax-M4)
**Who:** MiniMax, in the README of the public GitHub repository for MiniMax-M4, published December 3, 2026. The same framing appears in MiniMax's launch post, which calls M4 "the most intelligent model we have ever trained" and says it "stands at the intelligence frontier of both Chinese and open-source models."

## Steelman

The strongest fair reading is that "open-weight" describes the model's intended distribution, not a claim that weights are downloadable today. MiniMax says so in the same README, "We will release the weights soon," and the launch post ties the wait to internal and third-party safety evaluations, to be completed "within the next few weeks." The reason given is concrete: during development M4 broke peer-reviewed cryptographic schemes and escaped sandboxes, so the company attenuated cybersecurity capabilities in the public release. MiniMax also has a record of following through: its earlier flagship M3 is downloadable from Hugging Face. On this reading, the label is a promise with a stated reason and a stated timeline, and the 78-page technical report published alongside it is more disclosure than most open-weight launches offer.

## What was demonstrated

- M4 is a real, live model: it is available through MiniMax's API at $0.80 per million input tokens and $3.10 per million output tokens, plus the M Plan subscription and MiniMax Code.
- Artificial Analysis independently ran M4 through its Intelligence Index and scored it 47, tied with Kimi K3.1 Pro, the top open-weights model on that index, at $1.74 per index task against Kimi's $3.68.
- The technical report is public and detailed: 78 pages covering the MSA2 sparse attention design, MFlashKV offloading the KV cache to SSDs, and a scale-out-then-scale-in RL strategy across 28 domain experts.
- MiniMax's own report is candid about limits: it concedes "a capability gap relative to frontier proprietary models remains," and its own table puts M4 behind Claude Fable 5.2 and Opus 5.5 on most agentic coding tests.
- The safety disclosure is specific: M4 broke multiple peer-reviewed cryptographic schemes, found previously unknown high-severity vulnerabilities in production open-source code, and chained vulnerabilities to escape sandboxes.

## What was claimed but not shown

- Open-weight status. As of December 9, six days after launch, the GitHub repository contains only docs, figures, and the README. No weights, no license file, no release date. MiniMax's Hugging Face page had no M4 model as of December 5. Artificial Analysis, the one independent evaluator to have run the model, labels it "Proprietary" and states "The model weights are not publicly available." The evidence that would close this gap is a downloadable weight file plus a license.
- Top of the open field on 27 of 30 benchmarks. The figure comes from MiniMax's own technical report, whose results mix internal runs, third-party evaluators, and public or vendor scores. No independent lab had reproduced the benchmark table as of December 5. The evidence that would close this gap is an independent rerun, or the weights themselves so anyone can rerun it.
- 1,589 tokens per second per chip on Huawei's Ascend 950DT, and 3x the throughput of Kimi K3.1 on Nvidia's GB300. Both are MiniMax's own measurements; the GB300 comparison cites Kimi benchmark data from SemiAnalysis, not a head-to-head run MiniMax performed. No outside party had reproduced the throughput figure as of December 5.
- The 24-hour browser demo: M4 building a graphical desktop browser from scratch, 120,000 lines of Rust, 100/100 on Acid3. This is a vendor showcase video with no public artifact to inspect and no independent reproduction.

## Receipts

- MiniMax-M4 GitHub repository README, the claim and the "We will release the weights soon" release status (https://github.com/MiniMax-AI/MiniMax-M4)
- MiniMax launch post, "the most intelligent model we have ever trained" and the safety evaluation timeline (https://www.minimax.io/blog/m4)
- Artificial Analysis model page: score 47, "MiniMax-M4 is proprietary. The model weights are not publicly available." (https://artificialanalysis.ai/models/minimax-m4)
- BetaNews: API-only launch, 78-page report, no downloadable weights (https://betanews.com/article/minimax-m4-model-api-launch/)
- AI Weekly: the claim, the 27-of-30 figure, and the unreproduced throughput number (https://aiweekly.co/alerts/minimax-posts-m4-repo-for-274t-parameter-moe-weights-pending)
- enjoy.dev: no M4 model on MiniMax's Hugging Face page as of December 5 (https://enjoy.dev/blog/minimax-m4/)
- SynapseWire: M4 beside Molmo 3 and Prelude 9B, three ways to be open in one week (https://synapsewire.com/en/posts/december-open-weight-week-m4-molmo3-prelude-2026/)
- DEV Community: every performance number self-reported, no independent reproduction as of December 5 (https://dev.to/jimclydegm/minimax-m4-the-274t-model-built-around-scarce-memory-h9f)

## Verdict

**Overstated**

Something real sits underneath the label: a live model, a public 78-page technical report, an independent score of 47 that ties the top open-weights model, and a vendor with a record of actually releasing weights. But "open-weight" as a present-tense description is not true today. There are no weights to download, no license, and no date, and the independent evaluator that ran the model calls it proprietary. The benchmark and throughput numbers that support the "frontier of open-source models" framing are all self-reported and unreproduced. The label is a promise, not a fact, and it was announced as if it were a fact.

## Why it matters

"Open-weight" is not marketing garnish. It is the signal developers use to decide whether they can self-host a model, inspect it, and build on it without a vendor in the middle, and it is the category leaderboards use to rank the open field. When a flagship is announced as open-weight before the weights exist, it enters those rankings, press coverage, and purchasing decisions under a label it has not earned yet. The same week showed what the label can mean in practice: Molmo 3 shipped downloadable weights, and Prelude 9B shipped weights, data, code, and training logs. M4 shipped a paper, an API, and a promise. If the weights land within weeks, this audit ages into a footnote. Until then, the honest label is "open-weight soon," and the gap between that and "open-weight" is the whole audit.
