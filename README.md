# certimate for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for certimate 0.4.40,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/certimate-go/certimate
Help / documentation: https://github.com/certimate-go/certimate/blob/main/README.md
Source repository: https://github.com/fe2131-art/tos-certimate
Publisher: fe2131-art

## Package contents

The submitted package (`certimate-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `certimate-fe2131art.lang`, `certimate-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-certimate#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-certimate (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends certificate requests and renewals to the ACME certificate authority you configure (for example Let's Encrypt, Google Trust Services, ZeroSSL, SSL.com or Actalis) and to the DNS provider API you configure for domain validation (over 70 providers supported), plus deployment targets you configure (over 160, such as servers, CDNs and cloud platforms) and notification channels you enable (email, Discord, Slack, Telegram, DingTalk, Feishu, WeCom and others). All of these are sent only after you add a certificate, a deployment or a notification in the application; until then the server sends nothing. No telemetry, analytics or version check is sent by this package. Certificates and settings stay in the app data folder on this NAS (PocketBase SQLite files); nothing else leaves the NAS. This package is not affiliated with or endorsed by the Certimate project (certimate-go).

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends certificate requests and renewals to the ACME certificate authority you configure (for example Let's Encrypt, Google Trust Services, ZeroSSL, SSL.com or Actalis) and to the DNS provider API you configure for domain validation (over 70 providers supported), plus deployment targets you configure (over 160, such as servers, CDNs and cloud platforms) and notification channels you enable (email, Discord, Slack, Telegram, DingTalk, Feishu, WeCom and others). All of these are sent only after you add a certificate, a deployment or a notification in the application; until then the server sends nothing. No telemetry, analytics or version check is sent by this package. Certificates and settings stay in the app data folder on this NAS (PocketBase SQLite files); nothing else leaves the NAS. This package is not affiliated with or endorsed by the Certimate project (certimate-go).
