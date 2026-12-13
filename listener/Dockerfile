# reveille nwws-oi listener. same base and uv pins as rally's image.
FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e AS builder

COPY --from=ghcr.io/astral-sh/uv:0.13.13@sha256:b22461f453ec935bce4a4c3f81f6a0b108868936a28d19ba268187a561bb27af /uv /usr/local/bin/uv

WORKDIR /app
COPY pyproject.toml uv.lock .python-version ./
COPY src/ src/
RUN uv sync --no-dev --frozen --no-editable

FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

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
