[← Orientation](../README.md)

# Event setup and deployment

## Generated content workflow

Raw volunteer photos go under the gitignored `content-input/volunteers/<team>/`
tree. `content/asset-manifest.json` documents the reviewed output contract.
The template set is fixed at exactly 15 references: 14 unique two-person
templates and one three-person template. Approved meme references are installed
under `content/generated-assets/meme-references/`.

Approved mystery sources are square, text-free real photographs. `pnpm content:tiles` crops
each real source into its 7×4 set of 28 portrait WebP tiles. Coordinates remain
in private manifests and are never sent through participant APIs. See
`content/generated-assets/README.md` for the exact tree.

Runtime SVG stand-ins keep the game usable only in development/demo mode until
the organiser supplies real assets. Production requires an approved, complete
content bundle; `/ready` fails closed if anything is missing.

## Production environment

Copy `.env.example` into the Dokploy environment and replace every placeholder
with an independently generated random value:

```bash
openssl rand -base64 36
```

Production startup refuses weak/missing staff and session configuration. The
container contract is:

```text
port: 3000
database: /data/orientation.sqlite
captures: /data/media/event-main
volume: /data
approved content: /content (read-only)
```

Every production secret must be independently generated, at least 32 characters,
and must not contain demo/placeholder/example text. `SITE_URL` must be the public
HTTPS origin. The image includes the repository's `content/` directory; a
separately managed approved bundle may instead be mounted read-only at
`/content`.

The first start seeds exactly 20 fixed animal teams and volunteer slots.
After the persistent volume exists, run this once inside the app container to
rotate/provision the fixed volunteer credentials and print all private links:

```bash
node dist-server/server/provision-access.js
```

Do not share host/projector links with participants.

## Dokploy + Traefik deployment

1. Create one Dokploy application from
   `https://github.com/Phloraxx/mulearn-orientation`.
2. Select Dockerfile build, repository root context, and internal port `3000`.
3. Attach a named persistent volume such as `orientation-data` at `/data`. If
   content is managed separately, mount the approved bundle read-only at
   `/content`.
4. Add every variable from `.env.example`, using strong unique values. Keep
   `SITE_URL=https://orientation.mulearnscet.in`.
5. Configure the Dokploy domain `orientation.mulearnscet.in`, enable HTTPS, and
   route every path to this one service.
6. Ensure Traefik response buffering is disabled for `text/event-stream` and the
   idle timeout is above 30 seconds. The app emits 15-second SSE heartbeats and
   every client fetches an authoritative snapshot after reconnect.
7. Deploy and wait for both `/health` and `/ready` to return HTTP 200.
8. Run `node dist-server/server/provision-access.js` in the running container and distribute the 20
   resulting volunteer links plus the host/projector links privately.
9. Run `CONTENT_DIR=/path/to/approved-content pnpm content:validate`,
   `pnpm test`, and `pnpm simulate:550` against the release commit before
   opening registration.
10. Verify persistence by joining one test participant, restarting the container,
    confirming restoration, and deleting/deactivating that test record in Host recovery.
11. Create the `orientation` DNS record to the existing Dokploy/Traefik ingress.
    Do not alter the root domain or other subdomains.
12. Snapshot `/data/orientation.sqlite`, `/data/orientation.sqlite-wal` when
    applicable, final manifests, and media content after the dress rehearsal.

For a local container rehearsal:

```bash
cp .env.example .env
# replace every secret first
docker compose up --build
curl -fsS http://localhost:3000/ready
```

## Event access patterns

The provision command prints exact links following these patterns:

```text
https://orientation.mulearnscet.in/volunteer/lion?t=<private-team-token>
https://orientation.mulearnscet.in/host?t=<host-secret>
https://orientation.mulearnscet.in/projector?t=<projector-secret>
```

After successful bootstrap the query secret is removed from browser history and a
time-limited HttpOnly cookie is used.
