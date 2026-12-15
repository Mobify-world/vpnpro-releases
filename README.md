# VPN Pro Releases

Public releases for the VPN Pro desktop app on macOS and Windows. Each GitHub Release carries the signed installers and a `config.json`, and the app checks the latest release at startup to decide whether to show an update prompt.

## Download

These links always point at the latest published release.

- macOS, universal PKG (Apple Silicon and Intel), signed and notarized: [VPN-Pro-mac.pkg](https://github.com/Mobify-world/vpnpro-releases/releases/latest/download/VPN-Pro-mac.pkg)
- Windows installer for x64 and arm64, signed: [VPN-Pro-win-setup.exe](https://github.com/Mobify-world/vpnpro-releases/releases/latest/download/VPN-Pro-win-setup.exe)

## Updates

At startup the app reads [config.json](https://github.com/Mobify-world/vpnpro-releases/releases/latest/download/config.json) from the latest published release.

If that version is higher than the installed version:

- `force` true shows a full-screen cover asking the user to update.
- `force` false shows a dialog with Update and Ignore on each launch.

If GitHub can't be reached, the app keeps working. Lower or equal versions are ignored. Drafts and pre-releases are never picked up.

## config.json

```json
{
  "version": "1.2.0",
  "force": false,
  "description": "One short line, max 90 characters"
}
```

| Field | Meaning |
| --- | --- |
| `version` | Release version, `X.Y.Z`. Must match the tag `vX.Y.Z`. |
| `force` | `true` shows a full-screen cover. `false` shows a dialog with Update and Ignore. |
| `description` | One short line, max 90 characters. |

## Release assets

Every release needs these files, with these exact names:

- `config.json`
- `VPN-Pro-mac.pkg`
- `VPN-Pro-win-setup.exe`

Tag format: `vX.Y.Z`, matching the `version` field in `config.json`.

## Publishing

Releases are created by the release workflow in the private desktop app repo.

1. Stage the release as a draft.
2. Check both installers and `config.json`.
3. Publish the release.
4. Use `force` true only for breaking or security releases.
5. To roll back a bad release, unpublish it (mark as draft) so the previous release becomes latest again.

## Support

[vpn.pro/contact](https://vpn.pro/contact)
