# ---------- Build stage ----------
FROM node:20-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

ENV NODE_OPTIONS=--max_old_space_size=4096
RUN npm run build


# ---------- Runtime stage ----------
FROM nginxinc/nginx-unprivileged:alpine

# Copy build output (no rm needed)
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 8080
