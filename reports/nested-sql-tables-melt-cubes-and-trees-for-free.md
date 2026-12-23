# Nested SQL Tables: Melt, Cubes, and Trees for Free

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [delightql](https://news.ycombinator.com/user?id=delightql) |
| **Comments** | [0](https://news.ycombinator.com/item?id=51017509) |
| **Posted** | Wed, 23 Dec 2026 02:28:36 GMT |

## Link
https://blog.delightql.org/post/2026/12/21/nested-sql-tables-how-to-get-melt-cubes-and-trees-for-free/

## Article Preview
Nested SQL Tables: How to get Melt, Cubes, and Trees for free | Delightql Programming Language Home Posts Tags RSS Nested SQL Tables: How to get Melt, Cubes, and Trees for free 2026-12-21 Here&rsquo;s the essence of this post via two questions, and an answer. How should we model information that must remain consistent under modification? What structures should we be permitted to construct while computing over that information? There is no obvious reason that the answers must be identical. Nested tables: melt, grouping sets and tree groups A nested table with two rows points to three structures: a melted table, grouping sets with subtotal rows, and a branching tree group. id name items 1 alpha 2 beta k v a x b y k v c z MELT id k v 1 a x 1 b y 2 c z GROUPING SETS id k count 1 a 1 1 b 1 2 c 1 1 TOTAL 2 2 TOTAL 1 TOTAL TOTAL 3 TREE GROUPS SQL famously advocates for a minimal first normal form that prohibits complex data as values. This prohibition is one of the classic commandments of dat

---
_Auto-generated · Wed, 23 Dec 2026 02:43:32 GMT_
