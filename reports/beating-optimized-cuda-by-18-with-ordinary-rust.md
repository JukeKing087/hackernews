# Beating optimized CUDA by 18% with ordinary Rust

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [solaarphunk](https://news.ycombinator.com/user?id=solaarphunk) |
| **Comments** | [0](https://news.ycombinator.com/item?id=51025260) |
| **Posted** | Wed, 23 Dec 2026 16:29:20 GMT |

## Link
https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/

## Article Preview
VectorWare Dispatches Beating optimized CUDA by 18% with ordinary Rust December 23, 2026 · 16 min read Pedantic mode: Off Rust written for the CPU can be fast on the GPU. We share our first performance results, including safe Rust that beats a state-of-the-art CUDA library. At VectorWare , we are building the first GPU-native software company . For the past year we have been building the infrastructure that makes this possible. We are excited to start sharing more of that work and the results we are seeing. Fast code on the CPU The advice for making a program fast on a modern CPU is well known: Use as many threads as possible. A modern CPU has dozens of cores. A program with fewer threads than cores leaves the rest idle. Fast programs split their work into enough independent pieces to keep every core busy. Use as much SIMD as possible. Each core also has vector units that can add, multiply, or compare several values with a single instruction. Code that works on one value at a time uses

---
_Auto-generated · Wed, 23 Dec 2026 16:31:36 GMT_
