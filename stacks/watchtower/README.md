# Watchtower

Merged changes reach the nodes on their own. Each service's repository builds
an image on every merge to main and publishes it to GHCR, and this Watchtower
pulls it and restarts the container, within about five minutes of the build
finishing.

| Service | Image | Built by | Compose file on the node |
|---|---|---|---|
| Chatter | `ghcr.io/kevinmcaleer/chatter:main` | Chatter `.github/workflows/publish-image.yml` | `ClusteredPi/stacks/chatter` |
| Search | `ghcr.io/kevinmcaleer/kevsrobots-search:main` | kevsrobots.com `publish-search-image.yml` (also nightly) | `ClusteredPi/stacks/search/docker-compose.prod.yml` |
| Projects API | `ghcr.io/kevinmcaleer/kevsrobots-projects-api:main` | kevsrobots.com `publish-projects-api-image.yml` | `kevsrobots.com/stacks/projects-api` |
| Nibsy API | `ghcr.io/kevinmcaleer/kevsrobots-nibsy-api:main` | kevsrobots.com `publish-nibsy-api-image.yml` | `kevsrobots.com/stacks/nibsy-api` |
| Countdown | `ghcr.io/kevinmcaleer/kevsrobots-countdown:main` | kevsrobots.com `publish-countdown-image.yml` | `kevsrobots.com/stacks/countdown` |

Only containers labelled `com.centurylinklabs.watchtower.enable=true` are
touched. Where a `cloudflared` sidecar shares the app's network
(`network_mode: service:...`), Watchtower restarts it onto the new container.

## First time (once per node)

1. **A read-only token (once, anywhere).** GitHub > Settings > Developer
   settings > Personal access tokens > Tokens (classic), scope `read:packages`
   only. Skip it if every image above is public (each package's page on
   GitHub > Package settings > Change visibility).

2. **Log in to GHCR on the node.** This writes `~/.docker/config.json`, which
   both `docker compose pull` and Watchtower read:

   ```bash
   echo <TOKEN> | docker login ghcr.io -u kevinmcaleer --password-stdin
   ```

   If the node has no `~/.docker/config.json` afterwards (a credential helper
   stores it elsewhere), create one with an empty `{}` before step 4, or the
   mount below turns into a folder.

3. **Move each service on that node to its GHCR image** (after the pull
   requests that add the workflows have merged and their first build has
   finished, visible in each repository's Actions tab):

   ```bash
   cd ~/ClusteredPi && git pull
   (cd stacks/chatter && docker compose pull && docker compose up -d)
   (cd stacks/search && docker compose -f docker-compose.prod.yml pull && docker compose -f docker-compose.prod.yml up -d)
   cd ~/kevsrobots.com && git pull
   (cd stacks/projects-api && docker compose pull && docker compose up -d)
   (cd stacks/nibsy-api && docker compose pull && docker compose up -d)
   (cd stacks/countdown && docker compose pull && docker compose up -d)
   ```

   Only the lines for services that run on that node. Never add
   `--remove-orphans` in `stacks/chatter`.

4. **Start Watchtower:**

   ```bash
   cd ~/ClusteredPi/stacks/watchtower
   docker compose up -d
   ```

   If the node already runs `noodleplanner-watchtower` or BetterCAD's
   `watchtower` (`docker ps --filter name=watchtower`), stop that one
   (`docker stop noodleplanner-watchtower`, or remove
   `COMPOSE_PROFILES=autoupdate` from BetterCAD's `.env` and
   `docker compose up -d` there). This one updates their labelled containers
   too, and two Watchtowers would race each other.

5. **Check it.** `docker logs -f watchtower` shows each check. Merge anything to
   one of the repositories, wait for its Actions run, and within five minutes
   `docker ps` shows that container freshly started.

## Day to day

- **Roll back:** set the service's image variable in its `.env` to a
  `sha-<commit>` tag (`CHATTER_IMAGE`, `SEARCH_IMAGE`, `PROJECTS_API_IMAGE`,
  `NIBSY_API_IMAGE`, `COUNTDOWN_IMAGE`) and `docker compose up -d`. A pinned tag never changes,
  so Watchtower leaves it alone. Clear the variable to follow main again.
- **Search content:** search rebuilds nightly at 03:30 UTC. After a big
  publish, run "Publish search image" by hand from kevsrobots.com's Actions
  tab.
- **Nibsy data:** Nibsy reads `web/_data` from the node's kevsrobots.com
  checkout, not from the image, so that still needs a `git pull` on the node.
