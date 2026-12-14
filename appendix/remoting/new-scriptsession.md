# New-ScriptSession

Creates a session object that holds the connection and credentials for the other SPE remoting commands.

## Syntax

```powershell
New-ScriptSession -Username <string> -ConnectionUri <uri[]> [-Timeout <int>]
New-ScriptSession -Username <string> -SharedSecret <string> -ConnectionUri <uri[]> [-Timeout <int>] [-Credential <pscredential>] [-UseDefaultCredentials] [-Algorithm <string>]
New-ScriptSession -Username <string> -Password <string> -ConnectionUri <uri[]> [-Timeout <int>] [-Credential <pscredential>] [-UseDefaultCredentials]
New-ScriptSession -SharedSecret <string> -AccessKeyId <string> -ConnectionUri <uri[]> [-Timeout <int>] [-Algorithm <string>]
New-ScriptSession -AccessToken <string> -ConnectionUri <uri[]> [-Timeout <int>]
New-ScriptSession -ConnectionUri <uri[]> [-Timeout <int>] [-Credential <pscredential>]
New-ScriptSession -ConnectionUri <uri[]> [-Timeout <int>] [-UseDefaultCredentials]
```

## Detailed Description

The New-ScriptSession command builds a session object on the client. It doesn't contact the server: a wrong URL or secret shows up only when you use the session. Pass the session to `Invoke-RemoteScript`, `Send-RemoteItem`, `Receive-RemoteItem`, `Test-RemoteConnection` and the other commands with `-Session`, and end it with `Stop-ScriptSession`.

The parameters you pass choose how every request made with the session authenticates:

| Parameters | Authentication | See |
| :--- | :--- | :--- |
| `-AccessKeyId` and `-SharedSecret` | A Shared Secret Client. The script runs as the client's Impersonated User, limited by its Remoting Policy. | [Shared Secret Client](../../remoting.md#shared-secret-client-recommended) |
| `-AccessToken` | An OAuth Client, with a token from your identity provider. | [OAuth Client](../../remoting.md#oauth-client) |
| `-Username` and `-SharedSecret` | The config-level shared secret. | [Config-level shared secret](../../remoting.md#config-level-shared-secret) |
| `-Username` and `-Password` | Basic authentication with the Sitecore user's password. | [Authentication](../../remoting.md#authentication) |

With a shared secret, the module signs a new token for every request. The token is valid for 30 seconds.

`-ConnectionUri` accepts more than one URL. `Invoke-RemoteScript`, `Send-RemoteItem`, `Receive-RemoteItem`, `Test-RemoteConnection` and `Stop-ScriptSession` then send their request to every instance in turn, with the same credentials. Jobs don't work that way in SPE 9.0.2: `Invoke-RemoteScript -AsJob` returns one id per instance, `Wait-RemoteScriptSession` and `Wait-RemoteSitecoreJob` contact only the first URL, and `Wait-RemoteConnection` relies on both. Use a session with one URL for jobs and waits.

## Parameters

### -Username  &lt;String&gt;

The Sitecore user, including the domain, for example `sitecore\admin`. Used with `-Password` or the config-level `-SharedSecret`. Not used with `-AccessKeyId` or `-AccessToken`: the Remoting Client or the token decides who the script runs as.

| Aliases |  |
| :--- | :--- |
| Required? | In some parameter sets \(see Syntax\) |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Password  &lt;String&gt;

The Sitecore user's password, sent with Basic authentication on every request. Use HTTPS.

| Aliases |  |
| :--- | :--- |
| Required? | In some parameter sets \(see Syntax\) |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -SharedSecret  &lt;String&gt;

The secret that signs the request tokens: the **Shared Secret** of a Shared Secret Client (with `-AccessKeyId`), or the config-level `<sharedSecret>` (with `-Username`). It must be at least 32 characters for HS256, 48 for HS384 and 64 for HS512.

| Aliases |  |
| :--- | :--- |
| Required? | In some parameter sets \(see Syntax\) |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -AccessKeyId  &lt;String&gt;

The **Access Key Id** of a Shared Secret Client, for example `spe_a3f7b2c891d4e6f0a1b2c3d4`. It is sent as the token's `kid` header.

| Aliases |  |
| :--- | :--- |
| Required? | In some parameter sets \(see Syntax\) |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -AccessToken  &lt;String&gt;

An access token from your identity provider, such as Sitecore Identity Server, Auth0 or Microsoft Entra ID. The module sends it unchanged as a bearer token and doesn't refresh it: when it expires, create a new session with a new token.

| Aliases |  |
| :--- | :--- |
| Required? | In some parameter sets \(see Syntax\) |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -ConnectionUri  &lt;Uri[]&gt;

The URL of the Sitecore instance, for example `https://remotesitecore`. Give several URLs to run a command against several instances; see the Detailed Description for which commands do.

| Aliases |  |
| :--- | :--- |
| Required? | true |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Timeout  &lt;Int32&gt;

Accepted, but has no effect in SPE 9.0.2: the value isn't stored in the session.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Credential  &lt;PSCredential&gt;

Windows credentials that answer an authentication challenge from IIS, for example when the site requires Windows authentication. They don't sign you in to Sitecore: pass `-Username` with `-Password` or `-SharedSecret` as well.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -UseDefaultCredentials  &lt;SwitchParameter&gt;

Answers an authentication challenge from IIS with the Windows account that runs PowerShell. Like `-Credential`, it doesn't sign you in to Sitecore.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Algorithm  &lt;String&gt;

The HMAC algorithm used to sign tokens with `-SharedSecret`: `HS256` (the default), `HS384` or `HS512`. The server must allow it.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value | HS256 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

None. You can't pipe objects to this command.

## Outputs

* System.Management.Automation.PSCustomObject

  The session. Its properties include `Username`, `SessionId`, `AccessKeyId`, `Algorithm` and `Connection`. The secret, password and token are stored in it in plain text, so don't write the object to a log.

## Notes

* `-Username` with only `-Credential` or `-UseDefaultCredentials` fails with "Parameter set cannot be resolved". Add `-Password` or `-SharedSecret`.
* `-Username` on its own creates a session that sends Basic authentication without a password. Requests made with it fail with 401.
* Windows authentication in IIS and SPE's own authentication both use the HTTP `Authorization` header, so a site that requires Windows authentication (NTLM or Negotiate) may not work with SPE remoting ([#84](https://github.com/SitecorePowerShell/Book/issues/84)).

## Examples

### EXAMPLE 1

Connect with a Shared Secret Client and run a script.

```powershell
Import-Module -Name SPE
$session = New-ScriptSession -ConnectionUri "https://remotesitecore" `
    -AccessKeyId "spe_a3f7b2c891d4e6f0a1b2c3d4" -SharedSecret $env:SPE_SHARED_SECRET
Invoke-RemoteScript -Session $session -ScriptBlock { Get-Item -Path "master:\content\Home" | Select-Object Name, ID }
Stop-ScriptSession -Session $session
```

### EXAMPLE 2

Connect with the config-level shared secret, signing with HS512. The secret must be at least 64 characters.

```powershell
$session = New-ScriptSession -Username "sitecore\admin" -SharedSecret $env:SPE_SHARED_SECRET `
    -Algorithm HS512 -ConnectionUri "https://remotesitecore"
```

### EXAMPLE 3

Connect with an access token from an identity provider.

```powershell
$session = New-ScriptSession -AccessToken $token -ConnectionUri "https://remotesitecore"
```

### EXAMPLE 4

Create one session for two instances. `Invoke-RemoteScript` runs the script on both. Don't use this session with `-AsJob` or the wait commands.

```powershell
$session = New-ScriptSession -Username "sitecore\admin" -SharedSecret $env:SPE_SHARED_SECRET `
    -ConnectionUri "https://cm1.remotesitecore", "https://cm2.remotesitecore"
Invoke-RemoteScript -Session $session -ScriptBlock { $env:COMPUTERNAME }
```

### EXAMPLE 5

Show the session. The output below is from SPE 9.0.2.

```powershell
PS> $session = New-ScriptSession -Username "sitecore\admin" -SharedSecret $secret -ConnectionUri "https://remotesitecore"
PS> $session | Format-List Username, SessionId, AccessKeyId, Algorithm, Connection

Username    : sitecore\admin
SessionId   : f8212933-0add-4f56-b3b7-d81ab8a47622
AccessKeyId :
Algorithm   : HS256
Connection  : {@{Uri=https://remotesitecore/; BaseUri=https://remotesitecore/}}
```

## Related Topics

* [Invoke-RemoteScript](invoke-remotescript.md)
* [Stop-ScriptSession](stop-scriptsession.md)
* [Test-RemoteConnection](test-remoteconnection.md)
* [Remoting](../../remoting.md)
* [Remoting Clients](../../security/remoting-clients.md)
