# Paseo

Extends the upstream Paseo image with `pi`, `ketch`, `glab`, `gh`, and `mise` in `/usr/local/bin`. The daemon and tools run as `paseo` (UID/GID `1000:1000`).

Build and run from the repository root:

```sh
docker build -f images/paseo/Dockerfile -t paseo:local .
docker run --rm -p 127.0.0.1:6767:6767 \
  -e PASEO_PASSWORD="${PASEO_PASSWORD:?Set PASEO_PASSWORD first}" \
  -e PASEO_RELAY_ENABLED=false \
  -v paseo-home:/home/paseo -v paseo-workspace:/workspace paseo:local
```

For Kubernetes, make sure both mounts are writable by `1000:1000`. The image does not change volume ownership. No tool installation init containers, `/opt/tools` volume, or custom `PATH` are needed.
