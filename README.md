# pqshift

Small hybrid post-quantum fixes for TLS and SSH, each with a handshake test as proof.

**What a fix does**
- Turns on hybrid key exchange: `X25519MLKEM768` for TLS, `mlkem768x25519-sha256` for SSH.
- Keeps classical key exchange as the fallback, so older clients and servers still connect.
- Adds a test that runs real handshakes and checks both cases.

**Recent work**
- remark42: [reported](https://github.com/umputun/remark42/issues/2576) that SSL mode never offered ML-KEM. The maintainers fixed it in [#2579](https://github.com/umputun/remark42/pull/2579).
- Fleet: [PR #61139](https://github.com/fleetdm/fleet/pull/61139) adds hybrid key exchange to the server. Under review.

**How we work with open-source projects**
- We open an issue first and send a PR only if the maintainers want one.
- We follow each project's contributing guide and AI policy.
- Patches are written with AI assistance and reviewed by a person before we post them. We say so every time.

**Links**
- Website: [pqshift.dev](https://pqshift.dev)
- Is your site post-quantum? [Free check](https://pqshift.dev/check)
- GitHub App: [github.com/apps/pqshift](https://github.com/apps/pqshift)
- How we handle your code and data: [pqshift.dev/security](https://pqshift.dev/security)
