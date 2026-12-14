# New-Jwt

Creates a JSON Web Token signed with a shared secret.

## Syntax

```powershell
New-Jwt [-Algorithm] <string> [[-Type] <string>] [-Issuer] <string> [-Audience] <string> [[-Name] <string>] [[-KeyId] <string>] [[-ValidForSeconds] <int>] [-SecretKey] <string> [[-ClientSessionId] <string>] [[-NotBefore] <long>] [[-IssuedAt] <long>] [-NoIssuedAt]
```

## Detailed Description

The New-Jwt command builds a JWT and signs it with HMAC (HS256, HS384 or HS512). `New-ScriptSession` uses it to sign a token for every request, so you don't need it to use SPE remoting. Use it to call the SPE services from your own HTTP client, or to inspect what the module sends.

The token's header has `alg`, `typ` and, with `-KeyId`, `kid`. The payload has `iss`, `exp`, `aud` and, with the matching parameters, `name`, `client_session`, `iat` and `nbf`.

For SPE, the token the module builds uses:

| Claim | Value |
| :--- | :--- |
| `iss` | `SPE Remoting` |
| `aud` | The scheme and host of the Sitecore instance, plus the port if it isn't the default, for example `https://remotesitecore` or `https://remotesitecore:8443` |
| `name` | The Sitecore user, for the config-level shared secret |
| `kid` | The Access Key Id, for a Shared Secret Client |
| `exp` | 30 seconds after the token is created |

The server checks the signature, the issuer, the audience and the time claims. See [Token validation for shared secrets](../../security/remoting-settings.md#token-validation-for-shared-secrets).

## Parameters

### -Algorithm  &lt;String&gt;

The HMAC algorithm: `HS256`, `HS384` or `HS512`.

| Aliases |  |
| :--- | :--- |
| Required? | true |
| Position? | 1 |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Type  &lt;String&gt;

The `typ` header. The default is `JWT`.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | 2 |
| Default Value | JWT |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Issuer  &lt;String&gt;

The `iss` claim. SPE expects `SPE Remoting`.

| Aliases |  |
| :--- | :--- |
| Required? | true |
| Position? | 3 |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Audience  &lt;String&gt;

The `aud` claim. SPE expects the scheme and host of the instance, plus the port if it isn't the default for the scheme, without a path.

| Aliases |  |
| :--- | :--- |
| Required? | true |
| Position? | 4 |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Name  &lt;String&gt;

The `name` claim: the Sitecore user, including the domain. Used with the config-level shared secret.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | 5 |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -KeyId  &lt;String&gt;

The `kid` header: the Access Key Id of a Shared Secret Client.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | 6 |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -ValidForSeconds  &lt;Int32&gt;

How long the token is valid, which sets the `exp` claim. The default is 30. The server can refuse long-lived tokens: see [Token validation for shared secrets](../../security/remoting-settings.md#token-validation-for-shared-secrets).

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | 7 |
| Default Value | 30 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -SecretKey  &lt;String&gt;

The shared secret that signs the token. It must be at least 32 characters for HS256, 48 for HS384 and 64 for HS512, or SPE rejects the token.

| Aliases |  |
| :--- | :--- |
| Required? | true |
| Position? | 8 |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -ClientSessionId  &lt;String&gt;

The `client_session` claim.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | 9 |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -NoIssuedAt  &lt;SwitchParameter&gt;

Leaves out the `iat` claim, for a receiver other than SPE that rejects it. SPE can be set to require `iat`.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -NotBefore  &lt;Int64&gt;

The `nbf` claim, as Unix time in seconds. Left out when 0, the default.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | 10 |
| Default Value | 0 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -IssuedAt  &lt;Int64&gt;

The `iat` claim, as Unix time in seconds. When 0, the default, the current time is used. SPE 9.0 rejects a token whose `iat` or `nbf` is more than `clockSkewSeconds` (30 by default) in the future.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | 11 |
| Default Value | 0 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

None. You can't pipe objects to this command.

## Outputs

* System.String

  The token, in the form `header.payload.signature`.

## Notes

* The secret is in your script's memory and, if you pass it as text, in your command history. Read it from an environment variable or a secret store.
* `New-Jwt` adds `iat` by default since SPE 9.0.

## Examples

### EXAMPLE 1

Create the token the module would send for the config-level shared secret, and decode it. The output below is from SPE 9.0.2.

```powershell
PS> $jwt = New-Jwt -Algorithm HS256 -Issuer "SPE Remoting" -Audience "https://remotesitecore" `
>>     -Name "sitecore\admin" -SecretKey $env:SPE_SHARED_SECRET
PS> $jwt | ConvertFrom-JwtPayload

iss  : SPE Remoting
exp  : 1797279916
aud  : https://remotesitecore
name : sitecore\admin
iat  : 1797279886
```

### EXAMPLE 2

Test the connection with your own HTTP request instead of the module's commands. For a Shared Secret Client, pass `-KeyId` with its Access Key Id instead of `-Name`.

```powershell
PS> $jwt = New-Jwt -Algorithm HS256 -Issuer "SPE Remoting" -Audience "https://remotesitecore" `
>>     -Name "sitecore\admin" -SecretKey $env:SPE_SHARED_SECRET
PS> Invoke-RestMethod -Method Post -Uri "https://remotesitecore/-/script/script/?action=test" `
>>     -Headers @{ Authorization = "Bearer $jwt" }

SPEVersion  SitecoreVersion CurrentTime
----------  --------------- -----------
9.0.2.21067 10.5.0.14188    2026-12-14T20:32:41.1023076Z
```

## Related Topics

* [ConvertFrom-JwtHeader](convertfrom-jwtheader.md)
* [ConvertFrom-JwtPayload](convertfrom-jwtpayload.md)
* [New-ScriptSession](new-scriptsession.md)
* [Remoting](../../remoting.md#jwt-improvements)
