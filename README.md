# pqshift

We send small hybrid post-quantum fixes for TLS and SSH, and each one comes with handshake proof.

**What a fix looks like**
- It adds the hybrid key exchange: `X25519MLKEM768` for TLS, `mlkem768x25519-sha256` for SSH.
- Classical key exchange stays as the fallback, so older clients and servers keep working.
- It ships with a test that runs real handshakes. The test shows the hybrid group is negotiated and that classical-only peers still connect.

**How we work with open-source projects**
- We comment on the issue first, and only open a PR if the maintainers want one.
- We follow each project's contributing guide and AI policy.
- Patches are prepared with AI assistance and reviewed by a person before we post them. We say so every time.

**Links**
- Website: [pqshift.dev](https://pqshift.dev)
- Is your site post-quantum? [Free check](https://pqshift.dev/check)
- GitHub App: [github.com/apps/pqshift](https://github.com/apps/pqshift)
- How we handle your code and data: [pqshift.dev/security](https://pqshift.dev/security)
