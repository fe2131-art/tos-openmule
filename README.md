# openmule for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for openmule 0.1.1,
packaged unmodified from the official upstream Docker image.
Official site: https://openmule.muttlabs.io
Help / documentation: https://github.com/muttlabs/openmule
Source repository: https://github.com/fe2131-art/tos-openmule
Publisher: fe2131-art

## Package contents

The submitted package (`openmule-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `openmule-fe2131art.lang`, `openmule-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-openmule#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0-or-later licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-openmule (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry or analytics. The app checks for a new version once a day (api.github.com, public release list, no data sent) and downloads the country list once a month (download.db-ip.com). On first start it fetches the server list and Kad contacts from upd.emule-security.org; afterwards it talks only to the eD2K servers and peers you use, and to the notification services you configure (ntfy, Telegram or a webhook). The media player converts unplayable files with the bundled ffmpeg. It runs as a non-root user (65532:65532). There is no fixed default token: the first start prints a random access token once in the container log. Only the web UI port is published, so it runs with a Low ID. The web UI is plain HTTP (no TLS), so keep it on a trusted LAN only and never expose it directly to the internet. Pre-1.0 software.

## Licence

Upstream licence: GPL-3.0-or-later
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry or analytics. The app checks for a new version once a day (api.github.com, public release list, no data sent) and downloads the country list once a month (download.db-ip.com). On first start it fetches the server list and Kad contacts from upd.emule-security.org; afterwards it talks only to the eD2K servers and peers you use, and to the notification services you configure (ntfy, Telegram or a webhook). The media player converts unplayable files with the bundled ffmpeg. It runs as a non-root user (65532:65532). There is no fixed default token: the first start prints a random access token once in the container log. Only the web UI port is published, so it runs with a Low ID. The web UI is plain HTTP (no TLS), so keep it on a trusted LAN only and never expose it directly to the internet. Pre-1.0 software.
