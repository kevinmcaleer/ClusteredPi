# Chatter stack

Chatter (comments, likes and kevsrobots accounts) for kevsrobots.com, served at chatter.kevsrobots.com and
accounts.kevsrobots.com through the Cloudflare tunnel in this stack. Source: https://github.com/kevinmcaleer/chatter

## Updates

Automatic. Every merge to Chatter's main publishes `ghcr.io/kevinmcaleer/chatter:main`, and the Watchtower on each
node (`../watchtower`) restarts Chatter on it within about five minutes.

## First time on a node

```
cd ~/ClusteredPi && git pull
cd stacks/chatter
docker compose pull && docker compose up -d
```

Copy `.env.example` to `.env` and fill it in first if the node has none. Never add `--remove-orphans`. Then start
`../watchtower` once if the node doesn't run it yet.

To pin a build, set `CHATTER_IMAGE=ghcr.io/kevinmcaleer/chatter:sha-<commit>` in `.env` and `docker compose up -d`.
