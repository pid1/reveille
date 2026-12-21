# reveille nwws-oi listener. same base and uv pins as rally's image.
FROM python:3.15-slim@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d AS builder

COPY --from=ghcr.io/astral-sh/uv:0.13.15@sha256:9e1afff0fa28872489c48436636abdb8b81f1a7cb4ad2052e73cb28b834f0027 /uv /usr/local/bin/uv

WORKDIR /app
COPY pyproject.toml uv.lock .python-version ./
COPY src/ src/
RUN uv sync --no-dev --frozen --no-editable

FROM python:3.15-slim@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d

WORKDIR /app
COPY --from=builder /app/.venv .venv
COPY tests/fixtures/ fixtures/

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    STATE_DIR=/data

# not root. the mount point is created and chowned before VOLUME, because
# changes to a declared volume path later in the build are discarded.
RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin app \
    && mkdir -p /data && chown 10001 /data

VOLUME /data
USER 10001

# fixtures ship in the image so a replay can check the rules on the nas
# without opening a second nwws connection:
#   docker exec reveille-listener python -m nwws_listener replay /app/fixtures/TORFWD-0.txt
CMD ["python", "-m", "nwws_listener"]
