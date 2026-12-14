# Receive-RemoteItem

Downloads a file from the Sitecore server or a media item from the media library.

## Syntax

```powershell
Receive-RemoteItem -ConnectionUri <uri[]> -Path <string> -Destination <string> [-Username <string>] [-Password <string>] [-Credential <pscredential>] [-RootPath <string>] [-Force]
Receive-RemoteItem -Session <psobject> -Path <string> -Database <string> -Destination <string> [-Force] [-Container]
Receive-RemoteItem -Session <psobject> -Path <string> -Destination <string> [-RootPath <string>] [-Force]
Receive-RemoteItem -ConnectionUri <uri[]> -Path <string> -Database <string> -Destination <string> [-Username <string>] [-Password <string>] [-Credential <pscredential>] [-Force] [-Container]
```

## Detailed Description

The Receive-RemoteItem command downloads through the SPE file and media services.

* **A file on the server:** give `-RootPath` with a named folder, such as `Log` or `Package`, and `-Path` with a path inside it. This needs the **File Download** service.
* **A media item:** give `-Database` and `-Path` with the item's path under `/sitecore/media library` or its ID. This needs the **Media Download** service.

`-Destination` is a local folder or file. When it is a folder, the file keeps the name the server sends, with its extension. A file that already exists isn't replaced unless you add `-Force`.

Both services are disabled by default. See [Web Services](../../security/web-services.md) to enable them.

## Parameters

### -Session  &lt;PSObject&gt;

The session from `New-ScriptSession`.

| Aliases |  |
| :--- | :--- |
| Required? | In some parameter sets \(see Syntax\) |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -ConnectionUri  &lt;Uri[]&gt;

The URL of the Sitecore instance, for a call without a session.

| Aliases |  |
| :--- | :--- |
| Required? | In some parameter sets \(see Syntax\) |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Username  &lt;String&gt;

The Sitecore user, including the domain, for a call without a session.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Password  &lt;String&gt;

The user's password, sent with Basic authentication, for a call without a session.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Credential  &lt;PSCredential&gt;

Windows credentials that answer an authentication challenge from IIS. They don't sign you in to Sitecore.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Path  &lt;String&gt;

What to download: a path relative to `-RootPath`, a media library path such as `/Images/logo`, or a media item's ID. Accepts strings from the pipeline, for example the paths a remote script returns.

| Aliases |  |
| :--- | :--- |
| Required? | true |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | true \(ByValue\) |
| Accept Wildcard Characters? | false |

### -RootPath  &lt;String&gt;

The named folder on the server to download from: `App`, `Data`, `Debug`, `Layout`, `Log`, `Media`, `Package`, `Serialization` or `Temp`. `Index` is still offered, but SPE 9.0 removed that folder and refuses it with 403.

A full path, such as `C:\Exports\report.csv`, works without `-RootPath` only if the folder is listed in [`Spe.Remoting.AllowedFileRoots`](../../security/remoting-settings.md#allowed-file-roots).

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Database  &lt;String&gt;

The database to read a media item from, for example `master`.

| Aliases |  |
| :--- | :--- |
| Required? | In some parameter sets \(see Syntax\) |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Destination  &lt;String&gt;

The local folder or file to save to. A folder that doesn't exist is created.

| Aliases |  |
| :--- | :--- |
| Required? | true |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Force  &lt;SwitchParameter&gt;

Replaces a local file that already exists. Without it, the command skips the file and writes no error.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Container  &lt;SwitchParameter&gt;

With `-Database`: keeps the media library folders under `-Destination`. For example, `/sitecore/media library/Images/Logos/logo` is saved to `<Destination>\Images\Logos\logo.png`. Use the item's full path with this switch.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

* System.String

  The path of a file or media item.

## Outputs

None. The file is written to `-Destination`. Run the command with `-Verbose` to see where.

## Notes

* Without `-RootPath` or `-Database`, `-Path` must be a full path. Otherwise the command stops with `RootPath is required when Path is not fully qualified.`
* A file that another process has open for writing, such as the current Sitecore log, fails with `Download failed. Internal Server Error`.

## Examples

### EXAMPLE 1

Download a file from the server's temp folder. The output below is from SPE 9.0.2.

```powershell
PS> Receive-RemoteItem -Session $session -Path "book72\book72-sample.txt" -RootPath Temp -Destination "C:\Downloads\" -Verbose
VERBOSE: GET https://remotesitecore/-/script/file/Temp/?path=book72\book72-sample.txt& auth=SharedSecret(HMAC,sitecore\admin)
VERBOSE: Response: 200 OK in 20ms
VERBOSE: Body: 21 bytes received (Content-Type=text/plain, item=file)
VERBOSE: Response filename: book72-sample.txt
VERBOSE: Creating a new file C:\Downloads\book72-sample.txt
VERBOSE: Download complete.
```

### EXAMPLE 2

Download a media item by its path. The file gets the item's extension.

```powershell
PS> Receive-RemoteItem -Session $session -Path "/Images/logo" -Database master -Destination "C:\Downloads\"
PS> Get-ChildItem -Path "C:\Downloads"

Name     Length
----     ------
logo.png    125
```

### EXAMPLE 3

Download a media item by its ID, under a name you choose.

```powershell
Receive-RemoteItem -Session $session -Path "{04DAD0FD-DB66-4070-881F-17264CA257E1}" -Database master `
    -Destination "C:\Downloads\cover1.jpg" -Force
```

### EXAMPLE 4

Download every media item in a folder, keeping the folder structure.

```powershell
Invoke-RemoteScript -Session $session -ScriptBlock {
    Get-ChildItem -Path "master:\media library\Images" -Recurse |
        Where-Object { $_.Size -gt 0 } | ForEach-Object { $_.Paths.FullPath }
} | Receive-RemoteItem -Session $session -Database master -Destination "C:\Downloads\" -Container
```

### EXAMPLE 5

Download the newest log file that Sitecore has finished writing. The file it is writing to can't be read: the server answers 500.

```powershell
$log = Invoke-RemoteScript -Session $session -ScriptBlock {
    Get-ChildItem -Path $SitecoreLogFolder -Filter "log.*.txt" | Sort-Object LastWriteTime |
        Select-Object -SkipLast 1 | Select-Object -Last 1 -ExpandProperty Name
}
Receive-RemoteItem -Session $session -Path $log -RootPath Log -Destination "C:\Logs\"
```

## Related Topics

* [Send-RemoteItem](send-remoteitem.md)
* [Remoting](../../remoting.md#file-and-media-service)
* [Remoting Server Settings](../../security/remoting-settings.md#allowed-file-roots)
