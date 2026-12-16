# From Shared Postgres Outages to <270ms ML Streaming

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [paguasmar](https://news.ycombinator.com/user?id=paguasmar) |
| **Comments** | [1](https://news.ycombinator.com/item?id=50926976) |
| **Posted** | Wed, 16 Dec 2026 22:09:46 GMT |

## Link
https://datanautical.com/case-studies/zero-db-streaming-ml.html

## Article Preview
Pedro Aguas Marques | From Shared-DB Outages to &lt;270ms ML Streaming Pedro Aguas Marques Case Studies LinkedIn GitHub From Shared-DB Outages to Rebuilding a Disabled ML Service with Isolated Streaming Pedro Aguas Marques TL;DR Problem : An ML service detecting unlinked bank accounts for ~40K ineligible signups/month was hammering a shared Postgres replica, degrading other services, and hitting 28s p95. Solution : Isolated streaming feature pipeline One shared end-to-end dashboard across Backend and ML Fast indexed SELECTs monitored instead of a second stream Impact : &lt;270ms p95 inference latency (down from 28s) ~3s p95 end-to-end latency (&lt;6s SLA) 0 heavy Postgres queries (down from ~180K/day) We built an ML service that detects unlinked bank accounts for ~40K ineligible signups/month, helping them qualify for a $300M+ ARR product. Under load, it hammered a shared Postgres replica and hit 28s p95. Here’s how I rebuilt it on isolated streaming to reach &lt;270ms. The Problem: A 

---
_Auto-generated · Wed, 16 Dec 2026 22:12:49 GMT_
