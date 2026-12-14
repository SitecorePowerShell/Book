# Wait-RemoteConnection

Waits until a Sitecore instance accepts remoting requests and can run background jobs.

{% hint style="info" %}
Introduced in SPE 9.0.
{% endhint %}

## Syntax

```powershell
Wait-RemoteConnection [-Session] <psobject> [[-TimeoutSeconds] <int>]
```

## Detailed Description

After a deployment or an application pool recycle, a Sitecore instance can answer before it is ready: authentication can fail for a short time, and the first background job can take several seconds to start. The Wait-RemoteConnection command is for build and deployment scripts that must succeed on their first call after a restart.

It repeats two checks until both pass or `-TimeoutSeconds` run out:

1. `Test-RemoteConnection -Quiet`, until the server authenticates the session.
2. A small `Invoke-RemoteScript -AsJob`, followed by `Wait-RemoteScriptSession`, until the job runs and returns its output.

Between attempts it waits a random time of up to 15 seconds. It returns nothing when the instance is ready and throws an error when the time runs out. The error says which check never passed:

* `auth probe never succeeded` — the instance isn't running, the credentials are wrong, or the remoting service is disabled.
* `auth succeeded but -AsJob calls kept failing` — check the SPE log for policy or service errors.
* `-AsJob dispatched but never completed` — the Sitecore job dispatcher may be stalled.

The test job runs with the session's credentials and a new session id, so your session isn't changed.

## Parameters

### -Session  &lt;PSObject&gt;

The session from `New-ScriptSession`.

| Aliases |  |
| :--- | :--- |
| Required? | true |
| Position? | 1 |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -TimeoutSeconds  &lt;Int32&gt;

How long to keep trying, from 5 to 600 seconds. The default is 120. In SPE 9.0.2, use 60 or less: see the notes.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | 2 |
| Default Value | 120 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

None. You can't pipe objects to this command.

## Outputs

None. The command throws an error if the instance isn't ready in time.

## Notes

* **In SPE 9.0.2, keep `-TimeoutSeconds` at 60 or less.** The command passes the time it has left to `Wait-RemoteScriptSession -WaitTimeoutSeconds`, which accepts at most 60. While more than 60 seconds are left, the second check fails every time. With the default of 120, a server that is already ready took 72 seconds and 10 attempts to pass; with `-TimeoutSeconds 30`, it passed at once.
* A session created with `-AccessToken` never passes the first check in SPE 9.0.2, because `Test-RemoteConnection` doesn't send the token.
* Run the command with `-Verbose` to see each attempt.

## Examples

### EXAMPLE 1

Wait for the instance after a deployment, then start a job.

```powershell
$session = New-ScriptSession -AccessKeyId $accessKeyId -SharedSecret $env:SPE_SHARED_SECRET -ConnectionUri "https://remotesitecore"
Wait-RemoteConnection -Session $session -TimeoutSeconds 60
$jobId = Invoke-RemoteScript -Session $session -ScriptBlock { Get-Item -Path "master:\sitecore" } -AsJob
Wait-RemoteScriptSession -Session $session -Id $jobId
```

### EXAMPLE 2

See each attempt. The output below is from SPE 9.0.2, shortened.

```powershell
PS> Wait-RemoteConnection -Session $session -TimeoutSeconds 30 -Verbose
VERBOSE: POST https://remotesitecore/-/script/script/?action=test auth=SharedSecret(HMAC,sitecore\admin)
VERBOSE: Response: 200 OK in 10ms rid=9581115b
VERBOSE: Attempt 1: auth probe succeeded
...
VERBOSE: Attempt 1: -AsJob dispatched (40d2d96c-bafe-453a-903b-3d8f314819e8), waiting for completion
...
VERBOSE: Ready in 0.1s (1 attempt)
```

## Related Topics

* [Test-RemoteConnection](test-remoteconnection.md)
* [Wait-RemoteScriptSession](wait-remotescriptsession.md)
* [New-ScriptSession](new-scriptsession.md)
