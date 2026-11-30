# Changelog

## 0.1.7 Preview

- Republished from a clean repository history; all earlier preview releases withdrawn. Same functional changes as 0.1.6.
- Release tooling stores the historical LoxBerry identity only as a hash.

## 0.1.6 Preview (withdrawn)

- Fix PLX service exit when signing in again within five minutes of a failed status poll; refused automatic polls are retried later.
- Lift a sign-in/access block after a successful vehicle list; skip picture/vehicle requests after sign-in or access-blocked errors.
- Show the validation message for a poll without a saved vehicle.
- Await MQTT acknowledgements together; deadline scales with message count.
- Docker web login limit counts only recent failures.
- Rename the LoxBerry uninstall hook to `uninstall/uninstall`.
- Prevent a stale background status refresh from overwriting freshly saved settings.

## 0.1.5 Preview

- Show independent broker connection status and clear save feedback in German and English.
- Save MQTT selections during broker outages; privately queue only explicitly deselected retained routes and retry after reconnection. Reselection cancels pending deletion.
- Report safe broker failure categories without exposing credentials; preserve Porsche status independently.
- No catalogue-wide retained-topic purge. Existing public releases remain unchanged.


## 0.1.4 Preview — LoxBerry new installation only

- Company author square | com and contact plx@square-com.de create a new LoxBerry plugin identity. Not an in-place upgrade; no automatic state migration.
- Render plugin package version in its UI badge; Docker source/interface/image stay on 0.1.3.
- Dedicated plugin-only build/publication workflow, archive checks and source manifest. No running container change.

## 0.1.3 Preview

- Replace the former crest app icon with the exact user-selected original PLX artwork, in UI, README, plugin and container assets.
- Regenerate simulated preview screenshots and record artwork provenance; no Porsche/API/MQTT behavior changes.


## 0.1.2 Preview — prepared, not published

- Recognize TLS termination only from explicitly configured immediate proxy IPs and one unambiguous X-Forwarded-Proto value.
- Upgrade pre-fix/plain-HTTP PHP sessions to a new Secure cookie on first recognized HTTPS request; retain CSRF protection.
- Block login, CAPTCHA and configuration submission in HTTP browser pages before sending credentials; direct HTTPS and Docker HTTPS stay supported.
- Local proxy trust config survives official plugin updates and is excluded from distributed ZIPs. See docs/REVERSE-PROXY.md.

## 0.1.1 Preview

- One Compose path with server host as the only required setting, LAN default, persistent generated password and matching TLS SAN.
- Early host/certificate errors, verified local health check and legacy external-secret compatibility.
- Correct data-age guidance for simple/detailed MQTT and nonce-protected login language switch.
- No first-start mode chooser, no vehicle commands, no production activation implied.

## 0.1.0 Preview — unreleased

- Standalone HTTPS Docker deployment for AMD64/ARM64 and LoxBerry 4 plugin.
- Independent Porsche session, account sign-in/CAPTCHA and token renewal.
- Vehicle selection, account-provided vehicle image, compact overview and searchable parameters.
- German/English interface with aligned header and subtle Porsche connection indicator.
- Simple MQTT: one selected value per topic; tire pressure as a number in bar, missing values as `null`.
- Optional detailed MQTT, Loxone XML and CSV mappings.
- Fixed LoxBerry upgrade data loss: stop the plugin service and preserve private state before the installer purges old directories.
- MIT license for original PLX code; third-party dependencies/branding retain their own terms.
- Bilingual project pages, installation/manual, feedback templates and release overview, using the public Hue2Lox documentation structure as a reference.

See [test evidence](docs/TESTS.md) and [release limits](RELEASE.md). This is not a publication announcement.
