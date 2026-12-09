# Trusted Scripts

{% hint style="warning" %}
**Not in SPE 9.0.** An early 9.0 design included a Trusted Scripts registry under `Settings/Remoting/Trusted Scripts`. It was removed before release, and the `Trusted Script` template does not exist in the released module.
{% endhint %}

A [Remoting Policy](restriction-profiles.md)'s **Approved Scripts** field replaces it. Approved Scripts lists the Web API scripts that a caller under that policy may run by name through the `/-/script/v2/` endpoint. A Web API script that is not listed returns 403.

Two differences from the old design:

- **Approval is set per policy.** There is no global trust list. Each policy approves its own scripts.
- **Approval doesn't change the language mode.** An approved script runs in its policy's language mode, the same as an inline script. A script that needs .NET access must run under a policy with **Full Language** checked.

See [Remoting Policies](restriction-profiles.md#how-a-request-is-checked) for how inline and Web API scripts are checked, and [Web API](../modules/integration-points/web-api.md) for writing scripts that callers run by name.
