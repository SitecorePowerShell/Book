# Remoting Policies

{% hint style="info" %}
Introduced in SPE 9.0. Remoting Policies are content items, not `Spe.config` entries.
{% endhint %}

A Remoting Policy is a permission set for remote callers. It decides which language mode a remote script runs in, which commands an inline script may call, and which Web API scripts a caller may run by name. A policy does nothing on its own: it takes effect when a [Remoting Client](remoting-clients.md) points at it.

A policy limits **script execution** only. The file and media upload and download services, and the item source service, don't consult it. Those are limited by whether the service is enabled and authorized in `Spe.config` (see [Web Services](web-services.md)) and by the item security of the client's **Impersonated User**.

{% hint style="warning" %}
**Policies apply only to requests that authenticate as a Remoting Client.** A remoting request that does not match a Remoting Client runs **unrestricted** in Full Language. This covers username and password authentication, and a JWT signed with the config-level shared secret that carries no Access Key Id. Give every remote consumer its own Remoting Client and policy, and keep the config-level secret for trusted automation only.
{% endhint %}

Policies don't apply automatically to the ISE, the Console, or any other SPE interface used inside Sitecore. The ISE lets you pick a policy and run a script under its language mode and command list, which is a quick way to test a policy before you give it to a client.

## Where policies live

```text
/sitecore/system/Modules/PowerShell/Settings/Access/Policies/
```

Each policy is an item based on the `Remoting Policy` template. You can group policies in subfolders. Policies are looked up by **item name**, so keep names unique across the whole `Policies` tree.

![The Policies folder with a ReadOnly-Reporting Remoting Policy selected](../.gitbook/assets/security-remoting-policy-item.png)

## Policy fields

| Field | Section | Description |
| :--- | :--- | :--- |
| **Full Language** | General | Unchecked (default): scripts run in Constrained Language, non-core .NET types are blocked, and **Allowed Commands** is enforced. Checked: scripts run in Full Language and can reach any .NET type. |
| **Audit Level** | General | `None`, `Violations`, `Standard` or `Full`. Empty means `Violations`. See [Audit level](#audit-level). |
| **Allowed Commands** | Inline Remoting | Commands an inline script may call, one per line. Enforced only when **Full Language** is unchecked. |
| **Approved Scripts** | Web API | Web API scripts a caller may run through the `/-/script/v1/` and `/-/script/v2/` endpoints. A Web API script not listed here returns 403. |

{% hint style="danger" %}
**Full Language turns off Allowed Commands.** In Full Language a script can call .NET directly (for example `[System.IO.File]::Delete()`), so a command list cannot contain it and SPE ignores the list. Use Full Language only for callers you would trust with unrestricted code on the server.
{% endhint %}

## How a request is checked

1. The caller authenticates as a Remoting Client (see [Remoting Clients](remoting-clients.md)).
2. SPE resolves the client's **Remoting Policy**. If the client has no policy, the request returns 403. If the policy item is missing or isn't a Remoting Policy, SPE applies a deny-all policy (Constrained Language, no commands allowed) and logs an error.
3. **Inline script** (sent to the remoting endpoint): in Constrained Language, SPE parses the script before it runs and checks every command, including commands inside script blocks and function bodies, against **Allowed Commands**. Every command named anywhere in the script is checked before anything runs, whichever branch of an `if` it sits in. The first command not on the list rejects the whole script with 403. A call with no command name, such as `& $command`, is always rejected because SPE can't tell what it would run. `Invoke-Expression` is rejected only while it isn't on the list (see [Commands that defeat the list](#commands-that-defeat-the-list)).
4. **Web API script** (called through `/-/script/v1/` or `/-/script/v2/`): the script must be listed in **Approved Scripts**, otherwise the request returns 403.
5. The script runs in the policy's language mode. This applies to approved Web API scripts too: an approved script that needs .NET access only works under a Full Language policy.

### Commands that are always allowed

Every Constrained Language policy also allows these output commands without listing them: `Write-Output`, `Write-Host`, `Write-Information`, `Write-Verbose`, `Write-Debug`, `Write-Warning`, `Write-Error`, `Write-Progress`, `Out-Default`, `Out-Null`, `Out-String` and `ConvertTo-Json`. An empty **Allowed Commands** list therefore allows output and nothing else.

### Commands that defeat the list

{% hint style="danger" %}
Don't add these to **Allowed Commands** in a Constrained Language policy. Each one lets a script run code that the list never checked.

- `Invoke-Expression`: runs a string as code at run time.
- `Invoke-Command`: can run script files or reach other machines.
- `Start-Process`: starts programs outside PowerShell.
- `Import-Module`: loads commands that nobody reviewed.
- `Set-Alias` and `New-Alias`: can point an allowed name such as `Get-Item` at `Remove-Item`.
- `Add-Type`: compiles .NET code. Constrained Language blocks it, but its presence means the policy is misconfigured.
- `Update-TypeData` and `Update-FormatData`: change type behavior in ways the check does not model.

SPE still saves a policy that lists one of these commands, and logs a warning (`action=dangerousCommandOnAllowlist`) so the setting shows up in an audit.

Treat the **Script Execution** group (below) the same way. `Invoke-Script`, `Import-Function`, `Start-ScriptSession`, `Start-TaskSchedule`, `Invoke-Workflow` and `Invoke-SqlCommand` all run code that the command list never sees.
{% endhint %}

## Creating and editing a policy

Policies have their own dialogs. Right-click the `Policies` folder and choose **Insert > Remoting Policy** to open **Create Remoting Policy**. Right-click an existing policy and choose **Edit Remoting Policy** to change it. Use **Insert > Remoting Policies Folder** to group policies.

The dialog has three tabs:

- **General**: the policy name, the language mode (Constrained Language or Full Language) and the audit level.
- **Inline Remoting**: the allowed commands, offered as the groups below, plus an **Additional Commands** box for anything the groups don't cover.
- **Web API**: the **Approved Scripts**, listed by name from the Web API scripts installed in the Script Library.

![The Inline Remoting tab of Create Remoting Policy, with two Inert command groups selected](../.gitbook/assets/security-remoting-policy-dialog.png)

The groups let you add a related set of commands in one step. Groups prefixed `State Change:` modify content, security or system state. Groups prefixed `Inert:` don't change Sitecore content, with one caution: **Inert: Variables and Utilities** includes `Get-Content`, which reads any file the application pool can read (such as `App_Config`), and `Compress-Archive` and `Expand-Archive`, which write to the server's file system. Leave that group out unless the caller needs it.

| Group | Commands |
| :--- | :--- |
| Inert: Item Discovery and Inspection | `Find-Item`, `Get-ChildItem`, `Get-Item`, `Get-ItemClone`, `Get-ItemCloneNotification`, `Get-ItemField`, `Get-ItemReference`, `Get-ItemReferrer`, `Get-ItemTemplate`, `Get-ItemWorkflowEvent`, `Get-LockedChildItem`, `Initialize-Item`, `Test-BaseTemplate` |
| Inert: Presentation and Layout | `Get-Layout`, `Get-LayoutDevice`, `Get-PlaceholderSetting`, `Get-Preset`, `Get-Rendering`, `Get-RenderingParameter` |
| Inert: System and Security Audit | `Get-Archive`, `Get-ArchiveItem`, `Get-Cache`, `Get-Database`, `Get-Domain`, `Get-ItemAcl`, `Get-Package`, `Get-PackageItem`, `Get-Role`, `Get-RoleMember`, `Get-ScriptSession`, `Get-SearchIndex`, `Get-Session`, `Get-SitecoreJob`, `Get-SpeModule`, `Get-SpeModuleFeatureRoot`, `Get-TaskSchedule`, `Get-UpdatePackageDiff`, `Get-User`, `Get-UserAgent`, `Test-Account`, `Test-ItemAcl`, `Test-Rule` |
| Inert: Search | `Add-DateRangeFilter`, `Add-FieldContains`, `Add-FieldEquals`, `Add-SearchFilter`, `Add-SearchFilterGroup`, `Add-TemplateFilter`, `Get-SearchFilter`, `Get-SearchIndexField`, `Invoke-Search`, `New-SearchBuilder`, `New-SearchFilterGroup`, `New-SearchPredicate`, `Reset-SearchBuilder` |
| Inert: Data Transformation | `Compare-Object`, `ConvertFrom-CliXml`, `ConvertFrom-Csv`, `ConvertFrom-Json`, `ConvertTo-CliXml`, `ConvertTo-Csv`, `ConvertTo-Json`, `ConvertTo-Xml`, `ForEach-Object`, `Format-Custom`, `Format-List`, `Format-Table`, `Format-Wide`, `Group-Object`, `Measure-Object`, `New-PSObject`, `Select-Object`, `Sort-Object`, `Where-Object` |
| Inert: Output and Diagnostics | `Out-Null`, `Out-String`, `Resolve-Error`, `Write-Debug`, `Write-Error`, `Write-Host`, `Write-Log`, `Write-Output`, `Write-Verbose`, `Write-Warning` |
| Inert: Variables and Utilities | `Compress-Archive`, `Expand-Archive`, `Get-Content`, `Get-Date`, `Get-Member`, `Get-Random`, `Get-Variable`, `New-Object`, `New-UsingBlock`, `Resolve-Path`, `Set-Variable`, `Start-Sleep`, `Test-Path` |
| State Change: Content and Structure | `Add-BaseTemplate`, `Add-ItemVersion`, `Clear-Archive`, `Copy-Item`, `Expand-Token`, `Lock-Item`, `Move-Item`, `New-Item`, `New-ItemClone`, `New-ItemWorkflowEvent`, `Protect-Item`, `Receive-ItemCloneNotification`, `Remove-ArchiveItem`, `Remove-BaseTemplate`, `Remove-Item`, `Remove-ItemVersion`, `Reset-ItemField`, `Restore-ArchiveItem`, `Set-ItemTemplate`, `Unlock-Item`, `Unprotect-Item`, `Update-ItemReferrer` |
| State Change: Presentation and Layout | `Add-PlaceholderSetting`, `Add-Rendering`, `Merge-Layout`, `New-PlaceholderSetting`, `New-Rendering`, `Remove-Layout`, `Remove-PlaceholderSetting`, `Remove-Rendering`, `Remove-RenderingParameter`, `Reset-Layout`, `Set-Layout`, `Set-Rendering`, `Set-RenderingParameter`, `Switch-Rendering` |
| State Change: Security | `Add-ItemAcl`, `Add-RoleMember`, `Clear-ItemAcl`, `Disable-User`, `Enable-User`, `New-Domain`, `New-ItemAcl`, `New-Role`, `New-User`, `Remove-Domain`, `Remove-Role`, `Remove-RoleMember`, `Remove-User`, `Set-ItemAcl`, `Set-User`, `Set-UserPassword`, `Unlock-User` |
| State Change: Publishing and Indexing | `Initialize-SearchIndex`, `Initialize-SearchIndexItem`, `Publish-Item`, `Remove-SearchIndexItem`, `Resume-SearchIndex`, `Stop-SearchIndex`, `Suspend-SearchIndex`, `Update-SearchIndexItem` |
| State Change: Packages | `Export-Item`, `Export-Package`, `Export-Role`, `Export-UpdatePackage`, `Export-User`, `Import-Item`, `Import-Role`, `Import-User`, `Install-Package`, `Install-UpdatePackage`, `New-ExplicitFileSource`, `New-ExplicitItemSource`, `New-FileSource`, `New-ItemSource`, `New-Package`, `New-PackagePostStep`, `New-SecuritySource` |
| State Change: Sessions | `Remove-ScriptSession`, `Remove-Session`, `Stop-ScriptSession`, `Wait-ScriptSession` |
| Script Execution | `Import-Function`, `Invoke-Script`, `Invoke-SqlCommand`, `Invoke-Workflow`, `Start-ScriptSession`, `Start-TaskSchedule` |

The groups leave out commands that need the Sitecore UI (such as `Show-Alert`, `Read-Variable` and `Show-ListView`), the client-side remoting functions (such as `Invoke-RemoteScript`), and `Restart-Application`. You can still type any command name into **Allowed Commands** yourself.

When a policy is saved, SPE tidies **Allowed Commands**: it drops blank lines, `#` comment lines and entries that are not `Verb-Noun` command names, removes duplicates, and shortens module-qualified names such as `Microsoft.PowerShell.Utility\ConvertTo-Json` to `ConvertTo-Json`. SPE logs how many lines it dropped, but not which ones, and the Content Editor doesn't report them, so reopen the policy to check what was kept.

{% hint style="info" %}
`Settings/Access` is protected by the **ItemSave** [session elevation](session-elevation.md) gate. Content Editor hides the policy fields and asks you to elevate before you can create, view or save a policy.
{% endhint %}

## Step by step: a read-only reporting policy

This example lets a reporting integration run scripts that read content, and no scripts that change it.

1. In the Content Editor, go to `/sitecore/system/Modules/PowerShell/Settings/Access/Policies/` and elevate the session when prompted.
2. Right-click **Policies** and choose **Insert > Remoting Policy**.
3. On the **General** tab, name it `ReadOnly-Reporting` and leave the language mode as **Constrained Language**.
4. On the **Inline Remoting** tab, select **Inert: Item Discovery and Inspection** and **Inert: Data Transformation**. Together they allow commands such as `Get-Item`, `Get-ChildItem`, `Select-Object` and `Where-Object`, and nothing that changes content.
5. On the **Web API** tab, select any Web API scripts the integration calls by name. Leave it empty if it only sends inline scripts.
6. Create a [Shared Secret Client](remoting-clients.md#step-by-step-a-shared-secret-client) and set its **Remoting Policy** to `ReadOnly-Reporting`.

An inline script such as the following now runs. A script that calls `Remove-Item` or `Set-ItemTemplate` returns 403.

```powershell
Get-ChildItem -Path "master:\content\Home" |
    Select-Object Name, TemplateName, ItemPath
```

## Audit level

The policy's **Audit Level** controls what SPE writes to the SPE log for requests under that policy.

| Level | What is logged |
| :--- | :--- |
| `None` | No script-execution or violation lines. |
| `Violations` | Blocked scripts, unapproved Web API scripts and throttled requests. The default. |
| `Standard` | Violations plus each script execution, approved-script use and throttle bypass. |
| `Full` | Everything in `Standard`, plus the script length, output format and status code of each request, and the parameter count of each Web API script. |

Request and authentication lines (a request received, a caller authenticated or rejected, a client denied) are written at every level, including `None`.

Requests that run unrestricted because no Remoting Client matched are audited at `Standard`. See [Logging and Monitoring](logging-and-monitoring.md) for the log format.

## The `$RemotingPolicy` variable

Each remoting session receives a `$RemotingPolicy` variable so a script, or a tool such as the SPE MCP server, can see what it is allowed to do:

| Property | Description |
| :--- | :--- |
| `Name` | The policy name. |
| `FullLanguage` | `$true` when the policy runs in Full Language. |
| `AllowedCommands` | The allowed command names. Present only under Constrained Language. |
| `HasApprovedScripts` | `$true` when the policy approves at least one Web API script. The script IDs are not exposed. |
| `AuditLevel` | The audit level name. |

A caller can read it without listing any command, because `ConvertTo-Json` is always allowed:

```powershell
$RemotingPolicy | ConvertTo-Json
```

Don't use it as a runtime guard around a command that might not be allowed. SPE checks every command in the script before it runs, so a script that mentions a blocked command returns 403 even if the branch that calls it would never run.

## Response headers

| Header | When it is sent |
| :--- | :--- |
| `X-Spe-LanguageMode` | On every executed script: `FullLanguage` or `ConstrainedLanguage`. |
| `X-Spe-Restriction` | On a 403 for a blocked inline script, with the value `policy-blocked`. |
| `X-Spe-BlockedCommand` | The command that was blocked. Only when `Spe.Remoting.DetailedErrors` is `true`. |
| `X-Spe-Policy` | The policy that blocked the script. Only when `Spe.Remoting.DetailedErrors` is `true`. |

`Spe.Remoting.DetailedErrors` is `false` by default so that a caller probing the endpoint cannot learn the allowed command list from error responses. The blocked command and policy name are always written to the audit log.

## Common mistakes

- **Remoting Client without a policy:** the caller authenticates, then every script request returns 403. Set the client's **Remoting Policy** field.
- **Web API script not approved:** calling it by name returns 403. Select it in **Approved Scripts**.
- **Command not allowed:** the inline script returns 403. Add the command to **Allowed Commands**, or turn on `Spe.Remoting.DetailedErrors` in a development environment to see which command was blocked.
- **Script needs .NET under Constrained Language:** the script fails while running, not with a 403. For example, `[System.IO.File]::ReadAllText()` fails because `System.IO.File` is not an allowed type. Rewrite the script with cmdlets, or move the caller to a Full Language policy if you trust it.

## Removed before release

Development builds of SPE 9.0 tried a different design that no released version contains, including 9.0-rc-1. If you configured one of these, here is what replaces it:

| Pre-release feature | In SPE 9.0 and later |
| :--- | :--- |
| Restriction profiles (`<restrictionProfiles>` in `Spe.config`, the `profile` attribute on a service) | Remoting Policy items, attached to a [Remoting Client](remoting-clients.md). |
| `Remoting API Key` items under `Settings/Remoting/API Keys` | [Shared Secret Client](remoting-clients.md#shared-secret-client) items under `Settings/Access/Remoting Clients`. |
| The Trusted Scripts registry | The policy's **Approved Scripts** field. Approval is set per policy, and an approved script still runs in the policy's language mode. |
| Item path restrictions (`<itemPathRestrictions>`) | No direct replacement ([#1456](https://github.com/SitecorePowerShell/Console/issues/1456)). Deny the client's **Impersonated User** read access to the subtrees it should not reach, keep **Allowed Commands** short, and leave **Full Language** unchecked so scripts can't switch Sitecore security off through .NET. Deny that user read access to `Settings/Access` too, so a caller can't list other clients. |

## Related topics

- [Remoting Clients](remoting-clients.md): the credentials that a policy is attached to
- [Web Services](web-services.md): enabling the remoting and Web API services
- [Session Elevation](session-elevation.md): the ItemSave gate that protects `Settings/Access`
- [Web API](../modules/integration-points/web-api.md): writing scripts that callers run by name
