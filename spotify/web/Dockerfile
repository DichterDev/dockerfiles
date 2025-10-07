FROM oven/bun:1.2-slim as builder

WORKDIR /app

COPY package.json bun.lockb* ./

RUN bun install --frozen-lockfile

COPY . .

RUN bun run build

FROM caddy:2-alpine as runner

WORKDIR /usr/share/caddy

COPY --from=builder /app/dist .

COPY ./Caddyfile /etc/caddy/Caddyfile

EXPOSE 80

