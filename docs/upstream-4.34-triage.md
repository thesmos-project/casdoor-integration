# Upstream v4.34.0 triage

Working notes for the rebase from the pinned upstream `v4.15.0`
(`2301694036cbdcf932b3b1cbef02fb61d9820429`) to `v4.34.0`
(`fca343e7bde73e0cedb4df31027b5e8b080249b1`, published 2026-12-04).
Delete this file before the next release once the series is rebased.

## Method

Each patch was applied on its own to a clean `v4.34.0` tree with
`git apply --3way`, then the tree was reset. Applying the series cumulatively
is not informative yet: the first conflict removes paths from the index, so
every later patch fails with "does not exist in index" whether or not it is
sound.

Removal rule, set by the project owner: a patch is removed only after upstream
is shown to answer the same way the patch made it answer. A similarly named
field or feature is not evidence.

## Conflict map against v4.34.0

| Patch | Conflicted files | Files |
|---|---|---|
| `casdoor-ldap-license.patch` | 0 | applies as-is |
| `casdoor-secure-startup.patch` | 1 | `main.go` |
| `casdoor-build-chain.patch` | 2 | `web/package.json`, `web/yarn.lock` |
| `casdoor-claim-configuration.patch` | 2 | `object/init_data.go`, `object/token_jwt.go` |
| `casdoor-frontend.patch` | 4 | locales, `web/src/pages/SyncerEditPage.tsx`, `web/yarn.lock` |
| `casdoor-branding.patch` | 4 | `controllers/application.go`, `AuthLayout.tsx`, `AppLayout.tsx`, `index.css` |
| `casdoor-security.patch` | 6 | `certificate/account.go`, `go.mod`, `go.sum`, `object/syncer*.go` |
| `casdoor-integration.patch` | 11 | `controllers/token.go`, `object/application.go`, `object/saml_idp.go`, `object/token*.go` |
| `casdoor-modification-notices.patch` | 26 | licence headers across the modified file set |
| `casdoor-claim-errors.patch` | depends on claim configuration | `object/thesmos_claim_configuration.go` |

## Rebased so far

`casdoor-integration.patch` rebases onto the checkpoint with eleven files
resolved, `go build ./...` passes and `go test ./scim/...` passes. The object
package tests need a database and were not run here.

Resolutions, and what upstream had already answered:

| Area | Resolution |
|---|---|
| SCIM listing (`user_handler.go`, `group_handler.go`) | **Upstream supersedes.** `userFilterColumns` maps `username`, `externalid` and `displayname`; `groupFilterColumns` and `groupFilterCond` cover `displayname` and `members`. The patch's `listFilter`/`listSession` listing was dropped in favour of `filterToCond`. |
| Token hint lookup (`object/token.go`) | **Upstream supersedes.** Its getter list already tries the hinted type first and falls back to the other, with the RFC 7662 comment. |
| Token verification | Keep the patch: `getTokenVerificationCert` and retained signing certificates have no upstream counterpart; call sites in `token_jwt.go` and `token_standard_jwt.go` use it. |
| Refresh token signing | Keep both: upstream's `signJwtToken` helper plus the patch's `kid` header. |
| `GetOAuthToken` | Upstream's parameter list (phone and actor-token parameters) plus the patch's trailing `redirectUri`. |
| Application fields | Upstream struct plus `RetainedSigningCerts` and `UsePersistentSamlNameId`. |
| Application update | Upstream's `CheckApplicationCustomHtml` validation, then the patch's retained-certificate carry-over. |
| Introspection | Keep the patch's `GetApplicationToken`, which also checks expiry and application binding. |
| SCIM server config | Upstream plus `MaxResults: 100`. |

`casdoor-secure-startup.patch` applies to `v4.34.0` with one resolution in
`main.go`: upstream added `routers.TracingFilter` and
`routers.ForwardAuthFilter` where the patch inserts `routers.SecureCookieFilter`
for `sessionCookieSecure`. Keeping all three resolves it. `gofmt` is clean and
`go build ./object ./routers ./radius .` succeeds.

`casdoor-frontend.patch` and `casdoor-build-chain.patch` rebase together, since
both rewrite `web/package.json` and `web/yarn.lock`. The tree builds: the lock
regenerates reproducibly (`yarn install --frozen-lockfile`), and `yarn build`
passes with vite 6.4.3, react-router-dom 7.18.2 and SheetJS 0.20.3.

### Dependency decisions, with advisory evidence

| Dependency | Upstream 4.34.0 | Decision | Evidence |
|---|---|---|---|
| `vite` | `^5.4.11` | keep `6.4.3` | OSV reports 17 advisories against 5.4.11 |
| `postcss-selector-parser` | 6.1.4 in the lock | keep the 7.1.6 pin | OSV reports `GHSA-rj75-hqrm-r3gf` against 6.1.4 |
| `source-map-js` | 1.2.1 in the lock | keep the 1.2.2 pin | OSV reports `GHSA-68fv-2mgg-jv7q` against 1.2.1 |
| `qs` | 6.17.1 in the lock | **drop the 6.16.0 pin** | upstream is newer and OSV reports no advisory against 6.17.1 |
| `cypress` | `^16.4.0` | **drop the 16.1.1 pin** | upstream is newer |
| `xlsx` | `^0.18.5` from npm | keep the official-distribution tarball | OSV reports two advisories against 0.18.5; the patch uses 0.20.3 from cdn.sheetjs.com |

### SSH host key: upstream caught up, but not to the same answer

Upstream 4.34.0 now has the field: `object/viaSSHDialer.go` verifies the host
key, and `SyncerEditPage.tsx` declares `sshHostKey` with the same name, label
and condition, and the English locale has `"SSH host key"`.

It is not the same answer. Upstream renders a single-line `text` input that is
optional, and its dialer accepts an empty key
(`hostKey == "" || isMatched(...)`). The patch makes the field a `textarea`
with `required: true` and the `ssh-keyscan` guidance, so the tunnel is never
opened against an unverified server. The rebased patch therefore shrinks to a
delta on the upstream field plus one locale key per language, which is what the
tree now carries.

## Upstream equivalents, checked

| Area | Upstream state | Verdict |
|---|---|---|
| Initial administrator password | `object/init.go` reads the password when it creates `built-in/admin` | **not equivalent.** It sets the password at creation; it does not refuse unsafe settings, require a password file, or mark cookies Secure. Keep `ApplySecureStartup`, `SecureCookieFilter` and the refusal logic. |
| Structured token claims | `TokenFields []string` is a field whitelist (`object/application.go:187`) | **not equivalent.** The patch emits structured `tokenFields`/`tokenAttributes` objects with protected names, duplicate rejection and 64-field limits. Keep. |
| Persistent SAML NameID | `usePersistentSamlNameId` in no upstream file | **absent.** Keep unchanged. |
| Sign-in branding | pages redesigned in v4.25 | **superseded base.** Re-port the theme onto the new components. |
| SCIM | `object/syncer_scim.go` carries `externalId` and `displayName` | **unproven.** Compare lookups, paging totals, `active` and `PUT` behavior before deciding. |
| Security patch (dependencies, ACME, SAML) | dependencies and ACME area moved | **unproven.** Compare `go.mod` deltas and ACME behavior. |
| SheetJS | `web/package.json` pins `xlsx` `^0.18.5` | **unproven.** Compare the resolved version and distribution. |

## Verification each comparison needs

## Security patch: a design conflict, not a merge conflict

`casdoor-security.patch` conflicts in `certificate/account.go` (ACME),
`go.mod`, `go.sum`, `object/syncer.go`, `object/syncer_database.go` and
`object/viaSSHDialer.go`. The SSH part is the one that matters:

- **Upstream 4.34.0** refactored the dialers into one `dialSsh(sshUser,
  authMethod, sshHost, sshPort, hostKey)` helper returning
  `(*ssh.Client, observedHostKey, error)`. Its `getHostKeyCallback` accepts an
  **empty** host key and records the key it saw, which is trust on first use.
- **The patch** has three dial functions built on `newSshClientConfig`, and
  `sshHostKeyConfig` **requires** a key, parses authorized_keys or known_hosts
  lines, and restricts the offered host key algorithms. It records no observed
  key.

These are different security postures, so this is not a hunk to pick a side on.
The resolution to implement: keep upstream's single `dialSsh` structure and its
observed-key return, and put the patch's strict verification inside it, so an
empty key refuses the connection instead of trusting it. That preserves
upstream's refactor and the patch's guarantee, and leaves the rest of the
security patch (ACME, dependency floors) to compare item by item.

Nothing in the six files has been resolved yet; the checkpoint is before it.

### Resolved

`object/viaSSHDialer.go` keeps upstream's single `dialSsh` helper and its
observed-key return, with the patch's check inside: `parseSshHostKeys` requires
at least one configured key, accepts authorized_keys or known_hosts lines, and
`sshHostKeyCheck` restricts the offered algorithms. An empty key now refuses
the connection instead of trusting it.

`object/syncer.go` keeps `SshHostKey` as `text`, because the strict check
accepts several key lines. `object/syncer_database.go` keeps upstream's
three-value dial results and its organization-or-owner certificate lookup.

The ACME swap is **superseded**: upstream moved to `github.com/casbin/lego`, a
maintained fork, so `certificate/account.go`, `object/site_cert_account.go`,
`object/site_cert_http.go` and `certificate/dns.go` were restored to upstream
and the patch's ACME test was removed with the implementation it tested. The
patch's ACME proxy support is the one capability lost; note it for the next
security review.

`go.mod` and `go.sum` keep upstream's dependency set: upstream is at or above
every floor the patch raised, and `go mod tidy` regenerated the sums.
`object/thesmos_saml_security_test.go` now calls the exported
`GetOriginFromHost`, and `object/thesmos_ssh_host_key_test.go` uses the
three-value dial results.

`go build ./...`, `go vet` over `certificate`, `object`, `scim` and
`controllers`, `go test ./scim/...` and `go test ./object -run TestEvaluation`
all pass. The evaluation tests cover SAML trust and the SSH host key check.

1. SCIM: run lookups by `userName`, `externalId` and `displayName`, group
   `externalId` retention, paging totals, `active` disabling and a `PUT` that
   keeps Casdoor-only state against both builds and compare results.
2. Claims: emit the same token for a fixed user and application under both
   implementations, including the 64-field limit, protected names, duplicate
   rejection and object-valued attributes.
3. Secure startup: confirm the creation-time password behavior matches upstream,
   then keep the cookie filter and the refusal of unsafe settings.
4. SheetJS: compare the resolved version and the distribution the lockfile
   records.
5. Branding: port the theme onto the redesigned sign-in components and compare
   rendered sign-in pages, per organization.

## Order for the remaining rebase

### Claim configuration, claim errors and notices

`casdoor-claim-configuration.patch` conflicted in `object/init_data.go` only,
in the two places already recorded above. Upstream now has `initDataMerge`
itself, so the merge branch is upstream's and the resolution adds the
validation before it. The patch's test called `initDefinedApplication` with one
argument; upstream's takes the raw document too, so the test passes `nil`.

`casdoor-claim-errors.patch` applied cleanly.

`casdoor-modification-notices.patch` adds both notice lines to 27 files. The
four files restored from the dropped ACME swap are pristine upstream and carry
no notice, which is correct: they are no longer modified.

`go build ./...` and `go vet` over `object`, `scim`, `certificate` and
`controllers` pass at checkpoint `4b50c36e`.

### Branding

Resolved at checkpoint `9d682b31`. The tree builds, the console builds, and
`go vet ./...` reports only upstream's existing unkeyed-fields note in
`storage/casdoor.go`.

| File | Resolution |
|---|---|
| `controllers/application.go` | Upstream's mechanism is kept: a shared application returns the signed-in person's organization as `OrganizationObj`, from `GetOrganizationByUser`. The patch's per-organization application copy (`admin/<name>-org-<owner>`) is dropped as superseded. |
| `web/src/components/auth/AuthLayout.tsx` | Upstream's redesigned markup and logo sizing are kept; the patch's richer `alt` fallback (`title` before `displayName`) is applied to both images. |
| `web/src/components/layout/AppLayout.tsx` | Upstream's footer is kept, including `getSafeHtml(footerHtml, false)`. The patch's version rendered the organization footer without sanitising it, so taking it would have been a regression. |
| `web/src/index.css` | Both are kept: upstream's editions block, then the patch's toast text colours, which fix contrast below the 4.5:1 that WCAG 2.2 AA asks for. |

Visual verification of the sign-in pages per organization is still owed: it
needs a running Casdoor with a database and a browser, which this environment
does not provide. The console build proves the components compile, not that
each organization's brand renders correctly.

## Regenerating the series: one structural decision

The rebased tree is `9d682b31` in the scratch clone; the base is `v4.34.0`.
Reproducing the old ten-patch split faithfully is no longer mechanical:

- Five patches lost hunks to upstream (SCIM listing, token hint lookup, ACME,
  the per-organization application copy), so their boundaries moved.
- Four patches touch files that another patch also owns: `object/application.go`
  carries integration fields, claim fields and the retained-certificate
  carry-over; every modified file carries the notice lines.
- The notice patch is a cross-cutting edit over the final file set, so it cannot
  own files that earlier patches also own.

Two ways forward:

1. **Collapse to a smaller series, one patch per area.** Each patch owns its
   files, notices travel with the files they annotate, and the lock lists them
   in order. This is the cheapest to produce and the easiest to verify, but it
   changes the "ten-patch export" that `release-policy.json` names in its
   acceptance record, so the release notes and the acceptance entry change too.
2. **Keep ten topic patches.** Requires re-splitting the rebased diff hunk by
   hunk to the original topics, including splitting notices back out. Faithful
   to the published structure, materially more work, and the result still needs
   the same acceptance refresh because the inputs changed.

Either way the acceptance fingerprint is invalidated, because the patches, the
lock and the dependency set all changed.

Database-backed Go tests cannot run here either; `go test ./object` fails in
`thesmos_claim_configuration_test.go` because `getApplication` has no Metadata
Store, which is the same reason the rest of the object suite is skipped.

The series must be rebased in its own order, not patch by patch:
`casdoor-claim-configuration.patch` calls `isProtectedCustomClaim`, which
`casdoor-integration.patch` defines. Applying the claim patch alone compiles
only up to that missing symbol, which is how the dependency was found.

Work already resolved on the scratch tree for the claim patch, kept in
`/tmp/claims-rebase-wip.diff` until the integration patch lands first:

- `object/init_data.go` imports are the union of both sides
  (`encoding/json`, `fmt`, `path/filepath`, `strings`, `time`), all still used.
- In `initDefinedApplication`, upstream validates before replacing and the patch
  merges when `initDataMerge` is set; the resolution validates first, then
  merges and returns, then falls through to the replacement path.
- In `getTokenAttributeClaims`, upstream's guard
  (`item == nil || isProtectedCustomClaim(item.Name)`) is kept.

1. `casdoor-ldap-license.patch`: keep as-is.
2. `casdoor-build-chain.patch`, `casdoor-frontend.patch`: re-resolve the lockfile.
3. `casdoor-claim-configuration.patch` and `casdoor-claim-errors.patch`: merge the
   field definition with upstream's `TokenFields`, then run the token comparison.
4. `casdoor-integration.patch`: SCIM and SAML first, with the comparison above.
5. `casdoor-security.patch`: dependency and ACME comparison.
6. `casdoor-modification-notices.patch`: regenerate against the final file set.
7. `casdoor-branding.patch`: last, on the redesigned components.
