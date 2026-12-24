## Security research

Vulnerability research on widely used open source packages, reported
privately to maintainers and published only after a fix ships.

| package | title | advisory |
|---|---|---|
| outline | Share page HTML for bot User-Agents carries comment ids and commenter user ids (fixed in 1.14.0) | [GHSA-q3c4-q79x-38wx](https://github.com/outline/outline/security/advisories/GHSA-q3c4-q79x-38wx) |
| pdm | pdm sync installs a cached wheel built from an sdist whose hash does not match pdm.lock (fixed in 2.30.0) | [GHSA-vcxp-929v-g84h](https://github.com/pdm-project/pdm/security/advisories/GHSA-vcxp-929v-g84h) |
| tomcat | AJP response mix-up: a large non-blocking write could split a response body into the next request on the connection, possibly leaking data from one response to the next (Important, fixed in 11.0.30) | [CVE-2026-135281](https://tomcat.apache.org/security-11.html) |
| malcontent | Tar trailing data dropped unscanned on three header forms (incomplete fix of GHSA-fhhv-5r7x-fgjw, fixed in 1.28.5) | [GHSA-v8jw-p278-f9xq](https://github.com/chainguard-dev/malcontent/security/advisories/GHSA-v8jw-p278-f9xq) |
| dropbear | authorized_keys permitopen did not restrict Unix stream forwards (direct-streamlocal): a key limited to one host and port could open any Unix socket the account can reach (fixed in 2026.95) | [PR #505](https://github.com/mkj/dropbear/pull/505) |
| pnpm | pnpm 12.25.x installs package files after an end-of-archive marker where npm stops reading (fixed in 12.26.0) | [GHSA-pr7v-3fmr-r8wp](https://github.com/pnpm/pnpm/security/advisories/GHSA-pr7v-3fmr-r8wp) |
| composer | Code execution via script commands in an untrusted project despite --no-plugins and --no-scripts (fixed in 2.11.4) | [GHSA-9hpw-685q-356f](https://github.com/composer/composer/security/advisories/GHSA-9hpw-685q-356f) |
| composer | A project's vendor/composer/installed.php read by InstalledVersions without validation when a plugin queries it (hardening, fixed in 2.11.4 and 2.2.34) | [PR #13328](https://github.com/composer/composer/pull/13328) |
| undici | TLS server name not verified through proxies (ProxyAgent CONNECT tunnel, SOCKS5) | [PR #6332](https://github.com/nodejs/undici/pull/6332) |
| wiki.js | Edit suggestion notifications still name pages the reviewer may not read (incomplete fix of GHSA-74j8) | [GHSA-hxh2-wvcj-rmr6](https://github.com/requarks/wiki/security/advisories/GHSA-hxh2-wvcj-rmr6) |

<details>
<summary>Show 10 more advisories and fixes</summary>

| package | title | advisory |
|---|---|---|
| wiki.js | Users denied a page can still read its comments and annotated passages, and post on it | [GHSA-j3q8-5rjm-f7jv](https://github.com/requarks/wiki/security/advisories/GHSA-j3q8-5rjm-f7jv) |
| openiddict | Token invalidation bypass due to a race condition in the OpenIddict server stack (fixed in 7.10.1) | [GHSA-7rcv-637m-gmc3](https://github.com/openiddict/openiddict-core/security/advisories/GHSA-7rcv-637m-gmc3) |
| jsonata | $spread takes built-in and registered functions apart, so a registered function can be called without its signature | [GHSA-hq59-fr42-mc8m](https://github.com/jsonata-js/jsonata/security/advisories/GHSA-hq59-fr42-mc8m) |
| jsonata | Code execution via the transform operator leaking interpreter internals (the 1.8 line, fixed in 1.8.12) | [GHSA-3x2j-862j-x779](https://github.com/jsonata-js/jsonata/security/advisories/GHSA-3x2j-862j-x779) |
| brotli | Integer overflow in the bundled Brotli C library (CVE-2020-8927; analyst credit) | [GHSA-5v8v-66v8-mwm7](https://github.com/advisories/GHSA-5v8v-66v8-mwm7) |
| tar | After a header the parser refuses, its body is read as headers and its PAX fields go to the next entry | [GHSA-qm2x-gh7j-rqqf](https://github.com/isaacs/node-tar/security/advisories/GHSA-qm2x-gh7j-rqqf) |
| brace-expansion | Unbounded parsing and expansion work causes CPU denial of service | [GHSA-6jwq-xf8q-xcwh](https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-6jwq-xf8q-xcwh) |
| amqplib | Malicious broker can crash the client (frameMax below minimum) and incoming frame sizes are never checked | [GHSA-37f9-7m79-6866](https://github.com/amqp-node/amqplib/security/advisories/GHSA-37f9-7m79-6866) |
| authentik | Federated JWTs matched to existing users by username | [GHSA-6v2c-352p-ghmw](https://github.com/goauthentik/authentik/security/advisories/GHSA-6v2c-352p-ghmw) |
| openfga | Incorrect authorization in the ListUsers API with exclusions (fixed in 1.23.0) | [GHSA-ff83-98vv-96mp](https://github.com/openfga/openfga/security/advisories/GHSA-ff83-98vv-96mp) |

</details>

## Malicious package reports

- @ethersphere/bee-js 13.3.0 (2026-11-13): compromised npm release with a
  malicious postinstall loader that stole Swarm node keys and installed a
  remote-access agent. Credited as finder in the project's advisory
  GHSA-9f32-98m9-4jx3 (Critical).
  https://github.com/ethersphere/bee-js/security/advisories/GHSA-9f32-98m9-4jx3

30 entries in the OpenSSF malicious-packages database (ossf/malicious-packages),
all npm, 15 as finder and 15 as analyst, July to December 2026. Found through
ChainGate, supply chain threat detection for the npm ecosystem.

| OSV id | package | role | published |
|---|---|---|---|
| [MAL-2026-10165](https://osv.dev/vulnerability/MAL-2026-10165) | @injectivelabs/sdk-ts | analyst | 2026-07-10 |
| [MAL-2026-11212](https://osv.dev/vulnerability/MAL-2026-11212) | @goodjavascript/dotenv | analyst | 2026-07-30 |
| [MAL-2026-11656](https://osv.dev/vulnerability/MAL-2026-11656) | @onereach/styles | finder | 2026-08-04 |
| [MAL-2026-11674](https://osv.dev/vulnerability/MAL-2026-11674) | @or-sdk/base | finder | 2026-08-04 |
| [MAL-2026-11689](https://osv.dev/vulnerability/MAL-2026-11689) | @or-sdk/discovery | finder | 2026-08-04 |
| [MAL-2026-11691](https://osv.dev/vulnerability/MAL-2026-11691) | @or-sdk/event-manager | finder | 2026-08-04 |
| [MAL-2026-11721](https://osv.dev/vulnerability/MAL-2026-11721) | @or-sdk/providers | finder | 2026-08-04 |
| [MAL-2026-11724](https://osv.dev/vulnerability/MAL-2026-11724) | @or-sdk/sdk-api | finder | 2026-08-04 |
| [MAL-2026-11755](https://osv.dev/vulnerability/MAL-2026-11755) | @ornikar/eslint-plugin-ornikar | finder | 2026-08-04 |
| [MAL-2026-11758](https://osv.dev/vulnerability/MAL-2026-11758) | @ornikar/jest-config | finder | 2026-08-04 |
| [MAL-2026-11870](https://osv.dev/vulnerability/MAL-2026-11870) | @servicetitan/form | finder | 2026-08-04 |
| [MAL-2026-11889](https://osv.dev/vulnerability/MAL-2026-11889) | @servicetitan/log-service | finder | 2026-08-04 |
| [MAL-2026-11944](https://osv.dev/vulnerability/MAL-2026-11944) | @servicetitan/tokens | finder | 2026-08-04 |
| [MAL-2026-11949](https://osv.dev/vulnerability/MAL-2026-11949) | @servicetitan/web-components | finder | 2026-08-04 |
| [MAL-2026-11977](https://osv.dev/vulnerability/MAL-2026-11977) | picasso-plugin-hammer | finder | 2026-08-04 |
| [MAL-2026-11978](https://osv.dev/vulnerability/MAL-2026-11978) | picasso-plugin-q | finder | 2026-08-04 |
| [MAL-2026-11979](https://osv.dev/vulnerability/MAL-2026-11979) | picasso.js | finder | 2026-08-04 |
| [MAL-2026-18100](https://osv.dev/vulnerability/MAL-2026-18100) | unicode-title-normalizer | analyst | 2026-10-20 |
| [MAL-2026-18358](https://osv.dev/vulnerability/MAL-2026-18358) | @testsecuiitytestme/cache-helper | analyst | 2026-10-29 |
| [MAL-2026-18369](https://osv.dev/vulnerability/MAL-2026-18369) | mui-wrapper-x-date-pickers | analyst | 2026-10-29 |
| [MAL-2026-18370](https://osv.dev/vulnerability/MAL-2026-18370) | mw-communication-client | analyst | 2026-10-29 |
| [MAL-2026-18371](https://osv.dev/vulnerability/MAL-2026-18371) | mw-test-utils | analyst | 2026-10-29 |
| [MAL-2026-20107](https://osv.dev/vulnerability/MAL-2026-20107) | vant | analyst | 2026-11-17 |
| [MAL-2026-21824](https://osv.dev/vulnerability/MAL-2026-21824) | @habibicox10/zapo-id | analyst | 2026-12-11 |
| [MAL-2026-21825](https://osv.dev/vulnerability/MAL-2026-21825) | @rizzkezi/baileys | analyst | 2026-12-10 |
| [MAL-2026-21826](https://osv.dev/vulnerability/MAL-2026-21826) | arslanmd-baileys | analyst | 2026-12-12 |
| [MAL-2026-21827](https://osv.dev/vulnerability/MAL-2026-21827) | danzvip | analyst | 2026-12-10 |
| [MAL-2026-21828](https://osv.dev/vulnerability/MAL-2026-21828) | @dead.internet.company/hal-assistant | analyst | 2026-12-13 |
| [MAL-2026-21829](https://osv.dev/vulnerability/MAL-2026-21829) | @gwnshop/zapo | analyst | 2026-12-10 |
| [MAL-2026-21830](https://osv.dev/vulnerability/MAL-2026-21830) | @l4sagna/hal-assistant | analyst | 2026-12-13 |
