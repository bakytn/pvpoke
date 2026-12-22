# Managing Let’s Encrypt on Lightsail

Examples use `example.com`. Substitute your public IP or hostname, SSH key, login user, and checkout path when running these commands. HTTP is also available on port 80. If a browser shows “Not secure”, check that the address begins with `https://`.

## Restart the app

Connect from your workstation, then run the remaining commands on Lightsail unless indicated otherwise.

```sh
ssh -i /path/to/your-key.pem ec2-user@example.com
```

```sh
docker restart pvpoke
curl -fsS -o /dev/null -w 'HTTPS %{http_code}\n' https://example.com/pvpoke/src/
```

This guide assumes a container started with **standalone Docker** and the `unless-stopped` restart policy. A restart preserves its mounts. After a host reboot, Docker normally starts the app and systemd resumes renewal checks. If the container was manually stopped, run `docker start pvpoke`. To check both services:

```sh
docker ps -a --filter 'name=^/pvpoke$'
systemctl list-timers --all pvpoke-cert-renew.timer
```

## How HTTPS works

Certbot obtained an IP-address certificate with Let’s Encrypt’s `shortlived` profile using an HTTP-01 challenge. Certbot writes a temporary file under `/path/to/pvpoke/src/.well-known/acme-challenge/`. Apache exposes it at **the site root**, `http://example.com/.well-known/acme-challenge/`. Keep port 80 publicly reachable for renewal and port 443 reachable for the app.

| On the Lightsail host | Purpose |
| --- | --- |
| `/etc/letsencrypt/` | Persistent Certbot account, renewal configuration, certificates, and private keys. Keep this directory private and outside Git. |
| `/etc/letsencrypt/live/pvpoke-ip/` | Apache reads `fullchain.pem` and `privkey.pem` here. They are symlinks into `../../archive/pvpoke-ip/`, so the container mounts **both directories** read-only at their original paths. |
| `/etc/pvpoke-tls/apache-ssl.conf` | Production Apache virtual host that selects the certificate. It replaces the image’s self-signed configuration via a read-only bind mount. |
| `/etc/systemd/system/pvpoke-cert-renew.{service,timer}` | Host units that run the pinned Certbot Docker image twice daily with up to 15 minutes of jitter. After a successful check, the service tests Apache’s configuration and reloads it gracefully. |

The host owns this state. Pulling application updates does not renew certificates, and restarting a container does not require a new certificate. If the public IP changes, the existing certificate identifies the old address.

## Check or troubleshoot renewal

```sh
systemctl cat pvpoke-cert-renew.service pvpoke-cert-renew.timer
sudo journalctl -u pvpoke-cert-renew.service --since '7 days ago' --no-pager
sudo systemctl start pvpoke-cert-renew.service
sudo openssl x509 -in /etc/letsencrypt/live/pvpoke-ip/fullchain.pem -noout -issuer -dates -ext subjectAltName
```

Starting the service checks whether renewal is due. To exercise the HTTP challenge even with a fresh certificate, use the same image and mounts as the service with `--dry-run`. This tests renewal against staging and leaves the production certificate in place.

```sh
docker run --rm \
  -v /etc/letsencrypt:/etc/letsencrypt \
  -v /path/to/pvpoke/src/.well-known:/acme/.well-known \
  certbot/certbot@sha256:413b8d8eecba42541b89c2e0fa9bcc858ac110447371a7f4fd79b789283344dc \
  renew --cert-name pvpoke-ip --non-interactive --dry-run
```

If the timer is disabled, run `sudo systemctl enable --now pvpoke-cert-renew.timer`. If the certificate on disk is current but the browser sees an older one, check the mounts with `docker inspect pvpoke --format '{{json .Mounts}}'`, then run `docker exec pvpoke apache2ctl configtest && docker exec pvpoke apache2ctl graceful`. From your workstation, use the HTTPS `curl` command above to verify what the public endpoint actually serves. A valid response is HTTP 200 with certificate checking enabled.

## Recreate the standalone container

Use this only when you need a replacement container. A plain `docker restart` is sufficient for a restart. The development `docker run` command in the main README omits the production certificate mounts.

First confirm the files exist. Capture the running image ID so the replacement uses the same app version. Choose an unused backup name and keep the old container until you verify HTTPS.

```sh
sudo test -s /etc/letsencrypt/live/pvpoke-ip/fullchain.pem &&
sudo test -s /etc/letsencrypt/live/pvpoke-ip/privkey.pem &&
test -s /etc/pvpoke-tls/apache-ssl.conf &&
test -d /path/to/pvpoke/src/.well-known/acme-challenge
```

Proceed only if those checks succeed:

```sh
image=$(docker inspect --format '{{.Image}}' pvpoke)
backup="pvpoke-backup-$(date +%s)"
docker stop pvpoke && docker rename pvpoke "$backup" &&
docker run -d --name pvpoke --restart unless-stopped -p 80:80 -p 443:443 \
  -v /path/to/pvpoke/src:/var/www/html/pvpoke/src \
  -v /path/to/pvpoke/src/.well-known:/var/www/html/.well-known:ro \
  -v /etc/pvpoke-tls/apache-ssl.conf:/etc/apache2/conf-available/pvpoke-ssl.conf:ro \
  -v /etc/letsencrypt/live/pvpoke-ip:/etc/letsencrypt/live/pvpoke-ip:ro \
  -v /etc/letsencrypt/archive/pvpoke-ip:/etc/letsencrypt/archive/pvpoke-ip:ro \
  "$image"
```

Verify HTTPS and run the renewal dry run above. If the replacement fails, stop it and rename it to an unused name, then restore the saved container with `docker rename "$backup" pvpoke && docker start pvpoke`. Keep the name `pvpoke` for the active container because the renewal service reloads it by name.

## If you switch to Docker Compose

If you migrate from standalone Docker to Compose, use the production override in this repository **together with** the base file. From the repo root:

```sh
cd /path/to/pvpoke
pvpoke_compose() {
  docker compose -f docker/docker-compose.yml -f docker/docker-compose.lightsail.yml "$@"
}
pvpoke_compose config
```

For the first migration, run the file checks above, then `pvpoke_compose build web` while the old app still serves traffic. Stop and rename the standalone container to free the name and ports, as in the backup step above. Run `pvpoke_compose up -d web`, verify public HTTPS, and run the renewal dry run. The same backup procedure lets you roll back.

Once Compose manages the container, use `pvpoke_compose restart web` for ordinary restarts and `pvpoke_compose up -d --build web` after image or mount changes. Use both files for every recreation. The base file alone uses the self-signed development configuration.

For the issuance procedure on a fresh host, see [Let’s Encrypt’s instructions for IP certificates with Certbot](https://letsencrypt.org/2026/03/11/shorter-certs-certbot.html). The example lineage is named `pvpoke-ip`.
