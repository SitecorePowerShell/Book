# ConvertFrom-JwtHeader

Decodes the header of a JSON Web Token, so you can read its algorithm and key id.

{% hint style="info" %}
Introduced in SPE 9.0.
{% endhint %}

## Syntax

```powershell
ConvertFrom-JwtHeader [-Token] <string> [-Raw]
```

## Detailed Description

The ConvertFrom-JwtHeader command decodes the first part of a token and returns it as an object. Use it to diagnose a 401: compare the token's `alg` with the algorithms the server allows, and its `kid` with the Access Key Id or the identity provider's signing keys.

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

  The header, with `alg`, `typ` and, if present, `kid`.
* System.String

  With `-Raw`.

## Notes

* A token that doesn't have three parts separated by dots, or whose header isn't valid base64url or JSON, throws an error, for example `Expected a 3-segment JWT (header.payload.signature); got 1 segment(s).`

## Examples

### EXAMPLE 1

Read a token's header. The output below is from SPE 9.0.2.

```powershell
PS> $token | ConvertFrom-JwtHeader

alg   typ kid
---   --- ---
HS256 JWT spe_123
```

### EXAMPLE 2

Read only the algorithm, or the JSON text.

```powershell
PS> (ConvertFrom-JwtHeader -Token $token).alg
HS256

PS> ConvertFrom-JwtHeader -Token $token -Raw
{"alg":"HS256","typ":"JWT","kid":"spe_123"}
```

## Related Topics

* [ConvertFrom-JwtPayload](convertfrom-jwtpayload.md)
* [New-Jwt](new-jwt.md)
* [Remoting](../../remoting.md#reading-a-token)
* [OAuth Bearer Authentication](../../security/oauth-bearer.md)
