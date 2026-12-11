# Kafbat UI for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Kafbat UI](https://github.com/kafbat/kafka-ui)
— a web UI for Apache Kafka clusters — for
TerraMaster NAS devices running TOS 7.0+.

Single container. It is a management UI, not a
broker: your own Kafka cluster is required,
added in the wizard after signing in. Sign in
as `admin` with the password generated on first
start and saved as `.password` in the app
folder; no credential is packaged. Cluster
configuration stays in the app folder. Packaged
from the official Kafbat container image,
`kafbat/kafka-ui:v1.5.1` (amd64 + arm64).

## License

Kafbat UI is released under the **Apache-2.0**
license; see `upstream-LICENSE.txt`.

## First run

It serves plain HTTP while handling Kafka
credentials and messages, so use it only on a
trusted LAN and never expose it to the
internet. The first download is about 220 MB.

## Package contents

The submitted package
(`kafbat-ui-fe2131art.tar.gz`, one per
architecture) contains `config.ini`,
`docker-compose.yml`, `kafbat-ui-fe2131art.lang`
and `kafbat-ui-fe2131art.svg`. Run
`python3 build_packages.py` to rebuild both
architecture archives deterministically into
`dist/`; the rebuild is byte-identical to the
submitted packages.

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-kafbat-ui#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
