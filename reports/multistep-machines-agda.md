# Multistep Machines (Agda)

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [solomonb](https://news.ycombinator.com/user?id=solomonb) |
| **Comments** | [0](https://news.ycombinator.com/item?id=51128082) |
| **Posted** | Thu, 31 Dec 2026 03:08:57 GMT |

## Link
https://blog.cofree.coffee/2026-12-30-multistep-machines/

## Article Preview
Multistep Machines SOLOMON'S BLOG functional programming, permaculture, math Multistep Machines In Poly we encode a Moore machine as a lens S y^ S ⇒ O y^ I . This encodes one step. To turn the crank and run the Moore we might write a function that extracts the getter and setter from the lens and then calls them on a series of inputs and the initial state. step-moore : ∀{ S I O : Type } → I → S → S y^ S ⇒ O y^ I → ( O × S ) step-moore i s moore = moore . map-base s , moore . map-fiber s i But is there a way to get many steps out of a Moore machine using only the structures of Poly? The answer is yes using the ◁ monoidal product to compose polynomials together. NOTE: A literate Agda file is available here . The _◁_ monoidal product _ ◁&#39; _ : Poly → Poly → Poly ( P ◁&#39; Q ) . Base = Σ[ p-base ∈ P . Base ] ( P . Fiber p-base → Q . Base ) ( P ◁&#39; Q ) . Fiber ( pbase , f ) = Σ[ pfib ∈ P . Fiber pbase ] Q . Fiber ( f pfib ) _◁_ says "given a position in P, take a direction from that p

---
_Auto-generated · Thu, 31 Dec 2026 03:22:58 GMT_
