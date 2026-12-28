# Build from the repository root. Pin Node by digest and copy only executable sources.
FROM node:22.11-alpine@sha256:b64ced2e7cd0a4816699fe308ce6e8a08ccba463c757c00c14cd372e3d2c763e
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --ignore-scripts --no-audit --no-fund && npm cache clean --force
COPY lib/payout-split.js ./lib/
COPY payout-bot/*.js ./payout-bot/
USER node
ENTRYPOINT ["node","payout-bot/index.js"]
