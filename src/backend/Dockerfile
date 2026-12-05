
FROM golang:1.27.3-alpine3.24 AS builder

WORKDIR /app

COPY src/backend/go.mod src/backend/go.sum ./

RUN --mount=type=cache,target=/go/pkg/mod \
    go mod download

COPY src/backend/ .


FROM builder AS test

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    go test ./...

FROM builder AS build

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    CGO_ENABLED=0 GOOS=linux go build \
    -ldflags="-w -s" \
    -o app \
    ./cmd/api

FROM scratch AS runtime

WORKDIR /app

COPY --from=build /app/app ./app

EXPOSE 8081

CMD ["./app"]
