# Product asset

## Table of Services
1. [greenbone/asset-management-backend](#greenboneasset-management-backend)
2. [greenbone/asset-management-frontend](#greenboneasset-management-frontend)
3. [greenbone/opensight-postgres](#greenboneopensight-postgres)
4. [greenbone/opensight-keycloak](#greenboneopensight-keycloak)
5. [greenbone/opensight-opensearch](#greenboneopensight-opensearch)
6. [greenbone/opensight-ingress](#greenboneopensight-ingress)
7. [greenbone/opensight-notification-service](#greenboneopensight-notification-service)
8. [greenbone/opensight-notification-frontend](#greenboneopensight-notification-frontend)


## Current Services
| Service | Version |
|-|-|
| greenbone/asset-management-backend | 1.48.0 |
| greenbone/asset-management-frontend | 1.49.0 |
| greenbone/opensight-postgres | 17.12.1 |
| greenbone/opensight-keycloak | 100.4.0 |
| greenbone/opensight-opensearch | 2.23.0 |
| greenbone/opensight-ingress | 1.36.0 |
| greenbone/opensight-notification-service | 0.27.0 |
| greenbone/opensight-notification-frontend | 1.23.0 |


## CVEs

[Fixed CVEs](#Fixed-CVEs)

## greenbone/asset-management-backend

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


### Version 1.41.1-alpha5

[1.41.1-alpha5]: https://github.com/greenbone/asset-management-backend/compare/v1.41.1-alpha4...v1.41.1-alpha5


### Version 1.41.1-alpha4

#### Bug Fixes
* Handle assets without an appliance during indexing [a29dd1db](https://github.com/greenbone/asset-management-backend/commit/a29dd1db)
* Restore vulnerability exports with authenticated OpenSearch [4f772137](https://github.com/greenbone/asset-management-backend/commit/4f772137)

[1.41.1-alpha4]: https://github.com/greenbone/asset-management-backend/compare/v1.41.1-alpha3...v1.41.1-alpha4


### Version 1.41.1-alpha3

#### Added
* Support detailed list JSON exports [3541044d](https://github.com/greenbone/asset-management-backend/commit/3541044d)

#### Changed
* Fix export cancellation, cleanup, and progress ordering [b5d5394d](https://github.com/greenbone/asset-management-backend/commit/b5d5394d)
* shorten description texts [cc63fa63](https://github.com/greenbone/asset-management-backend/commit/cc63fa63)
* Fix export cancellation, cleanup, and progress ordering [2ee0a30f](https://github.com/greenbone/asset-management-backend/commit/2ee0a30f)
* shorten description texts [d2ea294f](https://github.com/greenbone/asset-management-backend/commit/d2ea294f)

#### Bug Fixes
* Preserve detailed export severity metadata [b2e80501](https://github.com/greenbone/asset-management-backend/commit/b2e80501)
* Keep detailed export schema dependency tidy [11b28ba2](https://github.com/greenbone/asset-management-backend/commit/11b28ba2)
* Restore Criticality sorting in PostgreSQL asset exports [f307cde7](https://github.com/greenbone/asset-management-backend/commit/f307cde7)
* Restore Criticality sorting in PostgreSQL asset exports [2dfb7b83](https://github.com/greenbone/asset-management-backend/commit/2dfb7b83)

[1.41.1-alpha3]: https://github.com/greenbone/asset-management-backend/compare/v1.41.1-alpha2...v1.41.1-alpha3


### Version 1.41.1-alpha2

#### Added
* Asset matcher [eef28a62](https://github.com/greenbone/asset-management-backend/commit/eef28a62)

#### Changed
* Make PostgreSQL main-store mode independent of OpenSearch (#2281) [67c96a56](https://github.com/greenbone/asset-management-backend/commit/67c96a56)
* Add golden image clone scenarios to the matcher tests [00b682e3](https://github.com/greenbone/asset-management-backend/commit/00b682e3)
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
* Merge identity tables into asset_identifier [730d5ac7](https://github.com/greenbone/asset-management-backend/commit/730d5ac7)
* Replace cloud source types with connector types [e9f3e280](https://github.com/greenbone/asset-management-backend/commit/e9f3e280)
* Drop blocked merges and received time from identity tables [15295ee4](https://github.com/greenbone/asset-management-backend/commit/15295ee4)
* Add asset identity tables [41332667](https://github.com/greenbone/asset-management-backend/commit/41332667)

#### Dependencies
* Bump golang (#2268) [7e0d7c7c](https://github.com/greenbone/asset-management-backend/commit/7e0d7c7c)

[1.41.1-alpha2]: https://github.com/greenbone/asset-management-backend/compare/v1.41.1-alpha1...v1.41.1-alpha2


### Version 1.40.1

[1.40.1]: https://github.com/greenbone/asset-management-backend/compare/v1.41.0...v1.40.1


### Version 1.41.1-alpha1

#### Added
* Asset identifier normalizer [d22e85a5](https://github.com/greenbone/asset-management-backend/commit/d22e85a5)

#### Changed
* Reject the tls key hash until the certificate is checked against the host [18af3ce5](https://github.com/greenbone/asset-management-backend/commit/18af3ce5)
* Move identifier normalizer to assetIdentity [ba10031b](https://github.com/greenbone/asset-management-backend/commit/ba10031b)
* Rename identifier kind to asset identifier type [d2a3255a](https://github.com/greenbone/asset-management-backend/commit/d2a3255a)
* Add identifier kinds [a96fc110](https://github.com/greenbone/asset-management-backend/commit/a96fc110)
* drop unused columns from asset [beeb4c8f](https://github.com/greenbone/asset-management-backend/commit/beeb4c8f)

[1.41.1-alpha1]: https://github.com/greenbone/asset-management-backend/compare/v1.41.0...v1.41.1-alpha1


## greenbone/asset-management-frontend

### Version 1.49.0

#### Bug Fixes
* Prevent login retries from reusing Keycloak callbacks (#1983) [98a34ec3](https://github.com/greenbone/asset-management-frontend/commit/98a34ec3)
* Submit tag permission users by ID (#1982) [28490322](https://github.com/greenbone/asset-management-frontend/commit/28490322)

[1.49.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.48.0...v1.49.0


### Version 1.48.1-alpha2

#### Bug Fixes
* Prevent login retries from reusing Keycloak callbacks (#1983) [98a34ec3](https://github.com/greenbone/asset-management-frontend/commit/98a34ec3)

[1.48.1-alpha2]: https://github.com/greenbone/asset-management-frontend/compare/v1.48.1-alpha1...v1.48.1-alpha2


### Version 1.48.1-alpha1

#### Bug Fixes
* Submit tag permission users by ID (#1982) [28490322](https://github.com/greenbone/asset-management-frontend/commit/28490322)

[1.48.1-alpha1]: https://github.com/greenbone/asset-management-frontend/compare/v1.48.0...v1.48.1-alpha1


### Version 1.48.0

#### Added
* Appliance scopes [0973dd8a](https://github.com/greenbone/asset-management-frontend/commit/0973dd8a)

#### Changed
* Improve the Scopes settings layout (#1979) [ec71a567](https://github.com/greenbone/asset-management-frontend/commit/ec71a567)
* Read the scope of an appliance from the appliance list [795ad519](https://github.com/greenbone/asset-management-frontend/commit/795ad519)
* Scope form rules, asset counts and scope column for sources [9434a062](https://github.com/greenbone/asset-management-frontend/commit/9434a062)

#### Bug Fixes
* Show a loading and an error state in the scope form [5e423d0d](https://github.com/greenbone/asset-management-frontend/commit/5e423d0d)

[1.48.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.47.0...v1.48.0


### Version 1.47.1-alpha2

#### Changed
* Improve the Scopes settings layout (#1979) [ec71a567](https://github.com/greenbone/asset-management-frontend/commit/ec71a567)

[1.47.1-alpha2]: https://github.com/greenbone/asset-management-frontend/compare/v1.47.1-alpha1...v1.47.1-alpha2


### Version 1.47.1-alpha1

#### Added
* Appliance scopes [0973dd8a](https://github.com/greenbone/asset-management-frontend/commit/0973dd8a)

#### Changed
* Read the scope of an appliance from the appliance list [795ad519](https://github.com/greenbone/asset-management-frontend/commit/795ad519)
* Scope form rules, asset counts and scope column for sources [9434a062](https://github.com/greenbone/asset-management-frontend/commit/9434a062)

#### Bug Fixes
* Show a loading and an error state in the scope form [5e423d0d](https://github.com/greenbone/asset-management-frontend/commit/5e423d0d)

[1.47.1-alpha1]: https://github.com/greenbone/asset-management-frontend/compare/v1.47.0...v1.47.1-alpha1


### Version 1.47.0

[1.47.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.46.0...v1.47.0


### Version 1.46.0

#### Removed
* Remove-Migration-for-OSI-1.7 (#1974) [b6f504a5](https://github.com/greenbone/asset-management-frontend/commit/b6f504a5)

#### Changed
* Clarify next import dates and schedule states (#1968) [a5bf4448](https://github.com/greenbone/asset-management-frontend/commit/a5bf4448)
* Update UI library to 2.24.1 (#1962) [3ec5e445](https://github.com/greenbone/asset-management-frontend/commit/3ec5e445)

[1.46.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.45.0...v1.46.0


### Version 1.45.1-alpha4

#### Removed
* Remove-Migration-for-OSI-1.7 (#1974) [b6f504a5](https://github.com/greenbone/asset-management-frontend/commit/b6f504a5)

[1.45.1-alpha4]: https://github.com/greenbone/asset-management-frontend/compare/v1.45.1-alpha3...v1.45.1-alpha4


### Version 1.45.1-alpha3

[1.45.1-alpha3]: https://github.com/greenbone/asset-management-frontend/compare/v1.45.1-alpha2...v1.45.1-alpha3


### Version 1.45.1-alpha2

#### Changed
* Clarify next import dates and schedule states (#1968) [a5bf4448](https://github.com/greenbone/asset-management-frontend/commit/a5bf4448)

[1.45.1-alpha2]: https://github.com/greenbone/asset-management-frontend/compare/v1.45.1-alpha1...v1.45.1-alpha2


### Version 1.45.1-alpha1

#### Changed
* Update UI library to 2.24.1 (#1962) [3ec5e445](https://github.com/greenbone/asset-management-frontend/commit/3ec5e445)

[1.45.1-alpha1]: https://github.com/greenbone/asset-management-frontend/compare/v1.45.0...v1.45.1-alpha1


### Version 1.45.0

[1.45.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.44.0...v1.45.0


### Version 1.44.0

[1.44.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.43.0...v1.44.0


### Version 1.43.0

[1.43.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.42.0...v1.43.0


### Version 1.42.0

#### Changed
* Turn off asset sources and identity details feature flags (#1961) [83b1d544](https://github.com/greenbone/asset-management-frontend/commit/83b1d544)

[1.42.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.41.0...v1.42.0


### Version 1.41.0

[1.41.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.40.0...v1.41.0


### Version 1.40.0

#### Added
* Offer detailed list JSON exports (#1940) [0ff5ceed](https://github.com/greenbone/asset-management-frontend/commit/0ff5ceed)
* Export detailed dashboard reports as portable HTML (#1946) [4331180e](https://github.com/greenbone/asset-management-frontend/commit/4331180e)
* Export dashboard management summaries as portable HTML (#1945) [633cd639](https://github.com/greenbone/asset-management-frontend/commit/633cd639)
* feature flag to envs [644425f9](https://github.com/greenbone/asset-management-frontend/commit/644425f9)
* feature flag [32803f7e](https://github.com/greenbone/asset-management-frontend/commit/32803f7e)
* show identity details and IP history on asset detail page [5d848d3d](https://github.com/greenbone/asset-management-frontend/commit/5d848d3d)

#### Changed
* Update UI library to 2.24.0 (#1960) [6f54b769](https://github.com/greenbone/asset-management-frontend/commit/6f54b769)
* Improve exports and enable asset identity details and sources (#1954) [6ab8c672](https://github.com/greenbone/asset-management-frontend/commit/6ab8c672)

#### Bug Fixes
* Update vulnerable frontend dependencies (ARTOSI-1235) (#1952) [bbbfca1c](https://github.com/greenbone/asset-management-frontend/commit/bbbfca1c)
* show migration note only for OSI users (#1959) [8556152c](https://github.com/greenbone/asset-management-frontend/commit/8556152c)
* Export HTML reports under restrictive image policies (ARTOSI-1289) (#1955) [88cc8116](https://github.com/greenbone/asset-management-frontend/commit/88cc8116)

[1.40.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.39.0...v1.40.0


### Version 1.39.1-alpha8

#### Changed
* Update UI library to 2.24.0 (#1960) [6f54b769](https://github.com/greenbone/asset-management-frontend/commit/6f54b769)

[1.39.1-alpha8]: https://github.com/greenbone/asset-management-frontend/compare/v1.39.1-alpha7...v1.39.1-alpha8


### Version 1.39.1-alpha7

#### Bug Fixes
* Update vulnerable frontend dependencies (ARTOSI-1235) (#1952) [bbbfca1c](https://github.com/greenbone/asset-management-frontend/commit/bbbfca1c)

[1.39.1-alpha7]: https://github.com/greenbone/asset-management-frontend/compare/v1.39.1-alpha6...v1.39.1-alpha7


### Version 1.39.1-alpha6

[1.39.1-alpha6]: https://github.com/greenbone/asset-management-frontend/compare/v1.39.1-alpha5...v1.39.1-alpha6


### Version 1.39.1-alpha5

#### Bug Fixes
* show migration note only for OSI users (#1959) [8556152c](https://github.com/greenbone/asset-management-frontend/commit/8556152c)

[1.39.1-alpha5]: https://github.com/greenbone/asset-management-frontend/compare/v1.39.1-alpha4...v1.39.1-alpha5


### Version 1.39.1-alpha4

[1.39.1-alpha4]: https://github.com/greenbone/asset-management-frontend/compare/v1.39.1-alpha3...v1.39.1-alpha4


### Version 1.39.1-alpha3

#### Bug Fixes
* Export HTML reports under restrictive image policies (ARTOSI-1289) (#1955) [88cc8116](https://github.com/greenbone/asset-management-frontend/commit/88cc8116)

[1.39.1-alpha3]: https://github.com/greenbone/asset-management-frontend/compare/v1.39.1-alpha2...v1.39.1-alpha3


### Version 1.39.1-alpha2

#### Added
* Offer detailed list JSON exports (#1940) [0ff5ceed](https://github.com/greenbone/asset-management-frontend/commit/0ff5ceed)
* Export detailed dashboard reports as portable HTML (#1946) [4331180e](https://github.com/greenbone/asset-management-frontend/commit/4331180e)
* Export dashboard management summaries as portable HTML (#1945) [633cd639](https://github.com/greenbone/asset-management-frontend/commit/633cd639)

#### Changed
* Improve exports and enable asset identity details and sources (#1954) [6ab8c672](https://github.com/greenbone/asset-management-frontend/commit/6ab8c672)

[1.39.1-alpha2]: https://github.com/greenbone/asset-management-frontend/compare/v1.39.1-alpha1...v1.39.1-alpha2


### Version 1.39.1-alpha1

#### Added
* feature flag to envs [644425f9](https://github.com/greenbone/asset-management-frontend/commit/644425f9)
* feature flag [32803f7e](https://github.com/greenbone/asset-management-frontend/commit/32803f7e)
* show identity details and IP history on asset detail page [5d848d3d](https://github.com/greenbone/asset-management-frontend/commit/5d848d3d)

[1.39.1-alpha1]: https://github.com/greenbone/asset-management-frontend/compare/v1.39.0...v1.39.1-alpha1


### Version 1.39.0

#### Added
* sources and merge status to assets table (#1914) [fab6743d](https://github.com/greenbone/asset-management-frontend/commit/fab6743d)

#### Changed
* CI worflows on all branches (#1912) [9d10fe1d](https://github.com/greenbone/asset-management-frontend/commit/9d10fe1d)

#### Bug Fixes
* duplicate error notifications (#1918) [d724b055](https://github.com/greenbone/asset-management-frontend/commit/d724b055)
* handle invalid API error responses with HTTP status fallback [8102a794](https://github.com/greenbone/asset-management-frontend/commit/8102a794)

[1.39.0]: https://github.com/greenbone/asset-management-frontend/compare/v1.38.0...v1.39.0


### Version 1.38.1-alpha4

[1.38.1-alpha4]: https://github.com/greenbone/asset-management-frontend/compare/v1.38.1-alpha3...v1.38.1-alpha4


### Version 1.38.1-alpha3

#### Added
* sources and merge status to assets table (#1914) [fab6743d](https://github.com/greenbone/asset-management-frontend/commit/fab6743d)

[1.38.1-alpha3]: https://github.com/greenbone/asset-management-frontend/compare/v1.38.1-alpha2...v1.38.1-alpha3


### Version 1.38.1-alpha2

#### Bug Fixes
* handle invalid API error responses with HTTP status fallback [8102a794](https://github.com/greenbone/asset-management-frontend/commit/8102a794)

[1.38.1-alpha2]: https://github.com/greenbone/asset-management-frontend/compare/v1.38.1-alpha1...v1.38.1-alpha2


## greenbone/opensight-keycloak

### Version 100.4.0

#### Dependencies
* Update Keycloak base image to 26.8.2-3 (#582) [0b80c6f](https://github.com/greenbone/opensight-keycloak/commit/0b80c6f)

[100.4.0]: https://github.com/greenbone/opensight-keycloak/compare/v100.3.0...v100.4.0


### Version 100.3.1-alpha1

#### Dependencies
* Update Keycloak base image to 26.8.2-3 (#582) [0b80c6f](https://github.com/greenbone/opensight-keycloak/commit/0b80c6f)

[100.3.1-alpha1]: https://github.com/greenbone/opensight-keycloak/compare/v100.3.0...v100.3.1-alpha1


### Version 100.3.0

#### Changed
* Add manage-realm to backend-client (#568) [4f0c9d5](https://github.com/greenbone/opensight-keycloak/commit/4f0c9d5)
* Assign the Admin API scope to CONTROL backend clients (#569) [54aa46d](https://github.com/greenbone/opensight-keycloak/commit/54aa46d)

#### Bug Fixes
* Restore asset permission user and group lookups (#576) [298404b](https://github.com/greenbone/opensight-keycloak/commit/298404b)
* Refresh Debian packages in sidecar runtime image (#560) [da5eb78](https://github.com/greenbone/opensight-keycloak/commit/da5eb78)

#### Dependencies
* Bump the python-packages group in /keycloak-sidecar with 4 updates (#566) [12d7ce5](https://github.com/greenbone/opensight-keycloak/commit/12d7ce5)

[100.3.0]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.1...v100.3.0


### Version 100.2.2-alpha4

#### Bug Fixes
* Restore asset permission user and group lookups (#576) [298404b](https://github.com/greenbone/opensight-keycloak/commit/298404b)

[100.2.2-alpha4]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.2-alpha3...v100.2.2-alpha4


### Version 100.2.2-alpha3

#### Bug Fixes
* Refresh Debian packages in sidecar runtime image (#560) [da5eb78](https://github.com/greenbone/opensight-keycloak/commit/da5eb78)

[100.2.2-alpha3]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.2-alpha2...v100.2.2-alpha3


### Version 100.2.2-alpha2

#### Changed
* Add manage-realm to backend-client (#568) [4f0c9d5](https://github.com/greenbone/opensight-keycloak/commit/4f0c9d5)

[100.2.2-alpha2]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.2-alpha1...v100.2.2-alpha2


### Version 100.2.2-alpha1

#### Changed
* Assign the Admin API scope to CONTROL backend clients (#569) [54aa46d](https://github.com/greenbone/opensight-keycloak/commit/54aa46d)

[100.2.2-alpha1]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.1...v100.2.2-alpha1


### Version 100.2.1

#### Added
* Add new client scan-control-backend and new role (#561) [cb75ffc](https://github.com/greenbone/opensight-keycloak/commit/cb75ffc)
* Trivy ignore refresh skill (#558) [7f09e8b](https://github.com/greenbone/opensight-keycloak/commit/7f09e8b)

#### Bug Fixes
* Reduce Trivy suppressions with fresh image evidence (#559) [8319689](https://github.com/greenbone/opensight-keycloak/commit/8319689)
* refresh temporary Trivy exceptions from CI images (#557) [4ba9cee](https://github.com/greenbone/opensight-keycloak/commit/4ba9cee)

#### Dependencies
* Bump keycloak/keycloak from 26.8.1 to 26.8.2 in /keycloak (#565) [e759728](https://github.com/greenbone/opensight-keycloak/commit/e759728)
* Bump esbuild from 0.27.4 to 0.28.2 in /keycloak-theme (#555) [fcacbc4](https://github.com/greenbone/opensight-keycloak/commit/fcacbc4)
* Bump @humanfs/node from 0.16.7 to 0.16.8 in /keycloak-theme (#501) [4ba52a4](https://github.com/greenbone/opensight-keycloak/commit/4ba52a4)
* Bump vite from 8.0.16 to 8.3.5 in /keycloak-theme (#541) [76f6b57](https://github.com/greenbone/opensight-keycloak/commit/76f6b57)
* Bump qs from 6.15.2 to 6.17.1 in /keycloak-theme (#554) [a7874f6](https://github.com/greenbone/opensight-keycloak/commit/a7874f6)
* Bump brace-expansion from 1.1.18 to 1.1.21 in /keycloak-theme (#531) [bdd88d7](https://github.com/greenbone/opensight-keycloak/commit/bdd88d7)
* Bump zod from 4.4.3 to 4.6.7 in /keycloak-theme (#545) [3dcbf34](https://github.com/greenbone/opensight-keycloak/commit/3dcbf34)
* Bump source-map-js from 1.2.1 to 1.2.2 in /keycloak-theme (#532) [6f22de4](https://github.com/greenbone/opensight-keycloak/commit/6f22de4)
* Bump python from 3.14-slim-trixie to 3.15-slim-trixie in /keycloak-sidecar (#550) [d78976d](https://github.com/greenbone/opensight-keycloak/commit/d78976d)
* Bump node from 26.12.1-trixie to 26.13.0-trixie in /keycloak (#551) [fb7d4d8](https://github.com/greenbone/opensight-keycloak/commit/fb7d4d8)
* Bump the python-packages group in /keycloak-sidecar with 3 updates (#552) [7eb0f7d](https://github.com/greenbone/opensight-keycloak/commit/7eb0f7d)

[100.2.1]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.0...v100.2.1


### Version 100.2.1-alpha7

#### Dependencies
* Bump keycloak/keycloak from 26.8.1 to 26.8.2 in /keycloak (#565) [e759728](https://github.com/greenbone/opensight-keycloak/commit/e759728)

[100.2.1-alpha7]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.1-alpha6...v100.2.1-alpha7


### Version 100.2.1-alpha6

#### Added
* Add new client scan-control-backend and new role (#561) [cb75ffc](https://github.com/greenbone/opensight-keycloak/commit/cb75ffc)

[100.2.1-alpha6]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.1-alpha5...v100.2.1-alpha6


### Version 100.2.1-alpha5

#### Added
* Trivy ignore refresh skill (#558) [7f09e8b](https://github.com/greenbone/opensight-keycloak/commit/7f09e8b)

#### Bug Fixes
* Reduce Trivy suppressions with fresh image evidence (#559) [8319689](https://github.com/greenbone/opensight-keycloak/commit/8319689)

[100.2.1-alpha5]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.1-alpha4...v100.2.1-alpha5


### Version 100.2.1-alpha4

#### Bug Fixes
* refresh temporary Trivy exceptions from CI images (#557) [4ba9cee](https://github.com/greenbone/opensight-keycloak/commit/4ba9cee)

#### Dependencies
* Bump esbuild from 0.27.4 to 0.28.2 in /keycloak-theme (#555) [fcacbc4](https://github.com/greenbone/opensight-keycloak/commit/fcacbc4)
* Bump @humanfs/node from 0.16.7 to 0.16.8 in /keycloak-theme (#501) [4ba52a4](https://github.com/greenbone/opensight-keycloak/commit/4ba52a4)
* Bump vite from 8.0.16 to 8.3.5 in /keycloak-theme (#541) [76f6b57](https://github.com/greenbone/opensight-keycloak/commit/76f6b57)
* Bump qs from 6.15.2 to 6.17.1 in /keycloak-theme (#554) [a7874f6](https://github.com/greenbone/opensight-keycloak/commit/a7874f6)

[100.2.1-alpha4]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.1-alpha3...v100.2.1-alpha4


### Version 100.2.1-alpha3

[100.2.1-alpha3]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.1-alpha2...v100.2.1-alpha3


### Version 100.2.1-alpha2

#### Dependencies
* Bump brace-expansion from 1.1.18 to 1.1.21 in /keycloak-theme (#531) [bdd88d7](https://github.com/greenbone/opensight-keycloak/commit/bdd88d7)
* Bump zod from 4.4.3 to 4.6.7 in /keycloak-theme (#545) [3dcbf34](https://github.com/greenbone/opensight-keycloak/commit/3dcbf34)
* Bump source-map-js from 1.2.1 to 1.2.2 in /keycloak-theme (#532) [6f22de4](https://github.com/greenbone/opensight-keycloak/commit/6f22de4)

[100.2.1-alpha2]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.1-alpha1...v100.2.1-alpha2


### Version 100.2.1-alpha1

#### Dependencies
* Bump python from 3.14-slim-trixie to 3.15-slim-trixie in /keycloak-sidecar (#550) [d78976d](https://github.com/greenbone/opensight-keycloak/commit/d78976d)
* Bump node from 26.12.1-trixie to 26.13.0-trixie in /keycloak (#551) [fb7d4d8](https://github.com/greenbone/opensight-keycloak/commit/fb7d4d8)
* Bump the python-packages group in /keycloak-sidecar with 3 updates (#552) [7eb0f7d](https://github.com/greenbone/opensight-keycloak/commit/7eb0f7d)

[100.2.1-alpha1]: https://github.com/greenbone/opensight-keycloak/compare/v100.2.0...v100.2.1-alpha1


### Version 100.2.0

#### Dependencies
* Bump storybook from 10.4.5 to 10.6.3 in /keycloak-theme (#546) [f93bf48](https://github.com/greenbone/opensight-keycloak/commit/f93bf48)
* Bump node from 26.12.0-trixie to 26.12.1-trixie in /keycloak (#543) [ea8c865](https://github.com/greenbone/opensight-keycloak/commit/ea8c865)
* Bump ruff from 0.17.1 to 0.17.2 in /keycloak-sidecar in the python-packages group across 1 directory (#544) [3bdde68](https://github.com/greenbone/opensight-keycloak/commit/3bdde68)
* Bump certifi from 2026.1.4 to 2026.10.19 in /keycloak-sidecar (#542) [785ad23](https://github.com/greenbone/opensight-keycloak/commit/785ad23)
* Bump shell-quote from 1.10.0 to 1.12.0 in /keycloak-theme (#536) [97c6094](https://github.com/greenbone/opensight-keycloak/commit/97c6094)
* Bump node from 26.10.0-trixie to 26.12.0-trixie in /keycloak (#538) [1900ab2](https://github.com/greenbone/opensight-keycloak/commit/1900ab2)
* Bump the python-packages group across 1 directory with 3 updates (#539) [34b537a](https://github.com/greenbone/opensight-keycloak/commit/34b537a)

[100.2.0]: https://github.com/greenbone/opensight-keycloak/compare/v100.1.1...v100.2.0


### Version 100.1.1

#### Changed
* update keycloak to `26.8.1` (#537) [6e70606](https://github.com/greenbone/opensight-keycloak/commit/6e70606)

#### Dependencies
* Bump urllib3 from 2.7.0 to 2.8.0 in /keycloak-sidecar (#529) [872cefd](https://github.com/greenbone/opensight-keycloak/commit/872cefd)
* Bump ruff from 0.16.9 to 0.16.10 in /keycloak-sidecar in the python-packages group (#528) [334e0b6](https://github.com/greenbone/opensight-keycloak/commit/334e0b6)

[100.1.1]: https://github.com/greenbone/opensight-keycloak/compare/v100.1.0...v100.1.1


### Version 100.1.1-alpha2

#### Changed
* update keycloak to `26.8.1` (#537) [6e70606](https://github.com/greenbone/opensight-keycloak/commit/6e70606)

[100.1.1-alpha2]: https://github.com/greenbone/opensight-keycloak/compare/v100.1.1-alpha1...v100.1.1-alpha2


### Version 100.1.1-alpha1

#### Dependencies
* Bump urllib3 from 2.7.0 to 2.8.0 in /keycloak-sidecar (#529) [872cefd](https://github.com/greenbone/opensight-keycloak/commit/872cefd)
* Bump ruff from 0.16.9 to 0.16.10 in /keycloak-sidecar in the python-packages group (#528) [334e0b6](https://github.com/greenbone/opensight-keycloak/commit/334e0b6)

[100.1.1-alpha1]: https://github.com/greenbone/opensight-keycloak/compare/v100.1.0...v100.1.1-alpha1


### Version 100.1.0

#### Changed
* update keycloak to `26.8.0` (#526) [5f58592](https://github.com/greenbone/opensight-keycloak/commit/5f58592)

#### Bug Fixes
* selecting identity provider mapper (#523) [9099ef9](https://github.com/greenbone/opensight-keycloak/commit/9099ef9)

#### Dependencies
* Bump node from 26.8.2-trixie to 26.10.0-trixie in /keycloak (#524) [188236b](https://github.com/greenbone/opensight-keycloak/commit/188236b)
* Bump ruff from 0.16.8 to 0.16.9 in /keycloak-sidecar in the python-packages group (#525) [65e351a](https://github.com/greenbone/opensight-keycloak/commit/65e351a)
* bump @babel/core from 7.29.0 to 7.29.7 in /keycloak-theme (#522) [fb63faf](https://github.com/greenbone/opensight-keycloak/commit/fb63faf)
* Bump js-yaml from 4.3.1 to 4.3.2 in /keycloak-theme (#512) [fadd233](https://github.com/greenbone/opensight-keycloak/commit/fadd233)
* Bump node from 26.7.0-trixie to 26.8.2-trixie in /keycloak (#519) [1326771](https://github.com/greenbone/opensight-keycloak/commit/1326771)
* Bump the python-packages group across 1 directory with 5 updates (#514) [44e75bb](https://github.com/greenbone/opensight-keycloak/commit/44e75bb)
* Bump codecov/codecov-action from 7.0.0 to 7.1.1 in the github-actions group (#518) [da7eeb8](https://github.com/greenbone/opensight-keycloak/commit/da7eeb8)

[100.1.0]: https://github.com/greenbone/opensight-keycloak/compare/v100.0.0...v100.1.0


### Version 100.0.1-alpha1

#### Bug Fixes
* selecting identity provider mapper (#523) [9099ef9](https://github.com/greenbone/opensight-keycloak/commit/9099ef9)

#### Dependencies
* bump @babel/core from 7.29.0 to 7.29.7 in /keycloak-theme (#522) [fb63faf](https://github.com/greenbone/opensight-keycloak/commit/fb63faf)
* Bump js-yaml from 4.3.1 to 4.3.2 in /keycloak-theme (#512) [fadd233](https://github.com/greenbone/opensight-keycloak/commit/fadd233)
* Bump node from 26.7.0-trixie to 26.8.2-trixie in /keycloak (#519) [1326771](https://github.com/greenbone/opensight-keycloak/commit/1326771)
* Bump the python-packages group across 1 directory with 5 updates (#514) [44e75bb](https://github.com/greenbone/opensight-keycloak/commit/44e75bb)
* Bump codecov/codecov-action from 7.0.0 to 7.1.1 in the github-actions group (#518) [da7eeb8](https://github.com/greenbone/opensight-keycloak/commit/da7eeb8)

[100.0.1-alpha1]: https://github.com/greenbone/opensight-keycloak/compare/v100.0.0...v100.0.1-alpha1


### Version 100.0.0

[100.0.0]: https://github.com/greenbone/opensight-keycloak/compare/v27.9.2...v100.0.0


### Version 27.9.2

#### Dependencies
* update to keycloak `26.7.4` - security fixes (#516) [85fb29d](https://github.com/greenbone/opensight-keycloak/commit/85fb29d)

[27.9.2]: https://github.com/greenbone/opensight-keycloak/compare/v27.9.1...v27.9.2


### Version 27.9.2-alpha1

#### Dependencies
* update to keycloak `26.7.4` - security fixes (#516) [85fb29d](https://github.com/greenbone/opensight-keycloak/commit/85fb29d)

[27.9.2-alpha1]: https://github.com/greenbone/opensight-keycloak/compare/v27.9.1...v27.9.2-alpha1


### Version 27.9.1

#### Dependencies
* Bump vitest from 4.1.9 to 4.1.11 in /keycloak-theme (#510) [4c6dad7](https://github.com/greenbone/opensight-keycloak/commit/4c6dad7)

[27.9.1]: https://github.com/greenbone/opensight-keycloak/compare/v27.9.0...v27.9.1


### Version 27.9.0

#### Bug Fixes
* update base image from debian bullseye to trixie (#507) [c8a612c](https://github.com/greenbone/opensight-keycloak/commit/c8a612c)
* extend request read timeout (#495) [c16bb33](https://github.com/greenbone/opensight-keycloak/commit/c16bb33)

#### Dependencies
* Bump the python-packages group across 1 directory with 2 updates (#486) [deb73ac](https://github.com/greenbone/opensight-keycloak/commit/deb73ac)

[27.9.0]: https://github.com/greenbone/opensight-keycloak/compare/v27.8.0...v27.9.0


### Version 27.8.1-alpha4

#### Bug Fixes
* update base image from debian bullseye to trixie (#507) [c8a612c](https://github.com/greenbone/opensight-keycloak/commit/c8a612c)

[27.8.1-alpha4]: https://github.com/greenbone/opensight-keycloak/compare/v27.8.1-alpha3...v27.8.1-alpha4


### Version 27.8.1-alpha3

[27.8.1-alpha3]: https://github.com/greenbone/opensight-keycloak/compare/v27.8.1-alpha2...v27.8.1-alpha3


## greenbone/opensight-opensearch

### Version 2.23.0

#### Changed
* update opensearch from 2.19.6 to 2.19.7 (#72) [87ba9dc](https://github.com/greenbone/opensight-opensearch/commit/87ba9dc)

[2.23.0]: https://github.com/greenbone/opensight-opensearch/compare/v2.22.0...v2.23.0


### Version 2.22.1-alpha1

#### Changed
* update opensearch from 2.19.6 to 2.19.7 (#72) [87ba9dc](https://github.com/greenbone/opensight-opensearch/commit/87ba9dc)

[2.22.1-alpha1]: https://github.com/greenbone/opensight-opensearch/compare/v2.22.0...v2.22.1-alpha1


### Version 2.22.0

#### Changed
* update opensearch from `2.19.5` to `2.19.6` ([#70](https://github.com/greenbone/opensight-opensearch/pull/70)) [e4e4f6a](https://github.com/greenbone/opensight-opensearch/commit/e4e4f6a9d23355aebb0c0e1ee6e944d013f7cfa5)

[2.22.0]: https://github.com/greenbone/opensight-opensearch/compare/v2.21.0...v2.22.0


### Version 2.21.1-alpha1

[2.21.1-alpha1]: https://github.com/greenbone/opensight-opensearch/compare/v2.21.0...v2.21.1-alpha1


### Version 2.21.0

#### Changed
* update opensearch from `2.19.4` to `2.19.5` ([#68](https://github.com/greenbone/opensight-opensearch/pull/68)) [ec8bf5c](https://github.com/greenbone/opensight-opensearch/commit/ec8bf5cd16acfb19af8875dfc8d67b0cb77919f3)

[2.21.0]: https://github.com/greenbone/opensight-opensearch/compare/v2.20.0...v2.21.0


### Version 2.20.1-alpha1

[2.20.1-alpha1]: https://github.com/greenbone/opensight-opensearch/compare/v2.20.0...v2.20.1-alpha1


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


### Version 2.14.2-alpha1

[2.14.2-alpha1]: https://github.com/greenbone/opensight-opensearch/compare/v2.14.1...v2.14.2-alpha1


### Version 2.14.1

#### Added
* added comment in the entrypoint script to make clear where the original comes from [686d204](https://github.com/greenbone/opensight-opensearch/commit/686d204)

#### Bug Fixes
* changed the KEYCLOAK_URL parameter to exclude http:// as this is already part of the environment variable [fa8ba88](https://github.com/greenbone/opensight-opensearch/commit/fa8ba88)
* perform a update of the security settings after startup to make shure the actual config is taken [7199365](https://github.com/greenbone/opensight-opensearch/commit/7199365)
* added new setup for keycloak authentication [4300e0e](https://github.com/greenbone/opensight-opensearch/commit/4300e0e)

[2.14.1]: https://github.com/greenbone/opensight-opensearch/compare/v2.14.0...v2.14.1


## greenbone/opensight-ingress

### Version 1.36.0

#### Changed
* Update Nginx base image version to 1.31.9 (#56) [b027fe0](https://github.com/greenbone/opensight-ingress/commit/b027fe0)

[1.36.0]: https://github.com/greenbone/opensight-ingress/compare/v1.35.0...v1.36.0


### Version 1.35.1-alpha1

#### Changed
* Update Nginx base image version to 1.31.9 (#56) [b027fe0](https://github.com/greenbone/opensight-ingress/commit/b027fe0)

[1.35.1-alpha1]: https://github.com/greenbone/opensight-ingress/compare/v1.35.0...v1.35.1-alpha1


### Version 1.35.0

#### Added
* Update Openvas Ingress Agent Control (#40) [9cee8fc](https://github.com/greenbone/opensight-ingress/commit/9cee8fc)

#### Changed
* Allow ipv6 (#41) [1850c44](https://github.com/greenbone/opensight-ingress/commit/1850c44)

#### Dependencies
* Bump nginxinc/nginx-unprivileged from 1.31.6 to 1.31.7 (#51) [f765f9d](https://github.com/greenbone/opensight-ingress/commit/f765f9d)

[1.35.0]: https://github.com/greenbone/opensight-ingress/compare/v1.34.0...v1.35.0


### Version 1.34.1-alpha2

#### Dependencies
* Bump nginxinc/nginx-unprivileged from 1.31.6 to 1.31.7 (#51) [f765f9d](https://github.com/greenbone/opensight-ingress/commit/f765f9d)

[1.34.1-alpha2]: https://github.com/greenbone/opensight-ingress/compare/v1.34.1-alpha1...v1.34.1-alpha2


### Version 1.34.1-alpha1

#### Added
* Update Openvas Ingress Agent Control (#40) [9cee8fc](https://github.com/greenbone/opensight-ingress/commit/9cee8fc)

#### Changed
* Allow ipv6 (#41) [1850c44](https://github.com/greenbone/opensight-ingress/commit/1850c44)

[1.34.1-alpha1]: https://github.com/greenbone/opensight-ingress/compare/v1.34.0...v1.34.1-alpha1


### Version 1.34.0

#### Dependencies
* Bump nginxinc/nginx-unprivileged from 1.31.5 to 1.31.6 (#38) [dfd0234](https://github.com/greenbone/opensight-ingress/commit/dfd0234)
* Bump nginxinc/nginx-unprivileged from 1.31.3 to 1.31.5 (#37) [ff02686](https://github.com/greenbone/opensight-ingress/commit/ff02686)

[1.34.0]: https://github.com/greenbone/opensight-ingress/compare/v1.33.0...v1.34.0


### Version 1.33.1-alpha2

#### Dependencies
* Bump nginxinc/nginx-unprivileged from 1.31.5 to 1.31.6 (#38) [dfd0234](https://github.com/greenbone/opensight-ingress/commit/dfd0234)

[1.33.1-alpha2]: https://github.com/greenbone/opensight-ingress/compare/v1.33.1-alpha1...v1.33.1-alpha2


### Version 1.33.1-alpha1

#### Dependencies
* Bump nginxinc/nginx-unprivileged from 1.31.3 to 1.31.5 (#37) [ff02686](https://github.com/greenbone/opensight-ingress/commit/ff02686)

[1.33.1-alpha1]: https://github.com/greenbone/opensight-ingress/compare/v1.33.0...v1.33.1-alpha1


### Version 1.33.0

#### Dependencies
* Bump nginxinc/nginx-unprivileged from 1.31.2 to 1.31.3 (#34) [d32e84f](https://github.com/greenbone/opensight-ingress/commit/d32e84f)

[1.33.0]: https://github.com/greenbone/opensight-ingress/compare/v1.32.0...v1.33.0


### Version 1.32.1-alpha1

#### Dependencies
* Bump nginxinc/nginx-unprivileged from 1.31.2 to 1.31.3 (#34) [d32e84f](https://github.com/greenbone/opensight-ingress/commit/d32e84f)

[1.32.1-alpha1]: https://github.com/greenbone/opensight-ingress/compare/v1.32.0...v1.32.1-alpha1


### Version 1.32.0

#### Dependencies
* Bump nginxinc/nginx-unprivileged from 1.31.1 to 1.31.2 (#33) [67b78d0](https://github.com/greenbone/opensight-ingress/commit/67b78d0)

[1.32.0]: https://github.com/greenbone/opensight-ingress/compare/v1.31.0...v1.32.0


### Version 1.31.1-alpha1

#### Dependencies
* Bump nginxinc/nginx-unprivileged from 1.31.1 to 1.31.2 (#33) [67b78d0](https://github.com/greenbone/opensight-ingress/commit/67b78d0)

[1.31.1-alpha1]: https://github.com/greenbone/opensight-ingress/compare/v1.31.0...v1.31.1-alpha1


### Version 1.31.0

[1.31.0]: https://github.com/greenbone/opensight-ingress/compare/v1.30.0...v1.31.0


### Version 1.30.1-alpha1

[1.30.1-alpha1]: https://github.com/greenbone/opensight-ingress/compare/v1.30.0...v1.30.1-alpha1


### Version 1.30.0

[1.30.0]: https://github.com/greenbone/opensight-ingress/compare/v1.29.0...v1.30.0

#### Bug Fixes

- Updated image containing new openssl version fixing several vulnerabilities.


### Version 1.29.1-alpha1

[1.29.1-alpha1]: https://github.com/greenbone/opensight-ingress/compare/v1.29.0...v1.29.1-alpha1


#### Bug Fixes

- Updated image containing new openssl version fixing several vulnerabilities.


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


### Version 1.27.5-alpha1


## greenbone/opensight-notification-service

### Version 0.27.0

#### Dependencies
* Bump the go-modules group across 1 directory with 13 updates (#281) [b9a4d31](https://github.com/greenbone/opensight-notification-service/commit/b9a4d31)
* Update Go to 1.27.4 (#280) [bf51dff](https://github.com/greenbone/opensight-notification-service/commit/bf51dff)
* Bump the go-modules group with 10 updates (#278) [de5e214](https://github.com/greenbone/opensight-notification-service/commit/de5e214)
* Bump the go-modules group with 10 updates [982e295](https://github.com/greenbone/opensight-notification-service/commit/982e295)

[0.27.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.26.0...v0.27.0


### Version 0.26.0

#### Bug Fixes
* clarify retry exhaust notification wording (#261) [28009b8](https://github.com/greenbone/opensight-notification-service/commit/28009b8)

#### Dependencies
* Bump the go-modules group with 4 updates (#272) [8ddfe96](https://github.com/greenbone/opensight-notification-service/commit/8ddfe96)
* Bump golang from 1.27.2-alpine to 1.27.3-alpine (#271) [6f50a51](https://github.com/greenbone/opensight-notification-service/commit/6f50a51)
* Bump the go-modules group with 4 updates (#270) [3d777b2](https://github.com/greenbone/opensight-notification-service/commit/3d777b2)

[0.26.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.25.0...v0.26.0


### Version 0.25.0

#### Bug Fixes
* make encryption secrets required (#266) [691eb23](https://github.com/greenbone/opensight-notification-service/commit/691eb23)

#### Dependencies
* Bump golang from 1.27.1-alpine to 1.27.2-alpine (#267) [e594e72](https://github.com/greenbone/opensight-notification-service/commit/e594e72)
* Bump the go-modules group with 11 updates (#265) [c6063bf](https://github.com/greenbone/opensight-notification-service/commit/c6063bf)
* Bump the go-modules group with 5 updates (#264) [227c96a](https://github.com/greenbone/opensight-notification-service/commit/227c96a)

[0.25.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.24.0...v0.25.0


### Version 0.24.0

#### Changed
* Make PostgreSQL migration state schema configurable (#262) [1c0f329](https://github.com/greenbone/opensight-notification-service/commit/1c0f329)

#### Dependencies
* Bump codecov/codecov-action from 7.0.0 to 7.1.1 in the github-actions group (#259) [53ca6b0](https://github.com/greenbone/opensight-notification-service/commit/53ca6b0)
* Bump the go-modules group with 7 updates (#260) [5db50ac](https://github.com/greenbone/opensight-notification-service/commit/5db50ac)

[0.24.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.23.0...v0.24.0


### Version 0.23.0

#### Added
* notify user when forwarding a notification failed after max retries (#256) [3da7ddd](https://github.com/greenbone/opensight-notification-service/commit/3da7ddd)
* support reading all secrets from files (#257) [8f5ab48](https://github.com/greenbone/opensight-notification-service/commit/8f5ab48)

#### Dependencies
* Bump the go-modules group with 7 updates (#258) [fce71eb](https://github.com/greenbone/opensight-notification-service/commit/fce71eb)
* Bump the go-modules group with 22 updates (#255) [9fce2bb](https://github.com/greenbone/opensight-notification-service/commit/9fce2bb)

[0.23.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.22.0...v0.23.0


### Version 0.22.1-alpha2

#### Added
* notify user when forwarding a notification failed after max retries (#256) [3da7ddd](https://github.com/greenbone/opensight-notification-service/commit/3da7ddd)

[0.22.1-alpha2]: https://github.com/greenbone/opensight-notification-service/compare/v0.22.1-alpha1...v0.22.1-alpha2


### Version 0.22.1-alpha1

#### Added
* support reading all secrets from files (#257) [8f5ab48](https://github.com/greenbone/opensight-notification-service/commit/8f5ab48)

#### Dependencies
* Bump the go-modules group with 22 updates (#255) [9fce2bb](https://github.com/greenbone/opensight-notification-service/commit/9fce2bb)

[0.22.1-alpha1]: https://github.com/greenbone/opensight-notification-service/compare/v0.22.0...v0.22.1-alpha1


### Version 0.22.0

#### Dependencies
* Bump golang from 1.27.0-alpine to 1.27.1-alpine (#254) [2549e2b](https://github.com/greenbone/opensight-notification-service/commit/2549e2b)
* Bump golang from 1.26.6-alpine to 1.27.0-alpine (#249) [9d14b3e](https://github.com/greenbone/opensight-notification-service/commit/9d14b3e)
* Bump the go-modules group with 5 updates (#252) [0d9d365](https://github.com/greenbone/opensight-notification-service/commit/0d9d365)
* Bump the go-modules group with 8 updates (#250) [ef861e5](https://github.com/greenbone/opensight-notification-service/commit/ef861e5)

[0.22.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.21.0...v0.22.0


### Version 0.21.0

#### Dependencies
* Bump golang from 1.26.5-alpine to 1.26.6-alpine (#247) [1468a47](https://github.com/greenbone/opensight-notification-service/commit/1468a47)
* Bump the go-modules group across 1 directory with 9 updates (#248) [d837f78](https://github.com/greenbone/opensight-notification-service/commit/d837f78)
* Bump github.com/bytedance/sonic/loader from 0.5.1 to 0.5.2 in the go-modules group (#244) [b1a7dae](https://github.com/greenbone/opensight-notification-service/commit/b1a7dae)
* Bump the go-modules group with 14 updates (#243) [61fc3f2](https://github.com/greenbone/opensight-notification-service/commit/61fc3f2)

[0.21.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.20.0...v0.21.0


### Version 0.20.0

#### Changed
* revise JWT handling: restrict signing method, make more claims required (#238) [fb38925](https://github.com/greenbone/opensight-notification-service/commit/fb38925)

#### Dependencies
* Bump actions/setup-go from 6 to 7 in the github-actions group (#242) [00f7f26](https://github.com/greenbone/opensight-notification-service/commit/00f7f26)
* Bump the go-modules group with 9 updates (#240) [e5b5e81](https://github.com/greenbone/opensight-notification-service/commit/e5b5e81)
* Bump the go-modules group with 5 updates (#239) [b6d1604](https://github.com/greenbone/opensight-notification-service/commit/b6d1604)
* Bump golang from 1.26.4-alpine to 1.26.5-alpine (#237) [1aebdcf](https://github.com/greenbone/opensight-notification-service/commit/1aebdcf)
* Bump the go-modules group with 5 updates (#236) [36790b6](https://github.com/greenbone/opensight-notification-service/commit/36790b6)
* Bump the go-modules group with 11 updates (#235) [cf116c3](https://github.com/greenbone/opensight-notification-service/commit/cf116c3)

[0.20.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.19.0...v0.20.0


### Version 0.19.1-alpha1

#### Changed
* revise JWT handling: restrict signing method, make more claims required (#238) [fb38925](https://github.com/greenbone/opensight-notification-service/commit/fb38925)

#### Dependencies
* Bump golang from 1.26.4-alpine to 1.26.5-alpine (#237) [1aebdcf](https://github.com/greenbone/opensight-notification-service/commit/1aebdcf)
* Bump the go-modules group with 5 updates (#236) [36790b6](https://github.com/greenbone/opensight-notification-service/commit/36790b6)
* Bump the go-modules group with 11 updates (#235) [cf116c3](https://github.com/greenbone/opensight-notification-service/commit/cf116c3)

[0.19.1-alpha1]: https://github.com/greenbone/opensight-notification-service/compare/v0.19.0...v0.19.1-alpha1


### Version 0.19.0

[0.19.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.18.0...v0.19.0


### Version 0.18.0

#### Removed
* remove obsolete nested roles `user` and `admin` (#230) [59e6875](https://github.com/greenbone/opensight-notification-service/commit/59e6875)

#### Dependencies
* Bump actions/checkout from 6 to 7 in the github-actions group (#234) [e28bd7e](https://github.com/greenbone/opensight-notification-service/commit/e28bd7e)

[0.18.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.17.0...v0.18.0


### Version 0.16.1-alpha1

#### Removed
* remove obsolete nested roles `user` and `admin` (#230) [59e6875](https://github.com/greenbone/opensight-notification-service/commit/59e6875)

[0.16.1-alpha1]: https://github.com/greenbone/opensight-notification-service/compare/v0.16.0...v0.16.1-alpha1


### Version 0.16.0

#### Added
* Pre commit config & go vuln check [74f886d](https://github.com/greenbone/opensight-notification-service/commit/74f886d)
* role osi.user allowed for PUT OPTIONS /notifications (#217) [50225cb](https://github.com/greenbone/opensight-notification-service/commit/50225cb)

#### Changed
* allow notification admin to read notifications (#232) [2add128](https://github.com/greenbone/opensight-notification-service/commit/2add128)
* Allow all new roles to endpoints (#221) [3ba8fe2](https://github.com/greenbone/opensight-notification-service/commit/3ba8fe2)
* Unify permission tests & test all endpoints [2e76aea](https://github.com/greenbone/opensight-notification-service/commit/2e76aea)
* Allow all new roles to endpoints and keep old ones for backward compatibility [8c1a5a8](https://github.com/greenbone/opensight-notification-service/commit/8c1a5a8)

#### Bug Fixes
* give role `osi.admin` permissions for all settings related endpoints (#225) [9993246](https://github.com/greenbone/opensight-notification-service/commit/9993246)

#### Dependencies
* Bump the go-modules group with 7 updates [0c2c2ee](https://github.com/greenbone/opensight-notification-service/commit/0c2c2ee)
* Bump codecov/codecov-action in the github-actions group [02bbb14](https://github.com/greenbone/opensight-notification-service/commit/02bbb14)
* Bump codecov/codecov-action in the github-actions group [b827273](https://github.com/greenbone/opensight-notification-service/commit/b827273)

[0.16.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.15.0...v0.16.0


### Version 0.15.1-alpha3

#### Bug Fixes
* give role `osi.admin` permissions for all settings related endpoints (#225) [9993246](https://github.com/greenbone/opensight-notification-service/commit/9993246)

[0.15.1-alpha3]: https://github.com/greenbone/opensight-notification-service/compare/v0.15.1-alpha2...v0.15.1-alpha3


### Version 0.15.1-alpha2

#### Added
* Pre commit config & go vuln check [74f886d](https://github.com/greenbone/opensight-notification-service/commit/74f886d)

#### Changed
* Allow all new roles to endpoints (#221) [3ba8fe2](https://github.com/greenbone/opensight-notification-service/commit/3ba8fe2)
* Unify permission tests & test all endpoints [2e76aea](https://github.com/greenbone/opensight-notification-service/commit/2e76aea)
* Allow all new roles to endpoints and keep old ones for backward compatibility [8c1a5a8](https://github.com/greenbone/opensight-notification-service/commit/8c1a5a8)

#### Dependencies
* Bump codecov/codecov-action in the github-actions group [b827273](https://github.com/greenbone/opensight-notification-service/commit/b827273)

[0.15.1-alpha2]: https://github.com/greenbone/opensight-notification-service/compare/v0.15.1-alpha1...v0.15.1-alpha2


### Version 0.15.1-alpha1

#### Added
* role osi.user allowed for PUT OPTIONS /notifications (#217) [50225cb](https://github.com/greenbone/opensight-notification-service/commit/50225cb)

[0.15.1-alpha1]: https://github.com/greenbone/opensight-notification-service/compare/v0.15.0...v0.15.1-alpha1


### Version 0.15.0

#### Changed
* sort origin options alphabetically, highlight special origin `All` (#211) [5f21a9b](https://github.com/greenbone/opensight-notification-service/commit/5f21a9b)

#### Dependencies
* bump codecov/codecov-action in the github-actions group [39d14e7](https://github.com/greenbone/opensight-notification-service/commit/39d14e7)

[0.15.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.14.0...v0.15.0


### Version 0.14.1-alpha1

#### Changed
* sort origin options alphabetically, highlight special origin `All` (#211) [5f21a9b](https://github.com/greenbone/opensight-notification-service/commit/5f21a9b)

#### Dependencies
* bump codecov/codecov-action in the github-actions group [39d14e7](https://github.com/greenbone/opensight-notification-service/commit/39d14e7)

[0.14.1-alpha1]: https://github.com/greenbone/opensight-notification-service/compare/v0.14.0...v0.14.1-alpha1


### Version 0.14.0

#### Added
* forward notifications based on rules (#206) [5221006](https://github.com/greenbone/opensight-notification-service/commit/5221006)

#### Bug Fixes
* only notification role can create notifications (#203) [76eb32e](https://github.com/greenbone/opensight-notification-service/commit/76eb32e)

[0.14.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.13.0...v0.14.0


### Version 0.13.1-alpha1

#### Added
* forward notifications based on rules (#206) [5221006](https://github.com/greenbone/opensight-notification-service/commit/5221006)

#### Bug Fixes
* only notification role can create notifications (#203) [76eb32e](https://github.com/greenbone/opensight-notification-service/commit/76eb32e)

[0.13.1-alpha1]: https://github.com/greenbone/opensight-notification-service/compare/v0.13.0...v0.13.1-alpha1


### Version 0.13.0

#### Added
* Endpoint for ruleOptions [aff8958](https://github.com/greenbone/opensight-notification-service/commit/aff8958)
* add alert `rules` CRUD endpoints (#194) [7528be9](https://github.com/greenbone/opensight-notification-service/commit/7528be9)

#### Changed
* Add list of allowed channel types and validate against it [3b244b1](https://github.com/greenbone/opensight-notification-service/commit/3b244b1)
* Converted all Levels to notifications.Level [4f61af1](https://github.com/greenbone/opensight-notification-service/commit/4f61af1)
* use 'enum' for channel type (#198) [c4a38c3](https://github.com/greenbone/opensight-notification-service/commit/c4a38c3)
* deactivate invalid rules on retrieval (#197) [9e7c7ff](https://github.com/greenbone/opensight-notification-service/commit/9e7c7ff)

[0.13.0]: https://github.com/greenbone/opensight-notification-service/compare/v0.12.0...v0.13.0


### Version 0.12.1-alpha4

#### Added
* Endpoint for ruleOptions [aff8958](https://github.com/greenbone/opensight-notification-service/commit/aff8958)

#### Changed

* Add list of allowed channel types and validate against it [3b244b1](https://github.com/greenbone/opensight-notification-service/commit/3b244b1)
* Converted all Levels to notifications.Level [4f61af1](https://github.com/greenbone/opensight-notification-service/commit/4f61af1)
* use 'enum' for channel type (#198) [c4a38c3](https://github.com/greenbone/opensight-notification-service/commit/c4a38c3)

[0.12.1-alpha4]: https://github.com/greenbone/opensight-notification-service/compare/v0.12.1-alpha3...v0.12.1-alpha4


### Version 0.12.1-alpha3

#### Changed
* deactivate invalid rules on retrieval (#197) [9e7c7ff](https://github.com/greenbone/opensight-notification-service/commit/9e7c7ff)

[0.12.1-alpha3]: https://github.com/greenbone/opensight-notification-service/compare/v0.12.1-alpha2...v0.12.1-alpha3


### Version 0.12.1-alpha2

#### Added
* add alert `rules` CRUD endpoints (#194) [7528be9](https://github.com/greenbone/opensight-notification-service/commit/7528be9)

[0.12.1-alpha2]: https://github.com/greenbone/opensight-notification-service/compare/v0.12.1-alpha1...v0.12.1-alpha2


### Version 0.12.1-alpha1

[0.12.1-alpha1]: https://github.com/greenbone/opensight-notification-service/compare/v0.12.0...v0.12.1-alpha1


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

### Version 1.23.0

#### Removed
* Remove-Migration-for-OSI-1.7 (#334) [5b9ccdf](https://github.com/greenbone/opensight-notification-frontend/commit/5b9ccdf)

#### Changed
* Update UI library to 2.24.1 (#332) [1544f08](https://github.com/greenbone/opensight-notification-frontend/commit/1544f08)

[1.23.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.22.0...v1.23.0


### Version 1.22.1-alpha2

#### Removed
* Remove-Migration-for-OSI-1.7 (#334) [5b9ccdf](https://github.com/greenbone/opensight-notification-frontend/commit/5b9ccdf)

[1.22.1-alpha2]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.22.1-alpha1...v1.22.1-alpha2


### Version 1.22.1-alpha1

#### Changed
* Update UI library to 2.24.1 (#332) [1544f08](https://github.com/greenbone/opensight-notification-frontend/commit/1544f08)

[1.22.1-alpha1]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.22.0...v1.22.1-alpha1


### Version 1.22.0

[1.22.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.21.0...v1.22.0


### Version 1.21.0

#### Added
* MigrationNotice (#329) [636a9d6](https://github.com/greenbone/opensight-notification-frontend/commit/636a9d6)

[1.21.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.20.0...v1.21.0


### Version 1.20.1-alpha3

[1.20.1-alpha3]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.20.1-alpha2...v1.20.1-alpha3


### Version 1.20.1-alpha2

[1.20.1-alpha2]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.20.1-alpha1...v1.20.1-alpha2


### Version 1.20.1-alpha1

#### Added
* MigrationNotice (#329) [636a9d6](https://github.com/greenbone/opensight-notification-frontend/commit/636a9d6)

[1.20.1-alpha1]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.20.0...v1.20.1-alpha1


### Version 1.20.0

[1.20.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.19.0...v1.20.0


### Version 1.19.0

#### Changed
* update ui-lib (#321) [7d0411a](https://github.com/greenbone/opensight-notification-frontend/commit/7d0411a)
* update ui-lib (#320) [9ebfdcc](https://github.com/greenbone/opensight-notification-frontend/commit/9ebfdcc)
* Session Timeout Redirect (#315) [9048df7](https://github.com/greenbone/opensight-notification-frontend/commit/9048df7)

#### Bug Fixes
* package lock [a522b58](https://github.com/greenbone/opensight-notification-frontend/commit/a522b58)
* fix tsconfig [6cb3e1c](https://github.com/greenbone/opensight-notification-frontend/commit/6cb3e1c)
* package lock [aeb3093](https://github.com/greenbone/opensight-notification-frontend/commit/aeb3093)
* package lock [f80ab3e](https://github.com/greenbone/opensight-notification-frontend/commit/f80ab3e)
* service tests [b6bc707](https://github.com/greenbone/opensight-notification-frontend/commit/b6bc707)
* vite config [a35b108](https://github.com/greenbone/opensight-notification-frontend/commit/a35b108)
* package lock [86acf34](https://github.com/greenbone/opensight-notification-frontend/commit/86acf34)

[1.19.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.18.0...v1.19.0


### Version 1.18.1-alpha1

#### Changed
* Session Timeout Redirect (#315) [9048df7](https://github.com/greenbone/opensight-notification-frontend/commit/9048df7)

[1.18.1-alpha1]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.18.0...v1.18.1-alpha1


### Version 1.18.0

[1.18.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.17.0...v1.18.0


### Version 1.17.0

#### Added
* redirect uri on loggout (#313) [04e8c37](https://github.com/greenbone/opensight-notification-frontend/commit/04e8c37)

[1.17.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.16.0...v1.17.0


### Version 1.16.1-alpha2

[1.16.1-alpha2]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.16.1-alpha1...v1.16.1-alpha2


### Version 1.16.1-alpha1

[1.16.1-alpha1]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.16.0...v1.16.1-alpha1


### Version 1.16.0

#### Changed
* update ui-lib (#310) [f6968bf](https://github.com/greenbone/opensight-notification-frontend/commit/f6968bf)
* ui lib updated version (#306) [970bd2d](https://github.com/greenbone/opensight-notification-frontend/commit/970bd2d)

[1.16.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.15.0...v1.16.0


### Version 1.15.1-alpha4

#### Changed
* update ui-lib (#310) [f6968bf](https://github.com/greenbone/opensight-notification-frontend/commit/f6968bf)

[1.15.1-alpha4]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.15.1-alpha3...v1.15.1-alpha4


### Version 1.15.1-alpha3

[1.15.1-alpha3]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.15.1-alpha2...v1.15.1-alpha3


### Version 1.15.1-alpha2

[1.15.1-alpha2]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.15.1-alpha1...v1.15.1-alpha2


### Version 1.15.1-alpha1

#### Changed
* ui lib updated version (#306) [970bd2d](https://github.com/greenbone/opensight-notification-frontend/commit/970bd2d)

[1.15.1-alpha1]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.15.0...v1.15.1-alpha1


### Version 1.15.0

#### Added
* code cov workflow (#304) [902ce53](https://github.com/greenbone/opensight-notification-frontend/commit/902ce53)

[1.15.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.14.0...v1.15.0


### Version 1.14.0

#### Added
* Translation for side menu nav - About (#298) [1dd0c34](https://github.com/greenbone/opensight-notification-frontend/commit/1dd0c34)
* EUVD Advisories Menu point (#291) [ba7cda6](https://github.com/greenbone/opensight-notification-frontend/commit/ba7cda6)
* about us page [d9b384e](https://github.com/greenbone/opensight-notification-frontend/commit/d9b384e)

#### Changed
* remove not needed code [241fb74](https://github.com/greenbone/opensight-notification-frontend/commit/241fb74)
* md padding bottom below headers [47a3b59](https://github.com/greenbone/opensight-notification-frontend/commit/47a3b59)
* remove margin bottom below headers [8e42758](https://github.com/greenbone/opensight-notification-frontend/commit/8e42758)
* remove border bottom below headers [49ed34f](https://github.com/greenbone/opensight-notification-frontend/commit/49ed34f)
* fix vulnerability [5c8af08](https://github.com/greenbone/opensight-notification-frontend/commit/5c8af08)
* fix lint [53c6da9](https://github.com/greenbone/opensight-notification-frontend/commit/53c6da9)
* remove sidenav test - nothing to test [d53f50e](https://github.com/greenbone/opensight-notification-frontend/commit/d53f50e)
* remove versions from side nav [f75ae24](https://github.com/greenbone/opensight-notification-frontend/commit/f75ae24)
* add about us page test [df39b6f](https://github.com/greenbone/opensight-notification-frontend/commit/df39b6f)
* add about us page test [e89434c](https://github.com/greenbone/opensight-notification-frontend/commit/e89434c)
* add default version [1a69ab5](https://github.com/greenbone/opensight-notification-frontend/commit/1a69ab5)
* remove not needed mocks [362f1f6](https://github.com/greenbone/opensight-notification-frontend/commit/362f1f6)
* update package json [354210f](https://github.com/greenbone/opensight-notification-frontend/commit/354210f)
* refactor code [c4df1eb](https://github.com/greenbone/opensight-notification-frontend/commit/c4df1eb)
* update design [9275ca6](https://github.com/greenbone/opensight-notification-frontend/commit/9275ca6)
* update design [6da23a2](https://github.com/greenbone/opensight-notification-frontend/commit/6da23a2)
* lint changes [0e6f458](https://github.com/greenbone/opensight-notification-frontend/commit/0e6f458)
* set osiProductVersion as default undefined [76b2b8b](https://github.com/greenbone/opensight-notification-frontend/commit/76b2b8b)
* improvements to about us page [820815e](https://github.com/greenbone/opensight-notification-frontend/commit/820815e)
* improvements to about us page [39bb47c](https://github.com/greenbone/opensight-notification-frontend/commit/39bb47c)
* improvements to about us page [6e68e4e](https://github.com/greenbone/opensight-notification-frontend/commit/6e68e4e)
* fix lint [67a4fee](https://github.com/greenbone/opensight-notification-frontend/commit/67a4fee)
* fix unit tests [ecc32f8](https://github.com/greenbone/opensight-notification-frontend/commit/ecc32f8)
* update ui-lib [0d0aace](https://github.com/greenbone/opensight-notification-frontend/commit/0d0aace)
* remove backend mock service from handlers [802b0e9](https://github.com/greenbone/opensight-notification-frontend/commit/802b0e9)
* update ui-lib [c2d7957](https://github.com/greenbone/opensight-notification-frontend/commit/c2d7957)
* remove version info from side nav [f2c209f](https://github.com/greenbone/opensight-notification-frontend/commit/f2c209f)
* make about us page UX better and add translations [fc653e4](https://github.com/greenbone/opensight-notification-frontend/commit/fc653e4)

#### Bug Fixes
* Alerts with deleted channel not highlighted (#301) [53c5f4c](https://github.com/greenbone/opensight-notification-frontend/commit/53c5f4c)
* AlertRuleOptions refetch (#300) [673eceb](https://github.com/greenbone/opensight-notification-frontend/commit/673eceb)
* update alert settings when communication changed (#299) [ac386a9](https://github.com/greenbone/opensight-notification-frontend/commit/ac386a9)

[1.14.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.13.0...v1.14.0


### Version 1.13.1-alpha7

#### Bug Fixes
* Alerts with deleted channel not highlighted (#301) [53c5f4c](https://github.com/greenbone/opensight-notification-frontend/commit/53c5f4c)

[1.13.1-alpha7]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.13.1-alpha6...v1.13.1-alpha7


### Version 1.13.1-alpha6

#### Bug Fixes
* AlertRuleOptions refetch (#300) [673eceb](https://github.com/greenbone/opensight-notification-frontend/commit/673eceb)

[1.13.1-alpha6]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.13.1-alpha5...v1.13.1-alpha6


### Version 1.13.1-alpha5

#### Bug Fixes
* update alert settings when communication changed (#299) [ac386a9](https://github.com/greenbone/opensight-notification-frontend/commit/ac386a9)

[1.13.1-alpha5]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.13.1-alpha4...v1.13.1-alpha5


### Version 1.13.1-alpha4

#### Added
* Translation for side menu nav - About (#298) [1dd0c34](https://github.com/greenbone/opensight-notification-frontend/commit/1dd0c34)

[1.13.1-alpha4]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.13.1-alpha3...v1.13.1-alpha4


### Version 1.13.1-alpha3

[1.13.1-alpha3]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.13.1-alpha2...v1.13.1-alpha3


### Version 1.13.1-alpha2

#### Added
* about us page [d9b384e](https://github.com/greenbone/opensight-notification-frontend/commit/d9b384e)

#### Changed
* remove not needed code [241fb74](https://github.com/greenbone/opensight-notification-frontend/commit/241fb74)
* md padding bottom below headers [47a3b59](https://github.com/greenbone/opensight-notification-frontend/commit/47a3b59)
* remove margin bottom below headers [8e42758](https://github.com/greenbone/opensight-notification-frontend/commit/8e42758)
* remove border bottom below headers [49ed34f](https://github.com/greenbone/opensight-notification-frontend/commit/49ed34f)
* fix vulnerability [5c8af08](https://github.com/greenbone/opensight-notification-frontend/commit/5c8af08)
* fix lint [53c6da9](https://github.com/greenbone/opensight-notification-frontend/commit/53c6da9)
* remove sidenav test - nothing to test [d53f50e](https://github.com/greenbone/opensight-notification-frontend/commit/d53f50e)
* remove versions from side nav [f75ae24](https://github.com/greenbone/opensight-notification-frontend/commit/f75ae24)
* add about us page test [df39b6f](https://github.com/greenbone/opensight-notification-frontend/commit/df39b6f)
* add about us page test [e89434c](https://github.com/greenbone/opensight-notification-frontend/commit/e89434c)
* add default version [1a69ab5](https://github.com/greenbone/opensight-notification-frontend/commit/1a69ab5)
* remove not needed mocks [362f1f6](https://github.com/greenbone/opensight-notification-frontend/commit/362f1f6)
* update package json [354210f](https://github.com/greenbone/opensight-notification-frontend/commit/354210f)
* refactor code [c4df1eb](https://github.com/greenbone/opensight-notification-frontend/commit/c4df1eb)
* update design [9275ca6](https://github.com/greenbone/opensight-notification-frontend/commit/9275ca6)
* update design [6da23a2](https://github.com/greenbone/opensight-notification-frontend/commit/6da23a2)
* lint changes [0e6f458](https://github.com/greenbone/opensight-notification-frontend/commit/0e6f458)
* set osiProductVersion as default undefined [76b2b8b](https://github.com/greenbone/opensight-notification-frontend/commit/76b2b8b)
* improvements to about us page [820815e](https://github.com/greenbone/opensight-notification-frontend/commit/820815e)
* improvements to about us page [39bb47c](https://github.com/greenbone/opensight-notification-frontend/commit/39bb47c)
* improvements to about us page [6e68e4e](https://github.com/greenbone/opensight-notification-frontend/commit/6e68e4e)
* fix lint [67a4fee](https://github.com/greenbone/opensight-notification-frontend/commit/67a4fee)
* fix unit tests [ecc32f8](https://github.com/greenbone/opensight-notification-frontend/commit/ecc32f8)
* update ui-lib [0d0aace](https://github.com/greenbone/opensight-notification-frontend/commit/0d0aace)
* remove backend mock service from handlers [802b0e9](https://github.com/greenbone/opensight-notification-frontend/commit/802b0e9)
* update ui-lib [c2d7957](https://github.com/greenbone/opensight-notification-frontend/commit/c2d7957)
* remove version info from side nav [f2c209f](https://github.com/greenbone/opensight-notification-frontend/commit/f2c209f)
* make about us page UX better and add translations [fc653e4](https://github.com/greenbone/opensight-notification-frontend/commit/fc653e4)

[1.13.1-alpha2]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.13.1-alpha1...v1.13.1-alpha2


### Version 1.13.1-alpha1

#### Added
* EUVD Advisories Menu point (#291) [ba7cda6](https://github.com/greenbone/opensight-notification-frontend/commit/ba7cda6)

[1.13.1-alpha1]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.13.0...v1.13.1-alpha1


### Version 1.13.0

[1.13.0]: https://github.com/greenbone/opensight-notification-frontend/compare/v1.12.0...v1.13.0



## Fixed CVEs

No previous release was available for comparison.
