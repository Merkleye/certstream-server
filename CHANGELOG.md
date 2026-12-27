## [1.0.2](https://github.com/Merkleye/certstream-server/compare/v1.0.1...v1.0.2) (2026-12-27)

### Bug Fixes

* **ct:** publish leaf certificates the parser rejects, with parse_error ([#7](https://github.com/Merkleye/certstream-server/issues/7)) ([72fdcf4](https://github.com/Merkleye/certstream-server/commit/72fdcf45a89d07fb91ad019042a033a3e5d745da))



## Container Image

- `docker pull ghcr.io/merkleye/certstream-server:v1.0.2` — this exact release
- `docker pull ghcr.io/merkleye/certstream-server:v1` — newest 1.x
- `docker pull ghcr.io/merkleye/certstream-server:latest` — newest release

[Package page](https://github.com/merkleye/certstream-server/pkgs/container/certstream-server)

## [1.0.1](https://github.com/Merkleye/certstream-server/compare/v1.0.0...v1.0.1) (2026-12-20)

### Bug Fixes

* **release:** drop the SBOM asset label that aborted publish ([#6](https://github.com/Merkleye/certstream-server/issues/6)) ([6100b32](https://github.com/Merkleye/certstream-server/commit/6100b32a901127cc4ef07a0893714513d250fc25))



## Container Image

- `docker pull ghcr.io/merkleye/certstream-server:v1.0.1` — this exact release
- `docker pull ghcr.io/merkleye/certstream-server:v1` — newest 1.x
- `docker pull ghcr.io/merkleye/certstream-server:latest` — newest release

[Package page](https://github.com/merkleye/certstream-server/pkgs/container/certstream-server)

## 1.0.0 (2026-12-20)

### Features

* bandwidth optimization, stream control, Chrome-trusted log list ([d37e0b4](https://github.com/Merkleye/certstream-server/commit/d37e0b41320c525092f6689723d24c17d77d9919))
* **config:** fetch DigiCert and Microsec over HTTP/1.1 by default ([9a97f84](https://github.com/Merkleye/certstream-server/commit/9a97f8443c915bc5a71185d8fd5d89c9c3f840a6))
* **config:** hold Cloudflare to 125 ms between requests by default ([41b61a8](https://github.com/Merkleye/certstream-server/commit/41b61a8d56222de6792aa060a2a303e782efa37d))
* **config:** set per-operator request intervals from the environment ([b9a9aae](https://github.com/Merkleye/certstream-server/commit/b9a9aae739d37f087e74f0e546438b786d5f3211))
* **ct:** add opt-in bound on how far a watcher may stay behind ([a4f9051](https://github.com/Merkleye/certstream-server/commit/a4f90513983533947f5010cd4accde0d1659041d))
* **ct:** count requests started per operator ([38c0444](https://github.com/Merkleye/certstream-server/commit/38c044492f9f816a2e4de41929d9d9568a0c7edd))
* **ct:** hold the newest partial tile back and idle up to 15 s ([2eb158e](https://github.com/Merkleye/certstream-server/commit/2eb158ec0735108be86064e06398d392469c9a54))
* **ct:** let operators and single logs be excluded ([a29e9d3](https://github.com/Merkleye/certstream-server/commit/a29e9d3856479c99f214c58eb99c69ed60d7d052))
* **ct:** let the per-operator request interval follow 429 answers ([2282b4f](https://github.com/Merkleye/certstream-server/commit/2282b4f081e98c0f7640cd3c162ad4a69d8de4f7))
* publish under the Merkleye org with Merkleye's own CI/CD pipeline ([#2](https://github.com/Merkleye/certstream-server/issues/2)) ([9cd7190](https://github.com/Merkleye/certstream-server/commit/9cd71902e7ab6a70641af39955a757627b3d384c)), references [merkleye/merkleye#40](https://github.com/merkleye/merkleye/issues/40)
* **server:** find the client address behind a reverse proxy ([3fb0bfe](https://github.com/Merkleye/certstream-server/commit/3fb0bfe4fe6959dee72f93c3906ff8dc14ab3faf))
* **site:** add public API page with live usage ([44f4250](https://github.com/Merkleye/certstream-server/commit/44f42501965c278f14bd2724c22288b459dd75c3))
* **site:** add the new logo and favicon ([0280854](https://github.com/Merkleye/certstream-server/commit/0280854fb6f8bbf622e58a0587c12ea56736882b))
* **site:** make domains-only the default public stream ([2c8edf3](https://github.com/Merkleye/certstream-server/commit/2c8edf3dcb9f83f9632ce1a83cb3c06225f35b9f))
* **site:** rebuild the public API page as the free CertStream API landing page ([b97eb3f](https://github.com/Merkleye/certstream-server/commit/b97eb3f4dd0120c8baf95efe6b7877ab9530b993))
* **site:** show only star and image pull counts ([8c2bda0](https://github.com/Merkleye/certstream-server/commit/8c2bda00b1eaebedb8fc6c151a9f6dc37ebce266))
* **tls:** reload the certificate when its files change ([57d2a0f](https://github.com/Merkleye/certstream-server/commit/57d2a0f13df887f076bb7c6bbdee53b81cce9f1b))
* **websocket:** cap an account's open streams from proxy headers ([7fd8f7f](https://github.com/Merkleye/certstream-server/commit/7fd8f7f2ac55567b164d2c62f44854af21c8b54b))
* **websocket:** share one permessage-deflate stream across subscribers ([3aa94be](https://github.com/Merkleye/certstream-server/commit/3aa94be137e24d70f1644279f0dce8fe43242b09))

### Bug Fixes

* **catalog:** do not retire a running watcher because its log failed the probe ([a142f69](https://github.com/Merkleye/certstream-server/commit/a142f691c6624f7c6b1db5e00934acc17a04ab41))
* **catalog:** keep log list entries that have no description ([22b5495](https://github.com/Merkleye/certstream-server/commit/22b54958e83b7e167b810d917552a3c2c80e5088))
* **ct:** align get-entries requests to the page boundary of the log ([4355a7c](https://github.com/Merkleye/certstream-server/commit/4355a7c9e7fb7defaee2b15e43b8b5e8570903a8))
* **ct:** cap the catch-up delay by the time spent behind the head ([0787449](https://github.com/Merkleye/certstream-server/commit/0787449a48cecff78229ce9d54b8009728ab227f))
* **ct:** clear the time behind whenever a poll finds the watcher caught up ([b8271b8](https://github.com/Merkleye/certstream-server/commit/b8271b850948ceb5db478cce6f7f769d26ef3c36))
* **ct:** keep 429 answers out of the circuit breaker ([2271c15](https://github.com/Merkleye/certstream-server/commit/2271c15e7cdde16071512c28aa2688ddb4a55c40))
* **ct:** let the get-entries window grow back during a long catch-up ([efe9498](https://github.com/Merkleye/certstream-server/commit/efe9498e1117edc6a11f5f7a7d06e587fed20af7))
* **ct:** read Retry-After dates and wait 5 s when a 429 gives no hint ([5304a03](https://github.com/Merkleye/certstream-server/commit/5304a0353824a7dcaa61a86467cd59a9ffc0beef))
* **ct:** read up to an older head instead of refusing to advance ([a42d586](https://github.com/Merkleye/certstream-server/commit/a42d586bf76ffd2ff8874ce5ee0b8f22874cba48))
* **ct:** send the project URL in the default User-Agent ([09362e5](https://github.com/Merkleye/certstream-server/commit/09362e5cb9a0126cffe0df272e52e85efe6b28d9))
* **ct:** slow an operator down only when a quarter of its answers are 429 ([a76b21f](https://github.com/Merkleye/certstream-server/commit/a76b21f10e65819835610187ac332ce4789c7ee9))
* **ct:** stop skipping entries a late tree head makes look old ([1c134a0](https://github.com/Merkleye/certstream-server/commit/1c134a0124eac16f92ebec2b6068f47d5fb2d461))
* **ct:** time recovery from the last 429 and age out old answers ([6681110](https://github.com/Merkleye/certstream-server/commit/6681110b2250e85d32c17fc2aaabb42738daae5d))
* **ct:** wait one poll interval after an RFC 6962 watcher catches up ([7c1dbc5](https://github.com/Merkleye/certstream-server/commit/7c1dbc5aee7cdd22456879ef293c6f3dff1910e6))
* **deps:** pick up the h2 and rustls security fixes ([4194571](https://github.com/Merkleye/certstream-server/commit/41945716215ad5c6c1be6003a16bc74215c2865c))
* **merkle:** read a deleted partial hash tile from the full tile ([261b187](https://github.com/Merkleye/certstream-server/commit/261b1877ed864944eeda8c07a4b199582a1beb5d))
* **server:** end WebSocket and SSE streams when the server shuts down ([19ed7da](https://github.com/Merkleye/certstream-server/commit/19ed7da558c4312f2982cf3a1e3442ac9db2d9a8))
* **site:** drop the uptime box from the live usage grid ([7f7db11](https://github.com/Merkleye/certstream-server/commit/7f7db11ea57bd0fe67c8fc760e41da5962bf1c05))
* **site:** point the Status link at the hosted status page ([8a0ed23](https://github.com/Merkleye/certstream-server/commit/8a0ed232407e28f0b9133789dc94195402d7d929))
* **site:** show bandwidth and cert rate on first load ([165bf73](https://github.com/Merkleye/certstream-server/commit/165bf739a709290665c61d16a230e19e53a83dfe))
* **site:** space the endpoint table from the examples and shorten the Python line ([6dde944](https://github.com/Merkleye/certstream-server/commit/6dde94465eb9967c455a2347e70af9abc1425dba))
* **static-ct:** keep in-flight tiles when the drain stops to refresh the head ([fbbd0f4](https://github.com/Merkleye/certstream-server/commit/fbbd0f4dbf17b9f42cadf1bd76197bbcc9405bff)), references [#17](https://github.com/Merkleye/certstream-server/issues/17)
* **static-ct:** keep the tile pipeline full through head refreshes and timeouts ([124b483](https://github.com/Merkleye/certstream-server/commit/124b483077f791053b35255421bb343c233ce5fd))
* **streams:** stop sending empty dns_entries for IP address certificates ([965d730](https://github.com/Merkleye/certstream-server/commit/965d730fbd84065ef6bcdf4c30b0ab8e6d3f25da))
* **supervisor:** start a watcher again when it gives up on its own ([030afbb](https://github.com/Merkleye/certstream-server/commit/030afbbc91344f24b4590857bc6b35c876e9ef21))
* **tls:** install a rustls crypto provider at startup ([c3fa312](https://github.com/Merkleye/certstream-server/commit/c3fa312bdd75bbfe58742e26c7234f0016b8a917))
* **tls:** retry a certificate reload that failed until it succeeds ([693e541](https://github.com/Merkleye/certstream-server/commit/693e5416cd54b4495b89be93dd8eb73b4c395e9d))
* **watcher:** let a learned page boundary grow back after full responses ([f0ffe06](https://github.com/Merkleye/certstream-server/commit/f0ffe0679f48ca23e890aeffdcdf71bf84397047)), closes [#19](https://github.com/Merkleye/certstream-server/issues/19)
* **watcher:** retry an RFC 6962 get-entries range that returns 400 ([9583043](https://github.com/Merkleye/certstream-server/commit/9583043216e73f2d3d9f7089bbe29f9ace16c3e4)), closes [#18](https://github.com/Merkleye/certstream-server/issues/18)
* **websocket:** log account limit refusals, lag cuts and pong timeouts ([ec1fb89](https://github.com/Merkleye/certstream-server/commit/ec1fb8903a803197198717168c4776f07b25523a))

### Performance Improvements

* **alloc:** decay freed pages after one second instead of at once ([1374bed](https://github.com/Merkleye/certstream-server/commit/1374bed360db939a23b24a2f00c44ca211e1ef06))
* **alloc:** turn off the thread cache and decay freed pages at once ([e0350f4](https://github.com/Merkleye/certstream-server/commit/e0350f4ff1f4ba96d8d62056fb20d3280930a5f8))
* **ct:** ask operators at 25 ms and slow down by a quarter per 429 ([8ca3865](https://github.com/Merkleye/certstream-server/commit/8ca3865cc6a6a45dc89ac7cdf3af8c1b43a06b06))
* **ct:** back off head polling while a log has no new entries ([20f97f1](https://github.com/Merkleye/certstream-server/commit/20f97f17caeea035b87b97306721537e22f8a9c6))
* **dedup:** keep a 128 bit fingerprint per key in time slices ([6fdcec2](https://github.com/Merkleye/certstream-server/commit/6fdcec21d08cf55e808b2002db9e2a7c5d56e88e))



## Container Image

- `docker pull ghcr.io/merkleye/certstream-server:v1.0.0` — this exact release
- `docker pull ghcr.io/merkleye/certstream-server:v1` — newest 1.x
- `docker pull ghcr.io/merkleye/certstream-server:latest` — newest release

[Package page](https://github.com/merkleye/certstream-server/pkgs/container/certstream-server)
