# TODO

- [ ] Update upstream generator templates to provide and use the required boolean helpers, scope `DEBIAN_FRONTEND=noninteractive` to package commands, remove generated trailing whitespace and extra end-of-file blank lines, regenerate this repo, and rerun the syntax, reference, and diff checks.
- [ ] Fix the generated entrypoint's `HEALTH_ENDPOINTS` default so an image-provided endpoint can be loaded for healthcheck invocations, then move `rootfs/usr/local/etc/docker/env/10-healthcheck.sh` into the supported functions location and remove the retired env directory.
