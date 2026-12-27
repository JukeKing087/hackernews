# Skipping macOS in CI

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [lumpa](https://news.ycombinator.com/user?id=lumpa) |
| **Comments** | [0](https://news.ycombinator.com/item?id=51077993) |
| **Posted** | Sun, 27 Dec 2026 20:42:10 GMT |

## Link
https://nedbatchelder.com/blog/202612/skipping_macos_in_ci

## Article Preview
Skipping macOS in CI | Ned Batchelder Ned &nbsp; Bat chelder &#xb7;&#xb7; Blog · Text · Code &#xb7;&#xb7; BLM &nbsp; &nbsp; &nbsp; Skipping macOS in CI Sunday 27 December 2026 Some advanced techniques for fine-tuning how tests are run and coverage is measured. Recently GitHub&#8217;s continuous integration (CI) has been annoying: macOS jobs wait forever and then are cancelled because there aren&#8217;t enough runners available. Every pull request required me to click &#8220;Re-run failed jobs&#8221; a few times before all the macOS jobs completed. On top of the other current aggravations , this felt like an insulting waste of time and attention. My code rarely fails for Mac-specific reasons, and I use a Mac locally, so I&#8217;d likely find out about those problems anyway. To streamline merges I decided to disable Mac jobs in CI. But at the same time, I wanted to be as cautious as possible. So instead of turning off Mac jobs completely, I skipped them for pull requests, and kept them f

---
_Auto-generated · Sun, 27 Dec 2026 20:58:47 GMT_
