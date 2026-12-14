# Stop-ScriptSession

Removes the server-side session that a remoting session used to run scripts.

## Syntax

```powershell
Stop-ScriptSession [-Session <psobject>] [-Timeout <Object>]
Stop-ScriptSession [-ConnectionUri <uri[]>] [-SessionId <string>] [-Username <string>] [-Password <string>] [-Credential <pscredential>] [-Timeout <Object>]
```

## Detailed Description

Each `Invoke-RemoteScript` call runs in a PowerShell session on the server, named after your remoting session's id. The Stop-ScriptSession command asks the server to remove any such sessions that are still there (`/-/script/script/?action=cleanup`).

In SPE 9.0.2 the server already removes the session when each call ends, so Stop-ScriptSession usually finds nothing to remove. It does remove sessions that were kept because the session object's `PersistentSession` property was set to `$true`. Calling it when you have finished is still a good habit, and it costs one short request.

Variables don't carry over from one `Invoke-RemoteScript` call to the next. Pass what a script needs with `$using:` or `-Arguments` each time.

This is the remoting module's command. Inside SPE, the `Stop-ScriptSession` cmdlet stops a script session on the server itself; see [Advanced Script Sessions](../../remoting.md#advanced-script-sessions).

## Parameters

### -Session  &lt;PSObject&gt;

The session from `New-ScriptSession`.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -ConnectionUri  &lt;Uri[]&gt;

The URL of the Sitecore instance, for a call without a session.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -SessionId  &lt;String&gt;

The id of the server-side session to remove, for a call without a session.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Username  &lt;String&gt;

The Sitecore user, including the domain, for a call without a session. Used with `-Password`: this parameter set has no shared secret.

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

### -Credential  &lt;PSCredential&gt;

Windows credentials that answer an authentication challenge from IIS. They don't sign you in to Sitecore.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Timeout  &lt;Object&gt;

Accepted, but has no effect in SPE 9.0.2.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value | 30 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

None. You can't pipe objects to this command.

## Outputs

None.

## Notes

* If the request fails, the command writes a warning, `Failed to clean up session <id> on <url>`, not an error. That covers a request that can't reach the server. An error response such as 401, 403 or 500 writes no warning; run the command with `-Verbose` to see the response.
* The session object stays usable after the command.
* A background job started with `Invoke-RemoteScript -AsJob` has its own session on the server, which `Wait-RemoteScriptSession` removes when it collects the output. Stop-ScriptSession doesn't stop a running job.

## Examples

### EXAMPLE 1

Run a script and remove its server-side session.

```powershell
$session = New-ScriptSession -AccessKeyId $accessKeyId -SharedSecret $env:SPE_SHARED_SECRET -ConnectionUri "https://remotesitecore"
try {
    Invoke-RemoteScript -Session $session -ScriptBlock { Get-User -Current }
} finally {
    Stop-ScriptSession -Session $session
}
```

### EXAMPLE 2

See the request with `-Verbose`. The output below is from SPE 9.0.2.

```powershell
PS> Stop-ScriptSession -Session $session -Verbose
VERBOSE: POST https://remotesitecore/-/script/script/?sessionId=f8212933-0add-4f56-b3b7-d81ab8a47622&action=cleanup auth=SharedSecret(HMAC,sitecore\admin)
VERBOSE: Response: 200 OK in 10ms rid=5c772581
```

## Related Topics

* [New-ScriptSession](new-scriptsession.md)
* [Invoke-RemoteScript](invoke-remotescript.md)
* [Remoting](../../remoting.md)
