## Security research

Vulnerability research on widely used open source packages, reported
privately to maintainers and published only after a fix ships.

<table>
<tr><th width="130" align="left">package</th><th width="500" align="left">title</th><th width="220" align="left">advisory</th></tr>
<tr><td width="130">wiki.js</td><td width="500">Stored XSS in the WaveDrom diagram block: a diagram label runs script in the reader's session, up to administrator takeover (Critical, fixed in 3.13.0)</td><td width="220"><a href="https://github.com/requarks/wiki/security/advisories/GHSA-2gg7-cx9p-gw2p">GHSA-2gg7-cx9p-gw2p</a></td></tr>
<tr><td width="130">penpot</td><td width="500">A password set by someone who never proved the email address survives the owner's own registration (High, fixed in 2.20.2 and 2.19.6)</td><td width="220"><a href="https://github.com/penpot/penpot/security/advisories/GHSA-rm42-fgjx-722p">GHSA-rm42-fgjx-722p</a></td></tr>
<tr><td width="130">pnpm</td><td width="500">A package tarball can install different files with pnpm 12.23.0 to 12.24.0 than with npm (High, fixed in 12.25.0)</td><td width="220"><a href="https://github.com/pnpm/pnpm/security/advisories/GHSA-fjv5-c46m-mwj3">GHSA-fjv5-c46m-mwj3</a></td></tr>
<tr><td width="130">outline</td><td width="500">Share page HTML for bot User-Agents carries comment ids and commenter user ids (fixed in 1.14.0)</td><td width="220"><a href="https://github.com/outline/outline/security/advisories/GHSA-q3c4-q79x-38wx">GHSA-q3c4-q79x-38wx</a></td></tr>
<tr><td width="130">pdm</td><td width="500">pdm sync installs a cached wheel built from an sdist whose hash does not match pdm.lock (fixed in 2.30.0)</td><td width="220"><a href="https://github.com/pdm-project/pdm/security/advisories/GHSA-vcxp-929v-g84h">GHSA-vcxp-929v-g84h</a></td></tr>
<tr><td width="130">tomcat</td><td width="500">AJP response mix-up: a large non-blocking write could split a response body into the next request on the connection, possibly leaking data from one response to the next (Important, fixed in 11.0.30)</td><td width="220"><a href="https://tomcat.apache.org/security-11.html">CVE-2026-135281</a></td></tr>
<tr><td width="130">malcontent</td><td width="500">Tar trailing data dropped unscanned on three header forms (incomplete fix of GHSA-fhhv-5r7x-fgjw, fixed in 1.28.5)</td><td width="220"><a href="https://github.com/chainguard-dev/malcontent/security/advisories/GHSA-v8jw-p278-f9xq">GHSA-v8jw-p278-f9xq</a></td></tr>
<tr><td width="130">dropbear</td><td width="500">authorized_keys permitopen did not restrict Unix stream forwards (direct-streamlocal): a key limited to one host and port could open any Unix socket the account can reach (fixed in 2026.95)</td><td width="220"><a href="https://github.com/mkj/dropbear/pull/505">PR #505</a></td></tr>
<tr><td width="130">pnpm</td><td width="500">pnpm 12.25.x installs package files after an end-of-archive marker where npm stops reading (fixed in 12.26.0)</td><td width="220"><a href="https://github.com/pnpm/pnpm/security/advisories/GHSA-pr7v-3fmr-r8wp">GHSA-pr7v-3fmr-r8wp</a></td></tr>
<tr><td width="130">composer</td><td width="500">Code execution via script commands in an untrusted project despite --no-plugins and --no-scripts (fixed in 2.11.4)</td><td width="220"><a href="https://github.com/composer/composer/security/advisories/GHSA-9hpw-685q-356f">GHSA-9hpw-685q-356f</a></td></tr>
</table>

<details>
<summary>Show 16 more advisories and fixes</summary>

<table>
<tr><td width="130">composer</td><td width="500">A project's vendor/composer/installed.php read by InstalledVersions without validation when a plugin queries it (hardening, fixed in 2.11.4 and 2.2.34)</td><td width="220"><a href="https://github.com/composer/composer/pull/13328">PR #13328</a></td></tr>
<tr><td width="130">undici</td><td width="500">TLS server name not verified through proxies (ProxyAgent CONNECT tunnel, SOCKS5)</td><td width="220"><a href="https://github.com/nodejs/undici/pull/6332">PR #6332</a></td></tr>
<tr><td width="130">wiki.js</td><td width="500">Edit suggestion notifications still name pages the reviewer may not read (incomplete fix of GHSA-74j8)</td><td width="220"><a href="https://github.com/requarks/wiki/security/advisories/GHSA-hxh2-wvcj-rmr6">GHSA-hxh2-wvcj-rmr6</a></td></tr>
<tr><td width="130">wiki.js</td><td width="500">Data rooms: a link made within seconds of a removal shows its holder the removed text as a recovery copy (fixed in 3.13.0)</td><td width="220"><a href="https://github.com/requarks/wiki/security/advisories/GHSA-8wh5-f2f4-qjfv">GHSA-8wh5-f2f4-qjfv</a></td></tr>
<tr><td width="130">nodemailer</td><td width="500">Prototype pollution drops disableFileAccess, disableUrlAccess and requireTLS set in the connection URL (fixed in 11.3.1)</td><td width="220"><a href="https://github.com/nodemailer/nodemailer/security/advisories/GHSA-hx48-g5f7-gf47">GHSA-hx48-g5f7-gf47</a></td></tr>
<tr><td width="130">wiki.js</td><td width="500">Users denied a page can still read its comments and annotated passages, and post on it</td><td width="220"><a href="https://github.com/requarks/wiki/security/advisories/GHSA-j3q8-5rjm-f7jv">GHSA-j3q8-5rjm-f7jv</a></td></tr>
<tr><td width="130">openiddict</td><td width="500">Token invalidation bypass due to a race condition in the OpenIddict server stack (fixed in 7.10.1)</td><td width="220"><a href="https://github.com/openiddict/openiddict-core/security/advisories/GHSA-7rcv-637m-gmc3">GHSA-7rcv-637m-gmc3</a></td></tr>
<tr><td width="130">jsonata</td><td width="500">$spread takes built-in and registered functions apart, so a registered function can be called without its signature</td><td width="220"><a href="https://github.com/jsonata-js/jsonata/security/advisories/GHSA-hq59-fr42-mc8m">GHSA-hq59-fr42-mc8m</a></td></tr>
<tr><td width="130">jsonata</td><td width="500">Code execution via the transform operator leaking interpreter internals (the 1.8 line, fixed in 1.8.12)</td><td width="220"><a href="https://github.com/jsonata-js/jsonata/security/advisories/GHSA-3x2j-862j-x779">GHSA-3x2j-862j-x779</a></td></tr>
<tr><td width="130">brotli</td><td width="500">Integer overflow in the bundled Brotli C library (CVE-2020-8927; analyst credit)</td><td width="220"><a href="https://github.com/advisories/GHSA-5v8v-66v8-mwm7">GHSA-5v8v-66v8-mwm7</a></td></tr>
<tr><td width="130">tar</td><td width="500">On Windows, extract() writes a file through a symbolic link whose target does not exist (fixed in 8.2.2)</td><td width="220"><a href="https://github.com/isaacs/node-tar/security/advisories/GHSA-h4px-73qx-fmc4">CVE-2026-161966</a></td></tr>
<tr><td width="130">tar</td><td width="500">After a header the parser refuses, its body is read as headers and its PAX fields go to the next entry</td><td width="220"><a href="https://github.com/isaacs/node-tar/security/advisories/GHSA-qm2x-gh7j-rqqf">CVE-2026-162102</a></td></tr>
<tr><td width="130">brace-expansion</td><td width="500">Unbounded parsing and expansion work causes CPU denial of service</td><td width="220"><a href="https://github.com/juliangruber/brace-expansion/security/advisories/GHSA-6jwq-xf8q-xcwh">GHSA-6jwq-xf8q-xcwh</a></td></tr>
<tr><td width="130">amqplib</td><td width="500">Malicious broker can crash the client (frameMax below minimum) and incoming frame sizes are never checked</td><td width="220"><a href="https://github.com/amqp-node/amqplib/security/advisories/GHSA-37f9-7m79-6866">GHSA-37f9-7m79-6866</a></td></tr>
<tr><td width="130">authentik</td><td width="500">Federated JWTs matched to existing users by username</td><td width="220"><a href="https://github.com/goauthentik/authentik/security/advisories/GHSA-6v2c-352p-ghmw">GHSA-6v2c-352p-ghmw</a></td></tr>
<tr><td width="130">openfga</td><td width="500">Incorrect authorization in the ListUsers API with exclusions (fixed in 1.23.0)</td><td width="220"><a href="https://github.com/openfga/openfga/security/advisories/GHSA-ff83-98vv-96mp">GHSA-ff83-98vv-96mp</a></td></tr>
</table>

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

<table>
<tr><th width="190" align="left">OSV id</th><th width="380" align="left">package</th><th width="130" align="left">role</th><th width="150" align="left">published</th></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-20107">MAL-2026-20107</a></td><td width="380">vant</td><td width="130">analyst</td><td width="150">2026-11-17</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-10165">MAL-2026-10165</a></td><td width="380">@injectivelabs/sdk-ts</td><td width="130">analyst</td><td width="150">2026-07-10</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11944">MAL-2026-11944</a></td><td width="380">@servicetitan/tokens</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11889">MAL-2026-11889</a></td><td width="380">@servicetitan/log-service</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11949">MAL-2026-11949</a></td><td width="380">@servicetitan/web-components</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11979">MAL-2026-11979</a></td><td width="380">picasso.js</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11674">MAL-2026-11674</a></td><td width="380">@or-sdk/base</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11870">MAL-2026-11870</a></td><td width="380">@servicetitan/form</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11978">MAL-2026-11978</a></td><td width="380">picasso-plugin-q</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11724">MAL-2026-11724</a></td><td width="380">@or-sdk/sdk-api</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
</table>

<details>
<summary>Show 20 more packages</summary>

<table>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-21828">MAL-2026-21828</a></td><td width="380">@dead.internet.company/hal-assistant</td><td width="130">analyst</td><td width="150">2026-12-13</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-21830">MAL-2026-21830</a></td><td width="380">@l4sagna/hal-assistant</td><td width="130">analyst</td><td width="150">2026-12-13</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-21826">MAL-2026-21826</a></td><td width="380">arslanmd-baileys</td><td width="130">analyst</td><td width="150">2026-12-12</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-21824">MAL-2026-21824</a></td><td width="380">@habibicox10/zapo-id</td><td width="130">analyst</td><td width="150">2026-12-11</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-21825">MAL-2026-21825</a></td><td width="380">@rizzkezi/baileys</td><td width="130">analyst</td><td width="150">2026-12-10</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-21827">MAL-2026-21827</a></td><td width="380">danzvip</td><td width="130">analyst</td><td width="150">2026-12-10</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-21829">MAL-2026-21829</a></td><td width="380">@gwnshop/zapo</td><td width="130">analyst</td><td width="150">2026-12-10</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-18358">MAL-2026-18358</a></td><td width="380">@testsecuiitytestme/cache-helper</td><td width="130">analyst</td><td width="150">2026-10-29</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-18369">MAL-2026-18369</a></td><td width="380">mui-wrapper-x-date-pickers</td><td width="130">analyst</td><td width="150">2026-10-29</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-18370">MAL-2026-18370</a></td><td width="380">mw-communication-client</td><td width="130">analyst</td><td width="150">2026-10-29</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-18371">MAL-2026-18371</a></td><td width="380">mw-test-utils</td><td width="130">analyst</td><td width="150">2026-10-29</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-18100">MAL-2026-18100</a></td><td width="380">unicode-title-normalizer</td><td width="130">analyst</td><td width="150">2026-10-20</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11656">MAL-2026-11656</a></td><td width="380">@onereach/styles</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11689">MAL-2026-11689</a></td><td width="380">@or-sdk/discovery</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11691">MAL-2026-11691</a></td><td width="380">@or-sdk/event-manager</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11721">MAL-2026-11721</a></td><td width="380">@or-sdk/providers</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11755">MAL-2026-11755</a></td><td width="380">@ornikar/eslint-plugin-ornikar</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11758">MAL-2026-11758</a></td><td width="380">@ornikar/jest-config</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11977">MAL-2026-11977</a></td><td width="380">picasso-plugin-hammer</td><td width="130">finder</td><td width="150">2026-08-04</td></tr>
<tr><td width="190"><a href="https://osv.dev/vulnerability/MAL-2026-11212">MAL-2026-11212</a></td><td width="380">@goodjavascript/dotenv</td><td width="130">analyst</td><td width="150">2026-07-30</td></tr>
</table>

</details>
