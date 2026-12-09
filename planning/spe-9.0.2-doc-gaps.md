# SPE 8.0 → 9.0.2 Documentation Gap Analysis

Working document, not part of the published book (not listed in `SUMMARY.md`).

- **Compared:** SPE tags `8.0` and `9.0.2` in [SitecorePowerShell/Console](https://github.com/SitecorePowerShell/Console) (314 commits), the 9.0 and 9.0.2 release notes, and the Book on `release/9.0` at `62a74b3`.
- **Analysis date:** 2026-12-09.
- **Verification:** every claim below was checked against the `9.0.2` tag (`git show 9.0.2:<path>`), not the current SPE working tree.

## Ground rule: no published page is removed

Any page that is publicly available stays at its current URL. A page whose feature no longer exists is rewritten in place or reduced to a short page that explains the change and links to its replacement. Pages can be added; existing paths in `SUMMARY.md` are not deleted.

## Why the 9.0 security pages drifted

The SPE 9.0 security pages in this book were written on 2026-04-06 against the in-progress `#1426` design. After that date, SPE:

- rolled back config-based restriction profiles and removed item path restrictions ([#1456](https://github.com/SitecorePowerShell/Console/issues/1456));
- moved to item-based **Remoting Policies** and **Remoting Clients** ([#1426](https://github.com/SitecorePowerShell/Console/issues/1426));
- reorganized the module item tree under `Settings/Access` and `Settings/Resources` ([#1466](https://github.com/SitecorePowerShell/Console/issues/1466));
- added OAuth bearer authentication ([#1476](https://github.com/SitecorePowerShell/Console/issues/1476), [#1483](https://github.com/SitecorePowerShell/Console/issues/1483), [#1485](https://github.com/SitecorePowerShell/Console/issues/1485), [#1507](https://github.com/SitecorePowerShell/Console/issues/1507)).

About 80 of the 314 commits landed after the Book's 9.0 pages were written.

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

| Page | Problem | Proposed treatment (URL kept) |
| :--- | :--- | :--- |
| `security/restriction-profiles.md` | Built-in profiles `unrestricted`, `read-only`, `read-only-strict`, `content-editor` and their config do not exist. | Rewrite as **Remoting Policies**. Keep the title link in `SUMMARY.md` or rename the nav label only. |
| `security/api-keys.md` | Wrong template (`Remoting API Key`) and path (`Settings/Remoting/API Keys`). | Rewrite as **Remoting Clients** (Shared Secret Client, OAuth Client). |
| `security/trusted-scripts.md` | The trust registry was removed. | Short page: replaced by a policy's **Approved Scripts** field, with a link to Remoting Policies. |
| `security/item-path-restrictions.md` | The feature was removed (#1456). | Short page: removed in the final 9.0, with alternatives (Sitecore item security on the impersonated user, Allowed Commands). |

**Source material:** `docs/remoting-policy-setup.md` (tagged "TODO: Add this content to the SPE Book") and `docs/remoting-policy-commands.md` (allowlist command groups) in the SPE repo.
**Screenshots needed:** the Remoting Policy item, the Shared Secret Client item, the OAuth Client item, and the Insert options under `Settings/Access`.

### G2 (P1). Pages that depend on restriction profiles

- `remoting.md`: the "API Key Authentication" and "Restriction Profiles" sections, plus the response-header table.
- `security/clm-migration.md`: steps 2, 4 and 5, and the troubleshooting section, are built on profiles, audit/enforce mode and API keys.
- `security/web-services.md`, `security/README.md` and `mcp-server/security.md`: references to restriction profiles.
- The response headers were renamed from `X-SPE-*` to `X-Spe-*` (`38e3667ed`). `X-Spe-BlockedCommand` and `X-Spe-Policy` are only sent when `Spe.Remoting.DetailedErrors=true`.

### G3 (P2). OAuth bearer authentication (not documented)

- `App_Config/Include/Spe/Spe.OAuthBearer.config.example` (189 lines): JWKS endpoint, issuers, audiences, and routing to more than one IdP.
- The `<authenticationProviders hint="list:AddProvider">` element in `Spe.config`. Tokens are dispatched by `alg`: `HS*` goes to the shared secret provider, `RS*`/`ES*` go to OAuth.
- The OAuth Client item (`AllowedIssuer`, `OAuthClientIds`).
- `New-ScriptSession -AccessToken` and `-AccessKeyId`. The JWT helpers `New-Jwt`, `ConvertFrom-JwtHeader` and `ConvertFrom-JwtPayload`.
- Hardening: replay cache, strict `at+jwt`, `azp` enforcement, and JWKS refetch rate limiting.
- **Source material:** `docs/remoting-oauth-quickstart.md` and `docs/remoting-oauth-auth0.md`.

### G4 (P2). New remoting settings and breaking changes

Config snippets for each `Spe.config` setting below, with its default:

```xml
<setting name="Spe.Remoting.UseForwardedHeaders" value="true" />
<setting name="Spe.Remoting.AllowedFileRoots" value="" />
<setting name="Spe.Remoting.DetailedErrors" value="false" />
<setting name="Spe.Remoting.AllowQueryStringCredentials" value="true" />
<setting name="Spe.Remoting.MaxScriptBodySize" value="16MB" />
```

and under `<authenticationProvider>`: `requireIat` (shipped `false`), `maxTokenLifetimeSeconds`, `clockSkewSeconds`.

- **Breaking changes to call out:** `Invoke-RemoteScriptAsync` was removed (#1414). Setting `AllowQueryStringCredentials` to `false` rejects `?user=&password=` (#1454). Handled errors now return `424` (#1492). The `UseForwardedHeaders` default is planned to flip to `false` in 10.0.
- **Source material:** `docs/remoting-troubleshooting.md` and `docs/remoting-raw-http.md`.

### G5 (P2). Remoting long-poll and streams

- `Wait-RemoteScriptSession` long-poll with the `-OnVerbose`, `-OnInformation`, `-OnProgress`, `-OnWarning` and `-OnError` script blocks, for `-AsJob` scripts (#1474, #1486).
- Session ownership enforcement, retries with jitter (#1487), and the richer audit log fields (`authKind`, `clientId`, correlation id) (#1492).
- **Source material:** `docs/remoting-long-poll.md` and `docs/remoting-progress-streams.md`.

### G6 (P2). No appendix pages for the remoting module cmdlets (gap from before 9.0)

There are no reference pages for the SPE remoting module's exported functions: `Invoke-RemoteScript`, `New-ScriptSession`, `Stop-ScriptSession`, `Test-RemoteConnection`, `Wait-RemoteConnection`, `Wait-RemoteScriptSession`, `Wait-RemoteSitecoreJob`, `Send-RemoteItem`, `Receive-RemoteItem`, `Start-MediaSyncWatcher`, `Stop-MediaSyncWatcher`, `New-Jwt`, `ConvertFrom-JwtHeader`, `ConvertFrom-JwtPayload`, `ConvertFrom-CliXml`, `ConvertTo-CliXml`.

### G7 (P2). ISE page (`interfaces/scripting.md`) is out of date

- **Wrong:** Context and Session are listed under the Home tab. They moved to a dedicated **Context** tab (#1468), which also has the Remoting Policy picker (#1469).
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
  - the resize grip (#1500) and the tab strip spanning both panes side by side.
- **Snippets:** the prefix changed from `ps-` to `spe-`. 95 `spe-` snippets ship.
- **Shortcuts table:** add Ctrl+F12, Ctrl+Click and middle-click.
- **Screenshots to replace:** `ise-empty.png`, `ise-settings.png`, `ise-plugins.png`, `ise-opendialog.png`. **New:** the Context tab, the Variable Preview sidebar, the progress panel and the session dropdown.

### G8 (P2). Console page (`interfaces/console.md`)

- The unified terminal (#1462), new error colors (#1464), `Clear-Host`, the completion dropdown (#1512), clickable GUID links, the resize grip (#1500), and `$PSVersionTable` reporting the Sitecore version (#1398).
- **Screenshot to replace:** `cli-empty (1).png`.

### G9 (P2). Runner, ListView, Toolbox and interactive jobs

- The Runner shows script output while the script runs, instead of a results popup (#1499).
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

`Add-ImageField`, `Add-GeneralLinkField` and `Show-FieldDebugInfo` are not documented. Also missing: the v3.3.0 `Test-DialogBuilder` checks on image and link values, and scripted picker sources.

### G12 (P2). XM Cloud, item tree reorganization and other config

- `Spe.XMCloud.config` sets `Sitecore.Packages.Disabled=true` and hides the Package Generator (#1497).
- `Spe.IdentityServer.config` adds the site-neutral paths `/sitecore modules/PowerShell` and `/-/script/`, plus a `RequireAuthentication` ignore rule on XM Cloud. Shipping this file is the only change in 9.0.2.
- New web service `<itemSource>` in `Spe.config` (read-only item source service) and `Spe.DelegatedAccessCacheTtlSeconds` (#1446).
- Module tree reorganization (#1466): Delegated Access, Policies and Remoting Clients moved under `Settings/Access`; Console Colors, Fonts, Snippets and Remoting Options moved under `Settings/Resources`. The #1466 commit message mentions a "Migrate Module Tree" script, but it is not in the 9.0.2 tag; confirm the upgrade path for existing items before documenting it. `security/delegated-access.md` step 1 needs the new path.
- `security/README.md` "Sitecore XM Cloud" section is a placeholder ("Consult the latest SPE documentation").

### G13 (P3). Release history and upgrade notes

- `releases.md` has no 9.0, 9.0.1 or 9.0.2 entries.
- Add upgrade notes:
  - 9.0 requires Sitecore 10.0+ and .NET Framework 4.8;
  - the classic 9.0 package was missing items (#1516), so 9.0.2 is recommended;
  - 9.0.1 shipped the wrong `Spe.IdentityServer.config`;
  - the 9.0 `.scwdp.zip` files were replaced on 2026-11-06;
  - items under the module root moved under `Settings/Access` and `Settings/Resources` (#1466).

### G14 (P3). Contributor guide and leftovers

- `installation/contributor-guide.md` still describes Unicorn. SPE now uses Sitecore Content Serialization (#1411), a Docker stack on Sitecore 10.5, Taskfile build tasks and Playwright UI tests (#1463).
- 6 `TODO` placeholders remain in `security/logging-and-monitoring.md` (from before 9.0).
- `community.md` Unicorn section: third-party module, no change needed.

## Already covered (no action)

These 9.0 items were checked and are documented: CORS (`security/web-services.md`), JSON log format (`security/logging-and-monitoring.md`), JSON output and structured errors (`remoting.md`, apart from the header rename in G2), SearchBuilder, DialogBuilder basics, ISE split orientation, the Ace upgrade, the MCP Server section, and the compatibility matrix (`appendix/README.md`).
