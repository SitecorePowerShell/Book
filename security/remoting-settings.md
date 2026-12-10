# Remoting Server Settings

{% hint style="info" %}
Introduced in SPE 9.0.
{% endhint %}

These settings in `App_Config/Include/Spe/Spe.config` control how the remoting service treats requests, whichever way the caller authenticates. Change them with a patch file, never in `Spe.config` itself. SPE reads them when Sitecore starts, so a change takes effect after the application pool recycles. Saving a patch file in `App_Config` recycles it.

| Setting | Default | Controls |
| :--- | :--- | :--- |
| `Spe.Remoting.UseForwardedHeaders` | `true` | Whether SPE trusts the `X-Forwarded-Proto` and `X-Forwarded-For` headers set by a proxy. |
| `Spe.Remoting.AllowedFileRoots` | empty | Folders that the file services may use for a request with a full path. |
| `Spe.Remoting.DetailedErrors` | `false` | How much an error response tells the caller. |
| `Spe.Remoting.AllowQueryStringCredentials` | `true` | Whether a username and password in the URL are accepted. |
| `Spe.Remoting.MaxScriptBodySize` | `16MB` | The largest script, with its arguments, that the remoting service accepts. |

The [shared secret provider](#token-validation-for-shared-secrets) has its own settings for token lifetime and the `iat` claim.

This patch applies the values recommended for a server that clients reach directly, with no reverse proxy in front of it. Leave out the settings that don't apply to you, and read each section below before you use it. `requireIat` rejects tokens from the SPE 8.x remoting module, so upgrade callers first.

```xml
<configuration xmlns:patch="http://www.sitecore.net/xmlconfig/">
  <sitecore>
    <settings>
      <setting name="Spe.Remoting.UseForwardedHeaders">
        <patch:attribute name="value">false</patch:attribute>
      </setting>
      <setting name="Spe.Remoting.AllowQueryStringCredentials">
        <patch:attribute name="value">false</patch:attribute>
      </setting>
    </settings>
    <powershell>
      <authenticationProvider>
        <requireIat>true</requireIat>
        <maxTokenLifetimeSeconds>300</maxTokenLifetimeSeconds>
      </authenticationProvider>
    </powershell>
  </sitecore>
</configuration>
```

## Forwarded headers

`Spe.Remoting.UseForwardedHeaders` decides whether SPE believes the headers that a reverse proxy or load balancer adds to a request:

- **`X-Forwarded-Proto`.** A service with `requireSecureConnection="true"` accepts a plain HTTP request when this header is `https`, because the proxy ended TLS before passing the request on.
- **`X-Forwarded-For`.** SPE logs the first address in the header as the caller's `ip`, if it is a valid IP address. Otherwise it logs the address the connection came from.

The default, `true`, keeps the behaviour of SPE 8.x. It suits a server behind a proxy that sets both headers. On a server that clients reach directly, a caller can send these headers themselves: a fake `X-Forwarded-Proto: https` gets past `requireSecureConnection` over plain HTTP, and a fake `X-Forwarded-For` hides the caller's address in the log. Set it to `false` there:

```xml
<setting name="Spe.Remoting.UseForwardedHeaders">
  <patch:attribute name="value">false</patch:attribute>
</setting>
```

With `false` behind a proxy that ends TLS, every service with `requireSecureConnection="true"` returns 403 as if it were disabled (`The <service> service is disabled.`, logged as `action=serviceDisabled`), and the log records the proxy's address for every request.

{% hint style="warning" %}
The default is planned to change to `false` in SPE 10.0. If your server is behind a proxy, set the value to `true` in a patch now so that the upgrade doesn't change it.
{% endhint %}

## Allowed file roots

The file services (`fileDownload` and `fileUpload`) find a file in one of two ways:

- **A root and a relative path.** `Receive-RemoteItem -RootPath Data -Path "logs\log.txt"` reads from the Sitecore data folder. The roots are `App`, `Data`, `Debug`, `Layout`, `Log`, `Media`, `Package`, `Serialization` and `Temp`. A path that leaves its root, such as `..\..\Windows\win.ini`, is refused.
- **A full path and no root.** `Receive-RemoteItem -Path "C:\Exports\report.csv"`. SPE serves it only if it is inside one of the folders in `Spe.Remoting.AllowedFileRoots`.

The setting is empty by default, so every full path is refused. List the folders to allow, separated by `|`. Network paths (`\\server\share`) work, and a path without a drive letter, such as `/App_Data`, is read from the website root:

```xml
<setting name="Spe.Remoting.AllowedFileRoots">
  <patch:attribute name="value">D:\Exports|\\fileserver\sitecore-drop</patch:attribute>
</setting>
```

A refused request returns 403 with `Path is not allowed.`, and the SPE log records an `action=fileAccessDenied` line. Its `reason` is `unknownOrigin` for a full path when no folders are allowed, or for a root that doesn't exist; `outsideRoot` for a path that leaves its root or is outside every allowed folder; and `invalidPath` for a path SPE can't read. A folder in the setting that isn't a valid path is skipped, with a warning in the log at startup.

`Send-RemoteItem` follows the same rules for its destination.

## Detailed errors

`Spe.Remoting.DetailedErrors` is `false` by default: error responses give the caller the kind of error and a request id, and the details go to the SPE log. Set it to `true` in development to see full error messages, stack traces and the command a [Remoting Policy](remoting-policies.md) blocked. See [Structured Errors](../remoting.md#structured-errors) for what each mode returns.

```xml
<setting name="Spe.Remoting.DetailedErrors">
  <patch:attribute name="value">true</patch:attribute>
</setting>
```

{% hint style="danger" %}
Don't turn on detailed errors on a server that untrusted callers can reach. The responses show file paths, script text, and the command a Remoting Policy blocked along with the policy's name.
{% endhint %}

## Credentials in the URL

Older clients sent a username and password in the query string (`?user=...&password=...`). Credentials in a URL end up in IIS logs, browser history and proxy logs. SPE still accepts them by default and writes an `action=deprecatedAuth` warning to the SPE log for each such request.

Set `Spe.Remoting.AllowQueryStringCredentials` to `false` to refuse them. The request then returns 401, even if the credentials are correct, and the log records `action=credentialRejected`.

```xml
<setting name="Spe.Remoting.AllowQueryStringCredentials">
  <patch:attribute name="value">false</patch:attribute>
</setting>
```

The SPE remoting module, 8.x included, sends credentials in the `Authorization` header, so it isn't affected. Before you turn this off, search the SPE log for `deprecatedAuth` to find callers that still use the URL. [Adopting Remoting Policies](remoting-policy-rollout.md#step-4-retire-unrestricted-access) turns it off as part of retiring unrestricted access.

## Script size limit

`Spe.Remoting.MaxScriptBodySize` limits the size of a script and its arguments sent to the remoting service (`/-/script/script/`). For a compressed request, the limit applies to the size after decompression, so a small compressed request can't expand into a very large one. Use a size such as `512KB` or `16MB`. A value that SPE can't read is replaced by `16MB`, with a warning in the log.

```xml
<setting name="Spe.Remoting.MaxScriptBodySize">
  <patch:attribute name="value">4MB</patch:attribute>
</setting>
```

A larger script returns 413, and the SPE log records `action=scriptRejected reason=bodyTooLarge` unless the Remoting Policy's **Audit Level** is below `Standard`. The response says `The request body could not be processed.`, or names the limit in bytes when detailed errors are on.

## Token validation for shared secrets

The `<authenticationProvider>` element in `Spe.config` checks every token signed with a shared secret: tokens from [Shared Secret Clients](remoting-clients.md) and tokens signed with the config-level `<sharedSecret>`. Three settings decide how strict it is:

| Setting | `Spe.config` sets | If the element is missing | Description |
| :--- | :--- | :--- | :--- |
| `requireIat` | `false` | `true` | Rejects a token without an `iat` (issued at) claim. |
| `maxTokenLifetimeSeconds` | (commented out) | `0` | Rejects a token whose `exp` minus `iat` is longer than this. `0` turns the check off. |
| `clockSkewSeconds` | (commented out) | `30` | How far into the future `nbf` and `iat` may be, to allow for clocks that differ between machines. |

The checks:

- A token whose `iat` or `nbf` is more than `clockSkewSeconds` in the future is rejected (`reason=issuedInFuture` or `reason=notYetValid` in the log). The clock skew doesn't apply to `exp`: an expired token is rejected at once.
- With `requireIat` on, a token without `iat` is rejected (`reason=missingIatClaim`).
- With `maxTokenLifetimeSeconds` set, a token that lives longer is rejected (`reason=lifetimeExceeded`). A token without `iat` can't be measured: it is let through, with one warning in the log until the next restart, unless `requireIat` is also on.

`Spe.config` turns `requireIat` off so that clients that don't send `iat` keep working after an upgrade. The SPE 9.0 remoting module sends `iat` and asks for a new 30-second token for every request, so it works with all three checks. The 8.x module and its `New-Jwt` don't send `iat`: upgrade every caller's copy of the module before you turn `requireIat` on. To harden the provider, turn `requireIat` on and set a lifetime limit:

```xml
<configuration xmlns:patch="http://www.sitecore.net/xmlconfig/">
  <sitecore>
    <powershell>
      <authenticationProvider>
        <requireIat>true</requireIat>
        <maxTokenLifetimeSeconds>300</maxTokenLifetimeSeconds>
      </authenticationProvider>
    </powershell>
  </sitecore>
</configuration>
```

A rejected token returns 401. Third-party clients that build their own tokens must send `iat`, and `New-Jwt` adds it unless you pass `-NoIssuedAt`.

The [OAuth bearer provider](oauth-bearer.md#settings) has settings with the same names but stricter defaults: `requireIat` on and a lifetime limit of 3600 seconds.

## Related topics

- [Remoting](../remoting.md), including [what changed for callers upgrading from SPE 8.x](../remoting.md#upgrading-from-spe-8)
- [Web Services](web-services.md) for enabling services and `requireSecureConnection`
- [Logging and Monitoring](logging-and-monitoring.md) for reading the SPE log
