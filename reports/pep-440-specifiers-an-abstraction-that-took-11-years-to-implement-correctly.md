# PEP 440 Specifiers: An abstraction that took > 11 years to implement correctly

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [rbanffy](https://news.ycombinator.com/user?id=rbanffy) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50979648) |
| **Posted** | Sun, 20 Dec 2026 18:02:07 GMT |

## Link
https://notatallshaw.dev/specifiers/

## Article Preview
PEP 440 Specifiers: A messy abstraction that took &gt; 11 years to implement correctly - notatallshaw Skip to content notatallshaw Blog About Feed PEP 440 Specifiers: A messy abstraction that took &gt; 11 years to implement correctly December 8, 2026 In 2013, after the collapse of trying to put Distutils2 (then named packaging 1 ) into the Python standard library, some brave souls took on improving interoperability in Python packaging. This led to many PEPs . While not a perfect process, I truly believe it made the packaging ecosystem consistent enough for tools like uv to come along. With that said, let me complain about version specifiers from PEP 440 2 . Take pandas &gt;1.0, &lt;2.0 . You might think that means "any pandas version greater than 1.0 and less than 2.0". You'd be wrong. Let's go over what a version is first: PEP 440 Versions - Complex but fine During the olden times 3 , pkg_resources.parse_version accepted any string as a version. After earlier attempts to standardise v

---
_Auto-generated · Sun, 20 Dec 2026 18:20:02 GMT_
