# Lua as a Query Language

| Field | Value |
|---|---|
| **Score** | 3 |
| **Author** | [remywang](https://news.ycombinator.com/user?id=remywang) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50683565) |
| **Posted** | Sun, 29 Nov 2026 00:09:06 GMT |

## Link
https://remy.wang/blog/lua-ql.html

## Article Preview
lua-ql Lua as a Query Language Somehow I developed an allergy to writing parsers, so severe that I made up an entire query language (called Prela ) just to avoid having to parse SQL. Prela itself turned out to be very nice, but there is one problem: it's not really a query langauge. It's just a bunch of Rust types and methods that give the feel of a query language. On one hand that's very convinient, because it means all the tooling built for Rust, including type checking, syntax highlighting, go-to-definition, etc., all work for Prela immediately. On the other hand, every query is compiled by rustc which usually takes even more time than executing the query itself... That's fine if the same query is meant to run again and again, but would be too much overhead for ad hoc queries. So how do we support dynamic Prela queries? The right thing to do is probably just design a syntax and write a parser, but again I'm allergic. Also, DB queries are basically little programs embedded within the

---
_Auto-generated · Sun, 29 Nov 2026 00:33:47 GMT_
