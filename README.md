# pqshift

Small hybrid post-quantum fixes for TLS and SSH, each with a handshake test as proof.

**What a fix does**
- Turns on hybrid key exchange: `X25519MLKEM768` for TLS, `mlkem768x25519-sha256` for SSH.
- Keeps classical key exchange as the fallback, so older clients and servers still connect.
- Adds a test that runs real handshakes and checks both cases.

**Recent work**
- bex: [reported](https://github.com/bex-co/bex/issues/507) that the SSH gateway did not offer mlkem768x25519-sha256. The team added it in [2d1be65](https://github.com/bex-co/bex/commit/2d1be65dbfe2084e17411baab62a93394c75eec0) and checked it on production.
- Flagr: [reported](https://github.com/openflagr/flagr/issues/831) that the generated HTTPS server pinned TLS to P-256. The maintainer regenerated it without the pin in [#832](https://github.com/openflagr/flagr/pull/832), merged the next day.
- DietPi: [reported](https://github.com/MichaIng/DietPi/issues/8554) that the packaged HAProxy config blocked hybrid key exchange on Debian 13. Fixed the same day in [eeccb21](https://github.com/MichaIng/DietPi/commit/eeccb217b422c3a19a7bf0a024d26a352d9f4050).
- Beszel: the team invited our [PR #3055](https://github.com/henrygd/beszel/pull/3055), which makes hub-to-agent SSH prefer mlkem768x25519-sha256. Merged.
- ORAS: our [PR #2532](https://github.com/oras-project/oras/pull/2532) adds `--tls-key-exchange`, including ML-KEM-1024 for CNSA 2.0. Merged.
- agentrq: [reported](https://github.com/agentrq/agentrq/issues/1895) that the server's curve list blocked hybrid key exchange. Fixed the same day in [#1901](https://github.com/agentrq/agentrq/pull/1901).
- Fleet: the team invited our [PR #61139](https://github.com/fleetdm/fleet/pull/61139), which adds X25519MLKEM768 and SecP384r1MLKEM1024 to Fleet server's TLS profiles. Merged.
- remark42: [reported](https://github.com/umputun/remark42/issues/2576) that SSL mode never offered ML-KEM. The maintainers fixed it in [#2579](https://github.com/umputun/remark42/pull/2579).
- Velociraptor: [reported](https://github.com/Velocidex/velociraptor/issues/5201) that the server's curve list turned off hybrid key exchange. Fixed in [#5222](https://github.com/Velocidex/velociraptor/pull/5222).
- Vald: [reported](https://github.com/vdaas/vald/issues/3680) that the default TLS curve list blocked hybrid key exchange. Fixed in [#3683](https://github.com/vdaas/vald/pull/3683).

**How we work with open-source projects**
- We open an issue first and send a PR only if the maintainers want one.
- We follow each project's contributing guide and AI policy.
- Patches are written with AI assistance and reviewed by a person before we post them. We say so every time.

**Links**
- Website: [pqshift.dev](https://pqshift.dev)
- Is your site post-quantum? [Free check](https://pqshift.dev/check)
- GitHub App: [github.com/apps/pqshift](https://github.com/apps/pqshift)
- How we handle your code and data: [pqshift.dev/security](https://pqshift.dev/security)
