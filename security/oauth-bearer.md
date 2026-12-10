# OAuth Bearer Authentication

{% hint style="info" %}
Introduced in SPE 9.0.
{% endhint %}

With OAuth bearer authentication, a remote caller signs in through an identity provider (IdP), such as Sitecore Identity Server, Auth0, Microsoft Entra ID, Keycloak or Okta, instead of holding an SPE shared secret. The caller gets an access token from the IdP and passes it to `New-ScriptSession -AccessToken`. SPE checks the token's signature against the IdP's published keys (JWKS), checks its claims, and matches it to an [OAuth Client](remoting-clients.md#oauth-client) item. The script then runs as that client's **Impersonated User**, limited by its [Remoting Policy](remoting-policies.md).

Two things must be in place:

| Where | What |
| :--- | :--- |
| `App_Config/Include/Spe/Spe.OAuthBearer.config` | The OAuth bearer provider: which IdP to trust, where its keys are, and which audiences and scopes a token must carry. Ships as `Spe.OAuthBearer.config.example` and is off until you copy it without the `.example` suffix. |
| An OAuth Client item under `Settings/Access/Remoting Clients` | Which caller, identified by issuer and client id, may connect, who it runs as, and what it may run. |

## How SPE routes a token

The remoting service reads the `alg` header of the token before validating it:

| `alg` | Handled by |
| :--- | :--- |
| `HS256`, `HS384`, `HS512` | The shared secret provider in `Spe.config`: Shared Secret Clients and the config-level shared secret. |
| Any other `alg` | An OAuth bearer provider. By default a provider accepts `RS256`, `RS384`, `RS512` and `ES256`; `ES384` and `ES512` work if you add them to `<allowedAlgorithms>`. |

OAuth bearer providers are registered in the `<authenticationProviders>` list in `Spe.config`, which is empty by default. `Spe.OAuthBearer.config` adds one entry to it. When a token arrives, SPE picks the first provider whose `<allowedIssuers>` contains the token's `iss` claim and whose allowed algorithms include its `alg`. A token whose issuer no provider lists is rejected before any other check. A token is never passed from one provider to another.

Turning on OAuth doesn't turn anything off: Shared Secret Clients keep working alongside OAuth Clients.

## Before you start

The IdP must issue JWT access tokens (not opaque tokens) signed with RS256, RS384, RS512 or ES256, and publish its signing keys at an HTTPS JWKS URL that the CM server can reach and trust. Each token must carry:

- `iss`, `aud` and `exp`;
- `iat`, unless you turn off `<requireIat>`;
- a client id claim: SPE reads `client_id` first, then `azp`, `appid` and `cid`;
- every scope listed in `<requiredScopes>`, if you list any;
- a `kid` header that matches a key in the JWKS.

Callers normally use the `client_credentials` grant: a service identity, not a person.

## Step by step: Sitecore Identity Server

This walkthrough connects a CI pipeline through Sitecore Identity Server 9.0. Replace `https://id.example.com` with your Identity Server and `https://cm.example.com` with your CM.

1. **Register a client in Identity Server.** It needs an API resource, an API scope and a client allowed the `client_credentials` grant. In a container you can do this with environment variables on the Identity Server service. `RequireClientSecret` must be `true`; without it Identity Server rejects the client as invalid configuration and every token request returns `invalid_client`.

   ```yaml
   Sitecore_Sitecore__IdentityServer__ApiResources__SpeRemoting__Name: spe-remoting
   Sitecore_Sitecore__IdentityServer__ApiResources__SpeRemoting__Scopes__0: spe.remoting
   Sitecore_Sitecore__IdentityServer__ApiScopes__SpeRemoting__Name: spe.remoting
   Sitecore_Sitecore__IdentityServer__Clients__SpeRemoting__ClientId: spe-ci-pipeline
   Sitecore_Sitecore__IdentityServer__Clients__SpeRemoting__AllowedGrantTypes__0: client_credentials
   Sitecore_Sitecore__IdentityServer__Clients__SpeRemoting__AllowedScopes__0: spe.remoting
   Sitecore_Sitecore__IdentityServer__Clients__SpeRemoting__RequireClientSecret: "true"
   Sitecore_Sitecore__IdentityServer__Clients__SpeRemoting__ClientSecrets__ClientSecret1: ${SPE_OAUTH_CLIENT_SECRET}
   Sitecore_Sitecore__IdentityServer__Clients__SpeRemoting__AccessTokenType: 0
   Sitecore_Sitecore__IdentityServer__Clients__SpeRemoting__AccessTokenLifetimeInSeconds: 3600
   Sitecore_Sitecore__IdentityServer__Clients__SpeRemoting__IdentityTokenLifetimeInSeconds: 300
   ```

   `AccessTokenType: 0` asks for JWT tokens. `IdentityTokenLifetimeInSeconds` has no effect for this client, but Identity Server refuses a client where it is 0. Keep `AccessTokenLifetimeInSeconds` at or below SPE's `<maxTokenLifetimeSeconds>` (3600 by default).

2. **Turn on the provider on the CM.** Copy `App_Config/Include/Spe/Spe.OAuthBearer.config.example` to `Spe.OAuthBearer.config` and fill in the three required values, `jwksUri`, `allowedIssuers` and `allowedAudiences`. `requiredScopes` is optional: when it lists a scope, every token must carry it.

   ```xml
   <oauthBearer type="Spe.Core.Settings.Authorization.OAuthBearerTokenAuthenticationProvider, Spe">
     <jwksUri>https://id.example.com/.well-known/openid-configuration/jwks</jwksUri>
     <allowedIssuers hint="list">
       <issuer>https://id.example.com</issuer>
     </allowedIssuers>
     <allowedAudiences hint="list">
       <audience>spe-remoting</audience>
     </allowedAudiences>
     <requiredScopes hint="list">
       <scope>spe.remoting</scope>
     </requiredScopes>
   </oauthBearer>
   ```

   Identity Server adds a second audience, `https://id.example.com/resources`, to its tokens. A token is accepted when any one of its audiences is listed, so `spe-remoting` alone is enough.

3. **Get a token** and read its claims. `ConvertFrom-JwtPayload` and `ConvertFrom-JwtHeader` in the SPE remoting module decode a token without validating it.

   ```powershell
   Import-Module -Name SPE

   $response = Invoke-RestMethod -Uri "https://id.example.com/connect/token" -Method Post -Body @{
       grant_type    = "client_credentials"
       client_id     = "spe-ci-pipeline"
       client_secret = $env:SPE_OAUTH_CLIENT_SECRET
       scope         = "spe.remoting"
   }
   $token = $response.access_token

   $token | ConvertFrom-JwtHeader
   $token | ConvertFrom-JwtPayload
   ```

   A token from Identity Server 9.0 looks like this:

   ```text
   alg : RS256
   kid : B52A2F1DC93B4EF2F71EA9E003689A2C6EF41726RS256
   x5t : tSovHck7TvL3HqngA2iaLG70FyY
   typ : at+jwt

   iss       : https://id.example.com
   nbf       : 1796856874
   iat       : 1796856874
   exp       : 1796860474
   aud       : {spe-remoting, https://id.example.com/resources}
   scope     : {spe.remoting}
   client_id : spe-ci-pipeline
   jti       : 85F4EB4842DE9182E2D95CA86ED0A8CA
   ```

   Note the `iss` and `client_id` values for the next step.

4. **Create the OAuth Client.** See [OAuth Client](remoting-clients.md#oauth-client) for the fields.
   1. Create the [Remoting Policy](remoting-policies.md) the consumer needs, if it doesn't exist yet.
   2. In the Content Editor, go to `/sitecore/system/Modules/PowerShell/Settings/Access/Remoting Clients/` and elevate the session when prompted.
   3. Right-click **Remoting Clients** and choose **Insert > OAuth Client**.
   4. On the **Status** tab, name the client after the consumer, for example `CI-Pipeline`, and check **Enabled**. It is unchecked by default.
   5. On the **Authentication** tab, set **Allowed Issuer** to the token's `iss` and **OAuth Client Ids** to its `client_id`.
   6. On the **Runtime** tab, pick the **Impersonated User** and the **Remoting Policy**. Optionally set an expiry date.
   7. Optionally, on the **Throttling** tab, set a request limit, a window and an action.
   8. Click **Create**.

   ![An OAuth Client with its Allowed Issuer and OAuth Client Ids](../.gitbook/assets/security-remoting-oauth-client.png)

5. **Connect.**

   ```powershell
   $session = New-ScriptSession -ConnectionUri "https://cm.example.com" -AccessToken $token
   Invoke-RemoteScript -Session $session -ScriptBlock {
       Get-Item -Path "master:\content\Home" | Select-Object Name
   }
   Stop-ScriptSession -Session $session
   ```

   The SPE log records the request as `action=authenticated` with `authKind=oauthClient`, the client id, and the client's **Impersonated User** as `user`. `Stop-ScriptSession` sends a request too, so it fails when the [replay cache](#hardening) is on.

Changes to the OAuth Client item apply to the next request. Changes to `Spe.OAuthBearer.config` apply after the application restarts, which saving a file under `App_Config` triggers.

`-AccessToken` takes the token as a string: SPE doesn't refresh it. Cache the token for its lifetime, and when it expires, request a new one and create a new session.

## Auth0

The steps are the same, with these differences:

- **Audience.** Create an API in Auth0 with a stable identifier, such as `https://spe-remoting`, and the RS256 signing algorithm. That identifier is the token's `aud`. Request the token with an `audience` parameter: without it, Auth0 returns an opaque token that SPE can't validate.
- **Scope.** `<requiredScopes>` is optional. If you list a scope such as `spe.remoting`, add it as a permission on the API and grant it to the machine-to-machine application, or every token fails with `reason=missingScope`.
- **Domain.** Use your Auth0 domain: `https://<tenant>.<region>.auth0.com`, `https://<tenant>.auth0.com` for older US tenants, or your custom domain. The issuer and JWKS URL use the same host.
- **Token endpoint.** `https://<your Auth0 domain>/oauth/token`.
- **JWKS URL.** `https://<your Auth0 domain>/.well-known/jwks.json`.
- **Issuer.** Auth0 puts a slash at the end of `iss`, for example `https://tenant.us.auth0.com/`. SPE compares issuers without case in the scheme and host and without a trailing slash, so either form works in `<allowedIssuers>` and **Allowed Issuer**.
- **Client id.** Auth0 machine-to-machine tokens carry the client id in `azp`, not `client_id`. Put that value in **OAuth Client Ids**.
- **Token lifetime.** Auth0 issues 24-hour tokens by default, and SPE rejects tokens that live longer than `<maxTokenLifetimeSeconds>`, which is 3600 for the OAuth provider. Set the API's **Token Expiration** to 3600 seconds or less, or raise `<maxTokenLifetimeSeconds>`.
- **Token type.** Auth0 sets `typ` to `JWT`, so leave `<requireAccessTokenType>` off.

```powershell
$response = Invoke-RestMethod -Uri "https://tenant.us.auth0.com/oauth/token" -Method Post `
    -ContentType "application/json" -Body (@{
        grant_type    = "client_credentials"
        client_id     = $env:AUTH0_CLIENT_ID
        client_secret = $env:AUTH0_CLIENT_SECRET
        audience      = "https://spe-remoting"
        scope         = "spe.remoting"
    } | ConvertTo-Json)
$token = $response.access_token
```

```xml
<oauthBearer type="Spe.Core.Settings.Authorization.OAuthBearerTokenAuthenticationProvider, Spe">
  <jwksUri>https://tenant.us.auth0.com/.well-known/jwks.json</jwksUri>
  <allowedIssuers hint="list"><issuer>https://tenant.us.auth0.com/</issuer></allowedIssuers>
  <allowedAudiences hint="list"><audience>https://spe-remoting</audience></allowedAudiences>
  <requiredScopes hint="list"><scope>spe.remoting</scope></requiredScopes>
</oauthBearer>
```

## More than one identity provider

To accept tokens from more than one IdP, add one entry per IdP under `<authenticationProviders>`, each with its own element name, keys, issuers, audiences and scopes:

```xml
<authenticationProviders>
  <oauthBearerIdentityServer type="Spe.Core.Settings.Authorization.OAuthBearerTokenAuthenticationProvider, Spe">
    <jwksUri>https://id.example.com/.well-known/openid-configuration/jwks</jwksUri>
    <allowedIssuers hint="list"><issuer>https://id.example.com</issuer></allowedIssuers>
    <allowedAudiences hint="list"><audience>spe-remoting</audience></allowedAudiences>
  </oauthBearerIdentityServer>
  <oauthBearerAuth0 type="Spe.Core.Settings.Authorization.OAuthBearerTokenAuthenticationProvider, Spe">
    <jwksUri>https://tenant.us.auth0.com/.well-known/jwks.json</jwksUri>
    <allowedIssuers hint="list"><issuer>https://tenant.us.auth0.com/</issuer></allowedIssuers>
    <allowedAudiences hint="list"><audience>https://spe-remoting</audience></allowedAudiences>
  </oauthBearerAuth0>
</authenticationProviders>
```

Give each entry its own issuers. If two entries list the same issuer and algorithm, the first one Sitecore loads handles every such token, and SPE logs an `[AuthConfig] action=startupWarning` line at startup. OAuth Clients are matched by issuer and client id, so the same client id at two IdPs never matches the wrong client.

## Settings

Add any of these inside the `<oauthBearer>` entry. Only the first three are required.

| Setting | Default | Description |
| :--- | :--- | :--- |
| `jwksUri` | (none) | The IdP's JWKS URL. Must be HTTPS. |
| `allowedIssuers` | (none) | Issuers whose tokens this entry accepts. Also decides which entry handles a token. |
| `allowedAudiences` | (none) | A token must carry at least one of these audiences. |
| `requiredScopes` | (none) | A token must carry every scope listed. Read from `scope` (a space-separated string or an array) or `scp`. |
| `allowedAlgorithms` | `RS256`, `RS384`, `RS512`, `ES256` | Signing algorithms this entry accepts. Entries you list are added to the defaults: use it to add `ES384` or `ES512`. It can't remove a default algorithm. |
| `maxTokenLifetimeSeconds` | `3600` | Rejects a token whose `exp` minus `iat` is longer than this. `0` turns the check off. |
| `requireIat` | `true` | Rejects a token without an `iat` claim. Turn it off only for an IdP that can't emit `iat`: without `iat`, the lifetime check can't run. |
| `clockSkewSeconds` | `30` | Tolerance for `exp`, `nbf` and `iat`. |
| `jwksCacheSeconds` | `600` | How long SPE keeps the IdP's keys. |
| `requireAccessTokenType` | `false` | See [Hardening](#hardening). |
| `requireAzpWhenMultiAudience` | `false` | See [Hardening](#hardening). |
| `jtiReplayCacheEnabled` | `false` | See [Hardening](#hardening). |
| `jtiReplayCacheMaxEntries` | `10000` | The replay cache's soft limit, about 150 bytes an entry. |
| `jwksAllowLoopbackHttp` | `false` | Allows an `http://` JWKS URL on `localhost`, `127.0.0.1` or `[::1]`, for development only. Any other `http://` URL is always refused. |
| `suppressWarnings` | `false` | Stops most of the `[OAuthBearer]` and `[JWT]` warning lines. Leave it off while you set up a provider: troubleshooting depends on these lines. |

List settings take one child element per value, as in the examples above: `<issuer>`, `<audience>`, `<scope>` and, for `allowedAlgorithms`, `<algorithm>`:

```xml
<allowedAlgorithms hint="list">
  <algorithm>ES384</algorithm>
</allowedAlgorithms>
```

The OAuth provider's defaults are stricter than those of the shared secret provider in `Spe.config`, which ships with `requireIat` off and no lifetime limit (see [Token validation for shared secrets](remoting-settings.md#token-validation-for-shared-secrets)).

## Hardening

These checks are off by default because some IdPs don't support them. Turn on the ones your IdP supports.

- **`requireAccessTokenType`.** Only accepts tokens whose `typ` header is `at+jwt` (RFC 9068), so an ID token can't be used as an access token. Sitecore Identity Server 9.0, Duende IdentityServer 5 and later, Okta, Ping, and Keycloak 20 and later (when set up for it) send `at+jwt`. Auth0, Entra ID and older Identity Server versions send `JWT`, and every token from them is rejected when this is on.
- **`requireAzpWhenMultiAudience`.** When a token has more than one audience, requires an `azp` claim that matches its client id. Sitecore Identity Server 9.0 tokens have two audiences and no `azp`, so every one of them is rejected with `reason=azpMismatch` when this is on. Use it only with an IdP that sends `azp`.
- **`jtiReplayCacheEnabled`.** Remembers every accepted token's `jti` until the token expires, and rejects a second use with `X-Spe-AuthFailureReason: replay`. Tokens without `jti` are rejected. **Every request then needs a new token:** a session created with `-AccessToken` can make only one call, and the second fails with 401. The cache is held in memory on each server, so on a cluster of CM servers a captured token can still be used once on each server. Sticky sessions don't prevent this: an attacker can send the token to any server.

Some JWKS protections are always on: a JWKS response over 1 MB is refused, and an `http://` URL is refused unless `jwksAllowLoopbackHttp` allows it. After a failed fetch, SPE waits 15 seconds before trying that URL again. A token with an unknown `kid` makes SPE fetch the keys again in case the IdP rotated them, at most once every 30 seconds.

## Troubleshooting

A rejected token returns 401 with a `WWW-Authenticate: Bearer error="invalid_token"` header. To keep a caller from probing, the response says little else:

| `X-Spe-AuthFailureReason` | Meaning |
| :--- | :--- |
| `replay` | The token was already used and the replay cache is on. |
| `invalid` | The token is valid, but no enabled, unexpired OAuth Client matches its issuer and client id. A disabled or expired OAuth Client also gives `invalid`, not `disabled` or `expired`. |
| (none) | The token itself failed a check. Read the SPE log. |

The SPE log names the cause. The warning lines below carry no `rid`. Find the request's `requestReceived` and `authRejected` lines by its `rid` (the `X-Spe-Request-Id` response header), and read the warning lines between them. The three `oauthDispatchFailed` warnings are written once after each application start; later occurrences are logged only at Debug level, so search back to the first one.

| Log line | Cause and fix |
| :--- | :--- |
| `[Remoting] action=oauthDispatchFailed reason=oauthProviderUnregistered` | No OAuth provider is registered. Copy `Spe.OAuthBearer.config.example` to `Spe.OAuthBearer.config` and fill it in. |
| `[Remoting] action=oauthDispatchFailed reason=oauthProviderNotMatched` | No provider lists the token's `iss` and `alg`. Add the issuer to `<allowedIssuers>`. |
| `[Remoting] action=oauthDispatchFailed reason=tokenIssuerMissing` | The token has no `iss` claim, or isn't a JWT. |
| `[JWKS] action=jwksUriRejected reason=schemeNotAllowed` | `jwksUri` isn't HTTPS. Use the IdP's HTTPS URL. See `jwksAllowLoopbackHttp` for local development. |
| `[JWKS] action=fetchFailed` | The CM can't download the keys. Check that the CM server can reach `jwksUri` and trusts its certificate. |
| `[OAuthBearer] action=validationFailed reason=keyNotResolved` | No key matches the token's `kid`, often because the keys couldn't be fetched (see the two lines above). |
| `[OAuthBearer] action=validationFailed reason=missingKid` | The token has no `kid` header. |
| `[OAuthBearer] action=validationFailed reason=keyAlgorithmMismatch` | The key that matches the `kid` is for a different algorithm than the token's `alg`. |
| `[OAuthBearer] action=validationFailed reason=signatureInvalid` | The signature doesn't match. The token was changed, or `jwksUri` points at the wrong IdP. |
| `[OAuthBearer] action=validationFailed reason=audienceNotAllowed` | None of the token's audiences is in `<allowedAudiences>`. The line lists the token's audiences. |
| `[OAuthBearer] action=validationFailed reason=missingScope` | The token lacks a scope in `<requiredScopes>`. The line names it. |
| `[OAuthBearer] action=validationFailed reason=invalidTokenType` or `accessTokenTypeRequired` | The token's `typ` is not accepted. See `requireAccessTokenType`. |
| `[OAuthBearer] action=validationFailed reason=azpMismatch` | See `requireAzpWhenMultiAudience`. |
| `[OAuthBearer] action=validationFailed reason=tokenReplay` or `missingJti` | See `jtiReplayCacheEnabled`. |
| `[OAuthBearer] action=validationFailed reason=missingIat` | The token has no `iat` and `requireIat` is on. |
| `[JWT] action=validationFailed reason=lifetimeExceeded` | The token lives longer than `maxTokenLifetimeSeconds`. Shorten the token lifetime at the IdP. |
| `[JWT] action=validationFailed reason=tokenExpired` | Get a new token. |
| `[RemotingClient] action=clientNotFound reason=caseMismatch` | An OAuth Client matches except for letter case. Client ids, and the path part of the issuer, must match the token's exact case. |

When no OAuth Client matches and there is no `caseMismatch` line, compare the token's `iss` and client id with the **Allowed Issuer** and **OAuth Client Ids** of your clients, and check that the client is enabled and not expired.

## Related topics

- [Remoting Clients](remoting-clients.md): the OAuth Client item and its fields
- [Remoting Policies](remoting-policies.md): what a client is allowed to run
- [Remoting](../remoting.md): `New-ScriptSession`, `Invoke-RemoteScript` and the other remoting methods
- [Logging and Monitoring](logging-and-monitoring.md): the SPE log and its categories
