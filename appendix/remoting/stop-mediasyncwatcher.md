# Stop-MediaSyncWatcher

Stops the folder watchers that `Start-MediaSyncWatcher` started.

## Syntax

```powershell
Stop-MediaSyncWatcher [-Path] <string>
```

## Detailed Description

The Stop-MediaSyncWatcher command reads the same configuration file as `Start-MediaSyncWatcher` and removes the event subscriptions for each `<folder>` in it. Files changed after that aren't watched.

`Start-MediaSyncWatcher` doesn't sync in SPE 9.0.2: see its page.

## Parameters

### -Path  &lt;String&gt;

The path of the configuration file passed to `Start-MediaSyncWatcher`. `-configPath` is an alias.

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

None. The command writes a line to the host for each subscription it removes.

## Examples

### EXAMPLE 1

Stop the watchers. The output below is from SPE 9.0.2, shortened.

```powershell
PS> Stop-MediaSyncWatcher -Path "C:\Projects\mediasync.xml"
Event subscription with identifier 'FileCreated_C__Projects_Showcase' has been removed
Event subscription with identifier 'FileRenamed_C__Projects_Showcase' has been removed
...
```

## Related Topics

* [Start-MediaSyncWatcher](start-mediasyncwatcher.md)
