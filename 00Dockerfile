# OpenWA - Hugging Face Space Dockerfile
# Inherits from production build with HF port 7860 exposure

FROM --platform=$BUILDPLATFORM docker.io/node:22-slim@sha256:e9f565d32859f0cbfb52125eafe8be39390f24dac302dc3cdf566e8ba3ab21ee AS builder

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    python3 \
    make \
    g++ \
    && rm -rf /var/lib/apt/lists/*

COPY package*.json ./
COPY scripts/postinstall.js ./scripts/
RUN PUPPETEER_SKIP_DOWNLOAD=true npm ci --include=dev

COPY . .
RUN npm run build && npm run dashboard:ci -- --include=dev && npm run dashboard:build && rm -f dist/*.tsbuildinfo

FROM docker.io/node:22-slim@sha256:e9f565d32859f0cbfb52125eafe8be39390f24dac302dc3cdf566e8ba3ab21ee AS production

ENV NODE_ENV=production
# Hugging Face Spaces default port
ENV PORT=7860

RUN apt-get update && apt-get upgrade -y && apt-get install -y --no-install-recommends \
    fonts-liberation \
    libappindicator3-1 \
    libasound2 \
    libatk-bridge2.0-0 \
    libatk1.0-0 \
    libcups2 \
    libdbus-1-3 \
    libdrm2 \
    libgbm1 \
    libgtk-3-0 \
    libnspr4 \
    libnss3 \
    libx11-xcb1 \
    libxcomposite1 \
    libxdamage1 \
    libxrandr2 \
    xdg-utils \
    dumb-init \
    gosu \
    curl \
    unzip \
    procps \
    sqlite3 \
    ffmpeg \
    && rm -rf /var/lib/apt/lists/*

ENV PUPPETEER_SKIP_DOWNLOAD=true

RUN groupadd -r -g 997 openwa && useradd -r -u 997 -g openwa openwa

WORKDIR /app

COPY package*.json ./
COPY scripts/postinstall.js scripts/atomic-write.js scripts/patch-wwebjs-newsletter-preview.js scripts/patch-wwebjs-status.js scripts/patch-wwebjs-ready-sync.js scripts/patch-wwebjs-participant-arity.js scripts/patch-wwebjs-media-id.js scripts/patch-wwebjs-send-error.js scripts/patch-wwebjs-puppeteer.js scripts/patch-wwebjs-login-route.js scripts/patch-baileys-appstate.js scripts/patch-baileys-newsletter-create.js scripts/patch-baileys-pairing.js scripts/patch-baileys-media-stream.js scripts/patch-baileys-media-signal.js scripts/patch-baileys-status-ack.js scripts/patch-baileys-event-buffer.js ./scripts/

RUN npm ci --omit=dev --ignore-scripts \
    && node scripts/patch-wwebjs-newsletter-preview.js \
    && node scripts/patch-wwebjs-status.js \
    && node scripts/patch-wwebjs-ready-sync.js \
    && node scripts/patch-wwebjs-participant-arity.js \
    && node scripts/patch-wwebjs-media-id.js \
    && node scripts/patch-wwebjs-send-error.js \
    && node scripts/patch-baileys-appstate.js \
    && node scripts/patch-baileys-newsletter-create.js \
    && node scripts/patch-baileys-pairing.js \
    && node scripts/patch-baileys-media-stream.js \
    && node scripts/patch-baileys-media-signal.js \
    && node scripts/patch-baileys-status-ack.js \
    && node scripts/patch-baileys-event-buffer.js \
    && node scripts/patch-wwebjs-puppeteer.js \
    && node scripts/patch-wwebjs-login-route.js \
    && rm -rf node_modules/typescript node_modules/ts-node node_modules/.bin/tsc node_modules/.bin/tsserver \
        node_modules/.bin/ts-script node_modules/.bin/ts-node* \
    && npm cache clean --force

RUN npm install -g npm@12.2.1 && npm cache clean --force

RUN mkdir -p /opt/puppeteer && \
    PUPPETEER_CACHE_DIR=/opt/puppeteer ./node_modules/.bin/puppeteer browsers install 'chrome@158.0.8127.88' && \
    chown -R openwa:openwa /opt/puppeteer && \
    chrome_path=$(find /opt/puppeteer/chrome/linux*/chrome-linux64/chrome | head -n 1) && \
    ln -s "$chrome_path" /usr/local/bin/puppeteer-chrome

ENV PUPPETEER_EXECUTABLE_PATH=/usr/local/bin/puppeteer-chrome

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/dashboard/dist ./dashboard/dist

RUN mkdir -p ./data/sessions ./data/media ./data/plugins && \
    chown -R openwa:openwa ./data

ENV HOME=/app/data
ENV XDG_CONFIG_HOME=/tmp/.config
ENV XDG_CACHE_HOME=/tmp/.cache

COPY scripts/backup.sh scripts/restore.sh scripts/lib-env.sh ./scripts/
COPY docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh
RUN chmod +x /usr/local/bin/docker-entrypoint.sh

EXPOSE 7860

HEALTHCHECK --interval=30s --timeout=10s --start-period=30s --retries=3 \
    CMD curl -f "http://localhost:7860/api/health/ready" || exit 1

ENTRYPOINT ["dumb-init", "--", "/usr/local/bin/docker-entrypoint.sh"]
CMD ["node", "dist/main"]
