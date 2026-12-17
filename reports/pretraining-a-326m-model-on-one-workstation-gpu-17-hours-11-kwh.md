# Pretraining a 326M model on one workstation GPU: 17 hours, 11 kWh

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [tokenwatt](https://news.ycombinator.com/user?id=tokenwatt) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50944338) |
| **Posted** | Thu, 17 Dec 2026 23:07:10 GMT |

## Link
https://www.tokenwatt.io/blog/pretraining-326m-model-one-workstation-gpu.html

## Article Preview
Pretraining a 326M LLM From Scratch on One RTX PRO 6000: Time, Energy, Benchmarks Skip to content TokenWatt Studio Product Methodology Reports Blog GPU prices Calculator Node evaluation Try Studio free ← Lab notes Pretraining a 326M model on one workstation GPU: 17 hours, 11 kWh, GPT-2 Medium&#x27;s scores We pretrained a 326M-parameter language model from scratch with Lyra&#x27;s open recipe (Apache-2.0), unchanged, on one RTX PRO 6000 Workstation Edition: 6.4B tokens of FineWeb-Edu and Cosmopedia in 17.3 hours, 10.20 kWh of GPU board energy plus 1.15 kWh of CPU package energy. Zero-shot, with an evaluator that matches lm-evaluation-harness to four decimals, it ties GPT-2 Medium on HellaSwag (39.6% vs 39.4%) and PIQA (66.1% vs 66.4%) and beats it on ARC-Easy (49.4% vs 43.6%). Pythia-410M, trained on 47 times more tokens, lands in the same place. SmolLM2-360M, trained on 4 trillion tokens, is 6 to 19 points ahead. Three silent data issues are worth checking in any similar run. 2026-12-

---
_Auto-generated · Thu, 17 Dec 2026 23:08:45 GMT_
