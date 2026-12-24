# Changelog

## [0.16.4](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.16.3...paperwatch-v0.16.4) (2026-12-24)


### Bug Fixes

* **deps:** bump publicsuffixlist ([#141](https://github.com/enricoroncuzzi/paper-watch/issues/141)) ([d17bf0f](https://github.com/enricoroncuzzi/paper-watch/commit/d17bf0f0706617153c4e8c1f63eeb4fc3bde1d98))

## [0.16.3](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.16.2...paperwatch-v0.16.3) (2026-12-24)


### Bug Fixes

* **deps:** replace vulnerable orjson through langgraph-sdk and langsmith updates ([#149](https://github.com/enricoroncuzzi/paper-watch/issues/149)) ([b770d91](https://github.com/enricoroncuzzi/paper-watch/commit/b770d9174faac85f15f5fcd990a099c772a14a7b))

## [0.16.2](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.16.1...paperwatch-v0.16.2) (2026-11-22)


### Bug Fixes

* **sources:** stop a few unpaired Semantic Scholar rows degrading the run ([#123](https://github.com/enricoroncuzzi/paper-watch/issues/123)) ([653a541](https://github.com/enricoroncuzzi/paper-watch/commit/653a5415cf785922b76778efd021e74e50c57283))

## [0.16.1](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.16.0...paperwatch-v0.16.1) (2026-11-01)


### Bug Fixes

* **sources:** resume the arXiv harvest after cached pages and read timeouts ([#105](https://github.com/enricoroncuzzi/paper-watch/issues/105)) ([83f2858](https://github.com/enricoroncuzzi/paper-watch/commit/83f28582faacb7558cbd8f1291e60a5b23b689c6))

## [0.16.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.15.1...paperwatch-v0.16.0) (2026-10-29)


### Features

* **deploy:** let the paperwatch login update the API to a release through one root-owned script ([#98](https://github.com/enricoroncuzzi/paper-watch/issues/98)) ([6df88b4](https://github.com/enricoroncuzzi/paper-watch/commit/6df88b4bdaed4b547c05be18548d87ecf3d3ef90))


### Bug Fixes

* **deploy:** read each checkout's release tag as the account that owns it ([#97](https://github.com/enricoroncuzzi/paper-watch/issues/97)) ([f8aff96](https://github.com/enricoroncuzzi/paper-watch/commit/f8aff96a1e9afee4bf85e28f85301e24dbc3008f))

## [0.15.1](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.15.0...paperwatch-v0.15.1) (2026-10-26)


### Bug Fixes

* **deploy:** stop the tunnel soak probe at once on SIGINT or SIGTERM ([#95](https://github.com/enricoroncuzzi/paper-watch/issues/95)) ([885df33](https://github.com/enricoroncuzzi/paper-watch/commit/885df336638128c4c23f3564ead3720234e2fbc7))

## [0.15.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.14.4...paperwatch-v0.15.0) (2026-10-26)


### Features

* **deploy:** add move-api-account.sh to move the API onto its own account ([#92](https://github.com/enricoroncuzzi/paper-watch/issues/92)) ([65e42f3](https://github.com/enricoroncuzzi/paper-watch/commit/65e42f38f639dff64c4c27821311057faa8514ec))

## [0.14.4](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.14.3...paperwatch-v0.14.4) (2026-10-26)


### Bug Fixes

* harden web writes, logging, bounds, draft checks and the API deploy ([#89](https://github.com/enricoroncuzzi/paper-watch/issues/89)) ([5596857](https://github.com/enricoroncuzzi/paper-watch/commit/559685754605e2e1632c666b433a971af0f196d4))

## [0.14.3](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.14.2...paperwatch-v0.14.3) (2026-10-26)


### Bug Fixes

* **api:** harden ingestion against NUL characters and fix ask, OIDC and HMAC correctness bugs ([#87](https://github.com/enricoroncuzzi/paper-watch/issues/87)) ([30c16cf](https://github.com/enricoroncuzzi/paper-watch/commit/30c16cfda6c4029f51c0699f6415e41a2cdf1be7))

## [0.14.2](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.14.1...paperwatch-v0.14.2) (2026-10-26)


### Bug Fixes

* **api:** bind corpus cursors to their query and forward since ([#82](https://github.com/enricoroncuzzi/paper-watch/issues/82)) ([d3d7fd0](https://github.com/enricoroncuzzi/paper-watch/commit/d3d7fd0733cff39efab7a525aaa2350fdc06f326))
* **api:** name a new thread before its first answer so a dropped first question can be recovered ([#84](https://github.com/enricoroncuzzi/paper-watch/issues/84)) ([58b9b79](https://github.com/enricoroncuzzi/paper-watch/commit/58b9b7965f841ab183f0528395576683ac738bd9))

## [0.14.1](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.14.0...paperwatch-v0.14.1) (2026-10-26)


### Bug Fixes

* **drafts:** split sentences after acronyms and share one splitter ([#81](https://github.com/enricoroncuzzi/paper-watch/issues/81)) ([f4dc747](https://github.com/enricoroncuzzi/paper-watch/commit/f4dc74746c3e5e1b8ae9e37398b777bf3c1840ec))

## [0.14.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.13.0...paperwatch-v0.14.0) (2026-10-25)


### Features

* **deploy:** add the tunnel soak probe and SSE test stream ([#79](https://github.com/enricoroncuzzi/paper-watch/issues/79)) ([8d048a1](https://github.com/enricoroncuzzi/paper-watch/commit/8d048a1c0bb5166faa78d9a8bfe2e91879acd6c8))


### Documentation

* describe M3 as built ([#78](https://github.com/enricoroncuzzi/paper-watch/issues/78)) ([4f2e706](https://github.com/enricoroncuzzi/paper-watch/commit/4f2e70643cde4ebbaf3b1e9af3e7445d1000aae8))

## [0.13.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.12.1...paperwatch-v0.13.0) (2026-10-25)


### Features

* **web:** add corpus browsing with the item list API and item page ([#73](https://github.com/enricoroncuzzi/paper-watch/issues/73)) ([3cef1f5](https://github.com/enricoroncuzzi/paper-watch/commit/3cef1f52b34d1ba3e8ecbeefe209f552fcd5b4aa))

## [0.12.1](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.12.0...paperwatch-v0.12.1) (2026-10-25)


### Bug Fixes

* **drafts:** add a draft model setting and drop the training opt-out ([#72](https://github.com/enricoroncuzzi/paper-watch/issues/72)) ([1708594](https://github.com/enricoroncuzzi/paper-watch/commit/17085941a78973778fbb306f0cfc4d47b877c8cb))

## [0.12.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.11.0...paperwatch-v0.12.0) (2026-10-25)


### Features

* conversation threads with follow-up questions and recovery of interrupted answers ([#70](https://github.com/enricoroncuzzi/paper-watch/issues/70)) ([43af6ed](https://github.com/enricoroncuzzi/paper-watch/commit/43af6ed4925690eb61509cc28bd0b7129e2227d9))

## [0.11.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.10.2...paperwatch-v0.11.0) (2026-10-25)


### Features

* **drafts:** add checked LinkedIn drafts from a pick and the owner's point of view ([#68](https://github.com/enricoroncuzzi/paper-watch/issues/68)) ([fe42ed7](https://github.com/enricoroncuzzi/paper-watch/commit/fe42ed754b8150402194ab6b78a64e8ed9472281))

## [0.10.2](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.10.1...paperwatch-v0.10.2) (2026-10-24)


### Bug Fixes

* **suggestions:** detect plural superlatives in summaries ([#63](https://github.com/enricoroncuzzi/paper-watch/issues/63)) ([2fc6c87](https://github.com/enricoroncuzzi/paper-watch/commit/2fc6c876e2b0beb4983cbc8c6de121a07766ddb4))

## [0.10.1](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.10.0...paperwatch-v0.10.1) (2026-10-24)


### Bug Fixes

* match summary superlatives as whole words ([#61](https://github.com/enricoroncuzzi/paper-watch/issues/61)) ([af42527](https://github.com/enricoroncuzzi/paper-watch/commit/af425273aaa26a7f01cd08b4a5c90ab4f59bbde6))

## [0.10.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.9.2...paperwatch-v0.10.0) (2026-10-24)


### Features

* add ranked weekly picks with checked 30-second summaries and the Rising shelf ([#59](https://github.com/enricoroncuzzi/paper-watch/issues/59)) ([cc0482a](https://github.com/enricoroncuzzi/paper-watch/commit/cc0482a19fe836a7b9810280215e18cf10bceacb))

## [0.9.2](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.9.1...paperwatch-v0.9.2) (2026-10-24)


### Bug Fixes

* **web:** keep the watchdog of the newer question when an older one aborts ([#55](https://github.com/enricoroncuzzi/paper-watch/issues/55)) ([c9461ce](https://github.com/enricoroncuzzi/paper-watch/commit/c9461ce3ea1bad151cd0e808438cad1b4501e54e))

## [0.9.1](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.9.0...paperwatch-v0.9.1) (2026-10-24)


### Bug Fixes

* **api:** refuse an HMAC token minted in the future ([#54](https://github.com/enricoroncuzzi/paper-watch/issues/54)) ([bbc9437](https://github.com/enricoroncuzzi/paper-watch/commit/bbc94377a8263ddbacbb513b42a288f0360be228))

## [0.9.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.8.0...paperwatch-v0.9.0) (2026-10-24)


### Features

* **web:** add the private page on Vercel with sign-in, today strip, Runs and Ask ([#45](https://github.com/enricoroncuzzi/paper-watch/issues/45)) ([f925b94](https://github.com/enricoroncuzzi/paper-watch/commit/f925b94031e449736d13a6540a6bf76ebb4df130))


### Bug Fixes

* let the memory gate count the model child it would free ([#53](https://github.com/enricoroncuzzi/paper-watch/issues/53)) ([8c56e57](https://github.com/enricoroncuzzi/paper-watch/commit/8c56e575f2bde107a4fe4ad2e5a453bcc7c2f41f))

## [0.8.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.7.1...paperwatch-v0.8.0) (2026-10-24)


### Features

* make the API ready to be public ([#43](https://github.com/enricoroncuzzi/paper-watch/issues/43)) ([1289e24](https://github.com/enricoroncuzzi/paper-watch/commit/1289e2489b6facfd3fa3dd22384f4733381cae70))

## [0.7.1](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.7.0...paperwatch-v0.7.1) (2026-10-24)


### Bug Fixes

* mark runs that stored the Hugging Face listing ([#41](https://github.com/enricoroncuzzi/paper-watch/issues/41)) ([e917ea9](https://github.com/enricoroncuzzi/paper-watch/commit/e917ea9223d4a0b574c5af6cced7a35ad4635062))

## [0.7.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.6.6...paperwatch-v0.7.0) (2026-10-24)


### Features

* keep Hugging Face extras and record signal snapshots ([#37](https://github.com/enricoroncuzzi/paper-watch/issues/37)) ([385a2be](https://github.com/enricoroncuzzi/paper-watch/commit/385a2be412e6f936d8bb558a8b8cbec166f64ba7))


### Bug Fixes

* bump filelock to 4.2.4 and ignore two new unreachable Pillow advisories ([#38](https://github.com/enricoroncuzzi/paper-watch/issues/38)) ([4fb1e94](https://github.com/enricoroncuzzi/paper-watch/commit/4fb1e9432f0ae4345da4c331851de004f55fa6d3))

## [0.6.6](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.6.5...paperwatch-v0.6.6) (2026-10-23)


### Bug Fixes

* **sources:** drop credentials on cross-origin redirects, pin publicsuffixlist a week back, guard the drip test in CI ([#31](https://github.com/enricoroncuzzi/paper-watch/issues/31)) ([4c65cc6](https://github.com/enricoroncuzzi/paper-watch/commit/4c65cc62da54e80c5be0d6e91f7b9b26ef8dfa40))

## [0.6.5](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.6.4...paperwatch-v0.6.5) (2026-10-23)


### Bug Fixes

* **sources:** bound every fetch by size, time and redirect policy, and keep no transaction open across HTTP ([#29](https://github.com/enricoroncuzzi/paper-watch/issues/29)) ([11adb2c](https://github.com/enricoroncuzzi/paper-watch/commit/11adb2c047a45fd3e0cfcd3e6e5bcad8677e7f32))

## [0.6.4](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.6.3...paperwatch-v0.6.4) (2026-10-23)


### Documentation

* **deploy:** give the admin the pg_hba and pg_ident steps for the database roles ([#27](https://github.com/enricoroncuzzi/paper-watch/issues/27)) ([2dbc235](https://github.com/enricoroncuzzi/paper-watch/commit/2dbc2353daa58b0f357e01310610d70cac9fa6c8))

## [0.6.3](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.6.2...paperwatch-v0.6.3) (2026-10-23)


### Documentation

* **deploy:** give the API its own role, not the read-only one ([#25](https://github.com/enricoroncuzzi/paper-watch/issues/25)) ([7d8fa52](https://github.com/enricoroncuzzi/paper-watch/commit/7d8fa52503f28fdd495c9ec1811f087fcd4de6a7))

## [0.6.2](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.6.1...paperwatch-v0.6.2) (2026-10-23)


### Bug Fixes

* **deploy:** harden the morning check, the backup lock and retention, and loopback-only access ([#23](https://github.com/enricoroncuzzi/paper-watch/issues/23)) ([1708880](https://github.com/enricoroncuzzi/paper-watch/commit/1708880d4e096547675fbc731d2a63190705c465))

## [0.6.1](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.6.0...paperwatch-v0.6.1) (2026-10-23)


### Bug Fixes

* **cli:** resolve ingest config from the repo root and refresh pre-M3 docs ([#21](https://github.com/enricoroncuzzi/paper-watch/issues/21)) ([73dce1b](https://github.com/enricoroncuzzi/paper-watch/commit/73dce1b5b5b397b962ce306ceac74bf4a2d46944))

## [0.6.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.5.0...paperwatch-v0.6.0) (2026-10-23)


### Features

* **ingest:** retry Semantic Scholar refusals with follow-up passes ([#19](https://github.com/enricoroncuzzi/paper-watch/issues/19)) ([4595014](https://github.com/enricoroncuzzi/paper-watch/commit/4595014f9b9effb7e3ee010f257e2b6ee372b0a8))

## [0.5.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.4.1...paperwatch-v0.5.0) (2026-10-23)


### Features

* **sources:** tell Semantic Scholar refusals apart, stop after two refused chunks, and slack the re-check due time ([#17](https://github.com/enricoroncuzzi/paper-watch/issues/17)) ([0927538](https://github.com/enricoroncuzzi/paper-watch/commit/0927538836e4e15e618db5d5564a833778cbc349))


### Bug Fixes

* **ingest:** treat a first missed lab-feed day as a warning ([#16](https://github.com/enricoroncuzzi/paper-watch/issues/16)) ([e789dfe](https://github.com/enricoroncuzzi/paper-watch/commit/e789dfefb1e83bdfcede2c1068f460f2458fdd5b))

## [0.4.1](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.4.0...paperwatch-v0.4.1) (2026-10-22)


### Bug Fixes

* **sources:** join Semantic Scholar rows by arXiv id and record real run duration ([#14](https://github.com/enricoroncuzzi/paper-watch/issues/14)) ([687c7b5](https://github.com/enricoroncuzzi/paper-watch/commit/687c7b5404f7a127065bfafbb95242d70c41423b))

## [0.4.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.3.0...paperwatch-v0.4.0) (2026-10-22)


### Features

* **deploy:** run the daily ingestion on a shared VPS with systemd timers, backups and a morning check ([#12](https://github.com/enricoroncuzzi/paper-watch/issues/12)) ([9ce374c](https://github.com/enricoroncuzzi/paper-watch/commit/9ce374ca797131e8e1c6eec4ac510ed89ef3d317))

## [0.3.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.2.1...paperwatch-v0.3.0) (2026-10-21)


### Features

* **agent:** add question-answering agent, streaming API and QA eval ([#10](https://github.com/enricoroncuzzi/paper-watch/issues/10)) ([1b3e03c](https://github.com/enricoroncuzzi/paper-watch/commit/1b3e03cc4859457a1ca9cd4dcd7b5152d367a25a))

## [0.2.1](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.2.0...paperwatch-v0.2.1) (2026-10-19)


### Documentation

* add AGENTS.md and CLAUDE.md for coding agents ([#8](https://github.com/enricoroncuzzi/paper-watch/issues/8)) ([f697d41](https://github.com/enricoroncuzzi/paper-watch/commit/f697d419ae495e2000a0e5283b929199e393f96f))

## [0.2.0](https://github.com/enricoroncuzzi/paper-watch/compare/paperwatch-v0.1.0...paperwatch-v0.2.0) (2026-10-16)


### Features

* add tiered corpus ingestion and hybrid retrieval ([#5](https://github.com/enricoroncuzzi/paper-watch/issues/5)) ([35255dc](https://github.com/enricoroncuzzi/paper-watch/commit/35255dcad85c9785ae2d2fad8912fb97585a64be))


### Bug Fixes

* treat empty PW_* settings as unset ([c76b259](https://github.com/enricoroncuzzi/paper-watch/commit/c76b259a5373ad51728000186c712ee617573e5e))
