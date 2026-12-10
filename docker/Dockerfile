# syntax=docker/dockerfile:1
# Googich Takeaway container image.
# Base images are pinned by digest; Dependabot proposes updates.

FROM ghcr.io/astral-sh/uv:0.13.14@sha256:c27ad011934a5ce853963fef628d402706dac38f6621bf9ccdae416e8fb225e8 AS uv

FROM python:3.14-slim-trixie@sha256:51dafde81dbdb6ebde285137a295cf18a47ca95234fe388a343719cb97305b3d AS build
COPY --from=uv /uv /usr/local/bin/uv
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=never
WORKDIR /app
# Dependencies first, from the lockfile only, so this layer is cached across code changes.
COPY pyproject.toml uv.lock README.md LICENSE CHANGELOG.md ./
RUN uv sync --locked --no-dev --no-install-project
COPY src ./src
COPY deploy/updater ./deploy/updater
RUN uv sync --locked --no-dev --no-editable

FROM python:3.14-slim-trixie@sha256:51dafde81dbdb6ebde285137a295cf18a47ca95234fe388a343719cb97305b3d
LABEL org.opencontainers.image.title="Googich Takeaway" \
      org.opencontainers.image.description="Moves Google Photos into Immich using Google Takeout archives" \
      org.opencontainers.image.source="https://github.com/aistuartai/Googich_takeaway" \
      org.opencontainers.image.licenses="MIT"
RUN groupadd --gid 10001 googich \
 && useradd --uid 10001 --gid googich --no-create-home --home-dir /data --shell /usr/sbin/nologin googich \
 && mkdir -p /data && chown googich:googich /data && chmod 700 /data
COPY --from=build --chown=root:root /app/.venv /app/.venv
ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    GOOGICH_STATE=/data/state.db \
    GOOGICH_HOST=0.0.0.0 \
    GOOGICH_PORT=8080
USER googich
WORKDIR /data
VOLUME ["/data"]
EXPOSE 8080
HEALTHCHECK --interval=60s --timeout=5s --start-period=20s --retries=3 \
  CMD ["python", "-c", "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8080/healthz', timeout=4).status == 200 else 1)"]
ENTRYPOINT ["googich", "serve"]
