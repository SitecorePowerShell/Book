# Remoting Clients

{% hint style="info" %}
Introduced in SPE 9.0.
{% endhint %}

A Remoting Client is a credential for one remote consumer: a reporting job, a CI pipeline, or an MCP server. Each client says who the caller runs as, which [Remoting Policy](remoting-policies.md) limits what it can do, and how many requests it may make. Give every consumer its own client so you can throttle, expire or revoke it without touching anyone else.

SPE ships two kinds of client:

| Client | The caller authenticates with |
| :--- | :--- |
| **Shared Secret Client** | A JWT that the SPE remoting module signs with a shared secret (HMAC). The token carries the client's **Access Key Id** so SPE can find the item. |
| **OAuth Client** | A bearer token issued by an identity provider, such as Sitecore Identity Server, Auth0, Entra ID or Keycloak. |

{% hint style="warning" %}
**A client without a Remoting Policy can't run any script.** The caller authenticates, then every script request returns 403. A policy limits scripts only; the file, media and item source services are limited by `Spe.config` and the Impersonated User's item security. Requests that don't match any Remoting Client (username and password, or the config-level shared secret without an Access Key Id) bypass policies entirely and run unrestricted. See [Remoting Policies](remoting-policies.md).
{% endhint %}

## Where clients live

```text
/sitecore/system/Modules/PowerShell/Settings/Access/Remoting Clients/
```

Right-click the `Remoting Clients` folder and choose **Insert > Shared Secret Client** or **Insert > OAuth Client**, or use the **Insert** gallery on the **Home** ribbon. Right-click an existing client and choose **Edit Remoting Client** to change it. Use **Insert > Remoting Clients Folder** to group clients.

Keep client names unique across the whole `Remoting Clients` tree, subfolders included. SPE tracks request limits by client name, so two clients with the same name share one throttle count.

![The Insert gallery on the Home ribbon for the Remoting Clients folder: OAuth Client, Shared Secret Client and Remoting Clients Folder](../.gitbook/assets/security-remoting-access-insert-options.png)

{% hint style="info" %}
`Settings/Access` is protected by the **ItemSave** [session elevation](session-elevation.md) gate. Content Editor hides the client fields and asks you to elevate before you can create, view or save a client.
{% endhint %}

## Fields every client has

| Field | Description |
| :--- | :--- |
| **Enabled** | Labeled **Enable the Remoting Client** in the Content Editor. Unchecked: requests using this client are rejected with 401. Use it to revoke access without deleting the item. |
| **Expires** | Optional. After this date and time, requests using this client are rejected with 401. Leave empty for no expiry. |
| **Impersonated User** | Required. The Sitecore user that scripts run as, for example `sitecore\spe-reporting`. The user's item security applies, so a script can only read and change what this user can. A client without one returns 403. The account must be enabled: if it is disabled, every request returns 401 without an `X-Spe-AuthFailureReason` header. |
| **Remoting Policy** | Required. The [Remoting Policy](remoting-policies.md) that limits the caller. |
| **Request Limit** | Optional. The number of requests allowed in one throttle window. |
| **Throttle Window** | Optional. The window length in seconds. Throttling is on only when both **Request Limit** and **Throttle Window** are set. |
| **Throttle Action** | `Block` (default) rejects requests over the limit with 429. `Bypass` lets them through and logs that the limit was exceeded. |

{% hint style="info" %}
For the **Impersonated User**, create a dedicated user with only the item access the consumer needs. Avoid `sitecore\admin`. Sitecore item security on this user is the way to keep a remote caller out of parts of the content tree.
{% endhint %}

## Shared Secret Client

![A Shared Secret Client named Reporting-Dashboard, with its Access Key Id, Impersonated User and Remoting Policy](../.gitbook/assets/security-remoting-shared-secret-client.png)

| Field | Description |
| :--- | :--- |
| **Access Key Id** | Required and unique. The insert dialog generates one in the form `spe_` followed by 24 hex characters. The remoting module sends it in the token's `kid` header so SPE can find the client. |
| **Shared Secret** | Required. The key used to sign tokens. At least 32 characters for HS256, 48 for HS384 and 64 for HS512. The insert dialog generates a 64-character hex secret. |

The **Authentication** tab of the insert dialog shows the generated Access Key Id and Shared Secret. You can change the Access Key Id before you create the client. **Copy both before you click Create:** the edit dialog doesn't show the secret again. To replace a secret, open **Edit Remoting Client** and choose to rotate it. The new value is shown once after you save.

![The Authentication tab of Create Shared Secret Client, with the generated Access Key Id and Shared Secret](../.gitbook/assets/security-remoting-shared-secret-dialog.png)

{% hint style="warning" %}
The Content Editor shows the **Shared Secret** field in plain text to anyone who opens the item in an elevated session. Keep the **ItemSave** [session elevation](session-elevation.md) token at `Password` (the default) in every shared environment, and restrict read access to `Settings/Access`.
{% endhint %}

### Step by step: a Shared Secret Client

1. Create the [Remoting Policy](remoting-policies.md#step-by-step-a-read-only-reporting-policy) the consumer needs, if it doesn't exist yet.
2. In the Content Editor, go to `/sitecore/system/Modules/PowerShell/Settings/Access/Remoting Clients/` and elevate the session when prompted.
3. Right-click **Remoting Clients** and choose **Insert > Shared Secret Client**.
4. On the **Status** tab, name the client after the consumer, for example `Reporting-Dashboard`, and check **Enabled**. It is unchecked by default.
5. On the **Authentication** tab, copy the generated **Access Key Id** and **Shared Secret**.
6. On the **Runtime** tab, pick the **Impersonated User** and the **Remoting Policy**. Optionally set an expiry date.
7. Optionally, on the **Throttling** tab, set a request limit, a window and an action.
8. Click **Create**, then give the Access Key Id and Shared Secret to the consumer through a secure channel.

### Connecting with a Shared Secret Client

Pass the Access Key Id and the secret to `New-ScriptSession`. No username is needed: the script runs as the client's **Impersonated User**.

```powershell
Import-Module -Name SPE

$session = New-ScriptSession -ConnectionUri "https://spe.dev.local" `
    -AccessKeyId "spe_a3f7b2c891d4e6f0a1b2c3d4" `
    -SharedSecret $env:SPE_SHARED_SECRET

Invoke-RemoteScript -Session $session -ScriptBlock {
    Get-ChildItem -Path "master:\content\Home" | Select-Object Name, TemplateName
}

Stop-ScriptSession -Session $session
```

Use `-Algorithm HS384` or `-Algorithm HS512` with a secret long enough for that algorithm. The default is HS256.

## OAuth Client

An OAuth Client accepts bearer tokens from an identity provider instead of a shared secret. SPE validates the token's signature with the provider's OAuth bearer settings, then matches the token to a client by its issuer and client id.

![An OAuth Client with its Allowed Issuer and OAuth Client Ids](../.gitbook/assets/security-remoting-oauth-client.png)

| Field | Description |
| :--- | :--- |
| **Allowed Issuer** | Required. The token's `iss` claim must match this value, typically your identity provider's issuer URL, for example `https://idp.example.com`. |
| **OAuth Client Ids** | Required. Permitted caller client ids, one per line. SPE reads the token's `client_id` claim first, then `azp` (Auth0, Entra ID v2.0, Google), `appid` (Entra ID v1.0) and `cid` (Okta). |

Both values must match the token exactly, apart from letter case in the issuer's scheme and host and a slash at the end of the issuer. Decode a token with `ConvertFrom-JwtPayload` to see them.

An OAuth Client also needs the OAuth bearer provider turned on in `Spe.OAuthBearer.config`, which ships as `Spe.OAuthBearer.config.example`, with the same issuer in its `<allowedIssuers>`. The callers pass the token they got from the identity provider:

```powershell
$session = New-ScriptSession -ConnectionUri "https://spe.dev.local" -AccessToken $token
```

For the provider settings, a step-by-step setup with Sitecore Identity Server or Auth0, and troubleshooting, see [OAuth Bearer Authentication](oauth-bearer.md).

## Checks when a client is saved

SPE refuses to save a client that would make authentication ambiguous or too broad:

- A Shared Secret Client whose **Access Key Id** is already used by another client in the same folder or its subfolders.
- An OAuth Client whose **OAuth Client Ids** contains a wildcard (`*` or `?`), an id shorter than 8 characters, or a placeholder word such as `administrator` or `undefined`.
- An OAuth Client that claims an issuer and client id pair already registered to another OAuth Client in the same folder or its subfolders.

The Content Editor shows the reason and the item is not saved. The duplicate checks don't look across sibling folders; a duplicate there only produces a warning in the log when SPE loads the clients.

## Throttling

When a client has throttling on (both **Request Limit** and **Throttle Window** set), remoting responses include:

| Header | Description |
| :--- | :--- |
| `X-RateLimit-Limit` | The request limit for the window. |
| `X-RateLimit-Remaining` | Requests left in the current window. |
| `X-RateLimit-Reset` | When the window resets, as a Unix timestamp. |
| `Retry-After` | Seconds to wait, on a 429 response. |

`Invoke-RemoteScript` retries a 429 and waits for `Retry-After` only when you pass `-MaxRetries`. The default is no retry. Retried scripts can run twice, so make them safe to repeat.

## Authentication failures

A rejected Shared Secret Client returns 401 with an `X-Spe-AuthFailureReason` header: `expired`, `disabled` or `invalid`. `invalid` covers an unknown Access Key Id and a wrong signature.

An OAuth token that is valid but matches no enabled, unexpired OAuth Client returns 401 with `invalid`: a disabled or expired OAuth Client doesn't report `disabled` or `expired`. See [OAuth Bearer Authentication](oauth-bearer.md#troubleshooting).

If duplicates get in another way, for example in sibling folders or through serialized items, SPE logs a warning when it loads the clients. It also warns about an enabled client with no **Impersonated User**, and a client whose **Remoting Policy** item was deleted. A client pointing at a deleted policy gets a deny-all policy until you fix the field.

## Caching

SPE caches Remoting Clients and Remoting Policies for `Spe.AuthorizationCacheExpirationSecs` seconds (10 by default). Saving a Remoting Client or Remoting Policy clears the cache at once. Deleting one takes effect only when the cache expires, so to revoke a client immediately, uncheck **Enabled** and save it.

## Security considerations

- **One client per consumer.** Revoking or throttling one integration should not affect another.
- **Least privilege twice over.** Limit commands with the Remoting Policy and content access with the Impersonated User's item security.
- **Set an expiry** for temporary access, such as a contractor or a migration job.
- **Throttle external consumers** to protect the instance from runaway loops.
- **Keep secrets out of scripts.** Read them from environment variables or a secret store, as in the example above.

## Related topics

- [Remoting Policies](remoting-policies.md): what a client is allowed to run
- [Remoting](../remoting.md): the remoting module and its cmdlets
- [Web Services](web-services.md): enabling the remoting service
- [Session Elevation](session-elevation.md): the ItemSave gate that protects `Settings/Access`
