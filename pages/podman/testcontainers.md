# Using podman + testcontainers

> also see: https://java.testcontainers.org/supported_docker_environment/#podman
> Requires the user specific socket to be enabled.
> Check with `systemctl --user status podman.socket`

- rootless podman on linux

`export DOCKER_HOST=unix://${XDG_RUNTIME_DIR}/podman/podman.sock`
`export TESTCONTAINERS_RYUK_DISABLED=true`
