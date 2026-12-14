# ConvertFrom-JwtPayload

Decodes the claims of a JSON Web Token, so you can compare them with the server's settings.

{% hint style="info" %}
Introduced in SPE 9.0.
{% endhint %}

## Syntax

```powershell
ConvertFrom-JwtPayload [-Token] <string> [-Raw]
```

## Detailed Description

The ConvertFrom-JwtPayload command decodes the second part of a token and returns its claims as an object. Use it to diagnose a 401: compare the issuer (`iss`), audience (`aud`), expiry (`exp`), scope and client id with what the server expects.

{% hint style="warning" %}
The command doesn't check the signature or any claim. Use it to diagnose, never to decide whether to trust a token.
{% endhint %}

## Parameters

### -Token  &lt;String&gt;

The token, in the form `header.payload.signature`. Accepts a string from the pipeline. `-AccessToken` is an alias, matching `New-ScriptSession`.

| Aliases | AccessToken |
| :--- | :--- |
| Required? | true |
| Position? | 1 |
| Default Value |  |
| Accept Pipeline Input? | true \(ByValue\) |
| Accept Wildcard Characters? | false |

### -Raw  &lt;SwitchParameter&gt;

Returns the decoded JSON text instead of an object.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

* System.String

  The token.

## Outputs

* System.Management.Automation.PSCustomObject

  One property per claim.
* System.String

  With `-Raw`.

## Notes

* Time claims (`exp`, `iat`, `nbf`) are Unix time in seconds. Convert one with `[DateTimeOffset]::FromUnixTimeSeconds($claims.exp).UtcDateTime`.

## Examples

### EXAMPLE 1

Read a token's claims. The output below is from SPE 9.0.2.

```powershell
PS> $token | ConvertFrom-JwtPayload

iss  : SPE Remoting
exp  : 1797279916
aud  : https://remotesitecore
name : sitecore\admin
iat  : 1797279886
```

### EXAMPLE 2

Check when an access token expires, and the claims an OAuth Client is matched on.

```powershell
$claims = ConvertFrom-JwtPayload -Token $token
[DateTimeOffset]::FromUnixTimeSeconds($claims.exp).UtcDateTime
$claims | Select-Object iss, aud, client_id, scope
```

## Related Topics

* [ConvertFrom-JwtHeader](convertfrom-jwtheader.md)
* [New-Jwt](new-jwt.md)
* [Remoting](../../remoting.md#reading-a-token)
* [OAuth Bearer Authentication](../../security/oauth-bearer.md)
