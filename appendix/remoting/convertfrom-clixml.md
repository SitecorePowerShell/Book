# ConvertFrom-CliXml

Deserializes a CliXml string into objects on the client.

## Syntax

```powershell
ConvertFrom-CliXml [-InputObject] <string[]>
```

## Detailed Description

The ConvertFrom-CliXml command in the SPE remoting module reads CliXml, the XML format PowerShell uses for remoting and `Export-Clixml`, and returns the objects it describes. `Invoke-RemoteScript` uses it to read the server's output with the default `-OutputFormat CliXml`.

Most objects come back as deserialized copies: they have the original's properties and type names with `Deserialized.` in front, but no methods. Simple types, such as strings, numbers and dates, come back as the real type.

SPE has a cmdlet of the same name that runs inside Sitecore: see [ConvertFrom-CliXml](../common/convertfrom-clixml.md) in the Common commands.

## Parameters

### -InputObject  &lt;String[]&gt;

The CliXml text. Accepts strings from the pipeline and joins them before reading.

| Aliases |  |
| :--- | :--- |
| Required? | true |
| Position? | 1 |
| Default Value |  |
| Accept Pipeline Input? | true \(ByValue\) |
| Accept Wildcard Characters? | false |

## Inputs

* System.String

## Outputs

* The deserialized objects.

## Notes

* The command doesn't process DTDs or resolve external XML entities in the input.
* An object that can't be deserialized gives a warning and is left out.

## Examples

### EXAMPLE 1

Round-trip an object. The output below is from SPE 9.0.2.

```powershell
PS> $copy = [pscustomobject]@{ Name = "Home"; Count = 3 } | ConvertTo-CliXml | ConvertFrom-CliXml
PS> $copy

Name Count
---- -----
Home     3

PS> $copy.PSObject.TypeNames
Deserialized.System.Management.Automation.PSCustomObject
Deserialized.System.Object
```

### EXAMPLE 2

Read CliXml that a remote script returned as text.

```powershell
$xml = Invoke-RemoteScript -Session $session -OutputFormat Raw -ScriptBlock {
    Get-Item -Path "master:\content\Home" | Select-Object Name, ID | ConvertTo-CliXml
}
$xml | ConvertFrom-CliXml
```

## Related Topics

* [ConvertTo-CliXml](convertto-clixml.md)
* [ConvertFrom-CliXml (Common)](../common/convertfrom-clixml.md)
* [Invoke-RemoteScript](invoke-remotescript.md)
