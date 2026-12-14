# Invoke-RemoteScript

Runs a script on a remote Sitecore instance and returns its output.

## Syntax

```powershell
Invoke-RemoteScript [-ScriptBlock <scriptblock>] [-Arguments <hashtable>] [-Raw] [-OutputFormat <string>] [-StructuredErrors] [-MaxRetries <int>] [-WhatIf] [-Confirm]
Invoke-RemoteScript [-ScriptBlock <scriptblock>] [-ConnectionUri <uri[]>] [-SessionId <string>] [-Username <string>] [-Password <string>] [-SharedSecret <string>] [-Credential <pscredential>] [-Arguments <hashtable>] [-Raw] [-OutputFormat <string>] [-StructuredErrors] [-MaxRetries <int>] [-WhatIf] [-Confirm]
Invoke-RemoteScript [-ScriptBlock <scriptblock>] [-Session <psobject>] [-Arguments <hashtable>] [-AsJob] [-Raw] [-OutputFormat <string>] [-StructuredErrors] [-MaxRetries <int>] [-WhatIf] [-Confirm]
```

## Detailed Description

The Invoke-RemoteScript command sends a script block to the SPE remoting service (`/-/script/script/`) and returns what the script outputs. Use a session from `New-ScriptSession` with `-Session`, or pass `-ConnectionUri` with credentials for a one-off call.

Values from your local session reach the remote script in two ways:

* **`$using:`** — write `$using:name` in the script block, and the command sends the value of the local `$name`.
* **`-Arguments`** — pass a hashtable, and the remote script reads each entry from `$params`, for example `$params.date`. With `-AsJob`, each entry is a variable named after its key instead: `$date`, not `$params.date`.

The values are serialized with CliXml, so they arrive as deserialized objects, not live .NET objects. Variables the script sets don't carry over to the next call.

Messages the remote script writes with `Write-Verbose` or `Write-Debug` come back to your session's verbose and debug streams when you run the command with `-Verbose` or `-Debug`.

With `-AsJob` the script runs in the background on the server, and the command returns the job id at once. Wait for the job and collect its output with [Wait-RemoteScriptSession](wait-remotescriptsession.md).

## Parameters

### -ScriptBlock  &lt;ScriptBlock&gt;

The script to run on the server. Only its text is sent: local functions and variables aren't available on the server unless you pass them with `$using:` or `-Arguments`.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Session  &lt;PSObject&gt;

The session from `New-ScriptSession`. It carries the URL and credentials. Required for `-AsJob`, and the only way to use a Shared Secret Client or an access token.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -ConnectionUri  &lt;Uri[]&gt;

The URL of the Sitecore instance, for a call without a session. Use it with `-Username` and `-Password`, or `-Username` and `-SharedSecret`.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -SessionId  &lt;String&gt;

Accepted, but has no effect in SPE 9.0.2: a call without a session always runs in a new server-side session.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Username  &lt;String&gt;

The Sitecore user, including the domain, for a call without a session.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Password  &lt;String&gt;

The user's password, sent with Basic authentication, for a call without a session.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -SharedSecret  &lt;String&gt;

The config-level shared secret, for a call without a session. The call signs its token with HS256. For a Shared Secret Client or another algorithm, use a session.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Credential  &lt;PSCredential&gt;

Windows credentials that answer an authentication challenge from IIS. They don't sign you in to Sitecore.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Arguments  &lt;Hashtable&gt;

A hashtable of values for the remote script, which reads them from `$params`, for example `$params.who`. With `-AsJob`, the script reads each entry as a variable named after its key, for example `$who`. `-ArgumentList` is an alias.

| Aliases | ArgumentList |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -AsJob  &lt;SwitchParameter&gt;

Runs the script as a background script session on the server (with `Start-ScriptSession`) and returns the job id as a string. Pass the id to `Wait-RemoteScriptSession`. Only with `-Session`. Entries from `-Arguments` reach the job as variables named after their keys, not through `$params`; `$using:` works the same either way.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Raw  &lt;SwitchParameter&gt;

Same as `-OutputFormat Raw`, unless `-OutputFormat` is also given, which then wins. Kept for scripts written before SPE 9.0.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -OutputFormat  &lt;String&gt;

How the server returns the output: `CliXml` (the default) deserializes the objects with their properties and type names, `Json` returns their properties as JSON, which the command converts to objects, and `Raw` returns each object as a string. See [Output Formats](../../remoting.md#output-formats). New in SPE 9.0.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value | CliXml |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -StructuredErrors  &lt;SwitchParameter&gt;

Asks the server for error objects with a separate category and error id, instead of plain messages. Works only with `-OutputFormat Json`. See [Structured Errors](../../remoting.md#structured-errors). New in SPE 9.0.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -MaxRetries  &lt;Int32&gt;

How many times to retry a request that fails with HTTP 429, 502 or 503, or with a connection error before the request was sent. From 0 to 10. The default, 0, doesn't retry. A retried script can run twice: see [Retrying failed requests](../../remoting.md#retrying-failed-requests). New in SPE 9.0.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value | 0 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

None. You can't pipe objects to this command.

## Outputs

* The script's output: deserialized objects with `-OutputFormat CliXml`, objects built from JSON with `-OutputFormat Json`, or strings with `-OutputFormat Raw`.
* System.String

  With `-AsJob`, the id of the background job.

## Notes

* Without `-Session` or `-ConnectionUri`, the command runs the script block in the local PowerShell session. Nothing is sent to a server.
* With `-WhatIf`, the command sets `$WhatIfPreference` in the remote script, so commands there that support `-WhatIf` only report what they would do. The request is still sent.
* An error in the remote script is written to your error stream. A script that fails outright returns HTTP 424: see [Troubleshooting](../../remoting.md#troubleshooting).
* The script is limited to 16 MB. See [Script size limit](../../security/remoting-settings.md#script-size-limit).

## Examples

### EXAMPLE 1

Run a script with a session. The output below is from SPE 9.0.2.

```powershell
PS> $session = New-ScriptSession -Username "sitecore\admin" -SharedSecret $secret -ConnectionUri "https://remotesitecore"
PS> Invoke-RemoteScript -Session $session -ScriptBlock { Get-Item -Path "master:\content\Home" | Select-Object Name, ID, TemplateName }

Name ID                                     TemplateName
---- --                                     ------------
Home {110D559F-DEA5-42EA-9C1C-8A5DF7E70EF9} Sample Item
```

### EXAMPLE 2

Pass local values with `$using:` and with `-Arguments`.

```powershell
PS> $name = "Home"
PS> Invoke-RemoteScript -Session $session -ScriptBlock { (Get-Item -Path "master:\content\$($using:name)").Paths.FullPath }
/sitecore/content/Home

PS> Invoke-RemoteScript -Session $session -ScriptBlock { "Hello, $($params.who)" } -Arguments @{ who = "remote" }
Hello, remote
```

### EXAMPLE 3

Run a long script as a job and wait for its output.

```powershell
$jobId = Invoke-RemoteScript -Session $session -ScriptBlock {
    "master", "web" | Get-Database | ForEach-Object { [Sitecore.Globals]::LinkDatabase.Rebuild($_) }
    "Done"
} -AsJob
Wait-RemoteScriptSession -Session $session -Id $jobId
```

### EXAMPLE 4

Return JSON and collect errors by category.

```powershell
Invoke-RemoteScript -Session $session -OutputFormat Json -StructuredErrors -ScriptBlock {
    Get-Item -Path "master:\content\NonExistent"
} -ErrorAction SilentlyContinue -ErrorVariable remoteErrors

$remoteErrors | ForEach-Object { $_.CategoryInfo.Category }
```

### EXAMPLE 5

Run a one-off script without a session.

```powershell
Invoke-RemoteScript -ConnectionUri "https://remotesitecore" -Username "sitecore\admin" `
    -SharedSecret $env:SPE_SHARED_SECRET -ScriptBlock { Get-Database | Select-Object Name }
```

## Related Topics

* [New-ScriptSession](new-scriptsession.md)
* [Wait-RemoteScriptSession](wait-remotescriptsession.md)
* [Stop-ScriptSession](stop-scriptsession.md)
* [Remoting](../../remoting.md)
* [Remoting Policies](../../security/remoting-policies.md)
