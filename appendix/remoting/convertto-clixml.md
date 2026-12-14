# ConvertTo-CliXml

Serializes objects to a CliXml string on the client.

## Syntax

```powershell
ConvertTo-CliXml [-InputObject] <psobject[]>
```

## Detailed Description

The ConvertTo-CliXml command in the SPE remoting module serializes objects to CliXml, the XML format PowerShell uses for remoting and `Export-Clixml`, and returns it as one string. `Invoke-RemoteScript` uses it to send `$using:` values and `-Arguments` to the server.

SPE has a cmdlet of the same name that runs inside Sitecore: see [ConvertTo-CliXml](../common/convertto-clixml.md) in the Common commands. The two produce the same format, so a string made on one side can be read on the other with `ConvertFrom-CliXml`.

## Parameters

### -InputObject  &lt;PSObject[]&gt;

The objects to serialize. Accepts objects from the pipeline, and returns one string for all of them.

| Aliases |  |
| :--- | :--- |
| Required? | true |
| Position? | 1 |
| Default Value |  |
| Accept Pipeline Input? | true \(ByValue\) |
| Accept Wildcard Characters? | false |

## Inputs

* System.Management.Automation.PSObject

## Outputs

* System.String

## Notes

* An object that can't be serialized gives a warning, `Could not serialize <type>`, and is left out.

## Examples

### EXAMPLE 1

Serialize a date and read it back. The output below is from SPE 9.0.2, shortened.

```powershell
PS> $xml = Get-Date -Year 2026 -Month 12 -Day 14 -Hour 9 -Minute 0 -Second 0 | ConvertTo-CliXml
PS> $xml
<Objs Version="1.1.0.1" xmlns="http://schemas.microsoft.com/powershell/2004/04"><Obj RefId="0"><DT>2026-12-14T09:00:00.9041484-06:00</DT>...

PS> $xml | ConvertFrom-CliXml
Monday, December 14, 2026 09:00:00
```

## Related Topics

* [ConvertFrom-CliXml](convertfrom-clixml.md)
* [ConvertTo-CliXml (Common)](../common/convertto-clixml.md)
* [Invoke-RemoteScript](invoke-remotescript.md)
