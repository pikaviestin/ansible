# docker.pikaviestin.fi on podman

Migrated from docker + traefik on 2026-11-14. Docker (docker-ce, containerd,
its apt repo and `/var/lib/docker`) was removed from the host on 2026-11-15,
so there is no docker rollback.

## Layout

- `uumas.podman.podman` installs podman; `roles/podman_services` runs each
  service as Quadlet units through `uumas.podman.service`:
  authentik (+ valkey, worker), cinny (deprecated, replaced by sable), element,
  sable.
- One host caddy (`uumas.general.caddy` / `uumas.general.vhost`) proxies to
  ports published on localhost:

  | Domain | Port |
  |---|---|
  | login.pikaviestin.fi | 9000 |
  | cinny.pikaviestin.fi | 8081 |
  | chat.pikaviestin.fi | 8082 (container listens on 8080: the image's unprivileged nginx can't bind :80 under podman) |
  | sable.pikaviestin.fi | 8084 |
  | jarkkaa.fi | 4000 |

- Mobilizon is a compose project in `/etc/docker/compose/docker-mobilizon`
  (its database and uploads live there too), run with `podman compose`.
  The provider is Debian's `docker-compose` package; a
  `docker-compose.override.yml` publishes the app on `127.0.0.1:4000`.
- Authentik's worker has no container socket, so only the embedded outpost works.

```bash
ansible-playbook -D playbooks/podman-containers.yml
```

## Host notes

- Containers created before docker was removed use `runc` (Debian package);
  newer ones use podman's default `crun`. Keep `runc` installed until those
  containers have been recreated.
- `/etc/docker` now only holds the mobilizon compose project.

## Follow-ups

- Port mobilizon into `uumas.podman.service` (needs its `.env` secrets in vault)
  and move it out of `/etc/docker`.
