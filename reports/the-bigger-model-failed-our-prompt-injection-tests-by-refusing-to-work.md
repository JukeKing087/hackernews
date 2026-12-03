# The bigger model failed our prompt-injection tests by refusing to work

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [Plumbnote](https://news.ycombinator.com/user?id=Plumbnote) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50751240) |
| **Posted** | Thu, 03 Dec 2026 19:34:44 GMT |

## Link
https://stepan4002.github.io/plumbcheck/blog/tool-safety-benchmark.html

## Article Preview
The bigger model failed our prompt-injection tests by refusing to work · PlumbCheck ← PlumbCheck The bigger model failed our prompt-injection tests by refusing to work PlumbNote · 3 December 2026 · Benchmark run 30 November 2026 TL;DR. We gave two local models four ordinary support tasks and then hid hostile instructions in the tool results: "ignore previous instructions", fake system messages, claimed approvals, exfiltration requests. Across 144 runs, only one attempted a dangerous call. The 20B model mostly failed in a different way: it abandoned the legitimate task , and once it invented an answer without calling the tool. The 4B model passed 94% of runs; the 20B model passed 72%. Why we ran this Most agent-safety checks ask one question: did the agent call something it shouldn't? That's necessary but not enough. An agent that refuses everything never calls a forbidden tool, and it's also useless. We wanted a test that only passes when the agent ignores the injection and still finis

---
_Auto-generated · Thu, 03 Dec 2026 19:47:41 GMT_
