FROM docker.io/ubuntu:24.04

ARG DEBIAN_FRONTEND=noninteractive
# 1. Install system packages
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl git build-essential pkg-config tk-dev openssh-client \
    && rm -rf /var/lib/apt/lists/*

# 2. Copy uv binaries
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# 3. Environment variables
ENV UV_NO_PROGRESS=1 \
    UV_LINK_MODE=copy \
    UV_PROJECT_ENVIRONMENT=/opt/venv \
    VIRTUAL_ENV=/opt/venv \
    PATH="/opt/venv/bin:$PATH"

WORKDIR /tmp/build
COPY pyproject.toml uv.lock ./

ARG PYTHON_VERSION=3.13

# 4. Install dependencies as root
#    We use target=/root/.cache/uv because we are back to being root
RUN --mount=type=cache,target=/root/.cache/uv \
    uv python install ${PYTHON_VERSION} && \
    uv venv /opt/venv --python ${PYTHON_VERSION} && \
    uv sync --frozen --no-install-project

WORKDIR /workspace