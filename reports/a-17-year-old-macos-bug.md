# A 17 year old macOS bug

| Field | Value |
|---|---|
| **Score** | 2 |
| **Author** | [todsacerdoti](https://news.ycombinator.com/user?id=todsacerdoti) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50979750) |
| **Posted** | Sun, 20 Dec 2026 18:11:16 GMT |

## Link
https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug

## Article Preview
A 17 year old macOS bug ENOSUCHBLOG Programming, philosophy, pedaling. Home Tags Series Favorites Archive Main Site TILs A 17 year old macOS bug Dec 20, 2026 &nbsp; &nbsp; Tags: c , programming , reverse-engineering &nbsp; &nbsp; This is a short writeup of a bug that my colleague Konsti hit recently. As far as I can tell, it’s been lurking in macOS since 2009 (or 2001, depending on how you count). TL;DR : There’s a 17 year old bug in macOS’s install -C that can make pre-existing HFS-compressed files appear empty when they aren’t. More generally, copying or clearing file flags with APIs like chflags(2) and fchflags(2) can result in transparently compressed files appearing empty. Background # To understand how this bug manifested, we first need to go on a bit of a detour. If you don’t care at all about eMudhra or macOS’s unique 1 decision to have two separate trust stores, you can skip right to the failure . In my day job I work on uv , along with the rest of Astral ’s toolchain. My role

---
_Auto-generated · Sun, 20 Dec 2026 18:20:01 GMT_
