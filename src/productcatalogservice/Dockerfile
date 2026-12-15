# Build stage
FROM --platform=$BUILDPLATFORM golang:1.27.1 AS base

ARG TARGETOS=linux
ARG TARGETARCH=amd64

FROM base AS builder

WORKDIR /src

COPY go.mod go.sum ./

RUN go mod download

COPY . .

RUN CGO_ENABLED=0 GOOS=${TARGETOS} GOARCH=${TARGETARCH} go build -ldflags="-s -w" -o /go/bin/server .

# Runtime stage
FROM gcr.io/distroless/static-debian13:nonroot

WORKDIR /src

COPY --from=builder /go/bin/server /src/server

USER nonroot:nonroot

COPY ./products.json ./products.json

EXPOSE 3550

ENTRYPOINT [ "/src/server" ]