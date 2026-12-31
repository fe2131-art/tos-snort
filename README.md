# snort for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for snort 0.5.6,
packaged unmodified from the official upstream Docker image.
Official site: https://snort.social
Help / documentation: https://github.com/v0l/snort
Source repository: https://github.com/fe2131-art/tos-snort
Publisher: fe2131-art

## Package contents

The submitted package is released as `snort_x86_64.tar.gz` and
`snort_aarch64.tar.gz` (attached to this repository's Releases) and
submitted to the portal as `snort-fe2131art_0.5.6_x86_64.tar.gz`
and `snort-fe2131art_0.5.6_aarch64.tar.gz`; it contains exactly
four files at the root:
`config.ini`, `snort-fe2131art.lang`, `snort-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-snort#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-snort (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: connecting to Nostr relays is its core function. The server backfills its in-memory mirror from 4 public relays (relay.snort.social, nos.lol, relay.damus.io, relay.primal.net) and the browser connects to the default public relays directly; relays are a decentralized network, no account, API key or central service is needed, and you can change the relay list. NIP-05 names and LNURL are resolved through a proxy to the author's api.snort.social. The browser sends anonymous usage events (event name, hostname, referrer, page URL; no keys, no public keys, no event contents) to the author's pa.v0l.io analytics; it is on by default and can be turned off in Settings. There is no update check and no server-side telemetry. It runs as a non-root user (1000:1000). There is no server-side account and no default password: sign in with your Nostr key, which stays in your browser. Plain HTTP, trusted LAN only.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: connecting to Nostr relays is its core function. The server backfills its in-memory mirror from 4 public relays (relay.snort.social, nos.lol, relay.damus.io, relay.primal.net) and the browser connects to the default public relays directly; relays are a decentralized network, no account, API key or central service is needed, and you can change the relay list. NIP-05 names and LNURL are resolved through a proxy to the author's api.snort.social. The browser sends anonymous usage events (event name, hostname, referrer, page URL; no keys, no public keys, no event contents) to the author's pa.v0l.io analytics; it is on by default and can be turned off in Settings. There is no update check and no server-side telemetry. It runs as a non-root user (1000:1000). There is no server-side account and no default password: sign in with your Nostr key, which stays in your browser. Plain HTTP, trusted LAN only.
