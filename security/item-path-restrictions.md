# Item Path Restrictions

{% hint style="warning" %}
**Not in SPE 9.0.** An early 9.0 design restricted remoting access to content paths through `<itemPathRestrictions>` in `Spe.config`. The feature was removed before release ([#1456](https://github.com/SitecorePowerShell/Console/issues/1456)), and the configuration elements and override fields do not exist in the released module.
{% endhint %}

To limit what a remote caller can reach in the content tree, combine these:

- **Sitecore item security on the Impersonated User.** Each [Remoting Client](api-keys.md) runs its scripts as its **Impersonated User**. Create a dedicated user and deny it read access to the subtrees it should not see. Sitecore enforces it for provider commands and for Sitecore API calls alike, so it is the main control. Under a Full Language policy a script can switch Sitecore security off through .NET, which is one more reason to keep **Full Language** unchecked.
- **A tight Allowed Commands list.** A [Remoting Policy](restriction-profiles.md) in Constrained Language rejects any inline script that calls a command not on its list. Leave out the state-changing commands a read-only consumer doesn't need.
- **Constrained Language.** Leave **Full Language** unchecked so scripts can't reach the Sitecore API directly through .NET.
- **Approved Scripts instead of inline code.** For the most sensitive consumers, leave **Allowed Commands** minimal and expose only reviewed Web API scripts through **Approved Scripts**.

`/sitecore/system/Modules/PowerShell/Settings/Access` holds the Remoting Clients and Policies. Deny the Impersonated User read access to it as well, so a remote caller can't list other clients.

## Related topics

- [Remoting Policies](restriction-profiles.md)
- [Remoting Clients](api-keys.md)
- [Users and Roles](users-and-roles.md)
