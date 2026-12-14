# Remoting

These commands come from the SPE Remoting module (`SPE`), which runs on your own machine or build server, not in Sitecore. They connect to a Sitecore instance with SPE installed and its remoting services enabled. Download the module with each SPE release from [GitHub](https://github.com/SitecorePowerShell/Console/releases/), then import it:

```powershell
Import-Module -Name SPE
```

The pages describe the module in SPE 9.0.2. It runs in Windows PowerShell 5.1. For setup, authentication and worked examples, see [Remoting](../../remoting.md).

| Command | What it does |
| :--- | :--- |
| [New-ScriptSession](new-scriptsession.md) | Creates a session with the URL and credentials the other commands use. |
| [Invoke-RemoteScript](invoke-remotescript.md) | Runs a script on the server and returns its output. |
| [Stop-ScriptSession](stop-scriptsession.md) | Removes the server-side session after you have run scripts. |
| [Test-RemoteConnection](test-remoteconnection.md) | Checks that the server can be reached and returns its versions. |
| [Wait-RemoteConnection](wait-remoteconnection.md) | Waits until a restarted server can authenticate and run jobs. |
| [Wait-RemoteScriptSession](wait-remotescriptsession.md) | Waits for a script started with `-AsJob` and returns its output. |
| [Wait-RemoteSitecoreJob](wait-remotesitecorejob.md) | Waits for Sitecore jobs, such as a publish. |
| [Send-RemoteItem](send-remoteitem.md) | Uploads a file to the server or the media library. |
| [Receive-RemoteItem](receive-remoteitem.md) | Downloads a file from the server or a media item. |
| [Start-MediaSyncWatcher](start-mediasyncwatcher.md) | Watches local folders to sync them to the media library. Doesn't sync in SPE 9.0.2. |
| [Stop-MediaSyncWatcher](stop-mediasyncwatcher.md) | Stops those watchers. |
| [New-Jwt](new-jwt.md) | Creates a token signed with a shared secret. |
| [ConvertFrom-JwtHeader](convertfrom-jwtheader.md) | Decodes a token's header. |
| [ConvertFrom-JwtPayload](convertfrom-jwtpayload.md) | Decodes a token's claims. |
| [ConvertTo-CliXml](convertto-clixml.md) | Serializes objects to CliXml. |
| [ConvertFrom-CliXml](convertfrom-clixml.md) | Deserializes CliXml into objects. |

SPE 9.0 removed `Invoke-RemoteScriptAsync`, `Invoke-GenericMethod` and `New-RunspacedDelegate` from the module. See [Upgrading from SPE 8](../../remoting.md#upgrading-from-spe-8).
