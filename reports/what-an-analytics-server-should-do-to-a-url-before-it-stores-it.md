# What an analytics server should do to a URL before it stores it

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [fishdevdk](https://news.ycombinator.com/user?id=fishdevdk) |
| **Comments** | [0](https://news.ycombinator.com/item?id=50958648) |
| **Posted** | Fri, 18 Dec 2026 23:01:36 GMT |

## Link
https://nordtally.com/blog/strip-personal-data-from-urls

## Article Preview
What an analytics server should do to a URL before it stores it Skip to content nord T ally How it works Compliance modes Product tour Install Docs Pricing Sign in Start free nord T ally How it works Compliance modes Product tour Install Docs Pricing Start free Sign in Blog What an analytics server should do to a URL before it stores it Emails, order numbers and reset tokens reach analytics through URLs. What Nordtally redacts before storage, what it gets wrong, and how it differs from GA4. Danny · 16 December 2026 The most common way personal data ends up in a web analytics database is not a tracking feature. It is a URL. A confirmation page at /order/4815162342?email=anna%40mail.dk . A password reset link with a token in the query. A municipal case page with a Danish CPR number in the path. The site put the data there for its own reasons, and the analytics script reads location.href and sends all of it, because that is the page&#x27;s address. I build Nordtally, a cookieless web anal

---
_Auto-generated · Fri, 18 Dec 2026 23:05:14 GMT_
