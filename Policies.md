For per-profile browser settings, see [Preferences](https://github.com/Crysthamus/helium-browser-flake/wiki/preferences).<br>
For extension managed settings (and extensions in general), see [Extensions](https://github.com/Crysthamus/helium-browser-flake/wiki/extensions).

This page covers Chromium enterprise policies. On Linux, Helium reads them from
`/etc/chromium/policies/managed/*.json`; the NixOS module writes a single
`helium.json` there. On macOS, however, there is no equivalent JSON file;
instead, Home Manager writes recommended-level policies to macOS user defaults
under `net.imput.helium` for browser policies and
`net.imput.helium.extensions.<id>` for extension policies.

> [!NOTE]
> Policies should generally be used for installing/managing extensions, forcing browser behavior
> or certain organization-wide settings. For per-profile, user adjustable settings
> [Preferences](https://github.com/Crysthamus/helium-browser-flake/wiki/preferences)
> should be used instead.

## Platform Support
| Platform | Installation | Effect? |
| --- | --- | --- |
| Linux | NixOSmodule | Enforced and stored at `/etc/chromium/policies/managed/helium.json` |
| Linux | HomeManager | None :( it does warn you though. |
| macOS | HomeManager | Enforced as `net.imput.helium` and `net.imput.helium.extensions.<id>` user defaults. |

> [!NOTE]
> If you install Helium as package only, you will have to configure
> the policies manually at the places mentioned above.
> Going through the [Chromium docs](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/enterprise/policies.md)
> can be helpful.

## Policy Generation
Policy generation is based only on `extensions` and `extraPolicies`. `settings` and `preferences` do **NOT**
contribute to the policy and are instead written to browser preferences (or Local State).
See [Extensions](https://github.com/Crysthamus/helium-browser-flake/wiki/extensions) for details about extension
policy generation.

> [!IMPORTANT]
> `extraPolicies` is merged last, so it can overrides and replaces generated values
> from `extensions` when they conflict, however it cannot remove generated keys.

## extraPolicies
`extraPolicies` allow you to set raw Chromium policies. It is an attrset of JSON-compatible
values.
```nix
extraPolicies = {
  RestoreOnStartup = 1;
  HomepageLocation = "https://abc.xyz"
};
```
You can visit `helium://policy` to verify if policies are being set properly.
It can also be used to find other policies by ticking the "Show policies with no value set"
checkbox.