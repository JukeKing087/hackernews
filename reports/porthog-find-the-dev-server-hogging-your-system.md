# Porthog: Find the dev server hogging your system

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [handfuloflight](https://news.ycombinator.com/user?id=handfuloflight) |
| **Comments** | [0](https://news.ycombinator.com/item?id=51142999) |
| **Posted** | Fri, 01 Jan 2027 04:47:07 GMT |

## Link
https://porthog.dev/

## Article Preview
Porthog: find the dev server hogging your system Porthog Changelog GitHub Find the dev server hogging your system Porthog is a command that shows every localhost port, what runs on it and how much memory it takes. Copy command Copied Failed 3000 Next.js 1.1 GB 5173 Vite 412 MB 6379 Redis 186 MB 8787 Wrangler 141 MB 5000 ControlCenter 41 MB An example system. The bigger the block, the more memory it takes. One command for each question Pick a question to see what Porthog answers. What takes my memory? What takes my memory? porthog What runs on port 3000? What runs on port 3000? porthog 3000 Can I see it in a browser? Can I see it in a browser? porthog ui $ porthog PORT MEMORY CPU UPTIME PID PROCESS PROJECT 3000 1.1 GB 38.4% 2h 14m 30256 Next.js storefront 5173 412 MB 2.1% 3h 13m 27114 Vite admin 6379 186 MB 0.4% 3d 4h 902 Redis 8787, 9229 141 MB 0.1% 41m 41020 Wrangler webhooks 5000, 7000 41 MB 0.0% 3d 4h 674 ControlCenter 7 ports in 5 processes, 1.9 GB $ porthog 3000 http://localhost:3

---
_Auto-generated · Fri, 01 Jan 2027 04:57:49 GMT_
