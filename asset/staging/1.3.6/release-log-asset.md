# Product asset

## Table of Services
1. [greenbone/asset-management-backend](#greenboneasset-management-backend)
2. [greenbone/asset-management-frontend](#greenboneasset-management-frontend)
3. [greenbone/asset-management-browser](#greenboneasset-management-browser)
4. [greenbone/opensight-keycloak](#greenboneopensight-keycloak)
5. [greenbone/user-management-frontend](#greenboneuser-management-frontend)
6. [greenbone/user-management-backend](#greenboneuser-management-backend)
7. [greenbone/opensight-opensearch](#greenboneopensight-opensearch)
8. [greenbone/opensight-ingress](#greenboneopensight-ingress)
9. [greenbone/opensight-notification-service](#greenboneopensight-notification-service)
10. [greenbone/opensight-notification-frontend](#greenboneopensight-notification-frontend)


## Current Services
| Service | Version |
|-|-|
| greenbone/asset-management-backend | 1.48.2 |
| greenbone/asset-management-frontend | 1.15.0 |
| greenbone/asset-management-browser | 0.0.8 |
| greenbone/opensight-keycloak | 26.5.0 |
| greenbone/user-management-frontend | 1.7.0 |
| greenbone/user-management-backend | 1.1.0 |
| greenbone/opensight-opensearch | 2.20.0 |
| greenbone/opensight-ingress | 1.29.0 |
| greenbone/opensight-notification-service | 0.12.0 |
| greenbone/opensight-notification-frontend | 1.2.0 |


## CVEs

[Fixed CVEs](#Fixed-CVEs)

## greenbone/asset-management-backend

### Version 1.48.2

#### Changed
* Speed up findings history reconstruction (#2385) [0996a984a](https://github.com/greenbone/asset-management-backend/commit/0996a984a)

[1.48.2]: https://github.com/greenbone/asset-management-backend/compare/v1.48.1...v1.48.2


### Version 1.48.2-alpha1

#### Added
* Enforce current finding revision consistency (#2381) [3ae6ce4e4](https://github.com/greenbone/asset-management-backend/commit/3ae6ce4e4)
* agent owner or change requester as part of agents.md (#2365) [cfbba9872](https://github.com/greenbone/asset-management-backend/commit/cfbba9872)

#### Changed
* Upgrade Go to 1.27.5 (#2369) [9e5627c4c](https://github.com/greenbone/asset-management-backend/commit/9e5627c4c)
* (snapshot) Record both assets as they were before the merge (#2363) [19f656e59](https://github.com/greenbone/asset-management-backend/commit/19f656e59)
* Switch the importer to the asset pipeline (#2333) [7a5e76382](https://github.com/greenbone/asset-management-backend/commit/7a5e76382)
* Read the identity of an asset (#2312) [bb1b801c9](https://github.com/greenbone/asset-management-backend/commit/bb1b801c9)
* Take reports through the pipeline (#2311) [2b44b04ce](https://github.com/greenbone/asset-management-backend/commit/2b44b04ce)
* Match the hosts of a report to their assets (#2310) [26bc7b705](https://github.com/greenbone/asset-management-backend/commit/26bc7b705)
* Record the history of an asset (#2309) [31a4b3a3f](https://github.com/greenbone/asset-management-backend/commit/31a4b3a3f)
* Add the asset merge history and the merge engine (#2308) [44517c9c7](https://github.com/greenbone/asset-management-backend/commit/44517c9c7)
* Build the source tree of an appliance (#2307) [1ac5c3d01](https://github.com/greenbone/asset-management-backend/commit/1ac5c3d01)

#### Bug Fixes
* preserve tags shared by matching rules (ARTOSI-1405) (#2361) [a10c0b7fd](https://github.com/greenbone/asset-management-backend/commit/a10c0b7fd)
* evaluate tag rules before cleanup (ARTOSI-1405) [adb8de5df](https://github.com/greenbone/asset-management-backend/commit/adb8de5df)
* preserve shared tags during import and export cleanup (ARTOSI-1405) [aeb4e2609](https://github.com/greenbone/asset-management-backend/commit/aeb4e2609)
* guard tag cleanup and restore optional reorder target (ARTOSI-1405) [ac3e7f120](https://github.com/greenbone/asset-management-backend/commit/ac3e7f120)
* preserve match-all rules and correct tag cleanup (ARTOSI-1405) [bd57d7985](https://github.com/greenbone/asset-management-backend/commit/bd57d7985)
* reject empty tagging rule inputs (ARTOSI-1405) [3ee0a718b](https://github.com/greenbone/asset-management-backend/commit/3ee0a718b)
* protect shared tags during concurrent rule creation (ARTOSI-1405) [0164e8b57](https://github.com/greenbone/asset-management-backend/commit/0164e8b57)
* preserve tags shared by matching rules [a21b4238b](https://github.com/greenbone/asset-management-backend/commit/a21b4238b)
* Wait for the end of the import in the override service tests (#2359) [c738c7239](https://github.com/greenbone/asset-management-backend/commit/c738c7239)

#### Dependencies
* Bump the go-dev-dependencies group across 1 directory with 100 updates (#2366) [23f08151a](https://github.com/greenbone/asset-management-backend/commit/23f08151a)
* Bump golang from 1.27.3-alpine to 1.27.4-alpine in the docker group (#2332) [0b5fa2722](https://github.com/greenbone/asset-management-backend/commit/0b5fa2722)

[1.48.2-alpha1]: https://github.com/greenbone/asset-management-backend/compare/v1.48.1...v1.48.2-alpha1


### Version 1.48.1

#### Bug Fixes
* Discard asset severity summary readiness behavior (#2375) [d1a60e3cb](https://github.com/greenbone/asset-management-backend/commit/d1a60e3cb)
* Reconstruct findings history with no reports (#2368) [dc392cf04](https://github.com/greenbone/asset-management-backend/commit/dc392cf04)

[1.48.1]: https://github.com/greenbone/asset-management-backend/compare/v1.48.0...v1.48.1


### Version 1.48.1-alpha3

#### Changed
* (snapshot) Record both assets as they were before the merge (#2363) [19f656e59](https://github.com/greenbone/asset-management-backend/commit/19f656e59)

[1.48.1-alpha3]: https://github.com/greenbone/asset-management-backend/compare/v1.48.1-alpha2...v1.48.1-alpha3


### Version 1.48.1-alpha2

#### Added
* agent owner or change requester as part of agents.md (#2365) [cfbba9872](https://github.com/greenbone/asset-management-backend/commit/cfbba9872)

#### Bug Fixes
* preserve tags shared by matching rules (ARTOSI-1405) (#2361) [a10c0b7fd](https://github.com/greenbone/asset-management-backend/commit/a10c0b7fd)
* evaluate tag rules before cleanup (ARTOSI-1405) [adb8de5df](https://github.com/greenbone/asset-management-backend/commit/adb8de5df)
* preserve shared tags during import and export cleanup (ARTOSI-1405) [aeb4e2609](https://github.com/greenbone/asset-management-backend/commit/aeb4e2609)
* guard tag cleanup and restore optional reorder target (ARTOSI-1405) [ac3e7f120](https://github.com/greenbone/asset-management-backend/commit/ac3e7f120)
* preserve match-all rules and correct tag cleanup (ARTOSI-1405) [bd57d7985](https://github.com/greenbone/asset-management-backend/commit/bd57d7985)
* reject empty tagging rule inputs (ARTOSI-1405) [3ee0a718b](https://github.com/greenbone/asset-management-backend/commit/3ee0a718b)
* protect shared tags during concurrent rule creation (ARTOSI-1405) [0164e8b57](https://github.com/greenbone/asset-management-backend/commit/0164e8b57)
* preserve tags shared by matching rules [a21b4238b](https://github.com/greenbone/asset-management-backend/commit/a21b4238b)

[1.48.1-alpha2]: https://github.com/greenbone/asset-management-backend/compare/v1.48.1-alpha1...v1.48.1-alpha2


### Version 1.48.1-alpha1

#### Changed
* Switch the importer to the asset pipeline (#2333) [7a5e76382](https://github.com/greenbone/asset-management-backend/commit/7a5e76382)
* Read the identity of an asset (#2312) [bb1b801c9](https://github.com/greenbone/asset-management-backend/commit/bb1b801c9)
* Take reports through the pipeline (#2311) [2b44b04ce](https://github.com/greenbone/asset-management-backend/commit/2b44b04ce)
* Match the hosts of a report to their assets (#2310) [26bc7b705](https://github.com/greenbone/asset-management-backend/commit/26bc7b705)
* Record the history of an asset (#2309) [31a4b3a3f](https://github.com/greenbone/asset-management-backend/commit/31a4b3a3f)
* Add the asset merge history and the merge engine (#2308) [44517c9c7](https://github.com/greenbone/asset-management-backend/commit/44517c9c7)
* Build the source tree of an appliance (#2307) [1ac5c3d01](https://github.com/greenbone/asset-management-backend/commit/1ac5c3d01)

#### Bug Fixes
* Wait for the end of the import in the override service tests (#2359) [c738c7239](https://github.com/greenbone/asset-management-backend/commit/c738c7239)

#### Dependencies
* Bump golang from 1.27.3-alpine to 1.27.4-alpine in the docker group (#2332) [0b5fa2722](https://github.com/greenbone/asset-management-backend/commit/0b5fa2722)

[1.48.1-alpha1]: https://github.com/greenbone/asset-management-backend/compare/v1.48.0...v1.48.1-alpha1


### Version 1.48.0

#### Bug Fixes
* Allow replay of PostgreSQL migrations (#2354) [1d66eeca1](https://github.com/greenbone/asset-management-backend/commit/1d66eeca1)
* Speed up vulnerability trends for restricted users (#2353) [45832105c](https://github.com/greenbone/asset-management-backend/commit/45832105c)
* Resolve tag permission users by Keycloak ID (#2352) [773175426](https://github.com/greenbone/asset-management-backend/commit/773175426)

[1.48.0]: https://github.com/greenbone/asset-management-backend/compare/v1.47.0...v1.48.0


### Version 1.47.1-alpha3

#### Bug Fixes
* Allow replay of PostgreSQL migrations (#2354) [1d66eeca1](https://github.com/greenbone/asset-management-backend/commit/1d66eeca1)

[1.47.1-alpha3]: https://github.com/greenbone/asset-management-backend/compare/v1.47.1-alpha2...v1.47.1-alpha3


### Version 1.47.1-alpha2

#### Bug Fixes
* Speed up vulnerability trends for restricted users (#2353) [45832105c](https://github.com/greenbone/asset-management-backend/commit/45832105c)

[1.47.1-alpha2]: https://github.com/greenbone/asset-management-backend/compare/v1.47.1-alpha1...v1.47.1-alpha2


### Version 1.47.1-alpha1

#### Bug Fixes
* Resolve tag permission users by Keycloak ID (#2352) [773175426](https://github.com/greenbone/asset-management-backend/commit/773175426)

[1.47.1-alpha1]: https://github.com/greenbone/asset-management-backend/compare/v1.47.0...v1.47.1-alpha1


### Version 1.47.0

#### Added
* Appliance scopes (#2342) [34baa0633](https://github.com/greenbone/asset-management-backend/commit/34baa0633)
* Show the scope of each appliance in the appliance list [f4035e707](https://github.com/greenbone/asset-management-backend/commit/f4035e707)
* Appliance scopes [4855c396e](https://github.com/greenbone/asset-management-backend/commit/4855c396e)

#### Changed
* Name the scope table appliance_scope [d133075dc](https://github.com/greenbone/asset-management-backend/commit/d133075dc)
* Appliance ids of a scope request are uuids [e88c3ebb7](https://github.com/greenbone/asset-management-backend/commit/e88c3ebb7)
* Scope rules, asset counts and scope filter for vulnerabilities [ec4a844a6](https://github.com/greenbone/asset-management-backend/commit/ec4a844a6)
* Use the asset-identity library for asset identifier types (#2306) [b530e3376](https://github.com/greenbone/asset-management-backend/commit/b530e3376)

#### Bug Fixes
* Answer the scope filter when reading from OpenSearch [67cf0b1d1](https://github.com/greenbone/asset-management-backend/commit/67cf0b1d1)
* Keep the scope filter fast in the dashboard trend [e2558e1c5](https://github.com/greenbone/asset-management-backend/commit/e2558e1c5)
* Ignore an empty value list in the scope filter [41e8677dc](https://github.com/greenbone/asset-management-backend/commit/41e8677dc)
* Scope report deduplication to persisted import sources (#2335) [2273d7db1](https://github.com/greenbone/asset-management-backend/commit/2273d7db1)

#### Dependencies
* Update the asset-identity library to v0.5.0 (#2348) [07a492e82](https://github.com/greenbone/asset-management-backend/commit/07a492e82)

[1.47.0]: https://github.com/greenbone/asset-management-backend/compare/v1.46.0...v1.47.0


### Version 1.46.1-alpha3

#### Added
* Appliance scopes (#2342) [34baa0633](https://github.com/greenbone/asset-management-backend/commit/34baa0633)
* Show the scope of each appliance in the appliance list [f4035e707](https://github.com/greenbone/asset-management-backend/commit/f4035e707)
* Appliance scopes [4855c396e](https://github.com/greenbone/asset-management-backend/commit/4855c396e)

#### Changed
* Name the scope table appliance_scope [d133075dc](https://github.com/greenbone/asset-management-backend/commit/d133075dc)
* Appliance ids of a scope request are uuids [e88c3ebb7](https://github.com/greenbone/asset-management-backend/commit/e88c3ebb7)
* Scope rules, asset counts and scope filter for vulnerabilities [ec4a844a6](https://github.com/greenbone/asset-management-backend/commit/ec4a844a6)
* Use the asset-identity library for asset identifier types (#2306) [b530e3376](https://github.com/greenbone/asset-management-backend/commit/b530e3376)

#### Bug Fixes
* Answer the scope filter when reading from OpenSearch [67cf0b1d1](https://github.com/greenbone/asset-management-backend/commit/67cf0b1d1)
* Keep the scope filter fast in the dashboard trend [e2558e1c5](https://github.com/greenbone/asset-management-backend/commit/e2558e1c5)
* Ignore an empty value list in the scope filter [41e8677dc](https://github.com/greenbone/asset-management-backend/commit/41e8677dc)

[1.46.1-alpha3]: https://github.com/greenbone/asset-management-backend/compare/v1.46.1-alpha2...v1.46.1-alpha3


### Version 1.46.1-alpha2

#### Bug Fixes
* Scope report deduplication to persisted import sources (#2335) [2273d7db1](https://github.com/greenbone/asset-management-backend/commit/2273d7db1)

[1.46.1-alpha2]: https://github.com/greenbone/asset-management-backend/compare/v1.46.1-alpha1...v1.46.1-alpha2


### Version 1.46.1-alpha1

[1.46.1-alpha1]: https://github.com/greenbone/asset-management-backend/compare/v1.46.0...v1.46.1-alpha1


### Version 1.46.0

#### Bug Fixes
* Create finding revisions only for user-relevant changes  (#2336) [ca9d91c5f](https://github.com/greenbone/asset-management-backend/commit/ca9d91c5f)
* Omit empty CVE references from JSON exports (#2339) [8eb194ad2](https://github.com/greenbone/asset-management-backend/commit/8eb194ad2)
* Omit empty CVE references from JSON exports [19c979e7e](https://github.com/greenbone/asset-management-backend/commit/19c979e7e)
* fix bound database connection pool (#2326) [2e9bcdbbd](https://github.com/greenbone/asset-management-backend/commit/2e9bcdbbd)

[1.46.0]: https://github.com/greenbone/asset-management-backend/compare/v1.45.0...v1.46.0


### Version 1.45.1-alpha4

#### Bug Fixes
* Create finding revisions only for user-relevant changes  (#2336) [ca9d91c5f](https://github.com/greenbone/asset-management-backend/commit/ca9d91c5f)

[1.45.1-alpha4]: https://github.com/greenbone/asset-management-backend/compare/v1.45.1-alpha3...v1.45.1-alpha4


### Version 1.45.1-alpha3

#### Bug Fixes
* Omit empty CVE references from JSON exports (#2339) [8eb194ad2](https://github.com/greenbone/asset-management-backend/commit/8eb194ad2)
* Omit empty CVE references from JSON exports [19c979e7e](https://github.com/greenbone/asset-management-backend/commit/19c979e7e)

[1.45.1-alpha3]: https://github.com/greenbone/asset-management-backend/compare/v1.45.1-alpha2...v1.45.1-alpha3


### Version 1.45.1-alpha2

[1.45.1-alpha2]: https://github.com/greenbone/asset-management-backend/compare/v1.45.1-alpha1...v1.45.1-alpha2


### Version 1.45.1-alpha1

#### Bug Fixes
* fix bound database connection pool (#2326) [2e9bcdbbd](https://github.com/greenbone/asset-management-backend/commit/2e9bcdbbd)

[1.45.1-alpha1]: https://github.com/greenbone/asset-management-backend/compare/v1.45.0...v1.45.1-alpha1


### Version 1.45.0

#### Bug Fixes
* reconstruct findings history with missing host timestamps (#2329) [b308befc](https://github.com/greenbone/asset-management-backend/commit/b308befc)

[1.45.0]: https://github.com/greenbone/asset-management-backend/compare/v1.44.0...v1.45.0


### Version 1.44.0

#### Added
* Notify customers when appliance imports have no new data (#2318) [b512322f](https://github.com/greenbone/asset-management-backend/commit/b512322f)

#### Bug Fixes
* avoid logging PostgreSQL credentials at trace level (#2319) [7a707a05](https://github.com/greenbone/asset-management-backend/commit/7a707a05)
* Prevent orphan evidence after appliance deletion (#2324) [9a3e3e8f](https://github.com/greenbone/asset-management-backend/commit/9a3e3e8f)
* Resolve hidden Unicode check failure [f80ffce5](https://github.com/greenbone/asset-management-backend/commit/f80ffce5)
* Clear next import after a Once schedule is queued (#2304) [d259ae40](https://github.com/greenbone/asset-management-backend/commit/d259ae40)

[1.44.0]: https://github.com/greenbone/asset-management-backend/compare/v1.43.0...v1.44.0


### Version 1.43.1-alpha4

#### Bug Fixes
* Prevent orphan evidence after appliance deletion (#2324) [9a3e3e8f](https://github.com/greenbone/asset-management-backend/commit/9a3e3e8f)

[1.43.1-alpha4]: https://github.com/greenbone/asset-management-backend/compare/v1.43.1-alpha3...v1.43.1-alpha4


### Version 1.43.1-alpha3

#### Bug Fixes
* Resolve hidden Unicode check failure [f80ffce5](https://github.com/greenbone/asset-management-backend/commit/f80ffce5)

[1.43.1-alpha3]: https://github.com/greenbone/asset-management-backend/compare/v1.43.1-alpha2...v1.43.1-alpha3


### Version 1.43.1-alpha2

#### Added
* Notify customers when appliance imports have no new data (#2318) [b512322f](https://github.com/greenbone/asset-management-backend/commit/b512322f)

[1.43.1-alpha2]: https://github.com/greenbone/asset-management-backend/compare/v1.43.1-alpha1...v1.43.1-alpha2


### Version 1.43.1-alpha1

#### Bug Fixes
* Clear next import after a Once schedule is queued (#2304) [d259ae40](https://github.com/greenbone/asset-management-backend/commit/d259ae40)

[1.43.1-alpha1]: https://github.com/greenbone/asset-management-backend/compare/v1.43.0...v1.43.1-alpha1


### Version 1.43.0

#### Bug Fixes
* return empty trend when OpenSearch index is missing (#2299) [8ce3ec90](https://github.com/greenbone/asset-management-backend/commit/8ce3ec90)

[1.43.0]: https://github.com/greenbone/asset-management-backend/compare/v1.42.0...v1.43.0


### Version 1.42.1-alpha2

[1.42.1-alpha2]: https://github.com/greenbone/asset-management-backend/compare/v1.42.1-alpha1...v1.42.1-alpha2


### Version 1.42.1-alpha1

#### Bug Fixes
* return empty trend when OpenSearch index is missing (#2299) [8ce3ec90](https://github.com/greenbone/asset-management-backend/commit/8ce3ec90)

[1.42.1-alpha1]: https://github.com/greenbone/asset-management-backend/compare/v1.42.0...v1.42.1-alpha1


### Version 1.42.0

#### Added
* Support detailed list JSON exports [3541044d](https://github.com/greenbone/asset-management-backend/commit/3541044d)
* Asset matcher [eef28a62](https://github.com/greenbone/asset-management-backend/commit/eef28a62)
* Asset identifier normalizer [d22e85a5](https://github.com/greenbone/asset-management-backend/commit/d22e85a5)

#### Changed
* Fix export cancellation, cleanup, and progress ordering [b5d5394d](https://github.com/greenbone/asset-management-backend/commit/b5d5394d)
* shorten description texts [cc63fa63](https://github.com/greenbone/asset-management-backend/commit/cc63fa63)
* Make PostgreSQL main-store mode independent of OpenSearch (#2281) [67c96a56](https://github.com/greenbone/asset-management-backend/commit/67c96a56)
* Fix export cancellation, cleanup, and progress ordering [2ee0a30f](https://github.com/greenbone/asset-management-backend/commit/2ee0a30f)
* shorten description texts [d2ea294f](https://github.com/greenbone/asset-management-backend/commit/d2ea294f)
* Add golden image clone scenarios to the matcher tests [00b682e3](https://github.com/greenbone/asset-management-backend/commit/00b682e3)
* Reject the tls key hash until the certificate is checked against the host [18af3ce5](https://github.com/greenbone/asset-management-backend/commit/18af3ce5)
* Match on the request and response types without internal types [5c7ee806](https://github.com/greenbone/asset-management-backend/commit/5c7ee806)
* Match with the rules of the asset counting page in one file [8c9660d3](https://github.com/greenbone/asset-management-backend/commit/8c9660d3)
* Add source scenarios to the matcher tests [84a9935f](https://github.com/greenbone/asset-management-backend/commit/84a9935f)
* Let the fqdn bind unless the macs differ [d2e043e9](https://github.com/greenbone/asset-management-backend/commit/d2e043e9)
* Test every matcher rule alone, in combination and for every presence [89ec5e0d](https://github.com/greenbone/asset-management-backend/commit/89ec5e0d)
* Rank weak matches when choosing the reason [99756181](https://github.com/greenbone/asset-management-backend/commit/99756181)
* Match ssh host keys only together with the ip [7198ff20](https://github.com/greenbone/asset-management-backend/commit/7198ff20)
* Rank bios uuid before machine id and stop matching on tls key hash [cd67fbc9](https://github.com/greenbone/asset-management-backend/commit/cd67fbc9)
* Sort matcher evidence values and test the input untouched [6931a96f](https://github.com/greenbone/asset-management-backend/commit/6931a96f)
* Match ip and mac only when one source saw them together [39d60220](https://github.com/greenbone/asset-management-backend/commit/39d60220)
* Move asset matcher to assetIdentity [50748651](https://github.com/greenbone/asset-management-backend/commit/50748651)
* Move identifier normalizer to assetIdentity [ba10031b](https://github.com/greenbone/asset-management-backend/commit/ba10031b)
* Merge identity tables into asset_identifier [730d5ac7](https://github.com/greenbone/asset-management-backend/commit/730d5ac7)
* Replace cloud source types with connector types [e9f3e280](https://github.com/greenbone/asset-management-backend/commit/e9f3e280)
* Drop blocked merges and received time from identity tables [15295ee4](https://github.com/greenbone/asset-management-backend/commit/15295ee4)
* Add asset identity tables [41332667](https://github.com/greenbone/asset-management-backend/commit/41332667)
* Rename identifier kind to asset identifier type [d2a3255a](https://github.com/greenbone/asset-management-backend/commit/d2a3255a)
* Add identifier kinds [a96fc110](https://github.com/greenbone/asset-management-backend/commit/a96fc110)
* drop unused columns from asset [beeb4c8f](https://github.com/greenbone/asset-management-backend/commit/beeb4c8f)

#### Bug Fixes
* make export cancellation idempotent (#2296) [652c7163](https://github.com/greenbone/asset-management-backend/commit/652c7163)
* Handle assets without an appliance during indexing [a29dd1db](https://github.com/greenbone/asset-management-backend/commit/a29dd1db)
* Restore vulnerability exports with authenticated OpenSearch [4f772137](https://github.com/greenbone/asset-management-backend/commit/4f772137)
* Preserve detailed export severity metadata [b2e80501](https://github.com/greenbone/asset-management-backend/commit/b2e80501)
* Keep detailed export schema dependency tidy [11b28ba2](https://github.com/greenbone/asset-management-backend/commit/11b28ba2)
* Restore Criticality sorting in PostgreSQL asset exports [f307cde7](https://github.com/greenbone/asset-management-backend/commit/f307cde7)
* Restore Criticality sorting in PostgreSQL asset exports [2dfb7b83](https://github.com/greenbone/asset-management-backend/commit/2dfb7b83)

#### Dependencies
* Bump golang (#2268) [7e0d7c7c](https://github.com/greenbone/asset-management-backend/commit/7e0d7c7c)

[1.42.0]: https://github.com/greenbone/asset-management-backend/compare/v1.41.0...v1.42.0


### Version 1.41.1-alpha6

#### Bug Fixes
* make export cancellation idempotent (#2296) [652c7163](https://github.com/greenbone/asset-management-backend/commit/652c7163)

[1.41.1-alpha6]: https://github.com/greenbone/asset-management-backend/compare/v1.41.1-alpha5...v1.41.1-alpha6


## greenbone/asset-management-frontend

## greenbone/asset-management-browser

### Version 0.0.8

#### Added
* --ignore-certificate-errors [461d323](https://github.com/greenbone/asset-management-browser/commit/461d323)

[0.0.8]: https://github.com/greenbone/asset-management-browser/compare/v0.0.7...v0.0.8


### Version 0.0.8-alpha3

#### Added
* --ignore-certificate-errors [461d323](https://github.com/greenbone/asset-management-browser/commit/461d323)

[0.0.8-alpha3]: https://github.com/greenbone/asset-management-browser/compare/v0.0.8-alpha2...v0.0.8-alpha3


### Version 0.0.8-alpha2

[0.0.8-alpha2]: https://github.com/greenbone/asset-management-browser/compare/v0.0.8-alpha1...v0.0.8-alpha2


### Version 0.0.8-alpha1

[0.0.8-alpha1]: https://github.com/greenbone/asset-management-browser/compare/v0.0.7...v0.0.8-alpha1


### Version 0.0.7

[0.0.7]: https://github.com/greenbone/asset-management-browser/compare/v0.0.6...v0.0.7


### Version 0.0.7-alpha1

[0.0.7-alpha1]: https://github.com/greenbone/asset-management-browser/compare/v0.0.6...v0.0.7-alpha1


### Version 0.0.6

[0.0.6]: https://github.com/greenbone/asset-management-browser/compare/v0.0.5...v0.0.6


### Version 0.0.5

[0.0.5]: https://github.com/greenbone/asset-management-browser/compare/v0.0.4...v0.0.5


### Version 0.0.5-rc1

[0.0.5-rc1]: https://github.com/greenbone/asset-management-browser/compare/v0.0.4...v0.0.5-rc1


### Version 0.0.4

#### Changed
* give user 10022 ownership of /headless-shell directory [bfe8ee0](https://github.com/greenbone/asset-management-browser/commit/bfe8ee0)

#### Bug Fixes
* change to user 10022 [e82e0b9](https://github.com/greenbone/asset-management-browser/commit/e82e0b9)

[0.0.4]: https://github.com/greenbone/asset-management-browser/compare/v0.0.3...v0.0.4


### Version 0.0.4-rc1

[0.0.4-rc1]: https://github.com/greenbone/asset-management-browser/compare/v0.0.4-alpha4...v0.0.4-rc1


### Version 0.0.4-alpha4

#### Changed
* give user 10022 ownership of /headless-shell directory [bfe8ee0](https://github.com/greenbone/asset-management-browser/commit/bfe8ee0)

[0.0.4-alpha4]: https://github.com/greenbone/asset-management-browser/compare/v0.0.4-alpha3...v0.0.4-alpha4


### Version 0.0.4-alpha3

#### Bug Fixes
* change to user 10022 [e82e0b9](https://github.com/greenbone/asset-management-browser/commit/e82e0b9)

[0.0.4-alpha3]: https://github.com/greenbone/asset-management-browser/compare/v0.0.4-alpha2...v0.0.4-alpha3


### Version 0.0.4-alpha2

[0.0.4-alpha2]: https://github.com/greenbone/asset-management-browser/compare/v0.0.4-alpha1...v0.0.4-alpha2


### Version 0.0.4-alpha1

[0.0.4-alpha1]: https://github.com/greenbone/asset-management-browser/compare/v0.0.3...v0.0.4-alpha1


### Version 0.0.3

#### Removed
* service: browser [2766617](https://github.com/greenbone/asset-management-browser/commit/2766617)

[0.0.3]: https://github.com/greenbone/asset-management-browser/compare/v0.0.2...v0.0.3


### Version 0.0.2

[0.0.2]: https://github.com/greenbone/asset-management-browser/compare/v0.0.1...v0.0.2


### Version 0.0.1

#### Added
* README.md [cc9a25f](https://github.com/greenbone/opensight-browser/commit/cc9a25f)
* release.yml [0c33ef7](https://github.com/greenbone/opensight-browser/commit/0c33ef7)
* push.yml [8f2a2d7](https://github.com/greenbone/opensight-browser/commit/8f2a2d7)
* install curl for health probe and tini for removing zombie processes in Dockerfile [f444a4c](https://github.com/greenbone/opensight-browser/commit/f444a4c)
* CODEOWNERS and dependabot.yml [9e6ff6a](https://github.com/greenbone/opensight-browser/commit/9e6ff6a)
* Dockerfile and .dockerignore [c8d4ee7](https://github.com/greenbone/opensight-browser/commit/c8d4ee7)

[0.0.1]: https://github.com/greenbone/opensight-browser/compare/428adae...v0.0.1


## greenbone/opensight-keycloak

## greenbone/user-management-frontend

### Version 1.7.0

#### Added
* missing transaltion (#693) [b3f56fb](https://github.com/greenbone/user-management-frontend/commit/b3f56fb)

#### Changed
* update ui-lib to 2.0.2 (#702) [ad293c1](https://github.com/greenbone/user-management-frontend/commit/ad293c1)
* ui-lib version, add new translations (#697) [0838db7](https://github.com/greenbone/user-management-frontend/commit/0838db7)

[1.7.0]: https://github.com/greenbone/user-management-frontend/compare/v1.6.0...v1.7.0


### Version 1.6.1-alpha3

#### Changed
* update ui-lib to 2.0.2 (#702) [ad293c1](https://github.com/greenbone/user-management-frontend/commit/ad293c1)

[1.6.1-alpha3]: https://github.com/greenbone/user-management-frontend/compare/v1.6.1-alpha2...v1.6.1-alpha3


### Version 1.6.1-alpha2

#### Changed
* ui-lib version, add new translations (#697) [0838db7](https://github.com/greenbone/user-management-frontend/commit/0838db7)

[1.6.1-alpha2]: https://github.com/greenbone/user-management-frontend/compare/v1.6.1-alpha1...v1.6.1-alpha2


### Version 1.6.1-alpha1

#### Added
* missing transaltion (#693) [b3f56fb](https://github.com/greenbone/user-management-frontend/commit/b3f56fb)

[1.6.1-alpha1]: https://github.com/greenbone/user-management-frontend/compare/v1.6.0...v1.6.1-alpha1


### Version 1.6.0

[1.6.0]: https://github.com/greenbone/user-management-frontend/compare/v1.5.0...v1.6.0


### Version 1.5.1-alpha1

[1.5.1-alpha1]: https://github.com/greenbone/user-management-frontend/compare/v1.5.0...v1.5.1-alpha1


### Version 1.5.0

#### Added
* translations (#679) [93794aa](https://github.com/greenbone/user-management-frontend/commit/93794aa)

#### Changed
* 404 Page (#683) [78fee57](https://github.com/greenbone/user-management-frontend/commit/78fee57)
* enable OSI Header config (#677) [9f64354](https://github.com/greenbone/user-management-frontend/commit/9f64354)
* enable horizontal scrolling < 1200 (#672) [6efcaba](https://github.com/greenbone/user-management-frontend/commit/6efcaba)
* modals should not close (#675) [0be2209](https://github.com/greenbone/user-management-frontend/commit/0be2209)
* http only cookie (#669) [3d37b9f](https://github.com/greenbone/user-management-frontend/commit/3d37b9f)

#### Bug Fixes
* silentCheckSsoRedirectUri (#684) [77e96b6](https://github.com/greenbone/user-management-frontend/commit/77e96b6)

[1.5.0]: https://github.com/greenbone/user-management-frontend/compare/v1.4.0...v1.5.0


### Version 1.4.1-alpha6

[1.4.1-alpha6]: https://github.com/greenbone/user-management-frontend/compare/v1.4.1-alpha5...v1.4.1-alpha6


### Version 1.4.1-alpha5

#### Added
* translations (#679) [93794aa](https://github.com/greenbone/user-management-frontend/commit/93794aa)

#### Changed
* enable OSI Header config (#677) [9f64354](https://github.com/greenbone/user-management-frontend/commit/9f64354)

[1.4.1-alpha5]: https://github.com/greenbone/user-management-frontend/compare/v1.4.1-alpha4...v1.4.1-alpha5


### Version 1.4.1-alpha4

[1.4.1-alpha4]: https://github.com/greenbone/user-management-frontend/compare/v1.4.1-alpha3...v1.4.1-alpha4


### Version 1.4.1-alpha3

#### Changed
* enable horizontal scrolling < 1200 (#672) [6efcaba](https://github.com/greenbone/user-management-frontend/commit/6efcaba)

[1.4.1-alpha3]: https://github.com/greenbone/user-management-frontend/compare/v1.4.1-alpha2...v1.4.1-alpha3


### Version 1.4.1-alpha2

#### Changed
* modals should not close (#675) [0be2209](https://github.com/greenbone/user-management-frontend/commit/0be2209)

[1.4.1-alpha2]: https://github.com/greenbone/user-management-frontend/compare/v1.4.1-alpha1...v1.4.1-alpha2


### Version 1.4.1-alpha1

#### Changed
* http only cookie (#669) [3d37b9f](https://github.com/greenbone/user-management-frontend/commit/3d37b9f)

[1.4.1-alpha1]: https://github.com/greenbone/user-management-frontend/compare/v1.4.0...v1.4.1-alpha1


### Version 1.4.0

[1.4.0]: https://github.com/greenbone/user-management-frontend/compare/v1.3.0...v1.4.0


### Version 1.3.0

#### Changed
* update ui-lib to 1.2.0 (#665) [ad8d586](https://github.com/greenbone/user-management-frontend/commit/ad8d586)

[1.3.0]: https://github.com/greenbone/user-management-frontend/compare/v1.2.0...v1.3.0


### Version 1.2.0

#### Changed
* ui-lib version (#641) [6c43a0b](https://github.com/greenbone/user-management-frontend/commit/6c43a0b)
* align with view service tests configuration (#644) [f6d682c](https://github.com/greenbone/user-management-frontend/commit/f6d682c)

[1.2.0]: https://github.com/greenbone/user-management-frontend/compare/v1.1.0...v1.2.0


### Version 1.1.1-alpha5

[1.1.1-alpha5]: https://github.com/greenbone/user-management-frontend/compare/v1.1.1-alpha4...v1.1.1-alpha5


### Version 1.1.1-alpha4

[1.1.1-alpha4]: https://github.com/greenbone/user-management-frontend/compare/v1.1.1-alpha3...v1.1.1-alpha4


### Version 1.1.1-alpha3

[1.1.1-alpha3]: https://github.com/greenbone/user-management-frontend/compare/v1.1.1-alpha2...v1.1.1-alpha3


### Version 1.1.1-alpha2

[1.1.1-alpha2]: https://github.com/greenbone/user-management-frontend/compare/v1.1.1-alpha1...v1.1.1-alpha2


### Version 1.1.1-alpha1

#### Changed
* ui-lib version (#641) [6c43a0b](https://github.com/greenbone/user-management-frontend/commit/6c43a0b)
* align with view service tests configuration (#644) [f6d682c](https://github.com/greenbone/user-management-frontend/commit/f6d682c)

[1.1.1-alpha1]: https://github.com/greenbone/user-management-frontend/compare/v1.1.0...v1.1.1-alpha1


### Version 1.1.0

#### Added
* SBOM action with trivy (#617) [ec069c4](https://github.com/greenbone/user-management-frontend/commit/ec069c4)

#### Changed
* replace patch with hotfix in release.yml (#626) [f56da07](https://github.com/greenbone/user-management-frontend/commit/f56da07)
* use new ui-lib package (#628) [a9b0151](https://github.com/greenbone/user-management-frontend/commit/a9b0151)

[1.1.0]: https://github.com/greenbone/user-management-frontend/compare/v1.0.7...v1.1.0


### Version 1.0.8-alpha5

#### Changed
* replace patch with hotfix in release.yml (#626) [f56da07](https://github.com/greenbone/user-management-frontend/commit/f56da07)

[1.0.8-alpha5]: https://github.com/greenbone/user-management-frontend/compare/v1.0.8-alpha4...v1.0.8-alpha5


## greenbone/user-management-backend

### Version 1.1.0

#### Added
* Add SBOM generation workflow [fece83b](https://github.com/greenbone/user-management-backend/commit/fece83b)
* add codecov workflow [0277d07](https://github.com/greenbone/user-management-backend/commit/0277d07)

#### Changed
* replace patch with hotfix in release.yml (#368) [83ebdc9](https://github.com/greenbone/user-management-backend/commit/83ebdc9)

#### Bug Fixes
* Add checkout to SBOM job steps [fa60c28](https://github.com/greenbone/user-management-backend/commit/fa60c28)

[1.1.0]: https://github.com/greenbone/user-management-backend/compare/v1.0.1...v1.1.0


### Version 1.0.2-alpha3

#### Bug Fixes
* Add checkout to SBOM job steps [fa60c28](https://github.com/greenbone/user-management-backend/commit/fa60c28)

[1.0.2-alpha3]: https://github.com/greenbone/user-management-backend/compare/v1.0.2-alpha2...v1.0.2-alpha3


### Version 1.0.2-alpha2

#### Added
* Add SBOM generation workflow [fece83b](https://github.com/greenbone/user-management-backend/commit/fece83b)

[1.0.2-alpha2]: https://github.com/greenbone/user-management-backend/compare/v1.0.2-alpha1...v1.0.2-alpha2


### Version 1.0.2-alpha1

#### Added
* add codecov workflow [0277d07](https://github.com/greenbone/user-management-backend/commit/0277d07)

[1.0.2-alpha1]: https://github.com/greenbone/user-management-backend/compare/v1.0.1...v1.0.2-alpha1


### Version 1.0.1

[1.0.1]: https://github.com/greenbone/user-management-backend/compare/v1.0.0...v1.0.1


### Version 1.0.1-alpha2

[1.0.1-alpha2]: https://github.com/greenbone/user-management-backend/compare/v1.0.1-alpha1...v1.0.1-alpha2


### Version 1.0.1-alpha1

[1.0.1-alpha1]: https://github.com/greenbone/user-management-backend/compare/v1.0.0...v1.0.1-alpha1


### Version 1.0.0

[1.0.0]: https://github.com/greenbone/user-management-backend/compare/v0.4.3...v1.0.0


### Version 0.4.3

[0.4.3]: https://github.com/greenbone/user-management-backend/compare/v0.4.2...v0.4.3


### Version 0.4.3-rc1

[0.4.3-rc1]: https://github.com/greenbone/user-management-backend/compare/v0.4.2...v0.4.3-rc1


### Version 0.4.2

#### Added
* add staticcheck.conf [615c2c1](https://github.com/greenbone/user-management-backend/commit/615c2c1)

#### Changed
* use makefile target for linting [053e8e4](https://github.com/greenbone/user-management-backend/commit/053e8e4)

#### Bug Fixes
* error messages must be dispatched by Msg or Send method (zerologlint) (part 3) [ae93e9f](https://github.com/greenbone/user-management-backend/commit/ae93e9f)
* error messages must be dispatched by Msg or Send method (zerologlint) (part 2) [7a16da5](https://github.com/greenbone/user-management-backend/commit/7a16da5)
* error messages must be dispatched by Msg or Send method (zerologlint) [a270113](https://github.com/greenbone/user-management-backend/commit/a270113)

[0.4.2]: https://github.com/greenbone/user-management-backend/compare/v0.4.1...v0.4.2


### Version 0.4.1

#### Changed
* use startup.sh to set environment variables [fef0da8](https://github.com/greenbone/user-management-backend/commit/fef0da8)
* use startup.sh to set environment variables [5b7fa14](https://github.com/greenbone/user-management-backend/commit/5b7fa14)

[0.4.1]: https://github.com/greenbone/user-management-backend/compare/v0.4.0...v0.4.1


### Version 0.4.2-rc2

#### Changed
* use startup.sh to set environment variables [fef0da8](https://github.com/greenbone/user-management-backend/commit/fef0da8)
* use startup.sh to set environment variables [5b7fa14](https://github.com/greenbone/user-management-backend/commit/5b7fa14)

[0.4.2-rc2]: https://github.com/greenbone/user-management-backend/compare/v0.4.2-rc1...v0.4.2-rc2


### Version 0.4.2-rc1

[0.4.2-rc1]: https://github.com/greenbone/user-management-backend/compare/v0.4.2-alpha3...v0.4.2-rc1


### Version 0.4.2-alpha3

[0.4.2-alpha3]: https://github.com/greenbone/user-management-backend/compare/v0.4.2-alpha2...v0.4.2-alpha3


### Version 0.4.2-alpha2

[0.4.2-alpha2]: https://github.com/greenbone/user-management-backend/compare/v0.4.2-alpha1...v0.4.2-alpha2


### Version 0.4.2-alpha1

[0.4.2-alpha1]: https://github.com/greenbone/user-management-backend/compare/v0.4.1-rc1...v0.4.2-alpha1


### Version 0.4.1-rc1

[0.4.1-rc1]: https://github.com/greenbone/user-management-backend/compare/v0.4.0...v0.4.1-rc1


### Version 0.4.0

[0.4.0]: https://github.com/greenbone/user-management-backend/compare/v0.3.13...v0.4.0


### Version 0.3.14-alpha1

[0.3.14-alpha1]: https://github.com/greenbone/user-management-backend/compare/v0.3.13...v0.3.14-alpha1


### Version 0.3.13

#### Added
* set a default role if no roles are applied by the FE [4b76e4e](https://github.com/greenbone/user-management-backend/commit/4b76e4e)

#### Changed
* push.yml workflow name (#311) [371e45d](https://github.com/greenbone/user-management-backend/commit/371e45d)

#### Bug Fixes
* tests [b27acf0](https://github.com/greenbone/user-management-backend/commit/b27acf0)
* docker compose [12be77e](https://github.com/greenbone/user-management-backend/commit/12be77e)

[0.3.13]: https://github.com/greenbone/user-management-backend/compare/v0.3.12...v0.3.13


### Version 0.3.13-alpha8

[0.3.13-alpha8]: https://github.com/greenbone/user-management-backend/compare/v0.3.13-alpha7...v0.3.13-alpha8


### Version 0.3.13-alpha7

#### Added
* set a default role if no roles are applied by the FE [4b76e4e](https://github.com/greenbone/user-management-backend/commit/4b76e4e)

#### Changed
* push.yml workflow name (#311) [371e45d](https://github.com/greenbone/user-management-backend/commit/371e45d)

[0.3.13-alpha7]: https://github.com/greenbone/user-management-backend/compare/v0.3.13-alpha6...v0.3.13-alpha7


### Version 0.3.13-alpha6

[0.3.13-alpha6]: https://github.com/greenbone/user-management-backend/compare/v0.3.13-alpha5...v0.3.13-alpha6


### Version 0.3.13-alpha5

[0.3.13-alpha5]: https://github.com/greenbone/user-management-backend/compare/v0.3.13-alpha4...v0.3.13-alpha5


### Version 0.3.13-alpha4

[0.3.13-alpha4]: https://github.com/greenbone/user-management-backend/compare/v0.3.13-alpha3...v0.3.13-alpha4


### Version 0.3.13-alpha3

[0.3.13-alpha3]: https://github.com/greenbone/user-management-backend/compare/v0.3.13-alpha2...v0.3.13-alpha3


### Version 0.3.13-alpha2

#### Added
* add boilerplate file for license headers to mockery config [dc0af1f](https://github.com/greenbone/user-management-backend/commit/dc0af1f)
* swagger docu for update user [19040bd](https://github.com/greenbone/user-management-backend/commit/19040bd)

#### Removed
* ${{ vars.IMAGE_REGISTRY }} from push.yml (#265) [20d7eff](https://github.com/greenbone/user-management-backend/commit/20d7eff)

#### Bug Fixes
* tests [b27acf0](https://github.com/greenbone/user-management-backend/commit/b27acf0)
* docker compose [12be77e](https://github.com/greenbone/user-management-backend/commit/12be77e)
* revert upgrade of gorm.io/driver/postgres to v1.5.5 as it breaks build [d660f6b](https://github.com/greenbone/user-management-backend/commit/d660f6b)

[0.3.13-alpha2]: https://github.com/greenbone/user-management-backend/compare/v0.3.13-alpha1...v0.3.13-alpha2


### Version 0.3.12

#### Added
* add boilerplate file for license headers to mockery config [dc0af1f](https://github.com/greenbone/user-management-backend/commit/dc0af1f)
* swagger docu for update user [19040bd](https://github.com/greenbone/user-management-backend/commit/19040bd)

#### Removed
* ${{ vars.IMAGE_REGISTRY }} from push.yml (#265) [20d7eff](https://github.com/greenbone/user-management-backend/commit/20d7eff)

#### Changed
* use busybox as base image (#261) [7f62514](https://github.com/greenbone/user-management-backend/commit/7f62514)

#### Bug Fixes
* revert upgrade of gorm.io/driver/postgres to v1.5.5 as it breaks build [d660f6b](https://github.com/greenbone/user-management-backend/commit/d660f6b)

[0.3.12]: https://github.com/greenbone/user-management-backend/compare/v0.3.11...v0.3.12


### Version 0.3.13-alpha1

[0.3.13-alpha1]: https://github.com/greenbone/user-management-backend/compare/v0.3.12-rc2...v0.3.13-alpha1


## greenbone/opensight-opensearch

### Version 2.20.0

#### Changed
* replace patch with hotfix in release.yml (#63) [a1c2dc1](https://github.com/greenbone/opensight-opensearch/commit/a1c2dc1)

[2.20.0]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.5...v2.20.0


### Version 2.19.6-alpha4

[2.19.6-alpha4]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.6-alpha3...v2.19.6-alpha4


### Version 2.19.6-alpha3

[2.19.6-alpha3]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.6-alpha2...v2.19.6-alpha3


### Version 2.19.6-alpha2

#### Changed
* replace patch with hotfix in release.yml (#63) [a1c2dc1](https://github.com/greenbone/opensight-opensearch/commit/a1c2dc1)

[2.19.6-alpha2]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.6-alpha1...v2.19.6-alpha2


### Version 2.19.6-alpha1

[2.19.6-alpha1]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.5...v2.19.6-alpha1


### Version 2.19.5

#### Changed
* update opensearch from `2.18.0` to `2.19.2` ([#59](https://github.com/greenbone/opensight-opensearch/pull/59)) [ae4e8e7](https://github.com/greenbone/opensight-opensearch/commit/ae4e8e7b71a11dd25252cf788e8e6ef7beb40e03)

[2.19.5]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.4...v2.19.5


### Version 2.19.5-alpha1

[2.19.5-alpha1]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.4...v2.19.5-alpha1


### Version 2.19.4

#### Bug Fixes
* trap term and int signals and forward them to Opensearch (#57) [0d47ddc](https://github.com/greenbone/opensight-opensearch/commit/0d47ddc)
* trap term and int signals and forward them to Opensearch [dcea639](https://github.com/greenbone/opensight-opensearch/commit/dcea639)

[2.19.4]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.3...v2.19.4


### Version 2.19.4-alpha2

#### Bug Fixes
* trap term and int signals and forward them to Opensearch (#57) [0d47ddc](https://github.com/greenbone/opensight-opensearch/commit/0d47ddc)
* trap term and int signals and forward them to Opensearch [dcea639](https://github.com/greenbone/opensight-opensearch/commit/dcea639)

[2.19.4-alpha2]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.4-alpha1...v2.19.4-alpha2


### Version 2.19.4-alpha1

[2.19.4-alpha1]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.3...v2.19.4-alpha1


### Version 2.19.3

[2.19.3]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.2...v2.19.3


### Version 2.19.3-rc1

[2.19.3-rc1]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.2...v2.19.3-rc1


### Version 2.19.2

[2.19.2]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.1...v2.19.2


### Version 2.19.1

[2.19.1]: https://github.com/greenbone/opensight-opensearch/compare/v2.19.0...v2.19.1


### Version 2.19.0

[2.19.0]: https://github.com/greenbone/opensight-opensearch/compare/v2.18.2...v2.19.0


### Version 2.18.2

#### Changed
* use uid/gid 10001 for opensearch (#48) [15166a4](https://github.com/greenbone/opensight-opensearch/commit/15166a4)

[2.18.2]: https://github.com/greenbone/opensight-opensearch/compare/v2.18.1...v2.18.2


### Version 2.18.2-alpha1


### Version 2.18.1

#### Added
* support reading secrets from files (#46) [51757d7](https://github.com/greenbone/opensight-opensearch/commit/51757d7)

[2.18.1]: https://github.com/greenbone/opensight-opensearch/compare/v2.18.0...v2.18.1


### Version 2.18.0

#### Changed
* to new product compose workflow (#44) [0c19c8e](https://github.com/greenbone/opensight-opensearch/commit/0c19c8e)

[2.18.0]: https://github.com/greenbone/opensight-opensearch/compare/v2.17.0...v2.18.0


### Version 2.17.0

[2.17.0]: https://github.com/greenbone/opensight-opensearch/compare/v2.16.0...v2.17.0


### Version 2.16.0

[2.16.0]: https://github.com/greenbone/opensight-opensearch/compare/v2.15.0...v2.16.0


### Version 2.15.0

[2.15.0]: https://github.com/greenbone/opensight-opensearch/compare/v2.14.1...v2.15.0


## greenbone/opensight-ingress

### Version 1.29.0

#### Added
* A job to build and push SBOM with trivy (#20) [c2b1042](https://github.com/greenbone/opensight-ingress/commit/c2b1042)

#### Removed
* Job to generate and push SBOM (#22) [d039c81](https://github.com/greenbone/opensight-ingress/commit/d039c81)

#### Changed
* replace patch with hotfix in release.yml (#21) [6cfb0a2](https://github.com/greenbone/opensight-ingress/commit/6cfb0a2)

#### Bug Fixes
* exclude /proc (#23) [7339cd6](https://github.com/greenbone/opensight-ingress/commit/7339cd6)

[1.29.0]: https://github.com/greenbone/opensight-ingress/compare/v1.28.2...v1.29.0


### Version 1.28.3-alpha1

#### Added
* A job to build and push SBOM with trivy (#20) [c2b1042](https://github.com/greenbone/opensight-ingress/commit/c2b1042)

[1.28.3-alpha1]: https://github.com/greenbone/opensight-ingress/compare/v1.28.2...v1.28.3-alpha1


### Version 1.28.2

[1.28.2]: https://github.com/greenbone/opensight-ingress/compare/v1.28.1...v1.28.2


### Version 1.28.1

#### Added
* configuration for SBOM uploads (#15) [8b0c257](https://github.com/greenbone/opensight-ingress/commit/8b0c257)
* Configure stream context to allow ssl pass through for websockets (#14) [6cf7e86](https://github.com/greenbone/opensight-ingress/commit/6cf7e86)

#### Changed
* Move maps and locations to compose (#17) [ce33780](https://github.com/greenbone/opensight-ingress/commit/ce33780)

[1.28.1]: https://github.com/greenbone/opensight-ingress/compare/v1.28.0...v1.28.1


### Version 1.28.1-alpha6

#### Changed
* Move maps and locations to compose (#17) [ce33780](https://github.com/greenbone/opensight-ingress/commit/ce33780)

[1.28.1-alpha6]: https://github.com/greenbone/opensight-ingress/compare/v1.28.1-alpha5...v1.28.1-alpha6


### Version 1.28.1-alpha5


### Version 1.28.1-alpha4

[1.28.1-alpha4]: https://github.com/greenbone/opensight-ingress/compare/v1.28.1-alpha3...v1.28.1-alpha4


### Version 1.28.1-alpha3

#### Added
* configuration for SBOM uploads (#15) [8b0c257](https://github.com/greenbone/opensight-ingress/commit/8b0c257)

[1.28.1-alpha3]: https://github.com/greenbone/opensight-ingress/compare/v1.28.1-alpha2...v1.28.1-alpha3


### Version 1.28.1-alpha2

#### Added
* Configure stream context to allow ssl pass through for websockets (#14) [6cf7e86](https://github.com/greenbone/opensight-ingress/commit/6cf7e86)

[1.28.1-alpha2]: https://github.com/greenbone/opensight-ingress/compare/v1.28.1-alpha1...v1.28.1-alpha2


### Version 1.28.1-alpha1

[1.28.1-alpha1]: https://github.com/greenbone/opensight-ingress/compare/v1.28.0...v1.28.1-alpha1


### Version 1.28.0

#### Added
* Nginx configuration to allow websockets (#12) [61e3179](https://github.com/greenbone/opensight-ingress/commit/61e3179)

#### Changed
* use uid/gid 10004 for ingress nginx (#11) [eb2a9a6](https://github.com/greenbone/opensight-ingress/commit/eb2a9a6)

[1.28.0]: https://github.com/greenbone/opensight-ingress/compare/v1.27.4...v1.28.0


### Version 1.27.5-alpha2

#### Added
* Nginx configuration to allow websockets (#12) [61e3179](https://github.com/greenbone/opensight-ingress/commit/61e3179)

#### Changed
* use uid/gid 10004 for ingress nginx (#11) [eb2a9a6](https://github.com/greenbone/opensight-ingress/commit/eb2a9a6)

[1.27.5-alpha2]: https://github.com/greenbone/opensight-ingress/compare/v1.27.5-alpha1...v1.27.5-alpha2


## greenbone/opensight-notification-service

### Version 0.12.0

#### Added
* add register origins endpoint [03672d3](https://github.com/greenbone/opensight-notification-service/commit/03672d3)
* `.idea/` to git ignore (#155) [08d489a](https://github.com/greenbone/opensight-notification-service/commit/08d489a)
* `.idea/` to git ignore [ef53210](https://github.com/greenbone/opensight-notification-service/commit/ef53210)

#### Changed
* split `originUri` into `originClass` and `originResourceID` [a2100ff](https://github.com/greenbone/opensight-notification-service/commit/a2100ff)
* [VTI-778] Reuse sqlx connection for psql autoMigrate (#186) [6fbc177](https://github.com/greenbone/opensight-notification-service/commit/6fbc177)
* [VTI-778] Reuse sqlx connection for psql autoMigrate [dbdd1e9](https://github.com/greenbone/opensight-notification-service/commit/dbdd1e9)

#### Bug Fixes
* translations for Mattermost (#184) [389b3a7](https://github.com/greenbone/opensight-notification-service/commit/389b3a7)
* translations for Mattermost [ffffb08](https://github.com/greenbone/opensight-notification-service/commit/ffffb08)

[0.12.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.11.0...v0.12.0


### Version 0.11.1-alpha17

[0.11.1-alpha17]: https://github.com/greenbone/opensight-notification-service/compare/v0.11.1-alpha16...v0.11.1-alpha17


### Version 0.11.1-alpha16

#### Added
* add register origins endpoint [03672d3](https://github.com/greenbone/opensight-notification-service/commit/03672d3)

#### Changed
* split `originUri` into `originClass` and `originResourceID` [a2100ff](https://github.com/greenbone/opensight-notification-service/commit/a2100ff)

[0.11.1-alpha16]: https://github.com/greenbone/opensight-notification-service/compare/v0.11.1-alpha15...v0.11.1-alpha16


## greenbone/opensight-notification-frontend


## Fixed CVEs

### asset-management-backend.v1.48.1

- GO-2026-5932 (golang.org/x/crypto v0.58.0, UNKNOWN)
- CVE-2026-78661 (golang.org/x/net v0.60.0, HIGH)
- CVE-2026-97044 (golang.org/x/net v0.60.0, HIGH)
- CVE-2026-97045 (golang.org/x/net v0.60.0, MEDIUM)
- CVE-2026-97047 (golang.org/x/net v0.60.0, HIGH)
- CVE-2026-97044 (stdlib v1.27.4, HIGH)
- CVE-2026-97047 (stdlib v1.27.4, HIGH)
- CVE-2026-97048 (stdlib v1.27.4, HIGH)
- CVE-2026-97049 (stdlib v1.27.4, HIGH)
- CVE-2026-97050 (stdlib v1.27.4, HIGH)
- CVE-2026-97053 (stdlib v1.27.4, HIGH)
