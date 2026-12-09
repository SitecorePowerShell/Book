# Adopting Remoting Policies

{% hint style="info" %}
Introduced in SPE 9.0.
{% endhint %}

This guide moves an existing SPE installation's remote callers onto [Remoting Clients](remoting-clients.md) and [Remoting Policies](remoting-policies.md), one caller at a time, without breaking the ones you haven't moved yet.

## Nothing changes when you upgrade

Remoting Policies apply only to requests that authenticate as a Remoting Client, and a new installation has none. After you upgrade to SPE 9.0:

- Scripts sent with a username and password, or with a token signed by the config-level `<sharedSecret>`, keep working as before, unrestricted and in Full Language.
- No language mode changes and no commands are blocked until you create a client and give it a policy.
- Moving callers over is up to you, and you can do it one consumer at a time.

| | Before 9.0 | 9.0, caller not moved | 9.0, caller on a Remoting Client |
| :--- | :--- | :--- | :--- |
| Signs in with | Username and password, or the config-level shared secret | The same | The client's Access Key Id and Shared Secret, or an OAuth token |
| Runs as | The user it names | The user it names | The client's **Impersonated User** |
| Language mode | Full Language | Full Language | The policy's language mode |
| Commands | All | All | The policy's **Allowed Commands** (in Constrained Language) |
| Web API scripts | All | All | The policy's **Approved Scripts** |
| Throttling | None | None | The client's request limit, if set |

## Step 1: Find your remote callers

Every authenticated request to the remoting handler (`RemoteScriptCall.ashx`, which serves remoting, the file and media services and the Web API) writes an `authenticated` line to the SPE log, with an `authKind` that says how the caller signed in:

```text
AUDIT (sitecore\admin) [Remoting] action=authenticated service=remoting endpoint=script ip=10.0.0.27 user=sitecore\admin authKind=configSecret remotingClient=<config> remotingClientKid=<none> clientId=<none> sessionId=b0016c63-096a-433f-8650-a471ecb8e114 rid=8048177a
```

Only `authKind=sharedSecretClient` and `authKind=oauthClient` requests are limited by a policy. Every other value (`configSecret`, `basic`, `queryString` or `session`) runs unrestricted. List those requests with their IP and user to see who still needs to move:

```powershell
Get-Content "$SitecoreLogFolder\SPE.log.*.txt" |
    Where-Object { $_ -match 'action=authenticated .*authKind=(?!sharedSecretClient|oauthClient)' } |
    ForEach-Object {
        [pscustomobject]@{
            Ip       = $(if ($_ -match ' ip=(\S+)') { $Matches[1] })
            User     = $(if ($_ -match ' user=(\S+)') { $Matches[1] })
            AuthKind = $(if ($_ -match ' authKind=(\S+)') { $Matches[1] })
            Service  = $(if ($_ -match ' service=(\S+)') { $Matches[1] })
        }
    } |
    Sort-Object Ip, User, AuthKind, Service -Unique
```

Callers of the older SOAP service (`RemoteAutomation.asmx`) don't write an `authenticated` line. They write a `[Remoting(SOAP)] action=loginSuccess user=…` line instead, and they always run unrestricted. List them too:

```powershell
Get-Content "$SitecoreLogFolder\SPE.log.*.txt" |
    Where-Object { $_ -match '\[Remoting\(SOAP\)\] action=loginSuccess' } |
    ForEach-Object { if ($_ -match ' user=(\S+)') { $Matches[1] } } |
    Sort-Object -Unique
```

If you set `Spe.LogFormat` to `json`, the same fields appear as JSON properties (see [Logging and Monitoring](logging-and-monitoring.md)). Run the check over a period that covers your scheduled jobs, so callers that run weekly or monthly show up too.

For each caller, note the scripts it sends: you need them in the next step.

## Step 2: Build and test a policy in the ISE

Create a [Remoting Policy](remoting-policies.md#creating-and-editing-a-policy) for the caller. Start in **Constrained Language** with only the command groups the caller's scripts use.

Then try the caller's scripts in the ISE under that policy before any caller depends on it. On the ISE's **Context** tab, pick the policy from **Policy** in the **Runspace** group, and run the script. The ISE checks the script against **Allowed Commands** and runs it in the policy's language mode, the same as the remoting service would. The test covers commands and language mode only. The script still runs as you, not as the client's Impersonated User, so it can pass in the ISE and then fail later on that user's item security. A command that isn't allowed stops the script before any of it runs, with a message that names the command:

```text
Blocked by policy 'ReadOnly-Reporting': command 'Remove-Item' is not in AllowedCommands.
```

![The ISE with ReadOnly-Reporting selected under Policy: the script is blocked because it calls Remove-Item](../.gitbook/assets/security-remoting-policy-ise-test.png)

For each blocked command, either add it to the policy or rewrite the script without it. Some scripts also fail while running in Constrained Language because they use .NET directly. Common fixes:

- Use `New-PSObject` or `Select-Object` instead of `[PSCustomObject]@{}` when a script builds output objects.
- Use cmdlets such as `Get-Content` instead of .NET calls such as `[System.IO.File]::ReadAllText()`.
- If a script really needs .NET and you trust its caller, give that caller a Full Language policy. Full Language ignores **Allowed Commands**, so keep such policies for callers you would trust with any code on the server.

{% hint style="info" %}
Running a script with the debugger in the ISE skips the policy check, so that breakpoints work. Test policies with a normal run.
{% endhint %}

## Step 3: Move each caller to a Remoting Client

For each caller:

1. Create a dedicated Sitecore user for it, enabled, with item access only to the content it works with. A disabled user can't be impersonated, and every request then fails with 401.
2. Add that user, or a role it belongs to, to the `<authorization>` list of each service the caller uses (see [Web Services](web-services.md)).
3. Create a [Shared Secret Client](remoting-clients.md#step-by-step-a-shared-secret-client) with that user as its **Impersonated User** and the policy from step 2.
4. Change the caller to connect with the client's Access Key Id and Shared Secret:

   ```powershell
   # Before
   $session = New-ScriptSession -Username "sitecore\reporting" -SharedSecret $env:SPE_SHARED_SECRET -ConnectionUri $uri

   # After
   $session = New-ScriptSession -AccessKeyId $env:SPE_ACCESS_KEY_ID -SharedSecret $env:SPE_CLIENT_SECRET -ConnectionUri $uri
   ```

5. Check the SPE log: the caller's `authenticated` lines now show `authKind=sharedSecretClient` and its `remotingClientKid`.

A caller that already signs in through an identity provider can use an [OAuth Client](remoting-clients.md#oauth-client) instead (see [OAuth Bearer Authentication](oauth-bearer.md)).

## Step 4: Retire unrestricted access

When both step 1 checks come back empty (no unrestricted `authenticated` lines and no SOAP logins):

1. **Remove the config-level secret.** Empty the `<sharedSecret>` element in your `Spe.config` patch, or remove the patch that sets it. Tokens without an Access Key Id are then rejected, while Shared Secret Clients keep working because each signs with its own secret.
2. **Refuse credentials in the URL.** Set `Spe.Remoting.AllowQueryStringCredentials` to `false`. Query-string credentials end up in IIS logs, browser history and proxy logs.
3. **Narrow `<authorization>`.** Limit each service's list to the Impersonated Users of your Remoting Clients, or a role that only they belong to. Give those users long random passwords that nobody uses, so they can't sign in with a username and password themselves.

```xml
<configuration xmlns:patch="http://www.sitecore.net/xmlconfig/">
  <sitecore>
    <settings>
      <setting name="Spe.Remoting.AllowQueryStringCredentials">
        <patch:attribute name="value">false</patch:attribute>
      </setting>
    </settings>
  </sitecore>
</configuration>
```

Keep running the step 1 checks after this: any `authKind=basic` or SOAP `loginSuccess` lines that remain are accounts on the `<authorization>` lists that still sign in with a password.

## Troubleshooting

### 401 after moving a caller

- Check the `X-Spe-AuthFailureReason` response header: `expired`, `disabled` or `invalid` (wrong Access Key Id or secret).
- With no `X-Spe-AuthFailureReason` and an `action=authRequired` line in the SPE log, the client's **Impersonated User** is a disabled Sitecore account. Enable it.
- With `action=userUnauthorized` in the log, the Impersonated User isn't on the service's `<authorization>` list.

### 403 after moving a caller

- `X-Spe-Restriction: policy-blocked`: the script calls a command the policy doesn't allow. The SPE log's `scriptRejectedByPolicy` line names it. Test the script in the ISE under the same policy (step 2).
- No `X-Spe-Restriction` header: the client has no policy or no Impersonated User, or a Web API script isn't in the policy's **Approved Scripts**. See [Common mistakes](remoting-policies.md#common-mistakes).

### A script runs but fails partway

The script uses something Constrained Language blocks, usually a .NET type or method. The error is in the response (in full only with detailed errors on). In the SPE log it is a `WARN` line without a `rid`: find the request's lines by `rid`, then read the lines after them that start with the same thread id. Rewrite that part with cmdlets, or move the caller to a Full Language policy if you trust it.

### 429 Too Many Requests

The client's request limit was exceeded. Raise **Request Limit** or **Throttle Window** on the client, or set **Throttle Action** to `Bypass` to log the excess instead of blocking it while you tune the limit. See [Throttling](remoting-clients.md#throttling).

## Related topics

- [Remoting Policies](remoting-policies.md): what a policy controls
- [Remoting Clients](remoting-clients.md): creating clients and connecting with them
- [Web Services](web-services.md): enabling services and their `<authorization>` lists
- [Logging and Monitoring](logging-and-monitoring.md): the SPE log format
- [Remoting](../remoting.md): the remoting module, response headers and errors
