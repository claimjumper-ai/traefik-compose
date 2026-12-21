# traefik-compose

Traefik v3 for one claimjumper.ai host: terminates TLS (Let's Encrypt HTTP-01)
and routes to the other stacks on the same box. One Traefik per host, no
shared proxy, no single point of failure across hosts.

## Deploy

Portainer git-ops stack, first on any host, before the stacks that need it:

- Repository: this repo, branch `main`, compose path `docker-compose.yml`
- Environment variables: see `.env.example` (`ACME_EMAIL`, optional `ACME_CASERVER`)

It creates the docker network `proxy`. Every other stack joins it:

```yaml
services:
  app:
    networks: [proxy]
    labels:
      - traefik.enable=true
      - traefik.http.routers.app.rule=Host(`app.claimjumper.ai`)
      - traefik.http.routers.app.entrypoints=websecure
      - traefik.http.routers.app.tls.certresolver=le
      - traefik.http.services.app.loadbalancer.server.port=8080
networks:
  proxy:
    external: true
```

## Panel-created hosts: pinned subnet

The Backlayer admin panel deploys this repo as each new host's Traefik stack
with `ACME_EMAIL`, as base + override: compose file `docker-compose.yml`,
additional file `docker-compose.panel.yml`. The override pins `proxy` to
`172.18.0.0/16`, so Traefik is always `172.18.0.2` and instances can set
`TRUSTED_PROXY_CIDRS=172.18.0.2/32`.

Existing hosts must not add the override to a running stack: it changes the
network's config hash, so the next `up` stops Traefik and fails to recreate
`proxy` while other stacks are attached. They keep `docker-compose.yml` alone.

## Chat host: chat-edge

`docker-compose.chat.yml` attaches Traefik to the external `chat-edge` network (172.29.0.2); only the host that runs the shared chat (the metarein box) deploys it, as base + this file.

## Rule: the base must deploy on a blank host

`docker-compose.yml` must deploy on a blank host. Whatever only one host has (an external network, a pinned address on it) goes in an override file that only that host deploys: `docker-compose.panel.yml` (panel-created hosts, deployed by the admin panel) and `docker-compose.chat.yml` (the chat host, deployed by its operator).

## Certificates

Staging CA while a host is being rebuilt (untrusted certs, no rate limit).
To switch to production: remove `ACME_CASERVER`, delete the
`traefik_letsencrypt` volume on the host, redeploy.

## Timeouts

`websecure` reads a whole request (body included) for up to 300 s, not
Traefik's default 60 s, so large backlayer transcript uploads over a slow
uplink finish; it matches backlayer's `transcriptUploadWait` (5 min).
writeTimeout stays 0 (streams) and idleTimeout at its default.
