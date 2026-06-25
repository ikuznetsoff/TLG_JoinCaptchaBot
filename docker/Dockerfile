# syntax=docker/dockerfile:1
#
# Builds the TLG_JoinCaptchaBot from the LOCAL source tree (not from GitHub),
# so your current branch/changes are what gets deployed.
#
# Build context must be the repository root, e.g.:
#   docker build -f docker/Dockerfile -t captcha-bot .
# (the docker/Makefile `build` target already sets this context).

ARG PYTHON_VERSION=3.12-slim-bookworm

################################################################################
# Builder: install build toolchain + Python deps into a user-local prefix
################################################################################
FROM python:${PYTHON_VERSION} AS builder

ENV DEBIAN_FRONTEND=noninteractive \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# Build-time system deps:
#   - build-essential / pkg-config / python3-dev: compile native wheels
#   - libcairo2-dev / libpango1.0-dev: required by manim (video captcha)
RUN apt-get update && apt-get install --no-install-recommends -y \
        build-essential \
        pkg-config \
        python3-dev \
        libcairo2-dev \
        libpango1.0-dev \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /build
COPY requirements.txt ./
RUN pip install --user --requirement requirements.txt

################################################################################
# Runtime: slim image with only runtime libraries + the app code
################################################################################
FROM python:${PYTHON_VERSION} AS app

ARG BOT_USER="nobody"
ARG BOT_GROUP="nogroup"
ARG APP_DIR="/srv/app"

ENV DEBIAN_FRONTEND=noninteractive \
    APP_DIR="${APP_DIR}" \
    # Make the user-local pip prefix copied from the builder importable
    PATH="/home/bot/.local/bin:${PATH}" \
    PYTHONPATH="/home/bot/.local/lib/python3.12/site-packages" \
    PYTHONUNBUFFERED=1

# Runtime-only system deps:
#   - ffmpeg: video captcha rendering (manim)
#   - libcairo2 / libpangocairo: manim text rendering
#   - fonts-dejavu-core: a system font for manim to render with
RUN apt-get update && apt-get install --no-install-recommends -y \
        ffmpeg \
        libcairo2 \
        libpangocairo-1.0-0 \
        fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/*

# Copy installed Python packages from the builder
COPY --from=builder /root/.local /home/bot/.local

# Copy the application source (build context = repo root)
COPY . ${APP_DIR}

# Ensure the data directory exists and the whole tree is owned by the
# unprivileged runtime user. /srv/app/src/data is the persistence point.
RUN mkdir -p ${APP_DIR}/src/data \
    && chown -R ${BOT_USER}:${BOT_GROUP} ${APP_DIR} /home/bot/.local \
    && chmod +x ${APP_DIR}/tools/entrypoint.sh

USER ${BOT_USER}
WORKDIR ${APP_DIR}

# Persist chat configs / allowed-user lists across container rebuilds
VOLUME ["${APP_DIR}/src/data"]

CMD ["./tools/entrypoint.sh"]
