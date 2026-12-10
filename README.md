# lavinmq for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for lavinmq 2.12.1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/cloudamqp/lavinmq
Help / documentation: https://lavinmq.com/
Publisher: fe2131-art

## Package contents

The submitted package (`lavinmq-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `lavinmq-fe2131art.lang`, `lavinmq-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no external service is contacted by default; queues, messages, users and settings stay on this NAS. Federation and shovel links connect only to brokers the administrator configures in the management interface. Root-start exemption: the official cloudamqp/lavinmq image declares no user and LavinMQ must start as root to write its data folder /var/lib/lavinmq; the image has no privilege-drop step

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no external service is contacted by default; queues, messages, users and settings stay on this NAS. Federation and shovel links connect only to brokers the administrator configures in the management interface.
