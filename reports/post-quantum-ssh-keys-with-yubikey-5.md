# Post-quantum SSH keys with Yubikey 5

| Field | Value |
|---|---|
| **Score** | 1 |
| **Author** | [shintoist](https://news.ycombinator.com/user?id=shintoist) |
| **Comments** | [0](https://news.ycombinator.com/item?id=51116819) |
| **Posted** | Wed, 30 Dec 2026 09:54:30 GMT |

## Link
https://jola.dev/posts/post-quantum-ssh-keys-with-yubikey

## Article Preview
Post-quantum SSH keys with Yubikey | jola.dev jola.dev Home About Blog Newsletter Projects Talks Home About Blog Newsletter Projects Talks Post-quantum SSH keys with Yubikey December 27, 2026 6 min read ssh post-quantum yubikey tangled I’ve previously written about moving my SSH keys off disk, using Bitwarden, but unfortunately Bitwarden does not yet support the post-quantum or the so called hybrid keys that the security conscious are moving towards now that the NSA published their advisory and NIST has changed its recommendations around the common p256 based keys. Since a lot of infrastructure and tooling is not ready for this switch, this blog post uses a mix of key types where they're all better than the incredibly common P-256-based ED25519 , but they're not all post-quantum. It was a weird realization that the old-fashioned RSA 4096 key that I’ve had for a long time now somehow overnight became the most secure key I’ve got, just from its sheer size. Funny how things turn out. Anyw

---
_Auto-generated · Wed, 30 Dec 2026 10:07:30 GMT_
