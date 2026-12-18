# syntax=docker/dockerfile:1.7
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
    pnpm install --frozen-lockfile --filter @pkg/api... --store-dir /pnpm-store

COPY packages ./packages
COPY apps/api ./apps/api
RUN pnpm --filter @pkg/api... build

# `pnpm deploy` emits ONE package plus its production dependencies, flattened
# and self-contained. Copying the builder's node_modules instead ships the whole
# monorepo's dependency graph — React Native, Expo, Hermes, the linter binaries —
# into an image whose entrypoint is `node dist/main.js`. That was 2.1 GB crossing
# a network on every deploy.
# inject-workspace-packages is set HERE rather than in pnpm-workspace.yaml:
# repo-wide it would copy workspace packages instead of symlinking them, which
# breaks watch-mode development. `deploy` needs it to resolve a workspace
# package's own dependencies (@pkg/server declares @nestjs/jwt as both a
# dependency and a peer; --legacy resolves neither).
RUN --mount=type=cache,id=pnpm-store,target=/pnpm-store \
    pnpm --filter @pkg/api deploy --prod /prod \
      --store-dir /pnpm-store \
      --config.inject-workspace-packages=true

# Production stage
FROM node:26.15.0-alpine AS runner
WORKDIR /app

# Build identity, served by /health. Passed by the deploy workflow
# (`GIT_SHA=$(git rev-parse HEAD)` via compose build args) — never hand-set.
# Left empty (local builds) the app reports `sha: null`, which is the truth.
ARG GIT_SHA=
ARG BUILT_AT=
ENV GIT_SHA=$GIT_SHA \
    BUILT_AT=$BUILT_AT

COPY --from=builder /prod ./

# Copy entrypoint script and make executable
COPY --from=builder /app/apps/api/docker-entrypoint.sh /docker-entrypoint.sh
RUN chmod +x /docker-entrypoint.sh

# OS security fixes the base image does not have yet. OS_REFRESH_DATE is
# today's date (Specbook passes it), so this re-runs once a day and the
# layers above stay cached. See Specbook's docs/vulnerabilities.md.
ARG OS_REFRESH_DATE
RUN apk upgrade --no-cache

EXPOSE 3001

# Not root. The API, and the migrate CLI compose runs from this image, only
# read their files: logs go to stdout, attachments go to object storage, and
# nothing is written under /app. So the files stay root-owned and read-only to
# the process, and code that ever ran here uninvited can neither rewrite the
# app nor act as root in the container. If something later needs a writable
# path, give it its own directory owned by node, made above this line.
USER node

ENTRYPOINT ["/docker-entrypoint.sh"]
