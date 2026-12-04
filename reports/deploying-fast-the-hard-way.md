# Deploying Fast, the Hard Way

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [shayonj](https://news.ycombinator.com/user?id=shayonj) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50765098) |
| **Posted** | Fri, 04 Dec 2026 18:49:38 GMT |

## Link
https://notebook.tines.com/writing/deploying-fast-the-hard-way/

## Article Preview
Deploying fast, the hard way · Notebook Notebook Deploying fast, the hard way Avoid the easy way Optimize for the best case Inhabit your data Some things that worked for us The hard way gets easier Deploying fast, the hard way. Our learnings from 3x-ing deploy speed. December 4, 2026 · Stephen O’Brien Field notes 3B is a sophisticated application. It contains a lot of systems code, primarily in Rust, to power our custom compute, storage, and networking runtime that millions of executions every day rely upon. It has an ambitious frontend, powered by Zero and dedicated backend services. It deploys to many global regions, from the US to Europe to Australasia, and a variety of multi-tenant and dedicated stacks in each of those regions. Our target for a median deploy is 5 minutes . The clock starts with a workflow triggered by pressing merge, running right through to the last service being healthy on the last host in the last region. During that time we need to compile binaries, build Docke

---
_Auto-generated · Fri, 04 Dec 2026 18:51:50 GMT_
