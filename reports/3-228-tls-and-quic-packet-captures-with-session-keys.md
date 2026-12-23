# 3,228 TLS and QUIC packet captures with session keys

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [antedwards](https://news.ycombinator.com/user?id=antedwards) |
| **Comments** | [0](https://news.ycombinator.com/item?id=51025219) |
| **Posted** | Wed, 23 Dec 2026 16:26:42 GMT |

## Link
https://shorenet.co.uk/blog/tls-quic-packet-captures-with-session-keys/

## Article Preview
3,228 TLS and QUIC packet captures with session keys | Shorenet SHORE NET Developers Evidence AI Assurance Research Blog Company Menu Developers Evidence AI Assurance Research Blog Company &larr; Blog 3,228&nbsp;TLS and QUIC packet captures with session&nbsp;keys 23 December 2026 &middot; Shorenet &middot; Technical Take three builds of curl 8.24.0. Give them the same command-line options and connect them to the same server. One sends a ClientHello with 30 cipher suite entries. Another sends 27. The third sends 109, yet its ClientHello is less than a third of the size of the first. Amongst other build choices, the three use different TLS libraries. Whilst developing network analysis software at Shorenet, we’ve spent quite a bit of time looking at differences like these. It’s hard to find packet captures where you know exactly what generated the traffic, how the client was built, which libraries it used and how it was configured. Finding PCAP files with TLS session keys is harder still.

---
_Auto-generated · Wed, 23 Dec 2026 16:31:38 GMT_
