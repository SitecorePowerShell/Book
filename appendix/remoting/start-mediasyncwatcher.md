# Start-MediaSyncWatcher

Watches local folders and is meant to copy changes to the media library of a remote Sitecore instance.

{% hint style="danger" %}
**Doesn't sync in SPE 9.0.2.** The command starts the watchers, but every file change fails in the background, so nothing reaches the media library and no error appears in the console. The code is the same in SPE 8.0. Upload files with [Send-RemoteItem](send-remoteitem.md) instead.
{% endhint %}

## Syntax

```powershell
Start-MediaSyncWatcher [-Path] <string>
```

## Detailed Description

The Start-MediaSyncWatcher command reads an XML configuration file and starts a file system watcher for each `<folder>` in it. It is designed to:

* upload a file to the media library when it is created or changed, keeping the folder structure under `<mediaFolder>`;
* rename the media item when the file is renamed;
* delete the media item when the file is deleted;
* skip files that match a `<mask>`.

The watchers run as PowerShell event subscriptions in the current session, until you run [Stop-MediaSyncWatcher](stop-mediasyncwatcher.md) or close the session.

In SPE 9.0.2 the event handlers can't call the module's internal functions, so each change fails with an error such as `The term 'ShouldSkip' is not recognized`. The errors are only visible in the event jobs: `Get-Job | ForEach-Object { $_.ChildJobs.Error }`.

The configuration file looks like this:

```xml
<?xml version="1.0" encoding="utf-8"?>
<mediaSync>
  <folder path="C:\Projects\Showcase">
    <site>
      <host>https://remotesitecore</host>
      <credentials>
        <login>sitecore\admin</login>
        <password>...</password>
      </credentials>
    </site>
    <media>
      <mediaFolder>Project/Showcase</mediaFolder>
      <skippedPaths>
        <mask>node_modules*</mask>
        <mask>*.tmp</mask>
      </skippedPaths>
    </media>
  </folder>
  <!-- More folder elements can follow. -->
</mediaSync>
```

## Parameters

### -Path  &lt;String&gt;

The path of the configuration file. `-configPath` is an alias.

| Aliases | configPath |
| :--- | :--- |
| Required? | true |
| Position? | 1 |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

None. You can't pipe objects to this command.

## Outputs

* System.Management.Automation.PSEventJob

  Four event jobs for each folder, one for each file event the command subscribes to (Created, Renamed, Deleted and Changed). The command also writes `Watching '<folder>'`, `Uploaded to '<url>/-/media/<path>'` and `Watcher started.` to the host.

## Notes

* The command signs in with `<login>` and `<password>` only, using Basic authentication. It can't use a Shared Secret Client, the config-level shared secret or an access token, so no Remoting Policy applies.
* The password is stored in the file in plain text. Keep the file out of source control.
* Files are uploaded to the `master` database and need the **Media Upload** service, and renames and deletes need the **Remoting** service. See [Web Services](../../security/web-services.md).

## Examples

### EXAMPLE 1

Start and stop the watchers. With SPE 9.0.2 no changes reach the server.

```powershell
Import-Module -Name SPE
Start-MediaSyncWatcher -Path "C:\Projects\mediasync.xml"
# ... work on the files ...
Stop-MediaSyncWatcher -Path "C:\Projects\mediasync.xml"
```

## Related Topics

* [Stop-MediaSyncWatcher](stop-mediasyncwatcher.md)
* [Send-RemoteItem](send-remoteitem.md)
