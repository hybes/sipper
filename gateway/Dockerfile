# syntax=docker/dockerfile:1
FROM node:24.24.0-bookworm-slim@sha256:57701ab7c5e907b8a28c043c4ae5dad66156fc2016bc05602f07d688cf2c0202
ENV NODE_ENV=production
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --ignore-scripts && npm cache clean --force \
    && install -d -o node -g node -m 0700 /var/lib/sipper-gateway
COPY src/ ./src/
USER node
STOPSIGNAL SIGTERM
CMD ["node", "src/main.mjs"]
