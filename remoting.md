# Remoting

There are a number of use cases where you need to remotely run scripts within SPE. Here we will try to cover a few of those use cases.

## Remoting Automation Service

We have provided a handy way of executing scripts via web service using the Remoting Automation Service.

### Remoting Module Setup

The setup of the module only requires a few steps: 1. In the Sitecore instance install the Sitecore module package. 2. On the local desktop or server install the SPE Remoting module.

* After downloading you may need to _unblock_ the file by right-clicking the zip and unblocking.
* Ensure that you have run `Set-ExecutionPolicy RemoteSigned` in order for the SPE Remoting module will run. This typically requires elevated privileges.
  1. Enable the _remoting_ service through a configuration patch. See the [Security](security/) page for more details.
  2. Grant the _remoting_ service user account through a configuration patch and granting acess to the appropriate role. See the [Security](security/) page for more details.

Every command in the module, with its parameters and examples, is listed in the [Remoting appendix](appendix/remoting/README.md).

![SPE Remoting Module](https://img.youtube.com/vi/fGvT8eDdWrg/0.jpg)

[Click for a demo](https://www.youtube.com/watch?v=fGvT8eDdWrg)

The remoting services use a combination of a SOAP service \(ASMX\) and HttpHandler \(ASHX\). Remoting features are disabled by default and should be configured as needed as can be seen in the [security section here](security/). The SOAP service may require additional Windows authentication using the `-Credential` parameter which is common when logged into a Windows Active Directory domain.

### Authentication

{% hint style="info" %}
Introduced in SPE 9.0.
{% endhint %}

A remoting request authenticates in one of the following ways. Only the first two, the Remoting Clients, are limited by a [Remoting Policy](security/remoting-policies.md).

| Method | Configured in | What limits the caller |
| :--- | :--- | :--- |
| **Shared Secret Client** (recommended) | A [Remoting Client](security/remoting-clients.md) item | The client's Remoting Policy, Impersonated User and throttle settings. |
| **OAuth Client** | A [Remoting Client](security/remoting-clients.md#oauth-client) item and the [OAuth bearer provider](security/oauth-bearer.md) | The same as a Shared Secret Client. |
| **Config-level shared secret** | `<sharedSecret>` in `Spe.config` | Nothing beyond the user's own Sitecore permissions. Scripts run unrestricted in Full Language. |
| **Username and password** | A Sitecore user | Nothing beyond the user's own Sitecore permissions. Scripts run unrestricted in Full Language. |
| **An existing Sitecore session** | A signed-in user's session cookie, for example a Web API call from a browser | Nothing beyond the user's own Sitecore permissions. Scripts run unrestricted in Full Language. |

{% hint style="warning" %}
**Give each remote consumer its own Remoting Client.** A request that doesn't match a Remoting Client runs unrestricted, whatever the account. Keep the config-level secret and username and password for trusted automation only. To move existing callers over, see [Adopting Remoting Policies](security/remoting-policy-rollout.md).
{% endhint %}

#### Shared Secret Client (recommended)

A Shared Secret Client is an item under `/sitecore/system/Modules/PowerShell/Settings/Access/Remoting Clients/` with its own **Access Key Id** and **Shared Secret**. Pass both to `New-ScriptSession`. No username is needed: the script runs as the client's **Impersonated User**, limited by the client's **Remoting Policy**.

```powershell
Import-Module -Name SPE
$session = New-ScriptSession -ConnectionUri "https://remotesitecore" `
    -AccessKeyId "spe_a3f7b2c891d4e6f0a1b2c3d4" `
    -SharedSecret $env:SPE_SHARED_SECRET
Invoke-RemoteScript -Session $session -ScriptBlock { Get-Item -Path "master:\content\Home" | Select-Object Name }
Stop-ScriptSession -Session $session
```

See [Remoting Clients](security/remoting-clients.md) to create one, and [Remoting Policies](security/remoting-policies.md) for what it may run. A client can also be throttled. Its responses then carry `X-RateLimit-*` headers, and a caller over the limit gets 429 (see [Throttling](security/remoting-clients.md#throttling)).

#### OAuth Client

An OAuth Client accepts an access token from an identity provider, such as Sitecore Identity Server or Auth0, instead of a shared secret. Get the token from the provider and pass it with `-AccessToken`:

```powershell
$session = New-ScriptSession -ConnectionUri "https://remotesitecore" -AccessToken $token
```

The module sends the token unchanged and doesn't refresh it: when it expires, get a new token and create a new session. To set up the provider and the client, see [OAuth Bearer Authentication](security/oauth-bearer.md).

#### Config-level shared secret

The original method: one secret in the `<sharedSecret>` element of `Spe.config`, shared by every caller, with the username sent in the token. It ships commented out. A token signed with it carries no Access Key Id, so no Remoting Client or policy applies.

```powershell
$session = New-ScriptSession -Username admin -SharedSecret $env:SPE_SHARED_SECRET -ConnectionUri "https://remotesitecore"
```

#### JWT Improvements

SPE 9.0 includes several JWT enhancements:

- **HS384 and HS512 support** — pass `-Algorithm HS384` or `-Algorithm HS512` to `New-ScriptSession` along with the shared secret. The default is `HS256`. The secret must be at least 32 characters for HS256, 48 for HS384 and 64 for HS512.
- **`iat`/`nbf` claim validation** — tokens are validated for issued-at and not-before claims
- **`iat` by default** — `New-Jwt` now adds an `iat` claim. Pass `-NoIssuedAt` to `New-Jwt` when a third-party receiver rejects tokens that carry `iat`. `New-ScriptSession` always sends it.
- **Configurable token lifetime** — limit how long a token may live, and require `iat`, with the shared secret provider's [token validation settings](security/remoting-settings.md#token-validation-for-shared-secrets)
- **Proper HTTP status codes** — authentication failures now return HTTP 401 instead of 500, making it easier to distinguish auth problems from server errors

#### Reading a token

`ConvertFrom-JwtHeader` and `ConvertFrom-JwtPayload` decode a token so you can compare its algorithm, issuer, audience and client id with the server's settings. They don't check the signature or any claim. Use them to diagnose a 401, never to decide whether to trust a token.

```powershell
$token | ConvertFrom-JwtHeader                 # alg, kid, typ
$token | ConvertFrom-JwtPayload                # iss, aud, exp, scope, client_id ...
(ConvertFrom-JwtPayload -Token $token).aud     # one claim
ConvertFrom-JwtPayload -Token $token -Raw      # the JSON text
```

### Windows Authenticated Requests

If you have configured the web services to run under _Windows Authentication_ mode in IIS then you'll need to use the **Credential** parameter for the commands.

You'll definitely know you need it when you receive an error like the following:

```powershell
New-WebServiceProxy : The request failed with HTTP status 401: Unauthorized.
```

**Example:** The following connects Windows PowerShell ISE to a remote Sitecore instance using Windows credentials and executes the provided script.

```powershell
Import-Module -Name SPE
$credential = Get-Credential
$session = New-ScriptSession -Username admin -Password b -ConnectionUri https://remotesitecore -Credential $credential
Invoke-RemoteScript -Session $session -ScriptBlock { Get-User -id admin }
Stop-ScriptSession -Session $session

# Name                     Domain       IsAdministrator IsAuthenticated
# ----                     ------       --------------- ---------------
# sitecore\admin           sitecore     True            False
```

**Example:** The following connects to several remote instances of Sitecore and returns the server name.

```powershell
# If you need to connect to more than one instance of Sitecore add it to the list.
$instanceUrls = @("https://remotesitecore","https://remotesitecore2")
$session = New-ScriptSession -Username admin -Password b -ConnectionUri $instanceUrls
Invoke-RemoteScript -Session $session -ScriptBlock { $env:computername }
Stop-ScriptSession -Session $session
```

### File and Media Service

We have provided a service for downloading all files and media items from the server. This disabled by default and can be enabled using a patch file. See the [Security](security/) page for more details about the services available and how to configure.

**Example:** The following downloads a single file from the _Package_ directory.

```powershell
Import-Module -Name SPE
$session = New-ScriptSession -Username admin -Password b -ConnectionUri https://remotesitecore
Receive-RemoteItem -Session $session -Path "default.js" -RootPath App -Destination "C:\Files\"
Stop-ScriptSession -Session $session
```

**Example:** The following downloads a single media item from the library.

```powershell
Import-Module -Name SPE
$session = New-ScriptSession -Username admin -Password b -ConnectionUri https://remotesitecore
Receive-RemoteItem -Session $session -Path "/Default Website/cover" -Destination "C:\Images\" -Database master
Stop-ScriptSession -Session $session
```

### Output Formats

{% hint style="info" %}
Introduced in SPE 9.0.
{% endhint %}

The `Invoke-RemoteScript` command supports three output formats through the `-OutputFormat` parameter.

| Format | Description | Use Case |
| :--- | :--- | :--- |
| `CliXml` | Default. Full type-preserving serialization via PowerShell's CliXml. | When you need deserialized PowerShell objects with type information. |
| `Json` | Structured JSON with an `{"output":[], "errors":[]}` envelope. | When performance matters or when consumers expect JSON (APIs, CI/CD). |
| `Raw` | Unstructured `.ToString()` output. | When you only need simple string output. |

JSON serialization is approximately **2.4x faster** than CliXml for large result sets while still preserving structured property data.

**Example:** The following retrieves items using JSON output format.

```powershell
Import-Module -Name SPE
$session = New-ScriptSession -Username admin -Password b -ConnectionUri https://remotesitecore
$response = Invoke-RemoteScript -Session $session -OutputFormat Json -ScriptBlock {
    Get-ChildItem -Path "master:\content\Home" | 
        Select-Object -Property Name, TemplateName, "__Updated"
}
Stop-ScriptSession -Session $session
```

The JSON response envelope separates output from errors:

```json
{
  "output": [
    { "Name": "About", "TemplateName": "Sample Item", "__Updated": "20250401T120000Z" }
  ],
  "errors": []
}
```

{% hint style="info" %}
The `-Raw` switch is equivalent to `-OutputFormat Raw` and continues to work for backwards compatibility.
{% endhint %}

### Structured Errors

{% hint style="info" %}
Introduced in SPE 9.0.
{% endhint %}

By default, errors in JSON responses are returned as flat strings. The `-StructuredErrors` switch on `Invoke-RemoteScript` asks for error objects instead, with the error category and id kept separate so a script can act on them.

{% hint style="warning" %}
Structured errors require `-OutputFormat Json`.
{% endhint %}

How much each error object contains depends on the `Spe.Remoting.DetailedErrors` setting on the server.

**Sanitized (default, `Spe.Remoting.DetailedErrors` is `false`).** The caller learns what kind of error happened, not where or why. The details are written to the SPE log.

| Field | Description |
| :--- | :--- |
| `correlationId` | The request id, also sent as the `X-Spe-Request-Id` response header. See [Troubleshooting](#troubleshooting) to find the error in the SPE log. |
| `errorCategory` | The PowerShell error category, for example `ObjectNotFound`. |
| `fullyQualifiedErrorId` | The error id, for example `ItemNotFound,Microsoft.PowerShell.Commands.GetItemCommand`. |
| `message` | `Script error. See SPE log id=<correlationId>.` for an error the script wrote. A script that fails outright returns HTTP 424 with `Script execution failed. See SPE log id=<correlationId>.`, with the error id `Spe.Remoting.ScriptExecutionFailed` and the category `NotSpecified`. |

```json
{
  "output": [],
  "errors": [
    {
      "correlationId": "84062fb1",
      "errorCategory": "ObjectNotFound",
      "fullyQualifiedErrorId": "ItemNotFound,Microsoft.PowerShell.Commands.GetItemCommand",
      "message": "Script error. See SPE log id=84062fb1."
    }
  ]
}
```

**Detailed (`Spe.Remoting.DetailedErrors` is `true`).** Each object also carries the real message, the exception type, the script stack trace and the invocation details. Turn this on in development environments only: it shows callers file paths and script text from the server.

| Field | Description |
| :--- | :--- |
| `message` | The error message. |
| `exceptionType`, `exceptionMessage` | The .NET exception type and its message. |
| `categoryReason`, `categoryTargetName`, `categoryTargetType` | The rest of the error's category information. |
| `scriptStackTrace` | Where in the script the error happened. |
| `invocationInfo` | An object with `scriptName`, `scriptLineNumber`, `offsetInLine`, `line` and `positionMessage`. |

```json
{
  "output": [],
  "errors": [
    {
      "correlationId": "84062fb1",
      "message": "Cannot find path 'master:\\content\\NonExistent' because it does not exist.",
      "errorCategory": "ObjectNotFound",
      "categoryReason": "IOException",
      "categoryTargetName": "master:\\content\\NonExistent",
      "categoryTargetType": "String",
      "fullyQualifiedErrorId": "ItemNotFound,Microsoft.PowerShell.Commands.GetItemCommand",
      "exceptionType": "System.IO.IOException",
      "exceptionMessage": "Cannot find path 'master:\\content\\NonExistent' because it does not exist.",
      "scriptStackTrace": "at <ScriptBlock>, <No file>: line 1",
      "invocationInfo": {
        "scriptName": "",
        "scriptLineNumber": 1,
        "offsetInLine": 1,
        "line": "Get-Item -Path \"master:\\content\\NonExistent\"",
        "positionMessage": "At line:1 char:1\r\n+ Get-Item -Path \"master:\\content\\NonExistent\"\r\n+ ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~"
      }
    }
  ]
}
```

`Invoke-RemoteScript` doesn't return this JSON. It writes each error to the error stream as a PowerShell error record, with the error's message and category. The record's `FullyQualifiedErrorId` is the server's `fullyQualifiedErrorId` with `,Write-JsonErrors` added to the end. The stack trace and invocation details don't reach the record: to see them, turn on detailed errors and read the raw JSON response. Collect the records with `-ErrorVariable`.

**Example:** The following handles errors from a remote script by category.

```powershell
Import-Module -Name SPE
$session = New-ScriptSession -AccessKeyId $accessKeyId -SharedSecret $env:SPE_SHARED_SECRET -ConnectionUri https://remotesitecore
Invoke-RemoteScript -Session $session -OutputFormat Json -StructuredErrors -ScriptBlock {
    Get-Item -Path "master:\content\NonExistent"
} -ErrorAction SilentlyContinue -ErrorVariable remoteErrors
Stop-ScriptSession -Session $session

foreach ($err in $remoteErrors) {
    # In the default sanitized mode the message is "Script error. See SPE log id=<correlationId>."
    Write-Warning "[$($err.CategoryInfo.Category)] $($err.Exception.Message)"
}
```

### Script Sessions and Web API Tutorial

![SPE Web API](https://img.youtube.com/vi/SmZBGKOryzQ/0.jpg)

[Click for a demo](https://www.youtube.com/watch?v=SmZBGKOryzQ)

## Advanced Script Sessions

Inevitably you will need to have long running processes triggered remotely. In order to support this functionality without encountering a timeout using `Invoke-RemoteScript` you can use the following list of commands.

* `Get-ScriptSession` - Returns details about script sessions.
* `Receive-ScriptSession` - Returns the results of a completed script session.
* `Remove-ScriptSession` - Removes the script session from memory.
* `Start-ScriptSession` - Executes a new script session.
* `Stop-ScriptSession` - Terminates an existing script session.
* `Wait-ScriptSession` - Waits for all the script sessions to complete before continuing.

{% hint style="info" %}
These commands are not only used for remoting, we just thought it made sense to talk about them here.
{% endhint %}

**Example:** The following remotely runs the id of a `ScriptSession` and polls the server until completed.

```powershell
Import-Module -Name SPE
$session = New-ScriptSession -Username admin -Password b -ConnectionUri https://remotesitecore
$jobId = Invoke-RemoteScript -Session $session -ScriptBlock {
        "master", "web" | Get-Database | 
            ForEach-Object { 
                [Sitecore.Globals]::LinkDatabase.Rebuild($_)
            }
} -AsJob
Wait-RemoteScriptSession -Session $session -Id $jobId -Verbose
Stop-ScriptSession -Session $session
```

**Example:** The following remotely runs a script and checks for any output errors. The _LastErrors_ parameter is available for `ScriptSession` objects.

```powershell
$jobId = Invoke-RemoteScript -Session $session -ScriptBlock {
    Get-Session -ParameterDoesNotExist "SomeData"
} -AsJob
# This delay could actually be that you got up to get some coffee or tea.
Start-Sleep -Seconds 2

Invoke-RemoteScript -Session $session -ScriptBlock {
    $ss = Get-ScriptSession -Id $using:JobId
    $ss | Receive-ScriptSession

    if($ss.LastErrors) {
        $ss.LastErrors
    }
}
```

**Example:** The following redirects messages from `Write-Verbose` to the remote session. The data returned will be both `System.String` and `Deserialized.System.Management.Automation.VerboseRecord` so be sure to filter it out when needed. More information about the redirection `4>&1` can be read in [about_Redirection](https://learn.microsoft.com/powershell/module/microsoft.powershell.core/about/about_redirection). For a script started with `-AsJob`, you can receive these messages while it runs instead: see [Live output from a job](#live-output-from-a-job).

```powershell
Invoke-RemoteScript -ScriptBlock {
    Write-Verbose "Hello from the other side" -Verbose 4>&1
    "data"    
    Write-Verbose "Goodbye from the other side" -Verbose 4>&1
} -Session $session
```

**Example:** The following improves upon the previous example.

```powershell
Invoke-RemoteScript -ScriptBlock {
    function Write-Verbose {
        param([string]$Message)
        Microsoft.PowerShell.Utility\Write-Verbose -Message $Message -Verbose 4>&1
    }

    Write-Verbose "Hello from the other side"
    "data"    
    Write-Verbose "Goodbye from the other side"
} -Session $session
```

### Waiting for a job

`Wait-RemoteScriptSession` sends a request to the wait endpoint (`/-/script/wait/`), and the server holds it until the job finishes or `-WaitTimeoutSeconds` pass. The server answers as soon as the job finishes, so the command returns soon after the script ends. When the time runs out, the command sends the next request. It then returns the script's output.

| Parameter | Default | What it does |
| :--- | :--- | :--- |
| `-WaitTimeoutSeconds` | `30` | How long the server holds one request, from 1 to 60 seconds. |
| `-MaxRetries` | `2` | How many times to retry a request that gets 429, 502 or 503, from 0 to 10. |
| `-Delay` | `1` | The seconds between checks on a server older than SPE 9.0, and the base of the pause after a connection error. |

- **Older servers.** A server before SPE 9.0 has no wait endpoint and returns 404. The command then checks the job every `-Delay` seconds with `Invoke-RemoteScript`, as SPE 8.x did.
- **Connection errors.** If a wait request fails to connect, the command tries again after a random pause of up to twice `-Delay` seconds.
- **Unknown jobs.** If the id doesn't match a job, for example because the application pool recycled, the server answers `NotFound`, and the command returns no output and no error. Run it with `-Verbose` to see the status.
- **Request limits.** Each wait request counts once toward a [Remoting Client's](security/remoting-clients.md#throttling) request limit, however long the server holds it.

Sitecore jobs, such as a publish started by the script, aren't script sessions. Wait for those with `Wait-RemoteSitecoreJob`.

### Live output from a job

A script started with `-AsJob` returns its output only when it ends. To see what it is doing while it runs, give `Wait-RemoteScriptSession` a script block for each kind of message you want. The server sends the messages back with the wait requests, usually within a fraction of a second of the script writing them.

```powershell
$jobId = Invoke-RemoteScript -Session $session -ScriptBlock {
    Write-Verbose "Rebuilding the link database" -Verbose
    Write-Progress -Activity "Rebuild" -Status "master" -PercentComplete 50
    "master", "web" | Get-Database | ForEach-Object {
        [Sitecore.Globals]::LinkDatabase.Rebuild($_)
    }
    "Done"
} -AsJob

Wait-RemoteScriptSession -Session $session -Id $jobId `
    -OnVerbose  { param($record) Write-Host "[verbose] $($record.Message)" } `
    -OnProgress { param($record) Write-Host "[progress] $($record.Activity): $($record.StatusDescription) $($record.PercentComplete)%" }
```

| Written in the script with | Received by | Fields of the record |
| :--- | :--- | :--- |
| `Write-Verbose -Verbose` | `-OnVerbose` | `Message` |
| `Write-Information -InformationAction Continue`, `Write-Host` | `-OnInformation` | `Message` |
| `Write-Warning` | `-OnWarning` | `Message` |
| `Write-Progress` | `-OnProgress` | `Activity`, `StatusDescription`, `PercentComplete`, `CurrentOperation`, `SecondsRemaining`, `ParentActivityId`, `RecordType` |
| `Write-Error`, and errors that don't stop the script | `-OnError` | `Message`, `FullyQualifiedErrorId`, `CategoryInfo`, `PositionMessage`, `ScriptStackTrace` |

Every record also has `Stream`, `TimeUtc` and `Sequence`. `Sequence` counts across all five kinds, so it gives the order in which the script wrote them.

- **Output isn't streamed.** `Write-Output` and values the script returns arrive only when the script ends, as the result of `Wait-RemoteScriptSession`. To see a line while the script runs, write it with `Write-Information` or `Write-Verbose` as well.
- **Terminating errors aren't streamed.** An error that stops the script, such as `throw`, doesn't reach `-OnError`. Read it from `LastErrors` on the script session, as in the example above.
- **Debug messages aren't streamed.** `Write-Debug` with `-Debug` doesn't work in a job: PowerShell asks whether to continue, which a job can't answer, so the script writes an error instead.
- **`Write-Host` loses its colors.** The record has the text only.

The server keeps the messages for each job in a buffer, with these limits:

| Limit | What happens |
| :--- | :--- |
| 4 KB per message | The message is cut to 4,096 characters, ending in `[...truncated]`. |
| 1 MB per job | The oldest messages are dropped to make room. |
| 100 messages per second | Messages above the rate are dropped. |

Messages stay in the buffer after they are sent. On a long job, the size limit can push out messages you already received and count them as dropped. A saved cursor can only resume within the last 1 MB of messages.

When messages are dropped, `Wait-RemoteScriptSession` warns with the count and the reason, for example `WARNING: Stream buffer for job <id> dropped 298 record(s) (298 over rate cap, 0 over size cap).` A script that writes in a tight loop should write less often.

To pick up a wait where it stopped, for example after Ctrl+C, save the cursor with `-OnCursor` and pass it back with `-Cursor`. Messages already received aren't sent again:

```powershell
Wait-RemoteScriptSession -Session $session -Id $jobId `
    -OnVerbose { param($record) Write-Host $record.Message } `
    -OnCursor  { param($cursor) Set-Content -LiteralPath cursor.txt -Value $cursor }

# Later, in the same or a new PowerShell window
Wait-RemoteScriptSession -Session $session -Id $jobId `
    -Cursor (Get-Content -LiteralPath cursor.txt) `
    -OnVerbose { param($record) Write-Host $record.Message }
```

The server signs each cursor, so it works only for its own job. Cursors, jobs and their messages don't survive an application pool recycle: an old cursor then gets HTTP 400 `invalid_cursor`, and the command stops with a warning.

{% hint style="warning" %}
**Callers see everything the script writes.** A [Remoting Policy](security/remoting-policies.md#commands-that-are-always-allowed) always allows the `Write-*` commands, so streaming can't be turned off with **Allowed Commands**. Check what your scripts write to the verbose, information, warning and error streams before giving a caller access to them. A script could always return the same data as output, so this exposes nothing new to a caller who can run it. It only shows the data sooner.
{% endhint %}

Streamed messages are logged as counts, never their text. An `action=errorStreamed` line is written when a batch contains errors, from the `Standard` audit level, and an `action=progressStreamed` line for every batch at `Full`. See [Logging and Monitoring](security/logging-and-monitoring.md#streamed-messages).

### Retrying failed requests

`Invoke-RemoteScript` retries a failed request only when you pass `-MaxRetries` (default `0`). It then retries:

- HTTP 429, 502 and 503, waiting as long as the `Retry-After` header says, up to 60 seconds for 429 and 10 seconds for 502 and 503;
- connection errors that happen before the request is sent, such as a refused connection or a failed DNS lookup.

Without a `Retry-After` header, it waits a random time that grows with each attempt, so that many clients don't retry at the same moment.

{% hint style="warning" %}
**A retried script can run twice.** A proxy can return 502 after Sitecore has already started the script. Use `-MaxRetries` only with scripts that are safe to run again: for example, check whether an item exists before creating it.
{% endhint %}

## Response Headers

{% hint style="info" %}
Introduced in SPE 9.0. Header names changed from `X-SPE-` to `X-Spe-` during the 9.0 development builds. HTTP header names are case-insensitive, but code that compares them as exact strings needs the new spelling.
{% endhint %}

The remoting service adds these headers to its responses:

| Header | When it is sent |
| :--- | :--- |
| `X-Spe-Request-Id` | On every response. The id that the SPE log records as `rid=`. Quote it when you report a problem. |
| `X-Spe-Duration-Ms` | On every executed script: the time the server spent running it. |
| `X-Spe-LanguageMode` | On every executed script: `FullLanguage` or `ConstrainedLanguage`. |
| `X-Spe-Restriction` | On a 403 that SPE raised itself. `policy-blocked`: the script calls a command the [Remoting Policy](security/remoting-policies.md) doesn't allow. `session-not-owned`: the session id belongs to a different caller. |
| `X-Spe-BlockedCommand`, `X-Spe-Policy` | With `policy-blocked`: the command that was blocked and the policy that blocked it. Only when `Spe.Remoting.DetailedErrors` is `true`. |
| `X-Spe-AuthFailureReason` | On some 401 responses: why a token was rejected. For a Shared Secret Client: `expired`, `disabled` or `invalid`. For an OAuth token: `invalid` (no enabled OAuth Client matches) or `replay`. See [OAuth troubleshooting](security/oauth-bearer.md#troubleshooting). |
| `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After` | When the Remoting Client is throttled. See [Throttling](security/remoting-clients.md#throttling). |

`Spe.Remoting.DetailedErrors` is `false` by default so that a caller probing the endpoint can't learn the allowed commands from error responses. The blocked command and policy name are written to the SPE log unless the policy's **Audit Level** is `None`.

## Troubleshooting

When a request fails, note the `X-Spe-Request-Id` header (`Invoke-RemoteScript -Verbose` prints it as `rid=`) and search the SPE log for `rid=<id>`. That finds the request's own lines, such as `authenticated`, `authRejected` or `scriptRejectedByPolicy`, which name the cause even when the response doesn't. Errors raised by the script itself are logged as `WARN` lines without a `rid`: read the lines after the request's lines that start with the same thread id (the first column). See [Logging and Monitoring](security/logging-and-monitoring.md).

### HTTP 401 Unauthorized

Common causes:

- A wrong secret, or an Access Key Id that matches no Shared Secret Client
- A Remoting Client that is disabled or past its **Expires** date
- A Remoting Client whose **Impersonated User** is a disabled Sitecore account. The token is accepted, then the request fails with no `X-Spe-AuthFailureReason` and the log shows `action=authRequired`.
- A token whose audience doesn't match the server URL, or that has expired
- An OAuth token that the OAuth bearer provider rejects, or that matches no enabled OAuth Client (see [OAuth troubleshooting](security/oauth-bearer.md#troubleshooting))
- A user who isn't in the remoting service's `<authorization>` list (see [Web Services](security/web-services.md))
- A username and password in the URL when `Spe.Remoting.AllowQueryStringCredentials` is `false`. The log shows `action=credentialRejected` (see [Credentials in the URL](security/remoting-settings.md#credentials-in-the-url)).
- A token without `iat`, or one that lives too long, when the server's [token validation settings](security/remoting-settings.md#token-validation-for-shared-secrets) require it. The log shows `reason=missingIatClaim` or `reason=lifetimeExceeded`.
- A token whose `iat` or `nbf` is more than 30 seconds in the future, because the caller's clock is ahead of the server's. The log shows `reason=issuedInFuture` or `reason=notYetValid` (see [Token validation for shared secrets](security/remoting-settings.md#token-validation-for-shared-secrets)).

The response body says only that authentication failed unless detailed errors are turned on. Use the log.

### HTTP 403 Forbidden

Check the `X-Spe-Restriction` header:

- **`policy-blocked`:** the client's Remoting Policy doesn't allow a command in the script. Every command named anywhere in the script is checked before it runs. Add the command to the policy's **Allowed Commands** or rewrite the script without it. To see which command was blocked, read the `scriptRejectedByPolicy` line in the SPE log, or turn on `Spe.Remoting.DetailedErrors` in a development environment.
- **`session-not-owned`:** a persistent session id was reused by a different identity. Each caller needs its own session.
- **No header:** the Remoting Client has no Remoting Policy or no Impersonated User, the Web API script isn't in the policy's **Approved Scripts**, or the service is disabled. See [Common mistakes](security/remoting-policies.md#common-mistakes). A service with `requireSecureConnection="true"` also counts as disabled for a plain HTTP request, unless the request comes through a proxy that sends `X-Forwarded-Proto: https` and [`Spe.Remoting.UseForwardedHeaders`](security/remoting-settings.md#forwarded-headers) is `true`.
- **`Path is not allowed.` from `Receive-RemoteItem` or `Send-RemoteItem`:** the path leaves its `-RootPath`, or it is a full path outside every folder in [`Spe.Remoting.AllowedFileRoots`](security/remoting-settings.md#allowed-file-roots). The log shows `action=fileAccessDenied`.

### HTTP 413 Request Entity Too Large

The script is larger than `Spe.Remoting.MaxScriptBodySize` (16 MB by default). Send a smaller script, or raise the limit (see [Script size limit](security/remoting-settings.md#script-size-limit)).

### HTTP 424 Failed Dependency

The script stopped with a terminating error, for example a `throw` or a command run with `-ErrorAction Stop` outside `try`. `Invoke-RemoteScript` reports `Server response: Method Failure` with the request id, and returns no output. A proxy in front of Sitecore may replace the status text, giving `Server response: Failed Dependency`. A caller that reads the response itself with `outputFormat=json` finds the error message in `errors`, or `Script execution failed.` and the request id when detailed errors are off. In the SPE log, the request id finds the `action=scriptFailed` audit line with the exception type. The error message is on the `scriptFailed` ERROR line that follows it, which has no request id.

An error that doesn't stop the script, such as `Write-Error` or a command that can't find an item, doesn't cause a 424, unless the script sends the error record to its output, for example with `2>&1`. The response is 200 and the error comes back with the output.

### HTTP 429 Too Many Requests

The Remoting Client's request limit was exceeded. The `Retry-After` header says how many seconds to wait. `Invoke-RemoteScript` retries only when you pass `-MaxRetries`: see [Retrying failed requests](#retrying-failed-requests). See also [Throttling](security/remoting-clients.md#throttling).

### FileSystem Provider Error

If you receive the following error when trying to run a script (note the namespace is `Microsoft.PowerShell.Commands` instead of `Spe` or similar):

```
    + FullyQualifiedErrorId : NamedParameterNotFound,Microsoft.PowerShell.Commands.NewItemCommand
```

then add the following line as the first line within the Invoke-RemoteScript block: `Set-Location -Path "master:"`

**Example:**
```
Invoke-RemoteScript -ScriptBlock {
    Set-Location -Path "master:"
    ...
    [The rest of your script]
    ...
}
```

This issue occurs due to the fact that the remoting session defaults to the `FileSystem` provider. Changing the location activates the custom provider included with SPE. As part of the custom provider there are additional parameters added to commands native to PowerShell.

## Upgrading from SPE 8

{% hint style="info" %}
Applies to SPE 9.0 and later.
{% endhint %}

### Breaking changes

These changes can make an 8.x remoting script or server configuration fail after the upgrade.

| Change | What fails | What to do |
| :--- | :--- | :--- |
| `Invoke-RemoteScriptAsync`, `Invoke-GenericMethod` and `New-RunspacedDelegate` were removed from the SPE remoting module. | Scripts that call them: the command isn't found. | Instead of `Invoke-RemoteScriptAsync`, use `Invoke-RemoteScript -AsJob` with `Wait-RemoteScriptSession`, as in [Advanced Script Sessions](#advanced-script-sessions). For the other two, copy the function from the SPE 8.x module into your script. |
| The file services refuse full paths that aren't in an allowed folder, and paths that leave their `-RootPath`. 8.x served any full path and didn't check for `..`. | `Receive-RemoteItem -Path "C:\..."` and `Send-RemoteItem -Destination "C:\..."` without `-RootPath` fail with 403, as does a path such as `-RootPath Data -Path "..\..\x"`. | Use `-RootPath` with a path inside that root, or add the folder to [`Spe.Remoting.AllowedFileRoots`](security/remoting-settings.md#allowed-file-roots). |
| The file services no longer have an `Index` root. | `-RootPath Index` fails with 403. The module still offers the value. | Use `-RootPath Data` with a path under the index folder, which is `indexes` in the data folder unless your configuration moved it. |
| Shared secrets need more characters: at least 32 for HS256 (8.x accepted 30), 48 for HS384 and 64 for HS512. | Every request signed with a shorter secret fails with 401. The SPE log warns that the secret is too short. | Use a longer secret. A generated 64-character secret works with every algorithm. |

### Other changes

These don't break the 8.x module, but a caller or a log search may notice them.

- **Tokens issued in the future are rejected.** SPE 8.x ignored the `iat` and `nbf` claims. SPE 9.0 rejects a token whose `iat` or `nbf` is more than 30 seconds in the future, which happens when the caller's clock runs ahead of the server's. See [Token validation for shared secrets](security/remoting-settings.md#token-validation-for-shared-secrets).
- **A terminating error now returns 424 instead of 500.** SPE 8.x didn't catch a terminating error, and the request ended with a server error. `Invoke-RemoteScript` reports an error in both versions. See [HTTP 424](#http-424-failed-dependency).
- **Scripts are limited to 16 MB.** A larger script returns 413. See [Script size limit](security/remoting-settings.md#script-size-limit).
- **Credentials in the URL are logged.** A username and password in the query string still work, but each request writes an `action=deprecatedAuth` warning. Set `Spe.Remoting.AllowQueryStringCredentials` to `false` to refuse them. The SPE 9.0 release notes list this setting under breaking changes because turning it off breaks those callers; the default keeps them working.
- **Persistent sessions belong to their creator.** A second caller that reuses a persistent session id gets 403 with `X-Spe-Restriction: session-not-owned`. SPE 8.x didn't check. See [HTTP 403 Forbidden](#http-403-forbidden).
- **Forwarded headers are planned to stop being trusted by default in SPE 10.0.** SPE 9.0 still trusts `X-Forwarded-Proto` and `X-Forwarded-For` by default, as 8.x did. If your server is behind a proxy, set `Spe.Remoting.UseForwardedHeaders` to `true` in a patch now. See [Forwarded headers](security/remoting-settings.md#forwarded-headers).

## References

* [CORS Configuration](security/web-services.md#cors-configuration) - Configure cross-origin access for SPE web services
* Michael's follow up post on [Remoting](https://michaellwest.blogspot.com/2015/07/sitecore-powershell-extensions-remoting.html)
* Adam's initial post on [Remoting](https://blog.najmanowicz.com/2014/10/10/sitecore-powershell-extensions-remoting/)

