# Send-RemoteItem

Uploads a file to a folder on the Sitecore server or to the media library.

## Syntax

```powershell
Send-RemoteItem -Path <string> [-ConnectionUri <uri[]>] [-Username <string>] [-Password <string>] [-Credential <pscredential>] [-SharedSecret <string>] [-UseDefaultCredentials] [-RootPath <string>] [-Destination <string>]
Send-RemoteItem -Session <psobject> -Path <string> [-RootPath <string>] [-Destination <string>]
```

When `-RootPath` is `Media`, the command also accepts `-SkipUnpack` and `-SkipExisting`.

## Detailed Description

The Send-RemoteItem command uploads a local file through the SPE file and media services.

* **To a folder on the server:** give `-RootPath` with a named folder, such as `Temp` or `Package`, and `-Destination` with a path inside it. This needs the **File Upload** service.
* **To the media library:** give `-RootPath Media` and `-Destination` with a path under `/sitecore/media library`, or give `-Destination` with the ID of an existing media item. This needs the **Media Upload** service. Media items are always created in the `master` database.

If `-Destination` doesn't end with the file's extension, the file name is added to it. A media item that already exists at the destination gets the new file; with `-SkipExisting` it is left unchanged. A zip file uploaded to the media library is unpacked into one media item per file, unless you add `-SkipUnpack`.

Both services are disabled by default. See [Web Services](../../security/web-services.md) to enable them, and [File Upload Restrictions](../../security/file-upload-restrictions.md) for the file types and folders the server accepts.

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
| Required? | false |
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

### -SharedSecret  &lt;String&gt;

The config-level shared secret, for a call without a session.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -UseDefaultCredentials  &lt;SwitchParameter&gt;

Answers an authentication challenge from IIS with the Windows account that runs PowerShell. It doesn't sign you in to Sitecore.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Path  &lt;String&gt;

The local file to upload. Accepts the output of `Get-Item` and `Get-ChildItem` from the pipeline. `-FullName` is an alias.

| Aliases | FullName |
| :--- | :--- |
| Required? | true |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | true \(ByValue, ByPropertyName\) |
| Accept Wildcard Characters? | false |

### -RootPath  &lt;String&gt;

The named folder on the server to upload to: `App`, `Data`, `Debug`, `Layout`, `Log`, `Media`, `Package`, `Serialization` or `Temp`. `Media` means the media library. `Index` is still offered, but SPE 9.0 removed that folder and refuses it with 403.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -Destination  &lt;String&gt;

Where to put the file: a path relative to `-RootPath`, a media library path, or the ID of a media item. A full path, such as `C:\Exports\data.xml`, works without `-RootPath` only if the folder is listed in [`Spe.Remoting.AllowedFileRoots`](../../security/remoting-settings.md#allowed-file-roots).

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -SkipUnpack

With `-RootPath Media`: uploads a zip file as one media item instead of unpacking it.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

### -SkipExisting

With `-RootPath Media`: leaves a media item unchanged if it already exists, instead of replacing its file.

| Aliases |  |
| :--- | :--- |
| Required? | false |
| Position? | named |
| Default Value |  |
| Accept Pipeline Input? | false |
| Accept Wildcard Characters? | false |

## Inputs

* System.String
* System.IO.FileInfo

  The file to upload, by its `FullName` property.

## Outputs

None. Run the command with `-Verbose` to see each request.

## Notes

* Without `-RootPath`, `-Destination` must be a full path or a media item ID. Otherwise the command stops with `RootPath is required when Destination is not fully qualified.`
* A refused upload writes an error such as `Upload failed. Forbidden (rid=c5c68e4c)`. Search the SPE log for the `rid` value to see why.

## Examples

### EXAMPLE 1

Upload a file to the server's temp folder. The output below is from SPE 9.0.2.

```powershell
PS> Send-RemoteItem -Session $session -Path "C:\Exports\book72-sample.txt" -RootPath Temp -Destination "book72" -Verbose
VERBOSE: POST https://remotesitecore/-/script/file/Temp/?path=book72/book72-sample.txt& auth=SharedSecret(HMAC,sitecore\admin)
VERBOSE: Body: 21 bytes binary file (C:\Exports\book72-sample.txt)
VERBOSE: Response: 200 OK in 155ms rid=d057fa1b
```

### EXAMPLE 2

Upload an image to a media library folder. The item is named after the file, without its extension.

```powershell
PS> Send-RemoteItem -Session $session -Path "C:\Images\logo.png" -RootPath Media -Destination "Images/"
PS> Invoke-RemoteScript -Session $session -ScriptBlock { Get-ChildItem -Path "master:\media library\Images" | Select-Object Name, TemplateName }

Name TemplateName
---- ------------
logo Image
```

### EXAMPLE 3

Replace the file of an existing media item, by its ID.

```powershell
Send-RemoteItem -Session $session -Path "C:\Images\cover.jpg" -Destination "{04DAD0FD-DB66-4070-881F-17264CA257E1}"
```

### EXAMPLE 4

Upload every image in a folder, leaving the ones already in the media library unchanged.

```powershell
Get-ChildItem -Path "C:\Images" -Filter *.png |
    Send-RemoteItem -Session $session -RootPath Media -Destination "Images/" -SkipExisting
```

### EXAMPLE 5

Upload a zip file to the media library without unpacking it.

```powershell
Compress-Archive -Path "C:\Assets\fonts" -DestinationPath "C:\Assets\fonts.zip"
Send-RemoteItem -Session $session -Path "C:\Assets\fonts.zip" -RootPath Media -Destination "Files/" -SkipUnpack
```

## Related Topics

* [Receive-RemoteItem](receive-remoteitem.md)
* [Start-MediaSyncWatcher](start-mediasyncwatcher.md)
* [Remoting](../../remoting.md#file-and-media-service)
* [File Upload Restrictions](../../security/file-upload-restrictions.md)
