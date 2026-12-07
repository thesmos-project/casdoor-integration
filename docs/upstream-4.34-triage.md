# Upstream v4.34.0 triage

Working notes for the rebase from the pinned upstream `v4.15.0`
(`2301694036cbdcf932b3b1cbef02fb61d9820429`) to `v4.34.0`
(`fca343e7bde73e0cedb4df31027b5e8b080249b1`, published 2026-12-04).
Delete this file before the next release once the series is rebased.

## Method

Cloned upstream at the tag, then applied the ten patches from
`upstream.lock.json` in order with `git apply --check`. All ten fail. Because
the series is ordered and cumulative, a failure early in the list invalidates
the context of the patches after it, so a failing patch does not by itself show
that upstream replaced it.

Removal rule, set by the project owner: a patch is removed only after upstream
is shown to answer the same way the patch made it answer. Presence of a
similarly named field or feature is not evidence.

## What upstream now contains

| Patch | Applies | Upstream equivalent | Evidence |
|---|---|---|---|
| `casdoor-integration.patch` | no | partial | SCIM exists upstream (`object/syncer_scim.go` carries `externalId` and `displayName`); `usePersistentSamlNameId` appears in no upstream file |
| `casdoor-security.patch` | no | partial | upstream dependencies moved; ACME and SAML areas changed, comparison not done |
| `casdoor-frontend.patch` | no | partial | upstream `web/package.json` pins `xlsx` `^0.18.5`, the official-distribution release the patch introduced |
| `casdoor-build-chain.patch` | no | n/a | `web/package.json` and `web/yarn.lock` diverged; rebase only |
| `casdoor-claim-configuration.patch` | no | no | upstream `TokenFields []string` (`object/application.go:187`) is a field whitelist, not the structured `tokenFields`/`tokenAttributes` emission; `object/thesmos_claim_configuration.go` has no upstream counterpart |
| `casdoor-claim-errors.patch` | no | no | depends on the configuration patch |
| `casdoor-ldap-license.patch` | no | unknown | `go.mod`/`go.sum` context moved; licence inventory needs a fresh check |
| `casdoor-secure-startup.patch` | no | partial | upstream has `initAdminPassword` in the Helm chart and manifests; it has no `ApplySecureStartup`, `SecureCookieFilter` or unsafe-setting refusal |
| `casdoor-modification-notices.patch` | no | n/a | licence notices for modified files; regenerate against the new file set |
| `casdoor-branding.patch` | no | no | upstream redesigned the sign-in pages in v4.25; the branding patch targets the previous components |

## Consequences for the rebase

- **Keep, and rework:** claim configuration and claim errors (same field name,
  different feature), secure startup (upstream covers only the initial
  administrator password), branding (upstream replaced the components the patch
  styles), modification notices.
- **Keep, unchanged in intent:** persistent SAML NameID, which upstream still
  does not implement.
- **Compare before keeping or dropping:** SCIM behavior, the security patch's
  dependency and ACME changes, and the SheetJS pin.

## Verification each comparison needs

1. SCIM: run the existing lookups and updates by `userName`, `externalId` and
   `displayName`, group `externalId` retention, paging totals, `active`
   disabling and a `PUT` that keeps Casdoor-only state, against upstream, and
   compare results with the patch applied to v4.15.0.
2. Claims: emit the same token for a fixed user and application under both
   implementations, including the 64-field limit, protected names, duplicate
   rejection and object-valued attributes.
3. Secure startup: confirm the initial administrator password behavior matches,
   then keep the cookie filter and the refusal of unsafe settings.
4. SheetJS: compare the resolved version and the distribution the lockfile
   records.
5. Branding: port the theme onto the redesigned sign-in components and compare
   rendered sign-in pages, per organization.

