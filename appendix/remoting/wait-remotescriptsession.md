# Wait-RemoteScriptSession

Waits for a script started with `Invoke-RemoteScript -AsJob` to finish, and returns its output.

## Syntax

```powershell
Wait-RemoteScriptSession [-Session <psobject>] [-Id <string>] [-Delay <int>] [-Raw] [-MaxRetries <int>] [-WaitTimeoutSeconds <int>] [-OnVerbose <scriptblock>] [-OnInformation <scriptblock>] [-OnProgress <scriptblock>] [-OnWarning <scriptblock>] [-OnError <scriptblock>] [-Cursor <string>] [-OnCursor <scriptblock>]
```

## Detailed Description

The Wait-RemoteScriptSession command waits for a background script session on the server. It sends a request to the wait endpoint (`/-/script/wait/`), and the server holds the request until the job finishes or `-WaitTimeoutSeconds` pass. When the job finishes, the command receives its output, which also removes the job from the server, and returns it.

While the job runs, the command can pass the messages the script writes to script blocks you give it: `-OnVerbose`, `-OnInformation`, `-OnProgress`, `-OnWarning` and `-OnError`. Each script block gets one record at a time, as `$args[0]` or a `param($record)`.

The concepts, limits and examples are in [Remoting](../../remoting.md):

* [Waiting for a job](../../remoting.md#waiting-for-a-job): the wait endpoint, older servers, unknown jobs and request limits.
* [Live output from a job](../../remoting.md#live-output-from-a-job): the record fields, buffer limits, dropped messages and cursors.

For a Sitecore job, such as a publish or an index rebuild, use [Wait-RemoteSitecoreJob](wait-remotesitecorejob.md).

## Parameters

### -Session  &lt;PSObject&gt;

The session from `New-ScriptSession` that started the job.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Id  &lt;String&gt;

The job id that `Invoke-RemoteScript -AsJob` returned.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Delay  &lt;Int32&gt;

The seconds between checks on a server older than SPE 9.0, and the base of the pause after a connection error. The default is 1. With an SPE 9.0 server, the wait endpoint paces the requests and this value doesn't set how often the command checks.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value | 1 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Raw  &lt;SwitchParameter&gt;

Returns the job's output as strings, like `Invoke-RemoteScript -Raw`.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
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

How long the server holds one wait request, from 1 to 60 seconds. The default is 30. When it runs out, the command sends the next request: this isn't a limit on the whole wait.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value | 30 |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -OnVerbose  &lt;ScriptBlock&gt;

A script block that receives each `Write-Verbose` record from the job, with the `Message` field.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -OnInformation  &lt;ScriptBlock&gt;

A script block that receives each `Write-Information` and `Write-Host` record from the job, with the `Message` field.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -OnProgress  &lt;ScriptBlock&gt;

A script block that receives each `Write-Progress` record from the job, with `Activity`, `StatusDescription`, `PercentComplete` and the other progress fields.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -OnWarning  &lt;ScriptBlock&gt;

A script block that receives each `Write-Warning` record from the job, with the `Message` field.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -OnError  &lt;ScriptBlock&gt;

A script block that receives each error record that doesn't stop the job, with `Message`, `FullyQualifiedErrorId`, `CategoryInfo`, `PositionMessage` and `ScriptStackTrace`.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Cursor  &lt;String&gt;

A cursor saved with `-OnCursor`, to resume receiving messages where an earlier wait stopped. Messages already received aren't sent again.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -OnCursor  &lt;ScriptBlock&gt;

A script block that receives the new cursor, as a string, each time it moves. Save it to resume later with `-Cursor`.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

None. You can't pipe objects to this command.

## Outputs

* The job's output, as deserialized objects, or as strings with `-Raw`.

## Notes

* **Unknown ids.** If the id doesn't match a job, for example after an application pool recycle, the command returns nothing and writes no error. Run it with `-Verbose` to see the `NotFound` status.
* **Ctrl+C** stops the wait but not the job. Run the command again with the same id, and with `-Cursor` to skip messages you have already received.
* **Errors that stop the script**, such as `throw`, don't reach `-OnError`. Read them from `LastErrors` on the server's script session: see [Advanced Script Sessions](../../remoting.md#advanced-script-sessions).
* In SPE 9.0.2, a wait reply that isn't valid JSON counts as a finished job, with no warning, and the command goes on to collect the output.
* Changes coming in SPE 9.0.3 are tracked in [#83](https://github.com/SitecorePowerShell/Book/issues/83).

## Examples

### EXAMPLE 1

Wait for a job and return its output. The output below is from SPE 9.0.2, shortened.

```powershell
PS> $jobId = Invoke-RemoteScript -Session $session -ScriptBlock { Start-Sleep -Seconds 3; "Finished" } -AsJob
PS> Wait-RemoteScriptSession -Session $session -Id $jobId -Verbose
VERBOSE: GET https://remotesitecore/-/script/wait/?sessionId=...&jobId=6f7abca2-e8bd-4b8b-9833-db09e1d37beb&jobType=scriptsession&timeoutSeconds=30 auth=SharedSecret(HMAC,sitecore\admin)
VERBOSE: Response: 200 OK in 2,901ms rid=0ee747c7
VERBOSE: Wait: isDone=True status=Idle records=0
VERBOSE: Finished polling job 6f7abca2-e8bd-4b8b-9833-db09e1d37beb after 1 poll (3.1s total).
...
Finished
```

### EXAMPLE 2

Show the job's progress and warnings while it runs. The output below is from SPE 9.0.2.

```powershell
PS> $jobId = Invoke-RemoteScript -Session $session -AsJob -ScriptBlock {
>>     $names = "master", "web", "core"
>>     for ($i = 0; $i -lt $names.Count; $i++) {
>>         Write-Progress -Activity "Checking databases" -Status $names[$i] -PercentComplete (($i + 1) * 100 / $names.Count)
>>         $db = Get-Database -Name $names[$i]
>>         if (-not $db.ReadOnly -and $names[$i] -eq "core") { Write-Warning "$($names[$i]) is writable" }
>>         Start-Sleep -Seconds 1
>>     }
>>     "Checked $($names.Count) databases"
>> }
PS> Wait-RemoteScriptSession -Session $session -Id $jobId `
>>     -OnProgress { param($record) Write-Host "$($record.PercentComplete)% $($record.StatusDescription)" } `
>>     -OnWarning  { param($record) Write-Host "WARNING: $($record.Message)" }
33% master
67% web
100% core
WARNING: core is writable
Checked 3 databases
```

### EXAMPLE 3

Save the cursor, and resume after Ctrl+C.

```powershell
Wait-RemoteScriptSession -Session $session -Id $jobId `
    -OnVerbose { param($record) Write-Host $record.Message } `
    -OnCursor  { param($cursor) Set-Content -LiteralPath cursor.txt -Value $cursor }

Wait-RemoteScriptSession -Session $session -Id $jobId `
    -Cursor (Get-Content -LiteralPath cursor.txt) `
    -OnVerbose { param($record) Write-Host $record.Message }
```

## Related Topics

* [Invoke-RemoteScript](invoke-remotescript.md)
* [Wait-RemoteSitecoreJob](wait-remotesitecorejob.md)
* [Remoting](../../remoting.md#waiting-for-a-job)
* [Logging and Monitoring](../../security/logging-and-monitoring.md#streamed-messages)
