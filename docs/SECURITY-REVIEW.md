# Security review

Reviewed on 2026-12-08 for `v4.34.0-thesmos.1`. The source is Casdoor `v4.34.0`
(commit `fca343e7bde73e0cedb4df31027b5e8b080249b1`) with the
[two patches](PATCHES.md). The project maintainers checked published advisories
and dependency scanners against that exact source and the image built from it.

The previous review covered `v4.15.0-thesmos.1` to `v4.15.0-thesmos.5`.

## What was checked

| Area | Method | Result |
| --- | --- | --- |
| Casdoor advisories | Each of the 20 Casdoor records in the OSV database compared with the source code | Fixed upstream or by this version; see below |
| Go dependencies | `govulncheck` v1.8.0 with Go 1.27.4, vulnerability database of 2026-12-08 | No vulnerable code reached; four findings in packages Casdoor does not call |
| Image packages | Trivy 0.69.1, database of 2026-12-08 | Alpine 3.24.4 packages: none. Go binary: two module-level findings, below |
| Browser dependencies | OSV-Scanner 2.2.4 on `web/yarn.lock` | Findings in build tools and in `xlsx`, below; none in the served pages' code paths |

## Fixed in this version

| Problem | Change |
| --- | --- |
| Casdoor `v4.34.0` reset the database pool from its new site-wide settings, whose default of `0` removed the limit. Under load Casdoor opened 40 or more connections where the recipe allows 24, taking connections from other applications on a shared PostgreSQL server. | `dbMaxOpenConns` is the ceiling of those settings; they can lower it, never raise or remove it. |
| The SAML library gosaml2 0.11.0 could panic, without authentication, when decrypting an assertion ([CVE-2026-128073](https://avd.aquasec.com/nvd/cve-2026-128073)). | Updated to gosaml2 0.12.0. |
| go-jose 4.1.4 allowed a denial of service ([CVE-2026-116587](https://avd.aquasec.com/nvd/cve-2026-116587)). | Updated to go-jose 4.1.6. |
| OpenTelemetry 1.44.0 amplified memory when parsing W3C baggage and could leak exporter endpoints in logs ([GO-2026-6975](https://pkg.go.dev/vuln/GO-2026-6975), [GO-2026-6974](https://pkg.go.dev/vuln/GO-2026-6974), [GO-2026-6505](https://pkg.go.dev/vuln/GO-2026-6505)). | Updated to OpenTelemetry 1.47.0. |
| gorilla/websocket 1.5.3 used a weak random source for its mask key ([GO-2026-6278](https://pkg.go.dev/vuln/GO-2026-6278)). | Updated to the revision that fixes it. |
| Go 1.27.1 allowed a man-in-the-middle through `crypto/x509` ([CVE-2026-111943](https://avd.aquasec.com/nvd/cve-2026-111943)) and an HTTP server crash through a `MaxBytesReader` race ([GO-2026-6859](https://pkg.go.dev/vuln/GO-2026-6859)). | Built with Go 1.27.4. |
| BusyBox 1.37.0-r31 ([CVE-2026-140044](https://avd.aquasec.com/nvd/cve-2026-140044)) and OpenSSL 3.5.9 ([CVE-2026-107494](https://avd.aquasec.com/nvd/cve-2026-107494)) in the runtime image. | Runtime base Alpine 3.24.4, upgraded to BusyBox 1.37.0-r32 and OpenSSL 3.5.10 at build time. |
| DOMPurify 3.4.16 let a nested form reassemble a template expression ([GHSA-hrxw-jjj6-2g2j](https://github.com/advisories/GHSA-hrxw-jjj6-2g2j) and four smaller records); React Router 7.18.2 had a ReDoS in route matching and prototype pollution in its vendored deserializer ([GHSA-x8j4-g9rr-8j87](https://github.com/advisories/GHSA-x8j4-g9rr-8j87), [GHSA-qhgm-jj2j-75wj](https://github.com/advisories/GHSA-qhgm-jj2j-75wj) and three more). | Updated to DOMPurify 3.5.1 and React Router 7.18.5; Vite 6.4.4 and cross-spawn 7.1.1 for the build. |

Kept from the `v4.15.0` integration: redirect URIs registered as full URLs
match only their own scheme, host, port and path, and Coraza stays at 3.8.1.
Regression tests cover the pool limit, the redirect rules and the SSH host key
check; the image build runs them under the Go race detector.

## Casdoor advisories already fixed upstream

The OSV records list old Casdoor version numbers and often no fixed version, so a
scanner flags them for every release; OSV reports 16 of them against the module
version of `v4.34.0`. The code of this version contains these fixes:

| Advisory | Where the fix is |
| --- | --- |
| [Token exchange across organizations](https://github.com/advisories/GHSA-c9w5-qp6m-m395) | `object/token_oauth.go`: the subject token's user must belong to the application's organization, unless the application is shared. |
| [Revoked token accepted for exchange](https://github.com/advisories/GHSA-339w-3hqm-9pjc) | `object/token_oauth.go`: the stored token record must exist and be active. |
| [SAML signing certificate taken from the response](https://github.com/advisories/GHSA-fwgq-j9r9-qjgr) | `object/saml_sp.go`: only the provider's configured certificate is trusted. |
| [SAML audience not checked](https://github.com/advisories/GHSA-3w4h-g9f5-j84p), [SAML validity period not checked](https://github.com/advisories/GHSA-rgq2-93gj-ffxg) | `object/saml_sp.go`: the audience and the validity period are enforced. |
| [Unsolicited or replayed SAML response](https://github.com/advisories/GHSA-mfvp-7p3v-x9mh) | `object/saml_sp.go` and `controllers/auth.go`: the response must answer the request this browser session sent, and the request ID is used once. |
| [MFA skipped when linking a social account](https://github.com/advisories/GHSA-gv4m-v8c8-hr3g) | `controllers/auth.go`: the linking path checks MFA before signing in. |
| [File written outside the storage folder](https://github.com/advisories/GHSA-rmxx-v9rj-vpvg) | `storage/local_file_system.go` keeps every path inside the storage folder. |
| [Script in application HTML](https://github.com/advisories/GHSA-w799-7525-rpr6) | `object/application_util.go`: only a global administrator can change custom HTML. |
| Script in organization footer HTML | `controllers/organization.go`: an organization administrator's update keeps the saved `footerHtml`; only a global administrator sets it. |
| [Webhook requests to internal addresses](https://github.com/advisories/GHSA-p8c7-hjc4-gwf8) | `object/webhook_util.go`: webhooks of organizations other than `built-in` can reach only public addresses. |
| [Open redirect](https://github.com/advisories/GHSA-mj24-pqx2-6788) | `object/application_util.go`: redirect URIs must match the application's list exactly. |
| [SSH tunnel without host key verification](https://pkg.go.dev/vuln/GO-2024-3026) | `object/viaSSHDialer.go`: a syncer's SSH tunnel verifies the server against its configured host key and refuses to open without one. |
| Older records (SQL injection, file write and deletion, SCIM authorization, CSRF, CORS, reflected script, organization editing) | Fixed in Casdoor versions between 1.13.1 and 2.63.0, all older than `v4.34.0`. |

## Remaining findings

| Finding | Why it is accepted |
| --- | --- |
| `gopkg.in/square/go-jose.v2` [GO-2024-2631](https://pkg.go.dev/vuln/GO-2024-2631) | A dependency imports it, but Casdoor never calls the affected decompression path (`govulncheck`). The v2 module has no fixed version. |
| `golang.org/x/crypto` [GO-2026-5932](https://pkg.go.dev/vuln/GO-2026-5932) | Affects only the `openpgp` package, which Casdoor does not import. |
| `aws-sdk-go` [GO-2022-0635](https://pkg.go.dev/vuln/GO-2022-0635), [GO-2022-0646](https://pkg.go.dev/vuln/GO-2022-0646) | Affect only the S3 encryption client, which Casdoor does not import. |
| `i18next` 23 [GHSA-6jcc-5g8w-32mx](https://github.com/advisories/GHSA-6jcc-5g8w-32mx) | Reached only when untrusted data is passed to `addResourceBundle`; the console loads only its own bundled translations. The fix needs i18next 26. |
| `glob`, `minimatch`, `brace-expansion`, `vite` | Used only by the frontend build tools; they are not in the served pages. |
| `xlsx` 0.20.3 [GHSA-4r6h-8v6p-xvw6](https://github.com/advisories/GHSA-4r6h-8v6p-xvw6), [GHSA-5pgg-2g8v-p4x9](https://github.com/advisories/GHSA-5pgg-2g8v-p4x9) | SheetJS fixed both in 0.19.3 and 0.20.2 through its own distribution. The npm records have no fixed version, so scanners report every version. |

## Limits

- Organization administrators can still style their login pages with CSS.
  The CSS cannot run script, but it can load images from other sites.
- A global administrator can configure webhooks of the `built-in`
  organization to reach internal addresses, and can choose the storage folder.
- Host patterns without a scheme match subdomains by design. Register full URLs
  when a client has a single callback.
- The integration no longer routes ACME requests through a proxy: upstream's
  `casbin/lego` replaced the patched client.
- This review covers known advisories and the code paths they name. Report a
  newly found issue through the [security policy](../SECURITY.md).

## Repeat the scans

```sh
python3 scripts/prepare-source.py
cd .local/source
go run golang.org/x/vuln/cmd/govulncheck@v1.8.0 ./...
osv-scanner scan source -L web/yarn.lock
trivy image casdoor-integration:candidate
```
