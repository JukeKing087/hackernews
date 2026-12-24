# Everyone Is Sandboxing Agents Backwards

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [contrahax](https://news.ycombinator.com/user?id=contrahax) |
| **Comments** | [0](https://news.ycombinator.com/item?id=51031715) |
| **Posted** | Thu, 24 Dec 2026 01:27:58 GMT |

## Link
https://contra.io/blog/agent-sandboxing-network-first/

## Article Preview
Everyone Is Sandboxing Agents Backwards — contra ← blog Dec 23, 2026 · 10 min read Everyone Is Sandboxing Agents Backwards Filesystem sandboxes leak, especially on macOS. Kill the exfiltration path first with L4 allowlists, L7 inspection, and network profiles. security macos agents networking On this page Why filesystem-first sandboxing is Sisyphus Put the main wall on network policy Layer 1: Default-deny L4 with proxy-owned DNS Layer 2: L7 verbs, path scoping, and local classifiers Layer 3: Credential swapping Behavioral profiles and MCP declarations Why network sandboxing and steering are hard “I will just refuse to use macOS” Why process-tree tracing breaks What works today: nono.sh, gVisor, microVMs, and Cilium Better OS primitives and how to deploy now ◆ Disclaimer I worked on sandboxing at Apple for a good chunk of this year before leaving after roughly two and a half years there. Everything here reflects my personal views only, not those of my former employer. It is based solely

---
_Auto-generated · Thu, 24 Dec 2026 01:43:11 GMT_
