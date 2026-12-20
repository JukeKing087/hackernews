# Stop paying for your field names

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [loraxclient](https://news.ycombinator.com/user?id=loraxclient) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50979827) |
| **Posted** | Sun, 20 Dec 2026 18:17:51 GMT |

## Link
https://eng.finchlegal.com/blog/minify-structured-outputs

## Article Preview
Stop paying for your field names — Finch Engineering Skip to content ENGINEERING Finch Blog Careers December 18, 2026 · 1 min read · Dean Keinan Stop paying for your field names If you&#x27;re requesting N&gt;1 of the same structured output from your inference provider, you can save a couple beans (ex: ~20% savings in output tokens ) by minifying your output schema. ~20% savings was measured from evaluating plausible workloads. In practice it&#x27;s: output tokens saved = cardinality of structured outputs ( N ) × tokens in your property names Which can get pretty big! See results below. Contents Try it Results Next Contents Try it Results Next For example, say you&#x27;re trying to extract bank transactions from a monthly statement PDF, and provide your model with a schema for transactions: Before After class Transaction ( BaseModel ): posting_date : date merchant_name : str amount_usd : float = Field( description = &#x27;Negative for debits&#x27; ) spending_category : Literal[ ... ] i

---
_Auto-generated · Sun, 20 Dec 2026 18:19:52 GMT_
