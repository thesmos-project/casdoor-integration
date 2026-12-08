# Why each patch exists

The patches improve Casdoor's SCIM provisioning, SAML identity and JWT/OAuth
behavior for compatible applications and provisioners. Thesmos is the integration
example below. The base is Casdoor `v4.15.0`, commit
`2301694036cbdcf932b3b1cbef02fb61d9820429`.

## Provision users and groups through SCIM

**Thesmos → Casdoor:** a SCIM provisioner sends user/group changes to Casdoor's
SCIM API. This version improves how Casdoor finds and updates those records:

| Change | Why it matters |
| --- | --- |
| Match `userName` and `displayName` SCIM filters case-insensitively. | On PostgreSQL, upstream `v4.34.0` SCIM filters compare strings case-sensitively; applying `LOWER(...)` restores RFC 7643 case-insensitive lookups for `userName` and `displayName` (keeping `externalId` case-exact) and uses the documented expression indexes. |
| Count all matching records and paginate the returned results. | The provisioner can traverse a directory without mistaking a page's length for the total. |
| Preserve group `externalId` through creation and updates. | The provisioner can retain the source group's identity across synchronization. |
| Map SCIM `active` to Casdoor's account state, including PATCH. | A deactivation sent by the provisioner disables the corresponding Casdoor account. |
| Serialize updates to a user's session record. | Concurrent sign-ins of one user no longer fail with a duplicate-key error or drop a session id, which sign-out everywhere relies on. |
| Limit a full replacement (`PUT`) to the attributes SCIM maps. | Administrator status, MFA, linked sign-in providers, groups and properties survive a replacement, and a disabled account stays disabled unless the request sets `active`. |

**Casdoor → Thesmos:** a provisioner reads Casdoor's SCIM Users/Groups and writes
them to Thesmos's SCIM API. Filtered responses, correct pagination and retained
identifiers also support this direction.

There is also a fix for Casdoor's built-in remote-user import syncer: its HTTP
request remains usable after the request helper returns. The HTTP client retains
its 30-second timeout.

See [SCIM setup and a deactivation request](CONFIGURATION.md#scim-provisioning).

## Keep SAML account linking stable

The optional application setting `usePersistentSamlNameId` uses the user's ID
as a persistent SAML NameID. An email or username change therefore keeps the
same subject at the service provider. A deleted and recreated account receives
its own identity.

This supports stable linking when Casdoor provides SAML sign-in to Thesmos
Enterprise. Enable the setting before linking accounts where possible.
See [persistent SAML identity](CONFIGURATION.md#persistent-saml-identity).

## Add structured JWT authorization claims

The `JSON` token attribute type lets an administrator configure an object,
array, boolean or other JSON literal as a custom claim. This supports structured
application authorization data alongside Casdoor's existing field mappings.

Application saves validate claim names, types, JSON values and size limits.
They also reject a claim whose value Casdoor could not read back, such as role
names under `roles`, which Casdoor reserves for its own role objects.
Protected protocol claims retain their issuer-controlled values. Partial updates
preserve omitted claim settings, and custom refresh tokens carry their protocol
claims separately from the application's custom payload.

See the [typed JWT claim example](CONFIGURATION.md#typed-jwt-claims).

## Explain claim validation errors

Claim validation errors now name the allowed categories (`Static Value`,
`Existing Field`) and types (`String`, `Array`, `JSON`), and say that a reserved
name such as `roles` cannot carry another type. Previously the error reported the
conflict without the alternatives, so an administrator had to guess which values
the image accepts.

## Bind tokens to the correct client

Authorization-code exchange checks the exact redirect URI used to issue the
code. Introspection and refresh match the stored token's application owner,
name and organization to the authenticated client. A token issued to one client
therefore reports `active: false` when another client introspects it.
A shared application belongs to the built-in organization and signs in the
people of every organization whose default application it is; its tokens carry
the person's organization. Used by its plain client ID, it refreshes and
introspects the tokens it issued to any of those people. Used as
`<client ID>-org-<organization>`, it stays bound to that one organization.

Applications can also retain up to two previous JWT signing certificates for
verification during a bounded overlap. Newly issued refresh tokens include a
key ID. Organization administrators can keep editing an application after a
global administrator removes a retained certificate. See
[JWT signing-key overlap](CONFIGURATION.md#jwt-signing-key-overlap).

## Start safely on a new database

Upstream Casdoor creates a built-in `admin` account with the password `123` on a
fresh database. The secure-startup patch replaces it from a bootstrap secret file
before any listener starts and refuses to serve while it remains a default. It
never resets a password that has already changed. It also refuses development
mode, a default RADIUS secret and a missing initialization file, and disables the
RADIUS server when no port is configured; an empty port previously opened a
random public UDP port. The image enables these checks with `secureStartup=true`.

The same patch adds `dbMaxOpenConns` to limit the database connection pool, and
keeps the built-in policy adapters on two connections each. Without a limit,
16 concurrent clients exhausted a PostgreSQL server's connections, which would
also block other applications sharing it. Casdoor `v4.34.0` adds site-wide pool
settings, edited in the console and reapplied every minute; their default of
`0` removed the limit. The patch keeps `dbMaxOpenConns` as their ceiling: they
can lower the pool, never raise or remove it.
See [secure startup](CONFIGURATION.md#initial-administrator-and-secure-startup).

Behind an HTTPS proxy, Casdoor sends its session cookie without `Secure`, because
its web framework adds it only when Casdoor terminates TLS itself. The option
`sessionCookieSecure` marks every cookie `Secure`, so a Kubernetes Ingress or
the Compose HTTPS proxy does not need to rewrite cookies. See
[server configuration](CONFIGURATION.md#server-configuration-and-persistence).

## Close redirect and SSH tunnel gaps

Upstream Casdoor accepts every subdomain of a redirect URI registered as a full
URL, so `https://app.example.com/callback` also accepts
`https://evil.app.example.com/callback`. Whoever controls such a subdomain could
receive authorization codes. A full URL now matches only its own host. Host
patterns without a scheme, such as `.example.com`, still allow subdomains.

Database syncers that connect through an SSH tunnel accepted any server key. A
syncer now has an **SSH host key** setting; Casdoor verifies the server against
it and refuses to connect without it. See
[database syncers through an SSH tunnel](CONFIGURATION.md#database-syncers-through-an-ssh-tunnel).
The [security review](SECURITY-REVIEW.md) lists the advisories checked for this version.

## Brand each organization's pages

One shared application can sign in the people of several organizations, such
as a property manager and the contractor companies it works with. Casdoor
showed every one of them the application's logo and theme, and the console
always ended with "Powered by Casdoor".

| Change | Why it matters |
| --- | --- |
| A shared application served for an organization takes that organization's logo, favicon, display name and enabled theme. | Each company's people sign in on their own brand through one application. |
| An organization has a `footerHtml`, which replaces the console's default footer. | The account pages carry the organization's brand. Like an application's custom HTML, only a global administrator can change it. |
| A person's account page, reached through a shared application, follows their own organization: its account rows, theme and logo. | The rows an organization shows its people apply, instead of the shared application's organization's. |
| The forgotten-password link of a shared application keeps the organization it serves, as the sign-up link does. | Password recovery stays on the organization's brand. |
| The sign-in logo's alternative text is the page's title. | A screen reader names the brand the logo shows. |
| The text of success, warning, error and information toasts is darker on the light palette. | Their messages, such as a failed sign-in, reach the 4.5:1 contrast WCAG 2.2 AA requires; Sonner's defaults stayed between 3.1:1 and 4.4:1. |

See [themes and branding](CONFIGURATION.md#themes-and-branding).

## Update dependencies and distribution material

Backend changes update Go dependencies, including the Coraza web application
firewall library, and use the maintained `go-acme/lego` ACME implementation.
Frontend changes update runtime/build dependencies and use the official SheetJS
distribution. Related regression tests are included.

For `v4.34.0` the backend patch also raises OpenTelemetry to 1.47.0, go-jose to
4.1.6, gosaml2 to 0.12.0 and gorilla/websocket to the revision that fixes its mask
key, and the console patch raises DOMPurify to 3.5, React Router to 7.18.5, Vite
to 6.4.4 and cross-spawn to 7.1.1, each for an advisory the
[security review](SECURITY-REVIEW.md) lists.

The LDAP message library uses its author's MIT revision
[`8d785c64d1c87d6fa9c95591edf9d8abc603a34c`](https://github.com/lor00x/goldap/commit/8d785c64d1c87d6fa9c95591edf9d8abc603a34c).
Only its licence changed from the previously pinned revision. The original
notice is included with the other [distribution sources and notices](DISTRIBUTION.md).

## Patch files

[upstream.lock.json](../upstream.lock.json) records the application order and
SHA-256 checksums. Original Casdoor headers and authorship are preserved.

| File | Changes |
| --- | --- |
| [Integration](../patches/thesmos-integration.patch) | Every backend change: SCIM and SAML behavior, JSON claims and their save-time validation and errors, persistent SAML identity, redirect and client binding, retained signing certificates, strict SSH host key verification, secure startup, RADIUS port handling, Secure cookies behind a proxy, and the licence notice in each modified Go file. |
| [Console](../patches/thesmos-console.patch) | Every console change: runtime and build dependencies, the SheetJS distribution, locales, the syncer SSH host key field, per-organization sign-in branding and the toast contrast colours. |

## Series layout

The series is split by surface, backend and console, because the two parts own
disjoint files. Earlier releases split it by topic into ten patches. Upstream
`v4.34.0` took several of those topics over itself, so the boundaries moved:
its SCIM filters replace the integration's listing (with the integration
retaining case-insensitive `LOWER(...)` matching on `userName` and
`displayName`), its token lookup already
falls back across token types, `casbin/lego` replaces the ACME swap, and a
shared application already returns the person's organization. What remains is
what upstream still does not do, and the historical reasons below are kept
because they explain why each change exists.

Before deploying or upgrading, read the [release notes](RELEASE-NOTES.md).
