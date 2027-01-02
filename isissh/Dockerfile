FROM node:22-bookworm-slim AS cli
RUN npm install -g @openai/codex@0.180.0 && codex --version

FROM python:3.12-slim-bookworm
RUN apt-get update && apt-get install -y --no-install-recommends tmux openssh-client git ca-certificates curl tini ripgrep && rm -rf /var/lib/apt/lists/* \
 && pip install --no-cache-dir aiohttp==3.14.5
COPY --from=cli /usr/local/bin/node /usr/local/bin/node
COPY --from=cli /usr/local/lib/node_modules/@openai /usr/local/lib/node_modules/@openai
RUN ln -s /usr/local/lib/node_modules/@openai/codex/bin/codex.js /usr/local/bin/codex && codex --version
WORKDIR /opt/studio
COPY studio.tar.gz SHA256SUMS ./
RUN sha256sum -c SHA256SUMS && tar xzf studio.tar.gz && rm studio.tar.gz \
 && printf '#!/bin/sh\nexec /usr/local/bin/python3 /opt/studio/ha_tool.pyc "$@"\n' >/usr/local/bin/ha-dev \
 && chmod 755 /usr/local/bin/ha-dev && python3 -c 'import server,ha_tool,chat'
ENV HOME=/data TERM=xterm-256color LANG=C.UTF-8 CODEX_HOME=/data/.codex
ENTRYPOINT ["/usr/bin/tini","--","python3","/opt/studio/server.pyc"]
