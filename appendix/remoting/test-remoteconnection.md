# Test-RemoteConnection

Checks that a remoting session can reach and authenticate to a Sitecore instance, and returns its versions.

## Syntax

```powershell
Test-RemoteConnection [-Session <psobject>] [-Quiet]
```

## Detailed Description

The Test-RemoteConnection command sends a lightweight request (`/-/script/script/?action=test`) with the session's credentials. No script runs on the server. On success it returns the SPE and Sitecore versions and the server's time. On failure it returns nothing and writes no error: run it with `-Verbose` to see why.

With `-Quiet`, it returns `$true` or `$false` instead.

To wait until a freshly started instance can also run jobs, use [Wait-RemoteConnection](wait-remoteconnection.md).

## Parameters

### -Session  &lt;PSObject&gt;

The session from `New-ScriptSession`. With several URLs in the session, the command tests each one and returns the last successful answer.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Quiet  &lt;SwitchParameter&gt;

Returns `$true` when the server answered, and `$false` otherwise.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

None. You can't pipe objects to this command.

## Outputs

* System.Management.Automation.PSCustomObject

  With `SPEVersion`, `SitecoreVersion` and `CurrentTime` (UTC).
* System.Boolean

  With `-Quiet`.

## Notes

* In SPE 9.0.2 the command doesn't send a session's access token, so a session created with `-AccessToken` always tests as unreachable. Test it with `Invoke-RemoteScript` instead, for example `Invoke-RemoteScript -Session $session -ScriptBlock { "ok" }`.

## Examples

### EXAMPLE 1

Get the server's versions. The output below is from SPE 9.0.2.

```powershell
PS> $session = New-ScriptSession -AccessKeyId $accessKeyId -SharedSecret $env:SPE_SHARED_SECRET -ConnectionUri "https://remotesitecore"
PS> Test-RemoteConnection -Session $session

SPEVersion  SitecoreVersion CurrentTime
----------  --------------- -----------
9.0.2.21067 10.5.0.14188    2026-12-14T20:22:49.2010802Z
```

### EXAMPLE 2

Stop a script early if the server can't be reached.

```powershell
if (-not (Test-RemoteConnection -Session $session -Quiet)) {
    throw "Can't reach $($session.Connection.Uri). Run Test-RemoteConnection -Verbose for details."
}
```

## Related Topics

* [Wait-RemoteConnection](wait-remoteconnection.md)
* [New-ScriptSession](new-scriptsession.md)
* [Remoting](../../remoting.md)
