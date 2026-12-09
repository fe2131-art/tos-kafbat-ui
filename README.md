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
