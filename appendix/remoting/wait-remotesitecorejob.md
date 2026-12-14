# Wait-RemoteSitecoreJob

Waits for one or more Sitecore jobs on a remote instance to finish.

## Syntax

```powershell
Wait-RemoteSitecoreJob [-Session <psobject>] [-Ids <string[]>] [-Delay <int>] [-MaxRetries <int>] [-WaitTimeoutSeconds <int>]
```

## Detailed Description

The Wait-RemoteSitecoreJob command waits for Sitecore jobs (`Sitecore.Jobs.Job`), such as a publish or an index rebuild started with `-AsJob`. It identifies each job by its handle, which a remote script can return with `$job.Handle.ToString()`.

The command sends a request to the wait endpoint (`/-/script/wait/`) for each job in turn, and the server holds the request until the job finishes or `-WaitTimeoutSeconds` pass. It returns when every job has finished.

The command returns nothing, and a job that failed counts as finished: run the command with `-Verbose` to see each job's name and final status, such as `Done` or `Failed`. A job's results stay on the server; read them with another `Invoke-RemoteScript` call if you need them.

To wait for a script started with `Invoke-RemoteScript -AsJob`, use [Wait-RemoteScriptSession](wait-remotescriptsession.md).

## Parameters

### -Session  &lt;PSObject&gt;

The session from `New-ScriptSession`.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Ids  &lt;String[]&gt;

The handles of the jobs to wait for, as strings, for example `608fe396-c1f5-4254-8428-91f31a66e768;CM-Default Web Site`.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Delay  &lt;Int32&gt;

The seconds between checks on a server older than SPE 9.0. The default is 1. With an SPE 9.0 server, the wait endpoint paces the requests.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value | 1 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -MaxRetries  &lt;Int32&gt;

How many times to retry a request that fails with HTTP 429, 502 or 503, from 0 to 10. The default is 2.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value | 2 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -WaitTimeoutSeconds  &lt;Int32&gt;

How long the server holds one wait request, from 1 to 60 seconds. The default is 30. This isn't a limit on the whole wait.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value | 30 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

None. You can't pipe objects to this command.

## Outputs

None.

## Notes

* If a wait request fails with an HTTP error, the command stops with a warning, `Stopped polling job <id>. Long-poll returned HttpError_<status>.`
* With a server older than SPE 9.0, the command checks each job with a script that calls the Sitecore API directly. That script needs Full Language, so it fails under a Remoting Policy that sets Constrained Language. In SPE 9.0.2 the command also falls back to that script when a wait request can't reach the server, even on SPE 9.0. Under Constrained Language it then stops early with the warning `Poll call returned no result`.
* In SPE 9.0.2, a wait reply that isn't valid JSON counts as a finished job, with no warning. Changes coming in SPE 9.0.3 are tracked in [#83](https://github.com/SitecorePowerShell/Book/issues/83).

## Examples

### EXAMPLE 1

Publish an item as a job and wait for it. The output below is from SPE 9.0.2.

```powershell
PS> $handle = Invoke-RemoteScript -Session $session -ScriptBlock {
>>     Publish-Item -Path "master:\content\Home" -Target web -PublishMode Smart -AsJob | ForEach-Object { $_.Handle.ToString() }
>> }
PS> Wait-RemoteSitecoreJob -Session $session -Ids $handle -Verbose
VERBOSE: GET https://remotesitecore/-/script/wait/?sessionId=...&jobType=sitecore&timeoutSeconds=30 auth=SharedSecret(HMAC,sitecore\admin)
VERBOSE: Response: 200 OK in 230ms rid=0cd7babd
VERBOSE: Wait: isDone=True status=Done records=0
VERBOSE: Polling job Publish to 'web'. Status : Done. Elapsed : 0s.
VERBOSE: Finished polling job 608fe396-c1f5-4254-8428-91f31a66e768;CM-Default Web Site.
VERBOSE: Finished waiting on 1 job after 1 poll (0.3s total).
```

## Related Topics

* [Wait-RemoteScriptSession](wait-remotescriptsession.md)
* [Invoke-RemoteScript](invoke-remotescript.md)
* [Publish-Item](../common/publish-item.md)
