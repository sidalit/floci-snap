<div align="center">

<img src="snap/gui/floci.png" alt="Floci logo" width="128" />

# Floci

**Run AWS-compatible services locally for development, testing and CI.**

[![floci](https://snapcraft.io/floci/badge.svg)](https://snapcraft.io/floci)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64, arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Floci](https://github.com/floci-io/floci), an AWS emulator with local storage and optional Docker-backed services.

</div>

---

## Getting Started

<a href="https://snapcraft.io/floci"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install floci
export AWS_ENDPOINT_URL=http://127.0.0.1:4566
export AWS_DEFAULT_REGION=us-east-1
export AWS_ACCESS_KEY_ID=test
export AWS_SECRET_ACCESS_KEY=test
aws s3 mb s3://my-bucket
```

The daemon starts automatically. Use your existing AWS CLI or SDK against the endpoint above; no real AWS account is needed. S3, DynamoDB, SQS and other in-process APIs work without Docker.

For Lambda, RDS, ElastiCache, other container-backed services and the web console, install Docker Engine separately and connect its socket:

```bash
sudo snap connect floci:docker
sudo snap restart floci.daemon
```

On systems using the Docker snap, use `sudo snap connect floci:docker docker:docker-daemon`. The connection grants privileged Docker API access. The console starts on demand at [http://127.0.0.1:4566/_floci/ui](http://127.0.0.1:4566/_floci/ui).

## Configure

```bash
sudo snap set floci port=4567 storage-mode=persistent
sudo snap logs floci.daemon
```

| Option | Default | Purpose |
|---|---|---|
| `addr` | `127.0.0.1` | HTTP listener and console binding |
| `port` | `4566` | AWS API port, 1–65535 |
| `storage-mode` | `persistent` | `memory`, `persistent`, `hybrid` or `wal` |
| `region` | `us-east-1` | Default AWS region |
| `base-url` | Empty: `http://localhost:<port>` | Address advertised in API responses |
| `allow-unsafe-network-exposure` | `false` | Required to bind outside loopback |

Changes restart an enabled daemon. For a trusted development network:

```bash
sudo snap set floci addr=0.0.0.0 allow-unsafe-network-exposure=true \
  base-url=http://192.168.1.10:4566
```

State lives in `/var/snap/floci/common/data`. Docker-backed databases use Docker named volumes, which need separate backups. Additional [upstream configuration](https://floci.io/floci/configuration/) goes in `/var/snap/floci/common/config/application.properties`; restart the daemon after editing. The options above take precedence over that file. Shell init hooks go under `/var/snap/floci/common/init/{boot,start,ready,stop,shutdown}.d` and can use tools available inside the snap.

Run an independent foreground instance with upstream environment variables and JVM properties, for example `FLOCI_PORT=4567 FLOCI_BASE_URL=http://localhost:4567 floci`. Its state uses `~/snap/floci/common/data`; upstream's foreground default is memory storage, so set `FLOCI_STORAGE_MODE=persistent` to retain it. For user-selected files on external storage, connect `floci:removable-media`.

## Limitations

- Floci is a development emulator with unauthenticated APIs. Exposing it gives reachable clients control of emulated resources and, when connected, container-backed workloads.
- Docker-backed features and the console require Docker and suitable container networking. Container callbacks must reach Floci; see the [upstream networking configuration](https://floci.io/floci/configuration/environment-variables/). Docker can publish additional service ports.
- The Docker interface does not connect automatically. Connections on Ubuntu Core need the appropriate Snap Store declaration; ordinary Linux hosts can connect manually. No Docker daemon is bundled.
- Init hooks and foreground processes remain confined. Python, boto3 and the AWS CLI are not bundled for hooks; run provisioning scripts on the host against the local endpoint. Host tools, the optional MicroVM launcher and hidden home configuration are not available. This packages the AWS emulator, not the separate `floci-cli` container-management project.
- Refreshes preserve shared data, but reverting a snap does not roll back that data or Docker volumes. Back up before upgrades; use `sudo snap refresh floci` for updates.

## Build

```bash
git clone https://github.com/sidalit/floci-snap.git
cd floci-snap
sudo snap install snapcraft --classic
snapcraft pack
```

```bash
sudo snap install --dangerous ./floci_*.snap
sudo snap logs floci.daemon
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/floci-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/floci-io/floci/issues).

## License

Snap packaging: [MIT](LICENSE).
