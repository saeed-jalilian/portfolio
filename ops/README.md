# Deployment (Ubuntu server, Caddy)

The site is plain static files. The server builds them from this GitHub repository and Caddy serves them on `saeed-jalilian.ir`.

The server is shared with another project (mia-candle), which owns Caddy and HAProxy on ports 80/443. The portfolio only adds a drop-in Caddy site and its hostnames, and never edits the other project's files.

```
ops/
  bootstrap-server.sh   one-time install, safe to repeat; --ops-only refreshes scripts and the Caddy site
  deploy.sh [ref]       build a new release beside the live one, check it, switch the link
  rollback.sh [name]    point `current` back at an earlier release
  doctor.sh             read-only health report (exit 1 on any failure)
  remote.sh             run the above from your laptop over SSH (no arguments = menu)
  deploy.env.example    -> /etc/portfolio/deploy.env (domain, repo, build; all optional)
  templates/            the Caddy site
```

Server layout: `/opt/portfolio-ops` (root-owned scripts), `/etc/portfolio/deploy.env`, `/srv/portfolio/{repo.git,releases/<time>-<sha>,current,logs}` (user `portfolio`), `/etc/caddy/sites.d/portfolio.caddy`, and the hostnames in `/etc/haproxy/extra-{sni,http}.lst`. Only `out/` is kept per release (the last 5).

## First install

1. The server's existing Caddy and HAProxy setup must provide two hooks: an `import /etc/caddy/sites.d/*.caddy` line in the Caddyfile, and HAProxy hostname lists in `/etc/haproxy/extra-sni.lst` and `/etc/haproxy/extra-http.lst`. On this server they come from the other project's own ops scripts. The bootstrap here refuses to continue without them.
2. DNS: `A` records for `saeed-jalilian.ir` and `www` pointing to the server (DNS only, not proxied, so Caddy can get certificates).
3. Copy the scripts and bootstrap: `SERVER=<ssh alias> ops/remote.sh update-ops` (runs `bootstrap-server.sh` as root).
4. `SERVER=<ssh alias> ops/remote.sh deploy`, then `ops/remote.sh doctor`.

## Every deploy

```bash
git push origin main
ops/remote.sh deploy          # or: ops/remote.sh deploy v1.2   (branch, tag or commit)
```

`pnpm deploy:server` runs the same deploy.

`SERVER` is an ssh alias or `user@host`; it is remembered in `~/.config/portfolio-ops/server`. `deploy` refuses when local `main` differs from `origin/main`, because the server builds from GitHub. The live site keeps serving during the build and switches with one atomic link swap; if the new release does not answer 200, it goes back by itself. `ops/remote.sh rollback` undoes a deploy and `ops/remote.sh logs` shows the last log.

## Changing the domain

Edit `SITE_HOST` in `/etc/portfolio/deploy.env`, run `ops/remote.sh update-ops`, and remove the old name from `/etc/haproxy/extra-*.lst` by hand.

## Keeping both projects in step

If the other project's server setup is ever re-run from a version without the hooks, the portfolio site goes offline until `ops/remote.sh update-ops` is run here again.
