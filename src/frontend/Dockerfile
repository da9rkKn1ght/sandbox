FROM node:22-bookworm-slim AS builder

WORKDIR /app

COPY src/frontend/package*.json ./
RUN npm ci

COPY src/frontend/ .

RUN NODE_OPTIONS=--openssl-legacy-provider npm run build


FROM nginx:alpine AS runtime

COPY src/frontend/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]