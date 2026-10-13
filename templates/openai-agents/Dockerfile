# Base image pinned by digest, and the container runs as a non-root user.
#
# A tag is a moving pointer: two builds a week apart can ship different
# userland, so the build is not reproducible and an upstream change arrives with
# no diff here to review. renovate.json in the parent repo keeps the digest
# current.
#
# `USER app` because this is a template a customer's agent runs inside, reached
# over the network. Running as root means any flaw in the agent's own code
# starts with the ability to rewrite the image it is running from.
FROM python:3.12-slim@sha256:a6e34c598f2467ed0e9a8d349809fcd8b5c603269512df273a0bb1784edc11b1

RUN apt-get update && apt-get install -y --no-install-recommends \
    curl tini && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY shared /app/shared
RUN chmod +x /app/shared/start-with-chat-ui.sh

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY agent.py .
COPY entrypoint.sh .
RUN chmod +x entrypoint.sh

RUN mkdir -p /run/1claw

ENV NODE_ENV=production
ENV ONECLAW_DAEMON_SOCKET=/run/1claw/daemon.sock
ENV ONECLAW_FRAMEWORK=openai-agents

EXPOSE 3000

HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=5 \
    CMD curl -sf http://localhost:3000/health || exit 1

# Create an unprivileged user and give it the workdir. Done after the pip
# install so site-packages stays root-owned and read-only to the agent:
# the agent has no reason to be able to rewrite its own dependencies.
RUN useradd --create-home --uid 10001 app && chown -R app:app /app
USER app

ENTRYPOINT ["tini", "--"]
CMD ["./entrypoint.sh"]
