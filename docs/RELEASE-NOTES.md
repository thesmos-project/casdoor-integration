# Release notes

| Item | Value |
| --- | --- |
| Version | `v4.34.0-thesmos.2` (stable) |
| Based on | Casdoor `v4.34.0` with [two patches](PATCHES.md) |
| Platform | `linux/amd64` |
| Image | `registry.thesmos.dev/thesmos/casdoor:v4.34.0-thesmos.2`, digest `sha256:eab85108c2ecadce4354957312dc5b0b4526af0f27380349c98c6ea5c25ff004` |
| Recipes | [Compose](../recipes/compose/README.md), with an optional Caddy HTTPS proxy; [Kubernetes](../recipes/kubernetes/README.md), with a k3s overlay |

## v4.34.0-thesmos.2

Published stable: `registry.thesmos.dev/thesmos/casdoor:v4.34.0-thesmos.2`,
digest `sha256:eab85108c2ecadce4354957312dc5b0b4526af0f27380349c98c6ea5c25ff004`,
signed and attested by the publish workflow; the pulled digest passed the image
smoke test, the capacity test (22 connections, no failed request), and the live
SAML, SCIM and OIDC evaluation suite against Thesmos Enterprise and Community.

Fixes case-insensitive SCIM filtering on PostgreSQL. Live SAML and SCIM
acceptance against Thesmos Enterprise and Community on `v4.34.0-thesmos.1`
found that upstream `v4.34.0`'s SCIM filter implementation compared `userName`
and `displayName` case-sensitively on PostgreSQL, leaving the integration's
earlier `scim/list_filter.go` helper unused.

- **Case-insensitive `userName` and `displayName` SCIM filters.** `scim/filter.go`
  now compares `userName` and `displayName` with `LOWER(...)` (matching
  RFC 7643 and using the PostgreSQL expression indexes documented in
  [lookup fields](CONFIGURATION.md#lookup-fields)), while keeping `externalId`
  case-exact.
- **Dead code removed and unit tests updated.** Removes unused
  `scim/list_filter.go` and updates `scim/thesmos_integration_test.go` to test
  the live `filterToCond` path directly.

Built locally and verified against Thesmos Enterprise and Community over TLS:
`smoke-image.py` (9/9), live SCIM filter checks for case-insensitive `userName`
and group `displayName` plus `400 invalidFilter` on unknown attributes (7/7),
`protocols.py` (OIDC, Casdoor SCIM, Thesmos SCIM, JWT claim profiles and login
batch; 76/77, with the one remaining check expecting `co` to be rejected while
upstream `v4.34.0` now supports `co`), `browser.cjs` (12/12: SAML signed
assertions, dual response and assertion signatures, replay, tamper and
cross-browser rejection, and OIDC browser sign-in), and `scim-sync.cjs` (28/28:
automatic bidirectional SCIM sync, persistent SAML NameID sessions, offboarding,
reactivation, deletion and same-name replacement).

## v4.34.0-thesmos.1

Published stable: `registry.thesmos.dev/thesmos/casdoor:v4.34.0-thesmos.1`,
digest `sha256:b3f1e0d2495de558dd9504da823ca37505324db769fe03b16463062ce45daa19`,
signed and attested by the publish workflow; the pulled digest passed the image
smoke test and the capacity test (22 connections, no failed request).

The first stable release on Casdoor `v4.34.0`. It contains rc.2's pool limit
and the dependency updates the [security review](SECURITY-REVIEW.md) of
`v4.34.0` called for:

- **Go:** gosaml2 0.12.0 (an unauthenticated panic when decrypting an
  assertion), go-jose 4.1.6, OpenTelemetry 1.47.0 and the fixed
  gorilla/websocket; built with Go 1.27.4.
- **Runtime image:** Alpine 3.24.4, with BusyBox 1.37.0-r32 and OpenSSL 3.5.10.
- **Console:** DOMPurify 3.5.1 and React Router 7.18.5; Vite 6.4.4 and
  cross-spawn 7.1.1 for the build.

Trivy reports no vulnerable OS package and two module-level findings in the
binary that Casdoor does not call; the review explains both.

Upgrade from `v4.15.0-thesmos.5` by changing the image digest. Read the
changes listed under rc.1 below first: upstream now owns five things the
integration used to patch, and the ACME client no longer goes through a proxy.

## v4.34.0-thesmos.1-rc.2

Keeps Casdoor within `dbMaxOpenConns`. Casdoor `v4.34.0` added site-wide
database pool settings, edited in the console and reapplied every minute; their
default of `0` removed the pool limit after startup and kept only two idle
connections. Under the recipe's capacity test, rc.1 opened 40 to 42 PostgreSQL
connections where the recipe allows 24, and served discovery and JWKS at half
the rate of `v4.15.0-thesmos.5`. The integration patch now keeps
`dbMaxOpenConns` as the ceiling of those settings: they can lower the pool,
never raise or remove it, and without an idle limit the whole pool stays open.

Measured on one host with the recipe's capacity test (16 clients, 20 seconds per
workload, 384 MiB and one CPU):

| Image | Peak connections | Token/s | Introspection/s | Discovery and JWKS/s |
| --- | --- | --- | --- | --- |
| `v4.15.0-thesmos.5` | 22 | 55 | 158 | 273 |
| `v4.34.0-thesmos.1-rc.1` | 40, 42 | 43 to 46 | 126 to 141 | 105 to 134 |
| `v4.34.0-thesmos.1-rc.2` | 22, 22 | 51 to 55 | 161 to 168 | 168 to 180 |

Discovery and JWKS remain slower than on `v4.15.0`; no request failed.

## v4.34.0-thesmos.1-rc.1

Rebases the integration from Casdoor `v4.15.0` to `v4.34.0`. The two patches
apply to that tag and the pinned source builds. The publish workflow published
the candidate as
`registry.thesmos.dev/thesmos/casdoor:v4.34.0-thesmos.1-rc.1`, digest
`sha256:ed2e6c2e811f125978963d187dd9cb3d9fa56a81870821704d0089918b8f7a4a`,
signed and attested; it is not accepted yet.

Upstream took over five things the integration used to patch, so they are gone:

- **SCIM attribute filters.** `userFilterColumns` covers `userName`,
  `externalId` and `displayName`, and group filters cover `displayName` and
  `members`.
- **Token hint lookup.** The lookup already tries the hinted type and falls back
  to the other.
- **ACME client.** Upstream uses `casbin/lego`. The integration's proxy support
  for ACME requests is the one capability lost in that trade, and it is
  recorded for the next security review.
- **Shared application organization.** A shared application now returns the
  signed-in person's organization, so the per-organization application copy is
  gone.
- **Initial administrator password.** Upstream reads it when it creates the
  built-in administrator; the integration still requires a configured SSH host
  key and still refuses unsafe startup settings.

Kept, because upstream still does not do them: structured JSON claims with their
validation and errors, persistent SAML NameIDs, retained signing certificates,
the strict SSH host key check that refuses an empty key, secure startup and
Secure cookies behind a proxy, the console dependency floors that current
advisories still require, and the organization branding and toast contrast
styles.

`go build ./...`, the console build and the database-free evaluation tests pass
on the rebased tree. The Harbor Lane demonstration runs on the published
digest: its setup verifies the signature and SBOM attestation, and its 156 API
journeys (password grant) and 203 browser journeys (sign-in with PKCE,
per-organization branding) pass against it.

## v4.15.0-thesmos.5

Published stable: `registry.thesmos.dev/thesmos/casdoor:v4.15.0-thesmos.5`,
digest `sha256:edb3af265134c25ff1b0d209ab214b5269f865a1c706f602e83d8f7a0155a59c`,
signed and attested by the publish workflow. Promotes the candidate
`v4.15.0-thesmos.5-rc.1`
(`sha256:469a58c02d5ac71165a7a911868792b5c01b7c3d3784a922719ea904b470e4ed`)
after the project owner's acceptance.

- **Claim validation errors name the allowed values.** Unknown categories and
  types list what is accepted, and a reserved claim name says that another name
  is required. The documentation also covers public clients that omit the
  client secret and the limits of `initDataNewOnly`.
- **Packaging lock follows the current Alpine revisions.** `tzdata` moved from
  `2026e-r0` to `2026f-r0`; the corresponding source kit was rebuilt for it.

## v4.15.0-thesmos.4

- **Each organization's brand on a shared application.** Served for one of the
  organizations that share it, an application shows that organization's logo,
  favicon, name and theme on its sign-in pages.
- **Organization footer.** An organization's `footerHtml` replaces "Powered by
  Casdoor" under the console its people use, such as the account page. Only a
  global administrator can change it.
- **Readable notifications.** Success, warning, error and information messages
  meet the 4.5:1 text contrast of WCAG 2.2 AA on the light palette.
- **Every branding setting documented**, for applications and organizations;
  see [themes and branding](CONFIGURATION.md#themes-and-branding).

The database gains the `organization.footer_html` column on start; no other
change to stored data.

## v4.15.0-thesmos.3

- **Shared applications refresh their tokens.** A shared application signs in
  the people of several organizations. Refreshing or introspecting their tokens
  was refused because the token's organization differs from the application's
  `built-in` organization. Tokens now stay bound to the shared application, and
  to one organization when the client ID names it (`<client ID>-org-<name>`).
  See [bind tokens to the correct client](PATCHES.md#bind-tokens-to-the-correct-client).

## v4.15.0-thesmos.2

- **Kubernetes recipe.** Manifests for any cluster, an overlay for k3s with
  Traefik, Let's Encrypt certificates renewed automatically by cert-manager, and
  an automated test on k3s.
- **`sessionCookieSecure` option.** Casdoor marks its cookies `Secure` behind an
  HTTPS proxy or Ingress. The Kubernetes recipe and the Compose HTTPS overlay set
  it. See [server configuration](CONFIGURATION.md#server-configuration-and-persistence).
- **Compose files moved to `recipes/compose/`.** Update your commands, for
  example `docker compose -f recipes/compose/compose.yaml up -d`. The
  configuration folder `.local/deployment` and the volumes stay the same.

## v4.15.0-thesmos.1

- **Exact redirect hosts.** A redirect URI registered as a full URL matches only
  its own host; see [upgrading from upstream Casdoor](#upgrading-from-upstream-casdoor).
- **SSH host keys for database syncers.** A syncer that uses an SSH tunnel needs
  its **SSH host key** before it connects again. See
  [database syncers through an SSH tunnel](CONFIGURATION.md#database-syncers-through-an-ssh-tunnel).
- **Coraza 3.8.1** for Casdoor's web application firewall rules.
- **Compose project renamed `casdoor-integration`.** To keep the volumes of a
  deployment started from a release candidate, set
  `COMPOSE_PROJECT_NAME=casdoor-integration-evaluation` when you run Compose.

## Upgrading from upstream Casdoor

These behaviors differ from Casdoor `v4.15.0`. Test them against your
deployment before you switch.

| Area | What changes | What to do |
| --- | --- | --- |
| Redirect URIs | A redirect URI registered as a full URL, such as `https://app.example.com/callback`, no longer accepts subdomains such as `https://evil.app.example.com/callback`. | Register each callback URL, or use a pattern without a scheme, such as `.example.com`, when subdomains are intended. |
| Authorization codes | The code exchange must send the same redirect URI that started the sign-in. | Check clients that change the redirect URI between the two requests. |
| Introspection | A token is reported active only to the client it was issued to; other clients receive `active: false`. | Let an API verify JWT signatures, or introspect with the issuing client's credentials. |
| Refresh tokens | Custom refresh tokens no longer carry the application's custom claims. | Check clients that read those claims from a refresh token. |
| JWT claims | Saving an application rejects claims Casdoor could not read back, such as role names under `roles`. An initialization file with such a claim stops startup when `initDataNewOnly=false`. | Rename such claims, for example to `role_names`. |
| SCIM `PUT` | A replacement keeps administrator status, MFA, linked providers, groups and properties, and keeps a disabled account disabled unless the request sets `active`. | Send `active` to change whether the account is enabled. |
| Retained signing keys | When enabled, incoming JWTs need an authorized `kid`; older refresh tokens without one require signing in again. | See [JWT signing-key overlap](CONFIGURATION.md#jwt-signing-key-overlap). |
| SAML NameID | Enabling the persistent NameID changes the subject that service providers see. | Enable it before accounts are linked, or relink them. |
| Startup | A new database needs the administrator password file, and unsafe settings stop startup. | See [secure startup](CONFIGURATION.md#initial-administrator-and-secure-startup). |
| Database syncers over SSH | A syncer needs the SSH host key of its server. | Set **SSH host key** on each such syncer. |

## Limits

- JSON JWT claims, the persistent SAML NameID and retained signing keys are set
  through the application API; the administrator UI has no fields for them.
- JWT claims come from field mappings and fixed values; claims cannot run
  scripts.
- SCIM filters support the equality lookups listed in
  [lookup fields](CONFIGURATION.md#lookup-fields).
- Casdoor's built-in SCIM syncer imports remote users only. To sync in both
  directions, use a separate provisioner, decide which directory owns each set
  of users and groups, and prevent update loops.
- Application-specific JWKS publishes only the current signing key, and SAML
  certificates have no rollover.
- Run one Casdoor instance per database. Casdoor keeps captchas, firewall rules
  and syncer schedules in each process, so a second instance causes failed
  captchas, stale rules and duplicate imports; see
  [storage and scaling](../recipes/kubernetes/README.md#storage-and-scaling).
  Scale with the CPU limit.
- [Measured capacity](VALIDATION.md#measured-capacity) applies to the recipe
  limits on the test host; raise the CPU limit for higher sign-in rates.
- Thesmos Enterprise features need that edition and its licence; this repository
  contains no Enterprise code or image.

## Release acceptance

This release passed the [security review](SECURITY-REVIEW.md), the licence and
source coverage check of the [image contents](DISTRIBUTION.md), and the
[automated tests](VALIDATION.md): secure startup, MFA and recovery, upgrade from
`v4.15.0-thesmos.5`, rollback, key rotation, backup restore, HTTPS, Kubernetes
on k3s and capacity. OIDC sign-in was tested with Thesmos over TLS in the Harbor
Lane demonstration: its API journeys with the password grant and its browser
journeys with PKCE and per-organization sign-in pages. SAML and SCIM were rerun
live against Thesmos Enterprise and Community for `v4.34.0-thesmos.2`: signed SAML assertions, dual
signatures, replay/tamper/cross-browser rejection, persistent NameIDs,
case-insensitive `userName` and `displayName` SCIM filters, and automatic
bidirectional SCIM provisioning and offboarding all passed. The project owner
accepted the release;
[release-policy.json](../release-policy.json) records the acceptance and the
exact build inputs. [Maintenance](../MAINTENANCE.md) describes the release
process.
