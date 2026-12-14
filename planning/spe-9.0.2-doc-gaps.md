# SPE 8.0 → 9.0.2 Documentation Gap Analysis

Working document, not part of the published book (not listed in `SUMMARY.md`).

- **Compared:** SPE tags `8.0` and `9.0.2` in [SitecorePowerShell/Console](https://github.com/SitecorePowerShell/Console) (314 commits), the 9.0 and 9.0.2 release notes, and the Book on `release/9.0` at `62a74b3`.
- **Analysis date:** 2026-12-09.
- **Verification:** every claim below was checked against the `9.0.2` tag (`git show 9.0.2:<path>`), not the current SPE working tree.

## Ground rule: no published page is removed

Any page that is live on <https://doc.sitecorepowershell.com> stays at its current URL. A page whose feature no longer exists is rewritten in place or reduced to a short page that explains the change and links to its replacement. Pages can be added; published paths in `SUMMARY.md` are not deleted.

A page that exists only on `release/9.0` was never published and can be renamed, merged or removed. As of 2026-12-09 that covers `security/restriction-profiles.md`, `security/api-keys.md`, `security/trusted-scripts.md`, `security/item-path-restrictions.md` and `security/clm-migration.md` (all return 404 in production). G1 (#67) renamed the first two to `remoting-policies.md` and `remoting-clients.md` and removed the next two. G2 (#68) rewrote `clm-migration.md` as `security/remoting-policy-rollout.md` ("Adopting Remoting Policies").

## Why the 9.0 security pages drifted

The SPE 9.0 security pages in this book were written on 2026-04-06 against the in-progress `#1426` design. After that date, SPE:

- rolled back config-based restriction profiles and removed item path restrictions ([#1456](https://github.com/SitecorePowerShell/Console/issues/1456));
- moved to item-based **Remoting Policies** and **Remoting Clients** ([#1426](https://github.com/SitecorePowerShell/Console/issues/1426));
- reorganized the module item tree under `Settings/Access` and `Settings/Resources` ([#1466](https://github.com/SitecorePowerShell/Console/issues/1466));
- added OAuth bearer authentication ([#1476](https://github.com/SitecorePowerShell/Console/issues/1476), [#1483](https://github.com/SitecorePowerShell/Console/issues/1483), [#1485](https://github.com/SitecorePowerShell/Console/issues/1485), [#1507](https://github.com/SitecorePowerShell/Console/issues/1507)).

168 of the 314 commits (more than half) were authored after the Book's 9.0 pages were written.

### What ships in 9.0.2 (from the serialized templates)

| Item | Location | Fields |
| :--- | :--- | :--- |
| Remoting Policy | `/sitecore/system/Modules/PowerShell/Settings/Access/Policies/` | `FullLanguage`, `AuditLevel`, `AllowedCommands` (inline remoting), `ApprovedScripts` (Web API) |
| Remoting Client (base) | `/sitecore/system/Modules/PowerShell/Settings/Access/Remoting Clients/` | `Enabled`, `Expires`, `ImpersonatedUser`, `Policy`, `RequestLimit`, `ThrottleWindow`, `ThrottleAction` |
| Shared Secret Client | (inherits Remoting Client) | `AccessKeyId`, `SharedSecret` |
| OAuth Client | (inherits Remoting Client) | `AllowedIssuer`, `OAuthClientIds` |
| Delegated Access | `/sitecore/system/Modules/PowerShell/Settings/Access/Delegated Access/` | (moved from the module root) |

These do not exist in 9.0.2: `<restrictionProfiles>` config, `Restriction Profiles` items, `<itemPathRestrictions>`, the `Trusted Scripts` registry, the `Remoting API Key` template, and the `Settings/Remoting/` folder.

## Screenshot convention for the follow-up cycles

Capture screenshots inside each gap group's own `/work` cycle, so every image matches the text written alongside it. Each issue lists the shots it needs.

- Capture against the local Docker stack (`https://spe.dev.local`) running a build that matches the documented release. Don't show features from unreleased branches.
- Stage the scene: create sample items (for example a `ReadOnly-Reporting` Remoting Policy and a demo Shared Secret Client) and short example scripts, so a shot shows the feature in use instead of an empty folder or a blank editor.
- Widen the Content Editor tree pane until item names are readable, and use the same browser window size across a set.
- Open the Content Editor and ISE in their own tab. Don't navigate away from an ISE tab that has unsaved work.
- Save images to `.gitbook/assets/` with descriptive kebab-case names.

## Gap groups

Priority: **P1** = the Book currently states something wrong for 9.0.2. **P2** = a shipped feature or setting has no documentation. **P3** = cleanup.

### G1 (P1). Security pages describe a design that did not ship

| Page | Problem | Treatment (done in #67) |
| :--- | :--- | :--- |
| `security/restriction-profiles.md` | Built-in profiles `unrestricted`, `read-only`, `read-only-strict`, `content-editor` and their config do not exist. | Rewritten as **Remoting Policies** and renamed to `security/remoting-policies.md`. The page was never published, so the path could change. |
| `security/api-keys.md` | Wrong template (`Remoting API Key`) and path (`Settings/Remoting/API Keys`). | Rewritten as **Remoting Clients** (Shared Secret Client, OAuth Client) and renamed to `security/remoting-clients.md`. |
| `security/trusted-scripts.md` | The trust registry was removed. | Removed (never published). Folded into `remoting-policies.md#removed-before-release`: replaced by a policy's **Approved Scripts** field. |
| `security/item-path-restrictions.md` | The feature was removed (#1456). | Removed (never published). Folded into `remoting-policies.md#removed-before-release`, with alternatives (Sitecore item security on the impersonated user, Allowed Commands). |

**Source material:** `docs/remoting-policy-setup.md` (tagged "TODO: Add this content to the SPE Book") and `docs/remoting-policy-commands.md` (allowlist command groups) in the SPE repo.

**Elevation:** the ItemSave elevation gate now also covers the `Settings/Access` subtree (Delegated Access, Remoting Clients, Remoting Policies) (#1480). The how-to steps must mention the elevation prompt, and `security/session-elevation.md` (line 30, "Saving PowerShell script items in Content Editor") needs updating.

**Screenshots needed:** the Remoting Policy item, the Shared Secret Client item, the OAuth Client item, and the Insert options under `Settings/Access`.

### G2 (P1). Pages that depend on restriction profiles (done in #68)

- `remoting.md`: the "API Key Authentication" and "Restriction Profiles" sections, plus the response-header table.
- `security/clm-migration.md`: steps 2, 4 and 5, and the troubleshooting section, are built on profiles, audit/enforce mode and API keys. Rewritten and renamed to `security/remoting-policy-rollout.md` (never published, so the path could change).
- `security/web-services.md`: the config snippets (around lines 27, 41, 129 and 309) put a `profile="..."` attribute on `<remoting>`. That attribute does not exist in 9.0.2, so readers who copy these snippets get invalid configuration.
- `security/README.md` and `mcp-server/security.md`: references to restriction profiles.
- `mcp-server/tools.md` (line 6) and `mcp-server/configuration.md` (lines 12 and 82): "API key" wording. Use Shared Secret Client instead.
- `security/logging-and-monitoring.md` (lines 125-151): the category table lists `ApiKey` and `Trust`, which no longer exist. It is missing `RemotingClient`, `OAuthBearer`, `JWKS` and `Policy`, and its category count is stale.
- **Structured errors (`remoting.md`, lines 169-226):** the page documents `exceptionType`, `exceptionMessage`, `scriptStackTrace` and `invocationInfo` as the normal output. By default 9.0.2 returns only the sanitized form: `correlationId`, `errorCategory`, `fullyQualifiedErrorId` and a fixed `message`. The full detail is sent only when `Spe.Remoting.DetailedErrors=true`, and even then `invocationInfo` has a different shape (`scriptLineNumber`, `offsetInLine`, `positionMessage`). Document the sanitized default and the opt-in, and fix the `$err.exceptionMessage` example.
- **Response headers:** the `X-SPE-*` headers were renamed to `X-Spe-*` (`38e3667ed`), and `X-SPE-Profile` no longer exists. The 9.0.2 set:

  | Header | When sent |
  | :--- | :--- |
  | `X-Spe-Restriction` | Request blocked. Includes the value `session-not-owned`. |
  | `X-Spe-LanguageMode` | Language mode of the session. |
  | `X-Spe-BlockedCommand`, `X-Spe-Policy` | Only when `Spe.Remoting.DetailedErrors=true`. |
  | `X-Spe-AuthFailureReason` | Authentication failures. |

### G3 (P2). OAuth bearer authentication (done in #69)

- `App_Config/Include/Spe/Spe.OAuthBearer.config.example` (189 lines): JWKS endpoint, issuers, audiences, and routing to more than one IdP.
- The `<authenticationProviders hint="list:AddProvider">` element in `Spe.config`. Tokens are dispatched by `alg`: `HS*` goes to the shared secret provider, `RS*`/`ES*` go to OAuth.
- The OAuth Client item (`AllowedIssuer`, `OAuthClientIds`).
- `New-ScriptSession -AccessToken` (OAuth). Also new on `New-ScriptSession`: `-AccessKeyId` (Shared Secret Client, sends a `kid` header) and `-Algorithm` (`HS256`, `HS384` or `HS512`).
- New JWT helpers `ConvertFrom-JwtHeader` and `ConvertFrom-JwtPayload`. `New-Jwt` already existed in 8.0, but now emits `iat` by default (#1451).
- Hardening: replay cache, strict `at+jwt`, `azp` enforcement, and JWKS refetch rate limiting.
- **Source material:** `docs/remoting-oauth-quickstart.md` and `docs/remoting-oauth-auth0.md`.

### G4 (P2). New remoting settings and breaking changes (done in #70)

Config snippets for each `Spe.config` setting below, with its default:

```xml
<setting name="Spe.Remoting.UseForwardedHeaders" value="true" />
<setting name="Spe.Remoting.AllowedFileRoots" value="" />
<setting name="Spe.Remoting.DetailedErrors" value="false" />
<setting name="Spe.Remoting.AllowQueryStringCredentials" value="true" />
<setting name="Spe.Remoting.MaxScriptBodySize" value="16MB" />
```

and under `<authenticationProvider>`: `requireIat` (shipped `false`), `maxTokenLifetimeSeconds` (commented out; default 0 = disabled) and `clockSkewSeconds` (commented out; default 30).

- **Breaking changes to call out:** `Invoke-RemoteScriptAsync`, `Invoke-GenericMethod` and `New-RunspacedDelegate` were removed from the remoting module (#1414). Setting `AllowQueryStringCredentials` to `false` rejects `?user=&password=` (#1454). Handled errors now return `424` (#1492). The `UseForwardedHeaders` default is planned to flip to `false` in 10.0.
- **Source material:** `docs/remoting-troubleshooting.md` and `docs/remoting-raw-http.md`.
- **Corrected in #70** (checked against the `8.0` and `9.0.2` tags and on a 9.0.2 stack). `AllowQueryStringCredentials` defaults to `true`, so it isn't breaking unless turned off. #1492 is the title of a bug in a 9.0 development build: on 9.0.2 handled errors return 200, and so do `Write-Error` and non-terminating failures. Only a terminating error returns 424, where 8.0 let the exception escape (500). Three breaking changes the list missed: full file paths are refused unless they are in `AllowedFileRoots` (8.0 served any full path, #1443); the `index` file root was removed (#1322); the shared secret minimum went from 30 characters to 32, 48 or 64 by algorithm. Behaviour changes: `iat`/`nbf` more than 30 seconds in the future are rejected, and scripts are capped at 16 MB (413).

### G5 (P2). Remoting long-poll and streams (done in #71)

- `Wait-RemoteScriptSession` long-poll with the `-OnVerbose`, `-OnInformation`, `-OnProgress`, `-OnWarning` and `-OnError` script blocks, for `-AsJob` scripts (#1474, #1486).
- Session ownership enforcement, retries with jitter (#1487), and the richer audit log fields (`authKind`, `clientId`, correlation id) (#1492).
- **Source material:** `docs/remoting-long-poll.md` and `docs/remoting-progress-streams.md`.
- **Done in #71** (checked against the `9.0.2` tag and on a 9.0.2 stack). `remoting.md` "Advanced Script Sessions" has new sections: waiting for a job, live output from a job, and retrying failed requests. `security/logging-and-monitoring.md` has a new section on streamed messages. Session ownership and the `authKind`/`clientId`/`rid` audit fields were already covered (#70 and earlier cycles). #1492 is the wrong reference for them: it is the title of a bug in a 9.0 development build (see G4). Corrections to the SPE source docs: `action=progressStreamed` is logged only at the `Full` audit level, and `errorStreamed` at `Standard`. `Wait-RemoteScriptSession -MaxRetries` also retries 502, although SPE's `docs/remoting-long-poll.md` and the `Invoke-RemoteWait` help say 429/503. `Write-Debug -Debug` in a job raises a PromptForChoice error. The fallback to polling for pre-9.0 servers comes from the module source; it wasn't run. These findings are fixed in SPE 9.0.3; see G15.

### G6 (P2). No appendix pages for the remoting module cmdlets (gap from before 9.0)

There are no reference pages for the SPE remoting module's exported functions: `Invoke-RemoteScript`, `New-ScriptSession`, `Stop-ScriptSession`, `Test-RemoteConnection`, `Wait-RemoteConnection`, `Wait-RemoteScriptSession`, `Wait-RemoteSitecoreJob`, `Send-RemoteItem`, `Receive-RemoteItem`, `Start-MediaSyncWatcher`, `Stop-MediaSyncWatcher`, `New-Jwt`, `ConvertFrom-JwtHeader`, `ConvertFrom-JwtPayload`, `ConvertFrom-CliXml`, `ConvertTo-CliXml`.

- **Done in #72** (checked against the `9.0.2` tag and on a 9.0.2 stack). `appendix/remoting/` has a README and one page per function. Syntax and parameter tables come from `Get-Command` on the tag's module; the examples were run live with the config-level shared secret, including HS512 and a two-URL session. Not run: the Shared Secret Client and access token variants (the stack's client user is disabled and the identity server returned 400), and a working `Start-MediaSyncWatcher`, which doesn't sync in 9.0.2 (draft for Console in `wip/spe-issues/5-mediasyncwatcher-broken.md`). Found in 9.0.2: `Wait-RemoteConnection` over 60 s retries until less than 60 s are left (fixed on `release/9.0.3`); `New-ScriptSession -Timeout` and `Stop-ScriptSession -Timeout` have no effect; `Stop-ScriptSession` usually disposes nothing, because the server removes each call's session.

### G7 (P2). ISE page (`interfaces/scripting.md`) is out of date

- **Wrong:** Context, Session and UI Context (Language, User) are listed under the Home tab. They moved to a dedicated **Context** tab (#1468), which also has the Remoting Policy picker (#1469).
- **Missing:**
  - terminal output with an interactive command line (#1458) and `Clear-Host` (#1459);
  - the completion dropdown (#1512) and a Clear Output button (#1473);
  - the Variable Preview sidebar (#1460);
  - the session dropdown with a per-session kill button (#1470);
  - the docked progress panel (#1501);
  - tabs that persist across sessions (#1461) and survive a reload (#1472);
  - middle-click to close a tab (#1396);
  - Ctrl+Click / Ctrl+F12 to open the script behind `Import-Function` / `Invoke-Script` (#1478);
  - `Invoke-Script -Path` completion (#1477);
  - the reworked Open Script dropdown (current database by default, `~` searches script bodies, Load more) (#1467);
  - the resize grip (#1500) and the tab strip spanning both panes side by side;
  - typing terminal commands while paused at a breakpoint (#1067). The Debug text (line 22) doesn't mention it.
- **Snippets:** document the `spe-` snippet prefix (95 snippets ship).
- **Shortcuts table:** add Ctrl+F12, Ctrl+Click and middle-click.
- **Screenshots to replace:** `ise-empty.png`, `ise-settings.png`, `ise-plugins.png`, `ise-opendialog.png`. **New:** the Context tab, the Variable Preview sidebar, the progress panel and the session dropdown.

### G8 (P2). Console page (`interfaces/console.md`)

- The unified terminal (#1462), new error colors (#1464), `Clear-Host`, the completion dropdown (#1512), clickable GUID links, the resize grip (#1500), and `$PSVersionTable` reporting the Sitecore version (#1398).
- **Screenshot to replace:** `cli-empty (1).png`.

### G9 (P2). Runner, ListView, Toolbox and interactive jobs

- **Breaking (per the release notes):** the Runner shows script output while the script runs, instead of a results popup (#1499).
- Interactive jobs recover after the browser freezes or discards the tab (#1498). Config snippet:

```xml
<setting name="Spe.InteractiveJobs.UnattendedRetentionMinutes" value="30" />
<setting name="Spe.InteractiveJobs.ClaimAbandonedSeconds" value="120" />
<setting name="Spe.InteractiveJobs.OwnTabReclaimSeconds" value="5" />
<setting name="Spe.InteractiveJobs.HeartbeatSeconds" value="15" />
```

- PowerShell Toolbox opens as a start-menu submenu (#1510).
- The ListView export formats are now one split button that remembers the last format (#1502). A modal ListView shows its full title (#1504).
- **Screenshots:** the Runner with output, the ListView export button, and the Toolbox submenu.

### G10 (P2). Cmdlet reference updates

| Page | Gap |
| :--- | :--- |
| `appendix/common/show-listview.md` | `-ExportFileName` (#1503). |
| `appendix/common/show-result.md` | `-Icon` and `-Description` for `-Text` (#1465). |
| `appendix/common/read-variable.md` and `interfaces/interactive-dialogs.md` | `image` editor (#1508), `generallink` / `general link` editor (#1509), scripted sources and AllowNone for droplink/droplist/grouped pickers (#1481, #1482). |
| `appendix/common/write-log.md` | Output is tagged with a source so scripts cannot forge system log entries (#1455). |
| `appendix/indexing/find-item.md` | `-Template` no longer needs the `_templates` computed field (#1393). |
| `appendix/packaging/install-package.md` | Refuses to run when `Sitecore.Packages.Disabled` is true (#1497). |
| `appendix/security/export-user.md`, `export-role.md` | Output stays under `-Root`, so paths cannot escape it (#1448). |
| (new) `New-PSObject` | New cmdlet that works under Constrained Language Mode. No appendix page. |
| `working-with-items/*` | The new `ItemSource` property tells where an item is stored: `Database`, `Resource` (IAR), `Overridden` or `Unknown` (#1511). |

### G11 (P2). DialogBuilder (`modules/dialog-builder.md`)

Bring the page up to DialogBuilder v3.3.0:

- `Add-ImageField`, `Add-GeneralLinkField` and `Show-FieldDebugInfo` are not documented.
- The v3.3.0 `Test-DialogBuilder` checks on image and link values, and scripted picker sources.
- `-MaxLength` (v3.2.0) and `-Visible` (v3.1.0) are missing.
- Check the other v3.1.0 per-field parameters (`-Height`, `-Validator`, `-Description`) and the `Values` hashtable on the `Invoke-Dialog` result against the page.

### G12 (P2). XM Cloud, item tree reorganization and other config

- `Spe.XMCloud.config` sets `Sitecore.Packages.Disabled=true` and hides the Package Generator (#1497).
- `Spe.IdentityServer.config` adds the site-neutral paths `/sitecore modules/PowerShell` and `/-/script/`, plus a `RequireAuthentication` ignore rule on XM Cloud. Shipping this file is the only change in 9.0.2.
- New web service `<itemSource>` in `Spe.config` (read-only item source service). It ships **enabled by default** for `sitecore\Sitecore Client Users`, so add it to the service list and environment tables in `security/web-services.md` (around lines 530-541).
- `Spe.DelegatedAccessCacheTtlSeconds` (default 300) (#1446).
- **Module tree reorganization (#1466):**
  - Delegated Access, Policies and Remoting Clients moved under `Settings/Access`.
  - Console Colors, Fonts, Snippets and Remoting Options moved under `Settings/Resources`.
  - Per-app settings (Console, Context, Default, ISE, RemoteAutomation) moved from `Settings/*` to `Settings/User Settings/*`.
  - The #1466 commit message mentions a "Migrate Module Tree" script, but it is not in the 9.0.2 tag. Confirm the upgrade path for existing items before documenting it. #79 wrote the upgrade notes as a check-and-move step without testing the move; see G13.
- **Delegated Access template (#1481):** the `Access Mapping` section was renamed `Runtime`, and `Enabled` moved into a new `Status` section. In `security/delegated-access.md`, step 1 (line 74) gives no location: add the path `Settings/Access/Delegated Access` and replace the 2022 template screenshot (line 78).
- `security/README.md` "Sitecore XM Cloud" section is a placeholder ("Consult the latest SPE documentation").

### G13 (P1). Compatibility matrix, release history and upgrade notes (done in #79)

- **P1, compatibility matrix (`appendix/README.md`):** the "Sitecore 9.3 and older" table marks SPE 9.0 as supported on Sitecore 9.2 and 9.3, but 9.0 requires Sitecore 10.0 or later. Change that row to all "–". The 10.x table has no 10.5 column, although 9.0 was tested on 10.5. Add one.
- `releases.md` has no 9.0, 9.0.1 or 9.0.2 entries.
- Add upgrade notes:
  - 9.0 requires Sitecore 10.0+ and .NET Framework 4.8;
  - the classic 9.0 package was missing items (#1516), so 9.0.2 is recommended;
  - 9.0.1 shipped the wrong `Spe.IdentityServer.config`;
  - the 9.0 `.scwdp.zip` files were replaced on 2026-11-06;
  - module items moved under `Settings/Access`, `Settings/Resources` and `Settings/User Settings` (#1466);
  - breaking changes from the release notes: the .NET 4.8 / Sitecore 8 drop (#1410), the removed remoting functions (#1414), query-string credentials (#1454), `Sitecore.Packages.Disabled` (#1497) and Runner output (#1499).
- **Done in #79** (checked against the `8.0` and `9.0.2` tags and the GitHub release notes). The upgrade notes are in `installation/README.md` under "From 8.x". `releases.md` stays a page of links to GitHub releases. The 9.0.1 and 9.0.2 patch-release history (#1516, the outdated `Spe.IdentityServer.config` in 9.0.1, the 9.0 `.scwdp.zip` files that Web Deploy couldn't read and that were replaced about 40 minutes after publication) was left out on purpose: the page says to install the latest 9.0.x. The 10.5 column marks 8.0 and older "–" because no release states support. The #1466 "Migrate Module Tree" script isn't in the 9.0.2 tag, and nobody has tested whether an upgrade moves the items. The page tells upgraders to check and move them. It explains that application settings are read only from `Settings/User Settings` (new ID `F5FB604F`), while Delegated Access, Console Colors, Fonts and Snippets are found by ID. `#1454` is listed as not breaking, as in #70. The 9.0.2 tree has `Settings/Access/Remoting Clients`, not "API Keys".

### G14 (P3). Contributor guide and leftovers

- `installation/contributor-guide.md` still describes Unicorn. SPE now uses Sitecore Content Serialization (#1411), a Docker stack on Sitecore 10.5, Taskfile build tasks and Playwright UI tests (#1463).
- 4 `TODO` placeholders (lines 316, 346, 352 and 362) remain in `security/logging-and-monitoring.md` (from before 9.0).
- `community.md` Unicorn section: third-party module, no change needed.

### G15 (P2). Remoting changes in 9.0.3 (apply when 9.0.3 is tagged) (#83)

The #71 findings were fixed in Console on `release/9.0.3` (b47e09875, #1528 a2f76170d); the notes are in `wip/spe-issues/0-STATUS.md` and `4-spe-9.0.3-writeback.md`. The branch was rewritten on 2026-12-14, so older notes that cite 4217c0237 or 944fd93ee mean these commits. 9.0.3 isn't tagged yet, so #71 still describes 9.0.2. Once 9.0.3 is tagged, check the following against the tag and update these pages:

- `remoting.md` "Waiting for a job", **Unknown jobs** bullet: `Wait-RemoteScriptSession` now writes a non-terminating error (category `ObjectNotFound`, error id `JobNotFound`, the id as target) instead of returning nothing. `Wait-RemoteSitecoreJob` writes the same error for an unknown id and keeps waiting for the other ids. The fallback for servers older than 9.0 still treats a missing job as finished.
- `remoting.md` "Live output from a job", audit sentence, and `security/logging-and-monitoring.md` "Streamed Messages": `progressStreamed` is still written for every batch at `Full`. At `Standard` it is now also written when the job's `dropRate`, `dropSize` or `truncated` totals grew since the last audited response. `errorStreamed` is unchanged.
- `remoting.md` "Waiting for a job": a wait reply that isn't JSON (for example a proxy or WAF error page) or an HTTP error no longer counts as a finished job. `Wait-RemoteScriptSession` stops with a warning instead of receiving the running job. `Wait-RemoteSitecoreJob` stops with a warning that names the status (`MalformedResponse`, `HttpError_502`).
- `Get-Help Wait-RemoteScriptSession` now documents every parameter. Without callbacks, the client resumes from the server cursor instead of sending back-to-back requests.
- With `Spe.LogFormat` set to `json`, quoted `key="value"` audit fields keep the whole value. Check any JSON audit samples that have quoted values.
- `remoting.md` "HTTP 424 Failed Dependency" (#1526, 590cbee94): with `-OutputFormat Json`, `Invoke-RemoteScript` reads SPE's JSON error body and returns the server's error as one error record (the exception message when detailed errors are on, otherwise `Script execution failed.` with the request id), plus any `output` in the body. With CliXml it still reports `Server response: <status text>`, now as one error instead of three. A 200 JSON response with a non-empty `errors` array throws under `-ErrorAction Stop`.
- `remoting.md` "Retrying failed requests" (#1526): a connection failure that isn't retried, or runs out of retries, now writes one `Request failed: ...` error (category `ConnectionError`). In 9.0.2 it wrote no error of its own, so `$?` stayed `$true` and `-ErrorAction Stop` didn't throw.
- `appendix/common/receive-file.md` (#1518, 7ef59a723): from 9.0 to 9.0.2 the simple upload dialog saves the file but `Receive-File` returns nothing (CM log: `Method "EndUploading" not found`). Fixed in 9.0.3. The advanced dialog's "undetermined" result is a separate behaviour.
- `remoting.md` and `security/iis-security.md` (#1529, db85cb6a3): `-Credential` and `-UseDefaultCredentials` only answer an IIS challenge; SPE still needs `-Username` with `-Password`/`-SharedSecret`, or an access key or token. `-Username` with only `-Credential` fails with "Parameter set cannot be resolved" (also true in 9.0.2). `Test-RemoteConnection` with an `-AccessToken` session always reported no connectivity before 9.0.3.
- `appendix/remoting/` (#72): update `test-remoteconnection.md` and `wait-remoteconnection.md` (access tokens are sent; `-TimeoutSeconds` above 60 works), `wait-remotescriptsession.md` and `wait-remotesitecorejob.md` (unknown ids write `JobNotFound`; non-JSON replies stop with a warning), `invoke-remotescript.md` (#1526 error bodies) and `new-scriptsession.md` (#1529 help). Re-run `Get-Command` on the 9.0.3 module for parameter changes.
- Not for G15 (postponed to 9.1 in Console): #1520–#1525, #1527, #1530.
- Separate from G15: the Windows Authentication examples in `security/iis-security.md` are already wrong on 9.0.2 and are tracked in #84.

## Already covered (no action)

These 9.0 items were checked and are documented: CORS (`security/web-services.md`), JSON log format (`security/logging-and-monitoring.md`), JSON output format (`remoting.md`; structured errors are in G2), SearchBuilder, DialogBuilder basics, ISE split orientation, the Ace upgrade, and the MCP Server section (apart from the wording fixes in G2).
