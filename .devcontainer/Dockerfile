FROM eclipse-temurin:21-jdk-noble

# Node 24 (REA needs >=22.19)
COPY --from=node:24-bookworm-slim /usr/local/bin/node /usr/local/bin/
COPY --from=node:24-bookworm-slim /usr/local/lib/node_modules /usr/local/lib/node_modules
RUN ln -s /usr/local/lib/node_modules/npm/bin/npm-cli.js /usr/local/bin/npm \
 && ln -s /usr/local/lib/node_modules/npm/bin/npx-cli.js /usr/local/bin/npx \
 && apt-get update && apt-get install -y --no-install-recommends procps unzip curl git sudo \
 && rm -rf /var/lib/apt/lists/*

# Ghidra 12.1.4 (version REA verifies against)
RUN curl -fsSL -o /tmp/g.zip https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_12.1.4_build/ghidra_12.1.4_PUBLIC_20260921.zip \
 && unzip -q /tmp/g.zip -d /opt && mv /opt/ghidra_12.1.4_PUBLIC /opt/ghidra && rm /tmp/g.zip
ENV GHIDRA_INSTALL_DIR=/opt/ghidra

# JADX engine pinned by REA (docs/android-analysis.md)
RUN mkdir -p /opt/jadx && curl -fsSL -o /opt/jadx/jadx-headless-mcp-0.7.1-all.jar https://github.com/1013503897/jadx-headless-mcp/releases/download/v0.7.1/jadx-headless-mcp-0.7.1-all.jar \
 && echo '6e5eacf500b64292bfb73c49797c1958f6ee44646e43e868039ae7feb573ff75  /opt/jadx/jadx-headless-mcp-0.7.1-all.jar' | sha256sum -c -
ENV REA_JADX_MCP_JAR=/opt/jadx/jadx-headless-mcp-0.7.1-all.jar

RUN npm install -g rea-agents@6.4.0

# Chromium matching REA's playwright-core (Ubuntu's chromium is snap-only)
ENV PLAYWRIGHT_BROWSERS_PATH=/opt/ms-playwright
RUN npx -y playwright-core@1.58.2 install --with-deps chromium \
 && ln -s "$(find /opt/ms-playwright -path '*chrome-linux*/chrome' -type f | head -1)" /usr/local/bin/chromium \
 && chmod -R a+rX /opt/ms-playwright
ENV REA_BROWSER_EXECUTABLE=/usr/local/bin/chromium
ENV REA_BROWSER_NO_SANDBOX=true

# Create non-root devcontainer users with bash and passwordless sudo
RUN id -u vscode >/dev/null 2>&1 || useradd -m -s /bin/bash vscode \
 && id -u rea >/dev/null 2>&1 || useradd -m -s /bin/bash rea \
 && echo "vscode ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/vscode \
 && echo "rea ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/rea \
 && chmod 0440 /etc/sudoers.d/vscode /etc/sudoers.d/rea

USER vscode
WORKDIR /targets