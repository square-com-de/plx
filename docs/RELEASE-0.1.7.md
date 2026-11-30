# PLX 0.1.7 Preview — Docker and LoxBerry plugin

Maintenance release: one version for the public Docker image and the dedicated LoxBerry plugin. 0.1.7 is the current and only published release; it contains the same functional changes as the briefly published 0.1.6, which was withdrawn together with all earlier preview releases when the repository was republished with a clean history.

## Changes

- **Service stability:** signing in to Porsche again shortly after a failed status poll no longer ends the PLX service (LoxBerry: restart loop; Docker: container stopped). A refused automatic poll is retried after the five-minute spacing.
- **Account status:** a successful vehicle list lifts an earlier sign-in/access block, so automatic status polling resumes. After a sign-in or access-blocked error, PLX makes no further picture or vehicle-list requests with that session.
- **Clearer messages:** a manual poll without a saved vehicle shows that a vehicle must be selected first, instead of "Porsche unreachable".
- **MQTT delivery:** acknowledgements for large detailed selections are awaited together; the delivery deadline scales with the number of messages.
- **Docker web login limit:** only failed sign-ins within the last 60 seconds count; successful sign-ins no longer lock out an address.
- **LoxBerry uninstall:** the uninstall hook is now named `uninstall/uninstall`, so removing the plugin also removes its own systemd unit.
- **UI:** a background status refresh can no longer briefly show the previous settings right after saving.

## Downloads

- [**PLX-LoxBerry-Plugin-0.1.7.zip — LoxBerry plugin import**](https://github.com/square-com-de/plx/releases/download/v0.1.7/PLX-LoxBerry-Plugin-0.1.7.zip)
- [Docker Compose](https://github.com/square-com-de/plx/releases/download/v0.1.7/compose.yaml)
- [Docker documentation bundle](https://github.com/square-com-de/plx/releases/download/v0.1.7/PLX-Docker-0.1.7.tar.gz)
- [SHA256SUMS](https://github.com/square-com-de/plx/releases/download/v0.1.7/SHA256SUMS) and [manifest](https://github.com/square-com-de/plx/releases/download/v0.1.7/manifest.json)

The public Docker tag is `ghcr.io/square-com-de/plx:0.1.7`; Compose pins the accepted image digest. The Docker bundle contains Compose and documentation, not an offline image. Download the dedicated plugin ZIP for LoxBerry, not GitHub's automatic source ZIP.

## Installation and updates

[English installation](https://github.com/square-com-de/plx/blob/v0.1.7/INSTALL.md) · [Deutsch](https://github.com/square-com-de/plx/blob/v0.1.7/INSTALL.de.md).

**LoxBerry:** company identity is still square | com, the same as 0.1.4 to 0.1.6. Back up private settings/session first and use the plugin manager update; settings and session are preserved. Historical dubctrl packages have a different identity and require a deliberate fresh installation. No automatic updates are enabled.

**Docker:** retain the same project and named data volume. Back up stopped data and Compose first, then update to the reviewed digest. Do not use `down -v`.

## Acceptance and scope

The immutable candidate image and final plugin ZIP are tested before this release is published, without rebuilding or replacing their bytes during promotion. Exact source, image and package checksums are in the attached manifest. Remaining limits are recorded in [release gate #1](https://github.com/square-com-de/plx/issues/1).

This is **Preview**, not Stable/latest. The renamed uninstall hook has not yet been exercised on a physical LoxBerry. Linux/AMD64 is the supported runtime qualification target; real ARM64, physical MQTT Gateway → Loxone Miniserver acceptance, Podman/rootless and native non-LoxBerry runtime remain unqualified. No remote vehicle commands are included.

Existing versioned releases are not overwritten. Own PLX code is MIT; upstream software and Porsche-derived model images retain their separate notices and rights.
