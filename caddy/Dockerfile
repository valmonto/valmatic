# syntax=docker/dockerfile:1.7
# The app's gateway: the web build inside Caddy. See caddy/README.md.
FROM node:26.15.0-alpine AS base
RUN npm install -g pnpm@12.29.0
# Before every `pnpm run`/`exec`, pnpm checks that node_modules still matches
# the manifests by comparing file times. In this image the install runs on
# manifests stamped 2000-01-01 (see the manifests stage) and the source lands
# later with its real times, so the check would always see a "changed"
# manifest, start a full `pnpm install`, and then refuse to purge the filtered
# node_modules without a TTY (ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY).
# The install step in the builder is the source of truth here; skip the check.
# pnpm 11+ reads pnpm_config_*, not npm_config_*.
ENV pnpm_config_verify_deps_before_run=false

# --- Dependency manifests, nothing else ---
# What decides an install is the lockfile, the workspace config and every
# package.json, never a line of code. This stage sees the whole context (a
# copy and a find, seconds), but its OUTPUT is only those files, and BuildKit
# keys a `COPY --from` on what it copies. A code change re-runs this stage and
# still hits the cache for the install below.
# `bin/` folders come along because pnpm links a workspace package's bin at
# install time (packages/database's db-migrate). Timestamps are pinned because
# the `COPY --from` key includes them and this stage re-runs on every change;
# fresh times would defeat the point.
FROM base AS manifests
WORKDIR /src
COPY . .
RUN mkdir /out \
 && cp package.json pnpm-lock.yaml pnpm-workspace.yaml .npmrc /out/ \
 && find apps packages -mindepth 2 -maxdepth 2 \( -name package.json -o -name bin \) \
    | tar -cf - -T - | tar -xf - -C /out \
 && find /out -exec touch -h -d '2000-01-01 00:00:00' {} +

# Build stage
FROM base AS builder
WORKDIR /app

# Dependencies first, source second: the install is keyed on the manifests
# alone, so a code change reuses the installed layer whole. The install used
# to run after the source was copied, on the theory that the cache-mounted
# store made a re-install cheap. It was not: nothing was downloaded, yet
# linking into node_modules cost a descendant 1m21s on the API and 3m45s per
# web build, on every deploy.
COPY --from=manifests /out ./

# `pnpm fetch` has no filter: it primes the store from the ENTIRE monorepo
# lockfile — React Native and Expo included — to build one app that needs a
# fraction of it. A filtered install fetches only this app's closure, and the
# store lives in a build cache shared by every image and every build, so a
# lockfile change re-resolves just what moved.
RUN --mount=type=cache,id=pnpm-store,target=/pnpm-store \
    pnpm install --frozen-lockfile --filter @pkg/web... --store-dir /pnpm-store

COPY packages ./packages
COPY apps/web ./apps/web
# Vite inlines VITE_* at BUILD time. Unset unless passed (compose.e2e.yml
# turns on open signup this way).
ARG VITE_PUBLIC_REGISTRATION_ENABLED
RUN pnpm --filter @pkg/web... build

# The front door: Caddy serves the built files and load-balances /api across
# the api copies (caddy/app.caddy). Exact version; the weekly dependency task
# bumps it.
FROM caddy:2.11.9-alpine AS runner

COPY caddy/Caddyfile caddy/e2e.Caddyfile caddy/app.caddy /etc/caddy/
COPY --from=builder /app/apps/web/dist /srv

# OS security fixes the base image does not have yet. OS_REFRESH_DATE is
# today's date (Specbook passes it), so this re-runs once a day and the
# layers above stay cached. See Specbook's docs/vulnerabilities.md.
ARG OS_REFRESH_DATE
RUN apk upgrade --no-cache

EXPOSE 3000

# Not root: Caddy only reads /etc/caddy and /srv, and 3000 is above the ports only root may
# bind. The files stay root-owned, so the server cannot rewrite the site it
# serves. See apps/api/Dockerfile.
USER nobody

CMD ["caddy", "run", "--config", "/etc/caddy/Caddyfile", "--adapter", "caddyfile"]
