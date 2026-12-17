# AgentBase Runtime: listen 0.0.0.0:8080, GET /health -> 200. Build for linux/amd64 (`make docker-build`).
# Two stages: uv and its cache stay in the builder; the runtime image only gets Python, the venv and the code.
# Base images are pinned by digest (the tag stays for readability): a build never changes under you. Dependabot's
# docker ecosystem proposes the new digests; both Dockerfiles of these skills move together (check_skills.py).
FROM ghcr.io/astral-sh/uv:0.13@sha256:8378047194bd6f361220fb1a9af9cebb3f348ae967f2c7d5997d47fc3dd64fe9 AS uv
FROM python:3.15-slim@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d AS builder

COPY --from=uv /uv /bin/uv

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=never

WORKDIR /app

# Dependency layer (cache-friendly): copy only the lockfile first
COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-dev --no-install-project

COPY . .
RUN uv sync --locked --no-dev && python -m compileall -q main.py app

# python:3.13-slim ships /usr/share/zoneinfo; the tzdata package in the venv covers APP_TIMEZONE regardless
FROM python:3.15-slim@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d

# Release shown in Langfuse (tracing `release`) = the image tag: `make docker-build` and CI pass --build-arg.
# A deploy env file must not set AGENT_VERSION (it would override this value).
ARG AGENT_VERSION=dev
ENV AGENT_VERSION=$AGENT_VERSION \
    PYTHONUNBUFFERED=1 \
    PATH="/app/.venv/bin:$PATH"

RUN useradd --create-home --uid 10001 agent
WORKDIR /app
# Code and venv stay owned by root (read-only for the agent user) — no `chown -R` layer
COPY --from=builder /app /app
USER agent

EXPOSE 8080
CMD ["python", "main.py"]
