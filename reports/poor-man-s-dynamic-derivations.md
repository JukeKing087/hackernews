# Poor Man's Dynamic Derivations

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [meysamazad](https://news.ycombinator.com/user?id=meysamazad) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50887800) |
| **Posted** | Mon, 14 Dec 2026 10:00:56 GMT |

## Link
https://fzakaria.com/2026/12/12/poor-mans-dynamic-derivations

## Article Preview
Poor man’s dynamic derivations | Farid Zakaria’s Blog Skip to content Farid Zakaria 2026-12-12 &middot; 12 min read Poor man's dynamic derivations Traditional Nix is all about derivations: pure functions from inputs to outputs. We refer to such systems as Applicative build systems, following the Build Systems à la Carte paper : you can compose derivations, but you cannot have the structure of the build graph depend on the results of builds. 1 1 &nbsp;Technically the paper classifies Nix as a Monadic build system with import-from-derivation, but in practice it behaves as an Applicative build system since Nixpkgs disables that feature. What if you need the build graph to depend on the results of running a program? What if we want a Monadic build system, where the structure of the build graph can be determined dynamically? The new experimental dynamic derivations feature allows the structure of the build graph to depend on the results of running a program. If I don’t want to wait for that

---
_Auto-generated · Mon, 14 Dec 2026 10:09:41 GMT_
